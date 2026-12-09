---
title: "Model serving with Rust"
date: 2024-01-20
draft: false
tags: ["rust", "inference", "systems"]
summary: "用 Rust 搭一个最小可用的推理服务：请求解析、动态批处理、超时与背压。"
---

推理服务的瓶颈很少在模型本身。多数时候，时间花在排队、序列化和无效的批处理上。
这篇记录我用 Rust 做的一个最小实现，以及几个踩过的坑。

## 结构

一个请求进来，经过三层：

1. **协议层**：HTTP/JSON 解析，校验 `max_tokens`、`temperature` 这些参数。
2. **调度层**：把请求攒成 batch，等一个固定的时间窗口（比如 5ms），或者攒够 32 条就发车。
3. **执行层**：把 batch 交给引擎，拿回 token 流，再按请求拆开。

关键在于第二层。朴素实现是「来一个跑一个」，GPU 利用率能低到 10%。而固定批大小又会让首 token 延迟飙高。
所以真正的选择是**连续批处理**：每一步解码结束后，退出的请求让位，等待队列里的新请求立刻补进来。

## 一个容易写错的地方

```rust
// 错误示范：await 在锁内，整条链路被一个慢请求卡死
let mut queue = self.queue.lock().await;
let batch = queue.drain(..32).collect::<Vec<_>>();
let out = engine.run(batch).await;
```

锁必须在 `run` 之前释放。批处理是异步的，锁内 `await` 会让所有生产者也跟着等。

## 超时

超时不要只做在 HTTP 层。一个请求可能已经进了 batch，这时候 HTTP 层超时只是让客户端断开，
计算资源照样被占着。正确做法是把取消信号带进调度器，让它在下一轮 batch 组装时把该请求剔除。

## 小结

- 批处理窗口是个可调参数，直接决定首 token 延迟和吞吐的取舍
- 任何持有资源的 `await` 都要检查是否在锁内
- 超时要传递到执行层，而不是停在网络层
