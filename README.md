# today-hooked-ux

```yaml
skill: hooked-ux
repo: https://github.com/AlibabaDamo888/today-hooked-ux
for: Today (todayai.cn) local skill
category: design
what: "上瘾模型（Hooked）：用「触发 → 行动 → 可变奖励 → 投入」四步设计习惯循环（通知、连续打卡、奖励、动态流），也能用它检查这东西是不是在操纵人。"
use_when:
  - "「怎么让用户养成使用习惯」「连续打卡/推送怎么设计」"
  - "反思自己的产品有没有操纵用户"
not_for:
  - "成瘾性赌博机制"
  - "纯推送文案"
triggers:
  - "怎么让用户经常来"
  - "打卡机制怎么设计"
  - "通知怎么推"
  - "这设计是不是在操纵人"
skill_path: ~/.today/skills/user/hooked-ux/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-hooked-ux.git ~/.today/skills/user/hooked-ux
commands:
  - "读 references/upstream-skill.md 的完整流程（wondelai/skills）"
input: "产品/功能描述"
output: "四步循环设计 + 自检"
runtime: "纯提示词"
upstream: https://github.com/wondelai/skills
upstream_stars: "4,373"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [wondelai/skills](https://github.com/wondelai/skills)（2026-12-28：4,373 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-hooked-ux.git ~/.today/skills/user/hooked-ux
```

说「用上瘾模型帮我设计一个打卡机制」。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/case-studies.md
references/ethical-boundaries.md
references/habit-testing.md
references/neuroscience-foundations.md
references/product-applications.md
references/rewards.md
references/triggers.md
references/upstream-skill.md
```

## 致谢

- 上游：[wondelai/skills](https://github.com/wondelai/skills)

## 许可证

MIT，见 `LICENSE`。
