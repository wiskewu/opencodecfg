---
name: When Stuck - Problem-Solving Dispatch
description: 根据你卡住的方式将问题 dispatch 到正确的问题解决技术
when_to_use: 当卡住但不确定对特定类型的卡住应用哪种问题解决技术时
version: 1.1.0
---

# 卡住时 - 问题解决调度

## 概述

不同的卡住类型需要不同的技术。这个技能帮助你快速识别应该使用哪种问题解决技能。

**核心原则：** 将卡住症状与技术匹配。

## 快速调度

```dot
digraph stuck_dispatch {
    rankdir=TB;
    node [shape=box, style=rounded];

    stuck [label="You're Stuck", shape=ellipse, style=filled, fillcolor=lightblue];

    complexity [label="Same thing implemented 5+ ways?\nGrowing special cases?\nExcessive if/else?"];
    innovation [label="Can't find fitting approach?\nConventional solutions inadequate?\nNeed breakthrough?"];
    patterns [label="Same issue in different places?\nFeels familiar across domains?\nReinventing wheels?"];
    assumptions [label="Solution feels forced?\n'This must be done this way'?\nStuck on assumptions?"];
    scale [label="Will this work at production?\nEdge cases unclear?\nUnsure of limits?"];
    bugs [label="Code behaving wrong?\nTest failing?\nUnexpected output?"];

    stuck -> complexity;
    stuck -> innovation;
    stuck -> patterns;
    stuck -> assumptions;
    stuck -> scale;
    stuck -> bugs;

    complexity -> simp [label="yes"];
    innovation -> collision [label="yes"];
    patterns -> meta [label="yes"];
    assumptions -> invert [label="yes"];
    scale -> scale_skill [label="yes"];
    bugs -> debug [label="yes"];

    simp [label="skills/problem-solving/\nsimplification-cascades", shape=box, style="rounded,filled", fillcolor=lightgreen];
    collision [label="skills/problem-solving/\ncollision-zone-thinking", shape=box, style="rounded,filled", fillcolor=lightgreen];
    meta [label="skills/problem-solving/\nmeta-pattern-recognition", shape=box, style="rounded,filled", fillcolor=lightgreen];
    invert [label="skills/problem-solving/\ninversion-exercise", shape=box, style="rounded,filled", fillcolor=lightgreen];
    scale_skill [label="skills/problem-solving/\nscale-game", shape=box, style="rounded,filled", fillcolor=lightgreen];
    debug [label="skills/debugging/\nsystematic-debugging", shape=box, style="rounded,filled", fillcolor=lightyellow];
}
```

## 卡住类型 → 技术

| 你卡住的方式 | 使用这个技能 |
|--------------|--------------|
| **复杂度螺旋** - 同样的事情 5+ 种方式，不断增长的情况 | skills/problem-solving/simplification-cascades |
| **需要创新** - 传统解决方案不足，无法找到合适的方法 | skills/problem-solving/collision-zone-thinking |
| **重复模式** - 不同地方的相同问题，重新发明轮子 | skills/problem-solving/meta-pattern-recognition |
| **被假设强迫** - "必须这样做"，无法质疑前提 | skills/problem-solving/inversion-exercise |
| **规模不确定** - 能在生产环境工作吗？边缘情况不清晰？ | skills/problem-solving/scale-game |
| **代码坏了** - 行为错误，测试失败，意外输出 | skills/debugging/systematic-debugging |
| **多个独立问题** - 可以并行调查 | skills/collaboration/dispatching-parallel-agents |
| **根本原因未知** - 症状清晰，原因隐藏 | skills/debugging/root-cause-tracing |

## 流程

1. **识别卡住类型** - 什么症状与上面匹配？
2. **加载那个技能** - 阅读具体技术
3. **应用技术** - 遵循其流程
4. **如果仍然卡住** - 尝试不同的技术或组合

## 组合技术

一些问题需要多种技术：

- **简化 + 元模式**：找到模式，然后简化所有实例
- **碰撞 + 翻转**：强制隐喻，然后翻转其假设
- **简化 + 简化**：极端揭示要消除什么

## 记住

- 将症状与技术匹配
- 一次使用一种技术
- 如果第一种无效则组合
- 记录你尝试了什么
