---
name: hooked-ux
description: "上瘾模型（Hooked）：用「触发 → 行动 → 可变奖励 → 投入」四步设计习惯循环（通知、连续打卡、奖励、动态流），也能用它检查这东西是不是在操纵人。用户说「怎么让用户经常来」时用。"
metadata:
  version: "today.1"
  today:
    category: design
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# hooked-ux（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：「怎么让用户养成使用习惯」「连续打卡/推送怎么设计」
- **用**：反思自己的产品有没有操纵用户
- **不用**：成瘾性赌博机制
- **不用**：纯推送文案

## 怎么做

1. 画四步循环：外部/内部触发、最简单的行动、可变奖励、用户投入了什么。
2. 每个环节给 1–2 个具体设计。
3. 伦理自检：是不是在利用用户弱点？给一个「不操纵」的底线。

## 规则

- 必须做伦理自检。
- 奖励要可变但不要赌博化。
