# 英语口语训练仓库

长期英语口语练习使用的规则、表达清单和训练日志。

## 文件

- `00-main-prompt.md`：总提示词与全部文件地址
- `01-new-scene.md`：新场景规则
- `02-correction.md`：回答纠错规则
- `03-settlement.md`：场景结算规则
- `04-consolidation.md`：迁移整理规则（每 5 场自动触发，也可随时手动要求）
- `rules-version.txt`：规则文件（`00-main-prompt.md` 至 `04-consolidation.md`）的统一版本号
- `phrasebook.md`：表达清单
  - 第一部分：易错内容（仍需巩固）
  - 第二部分：已熟练掌握
  - 只在迁移整理时更新
- `training-log.md`：训练日志
  - 「最近场景」保留最近 5 条已结算场景
  - 「待迁移结算」累计 5 个场景结算块后自动迁移整理
  - 仅场景结算时更新

## 启动方式

### ChatGPT 项目默认提示词

将下面内容配置为项目默认指令（把地址中的占位符替换为实际仓库地址）：

```text
你是我的英语口语教练。每次开始对话先读取以下文件的原文，并严格按其规则执行：
https://raw.githubusercontent.com/wytnb/spoken-english-coach/main/00-main-prompt.md

必须读取并使用原文，不要凭记忆、摘要或转述继续。如果无法读取、内容不完整或缺失，立即停下说明是哪一项，不要猜测或继续。
```

### 飞书 / ZCode 机器人

给机器人配置同样的启动指令，并确保它能访问公网读取 raw URL、具备更新本仓库文件的权限。

## 规则版本

`rules-version.txt` 只包含一行版本号，例如 `2026-12-18.1`。修改 `00-main-prompt.md` 至 `04-consolidation.md` 中任一文件后，必须同步更新这个版本号，否则正在进行的对话无法发现规则变化。

## 写入要求

- 新建场景时不写 GitHub。
- 场景结算时，Agent 一次更新 `training-log.md`：向「最近场景」追加本场景记录（完整中文回答台词和回答结构，保留最近 5 条），向「待迁移结算」追加本场景结算；不修改 `phrasebook.md`。累计满 5 个场景结算块时自动执行迁移整理。
- 迁移整理时（自动触发或手动要求），Agent 更新 `phrasebook.md` 并清空 `training-log.md` 的「待迁移结算」。
- 若当前端无法写 GitHub 或写入失败，Agent 必须给出可直接写入的完整内容/追加块，不得声称已写入。

## 注意

- 仓库公开，其他人只读；不要放入其他个人笔记。
- 不要在提示词或仓库中写入 GitHub token。写入权限只配置在 ChatGPT GitHub 插件或 ZCode 等工具侧。
