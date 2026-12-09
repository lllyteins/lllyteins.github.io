---
title: "KV Cache 与连续批处理"
date: 2025-03-15
draft: false
tags: ["inference", "llm", "performance"]
summary: "显存是怎么被 KV cache 吃掉的，以及为什么连续批处理能把吞吐拉高一个数量级。"
---

自回归解码时，每生成一个 token 都要和前面所有 token 做注意力。如果不缓存，复杂度是 O(n²)；缓存了，每步就是 O(n)。

## 显存账

KV cache 的大小是：

```
2 × layers × heads × head_dim × seq_len × batch × dtype_bytes
```

以 7B 模型、4k 上下文、fp16 为例，单条序列大约 1GB。一张 24G 的卡，模型权重占 14G，
剩下的 10G 只够放不到 10 条并发序列。这就是为什么吞吐上不去——不是算力不够，是显存被占满了。

## PagedAttention 解决了什么

朴素实现给每条序列预分配最大长度的连续显存，浪费在「预留但用不到」上。
PagedAttention 把 KV cache 切成固定大小的 block，按需分配，逻辑上连续、物理上离散。
显存利用率能从 20-30% 提到 90% 以上。

## 连续批处理

传统批处理要等最慢的那条序列结束，整批才能释放。连续批处理在每一步都重新组批：

```python
while running or waiting:
    # 每步结束后，退出的请求让位
    running = [s for s in running if not s.finished]
    # 空出来的槽位立刻补新请求
    while waiting and len(running) < max_batch:
        running.append(waiting.pop(0))
    step(running)
```

代价是调度开销和更复杂的状态管理，收益是吞吐翻几倍。

## 工程上的取舍

- 批越大，单步延迟越高，但总吞吐更好
- 前缀缓存（prefix caching）对多轮对话收益极大，对一次性请求没用
- 量化 KV cache（int8）能省一半显存，精度损失通常可接受

## 小结

推理优化里，显存管理比算子优化更值得先做。先把 KV cache 的浪费堵住，再谈别的。
