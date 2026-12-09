---
title: "从零实现一个 LSM 存储引擎"
date: 2024-06-08
draft: false
tags: ["rust", "storage", "lsm"]
summary: "MemTable、SSTable、Compaction —— 把 LSM 拆成四个能单独测的模块。"
---

LSM 的本质是把随机写变成顺序写。所有复杂度都来自同一个约束：**磁盘只适合追加**。

## 四个模块

| 模块 | 职责 | 关键点 |
|---|---|---|
| MemTable | 内存里的有序表 | 跳表或 BTreeMap |
| WAL | 崩溃恢复 | 先写日志再改内存 |
| SSTable | 不可变的有序文件 | 块索引 + 布隆过滤器 |
| Compaction | 合并小文件 | 分层或分级策略 |

## MemTable 为什么要有序

因为它最终要按顺序刷成 SSTable。如果内存里是无序的，落盘前就得排序，等于把一次顺序写变成了一次全量排序。
用 `BTreeMap` 是最省事的；要更高并发就上跳表，读写分离。

## SSTable 的读路径

一次读请求会依次查：MemTable → Immutable MemTable → 各层 SSTable（从新到旧）。
每层内部靠布隆过滤器挡掉大部分文件，剩下的才真正读块索引。

```rust
fn get(&self, key: &[u8]) -> Option<Vec<u8>> {
    if let Some(v) = self.memtable.get(key) { return Some(v); }
    for level in &self.levels {
        for sst in level.iter().rev() {
            if !sst.might_contain(key) { continue; }
            if let Some(v) = sst.get(key) { return Some(v); }
        }
    }
    None
}
```

## Compaction 的取舍

分层（leveled）读放大低、写放大高；分级（tiered）反过来。
没有银弹，只有你的读多还是写多。个人项目里，我建议先用简单的 size-tiered，把正确性跑通再说。

## 验证方式

写完每个模块都要能单独测：MemTable 测并发，WAL 测断电恢复（直接 kill 进程），
SSTable 测损坏文件的容错。最后用 YCSB 的 workload A 跑一遍，心里才有底。
