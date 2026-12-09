# Mini-AgentStack

> 从底层算子、KV Cache 调度到上层 Harness Agent 与全链路评测的垂直 Coding 学习实验台。

本项目把大模型与 Agent 工程的「八股 + 实战」收敛成 **1 个四层强咬合的工程闭环**。上层 Agent 的上下文拼装、记忆压缩与并发调用，会直接驱动底层推理引擎的 `KV Cache` 占用、`RadixAttention` 前缀命中率与 `TTFT` 指标变化。

---

## 整体架构

```text
[Layer 4 · Eval & 可观测]      ← 同时盯「任务正确率」+「TTFT / Cache 命中率 / 成本」
        ▲
[Layer 3 · Agent 应用层]        ← Mini Harness + 复合检索 + 记忆三层治理
        ▲  （把 Context 拼装、工具定义、记忆压缩变成可测的前缀请求）
[Layer 2 · 推理调度网关层]      ← Continuous Batching + RadixAttention 前缀树 + 路由
        ▲  （把长会话、多轮 Prefix 切块映射到物理 KV Block）
[Layer 1 · 算子与模型内核层]    ← 手搓微型 Transformer（RMSNorm/RoPE/SwiGLU/GQA）+ KV Cache
```

---

## 四个跨层联动实验

1. **手搓算子 + 物理 KV Cache 显存账本**：用 PyTorch（Mac CPU/MPS 可跑）手搓 `RMSNorm`、`RoPE`、`SwiGLU`、`GQA` 与 `BlockTable` 分页显存，观测上层多轮对话带来的真实块分配与驱逐。
2. **Prompt Caching 破坏与修复实验**：故意在 System Prompt 插入时间戳或打乱工具顺序，观测底层 `RadixAttention` 命中率暴跌与 `TTFT` 飙升；改用 `<system-reminder>` 后置动态状态验证恢复。
3. **记忆压缩 vs 长上下文显存置换**：对比「全量历史直塞」与「`Review / Dedup / Merge` 三层治理压缩记忆」在底层 KV Cache 显存占用与并发上限上的差异。
4. **双层统一 Trace 面板**：单次任务同时输出应用层结果（Golden Set 正确率、工具步数、Hook 拦截次数）与 Infra 指标（`TTFT`、`TPOT`、Prefix 命中率、算子耗时占比）。

---

## 里程碑与 Issues

- **总览蓝图**：[#1 · Mini-AgentStack 四层全栈学习架构与核心联动闭环](https://github.com/wycocoyu/mini-agent-stack/issues/1)
- **Layer 1 · Infra**：[#2 · 手搓微型 Transformer 与分页 KV Cache（RMSNorm / RoPE / SwiGLU / GQA）](https://github.com/wycocoyu/mini-agent-stack/issues/2)
- **Layer 2 · Infra**：[#3 · 推理调度网关：RadixAttention 前缀树与 Continuous Batching](https://github.com/wycocoyu/mini-agent-stack/issues/3)
- **Layer 3 · Agent**：[#4 · Mini Harness + 复合检索 + 记忆三层治理](https://github.com/wycocoyu/mini-agent-stack/issues/4)
- **Layer 4 · Eval**：[#5 · 全链路 Trajectory 可观测与双层指标评测底座](https://github.com/wycocoyu/mini-agent-stack/issues/5)
