# English Speaking Coach Skill（英语口语陪练技能）

[English](./README.md) | **简体中文**

一个可移植、跨 Agent 通用的英语口语训练 Skill，覆盖每天 20 分钟实战练法、去中式英语「诊断反推法」、雅思口语冲 7 分 / 外企英文面试模拟，以及手机端「置顶复盘专用对话」闭环，帮助你从「哑巴英语」进阶到自然流畅表达。

全面兼容 **Antigravity**、**Codex**、**Claude Code** 以及任何支持标准 `SKILL.md` 格式的 AI Agent。

> 完整中文版技能文档：[SKILL.zh-CN.md](./SKILL.zh-CN.md) ｜ [完整练法说明](./references/methodology.zh-CN.md) ｜ [5 套提示词中文指南](./references/prompts.zh-CN.md)

## 核心亮点

- **拒绝无效闲聊，也拒绝逐句打断**：自然语速、回复精简（每次最多 2–3 句短句）、每次只问 1 个问题、停顿想词不抢话；默认全英文，仅在说出 `"explain in Chinese"` 时切中文解释；对话中**绝不打断纠错**，结束时只挑**最不自然的 3 处**给出地道表达 + 1 行中文提示，并要求立刻大声跟读。
- **三大使用模式合一**：
  - **Mode A — Agent 直接陪练**：在任意 AI Agent 对话中直接严格按规则实战演练。
  - **Mode B — 实时语音 AI 配套**：按你的水平与场景，一键生成可直接粘贴进 Gemini 4 Live / Google AI Studio（`https://aistudio.google.com/live?model=gemini-4-live`）、ChatGPT Live 或其他语音 AI 的定制提示词。
  - **Mode C — 置顶复盘专用对话与批量归档**：专为手机端设计的「练存分离」闭环，既可在手机置顶复盘对话里轻量存档与周测，也可随时批量同步到本地 Markdown 笔记库。
- **四大核心训练模块**：
  1. **每天 20 分钟标准练法（`3 + 12 + 5`）**：3 分钟热身 + 12 分钟真实场景角色扮演 + 5 分钟复盘与大声跟读。
  2. **诊断反推法（去中式英语）**：先自由聊 5 分钟，再从你真实卡壳和直译的地方反推出 3 个日常高频地道搭配（避开教科书习语和生僻俚语），紧接场景迁移造句 + 无提示突击抽测。
  3. **雅思口语冲 7 分 / 外企英文面试模拟**：不背标准答案、用真实经历反复打磨；包含每日 Part 2 题卡 + Part 3 深度追问（亮明态度 + 原因 + 身边小例子），以及每周完整 Part 1–3 模考。
  4. **视频 Live / 共享屏幕复述与日常输入**：开摄像头由近及远聊眼前画面、共享屏幕不看翻译直接英文复述海外博客/视频核心观点，以及日常刷手机攒输入材料的习惯。
- **次日短语自动复用闭环**：每次练完自动生成仅约 1 KB（~250–350 tokens）的精简 **Pocket Recap**，写入 `./notes/`（无本地文件权限时自动输出可复制代码块），并在次日开练热身时自动带入昨天的 3 个短语与 3 个新开场白。

## 仓库目录结构

```text
english-speaking-coach/
├── SKILL.md                        # 跨 Agent 主技能文件（英文标准版）
├── SKILL.zh-CN.md                  # 完整中文版技能指令文件
├── README.md                       # 仓库说明与安装指南（英文）
├── README.zh-CN.md                 # 仓库说明与安装指南（简体中文）
├── .gitignore                      # 忽略个人每日复盘记录，仅保留模板
├── references/
│   ├── prompts.md                  # 5 套标准口语练习提示词（英文版）
│   ├── prompts.zh-CN.md            # 5 套标准口语练习提示词（中文说明 + 英文提示词正文）
│   ├── methodology.md              # 完整练法、手机端方案与输入习惯（英文版）
│   └── methodology.zh-CN.md        # 完整练法、手机端方案与输入习惯（中文版）
└── notes/
    ├── recaps/
    │   └── _template.md            # 每日 Pocket Recap 模板
    ├── mistake-book.md             # 口语错题本模板
    └── phrase-bank.md              # 地道口语表达库模板
```

> 说明：绝大多数 AI Agent 默认自动识别 `SKILL.md`。如果你想完全使用中文版指令驱动 Agent，可直接参考 [SKILL.zh-CN.md](./SKILL.zh-CN.md)，或在本地克隆后将 `SKILL.zh-CN.md` 内容替换至 `SKILL.md`。5 套英文提示词正文始终保留英文，以确保发给英语陪练 AI 时效果最纯正。

## 安装与跨 Agent 复用

将本仓库克隆到对应 Agent 的 `skills/` 目录即可即插即用：

### Antigravity
- **全局安装**：
  ```bash
  git clone https://github.com/NeilAiLife/english-speaking-coach.git ~/.gemini/config/skills/english-speaking-coach
  ```
- **项目级安装**：
  ```bash
  git clone https://github.com/NeilAiLife/english-speaking-coach.git .agents/skills/english-speaking-coach
  ```

### Codex
```bash
git clone https://github.com/NeilAiLife/english-speaking-coach.git ~/.codex/skills/english-speaking-coach
```

### Claude Code / 其他支持 `SKILL.md` 的 Agent
将仓库克隆到对应 Agent 的 `skills/` 目录（例如 `.claude/skills/english-speaking-coach` 或 `.agents/skills/english-speaking-coach`）即可自动加载。

## 快速上手示例

安装完成后，直接在对话中说：

- `"开始今天的 20 分钟英语口语练习（场景：咖啡馆认识新朋友）"`
- `"给我生成今天站会解释项目延期的 Gemini 4 Live 提示词"`
- `"开始诊断反推练习，话题是最近用的 AI 工具"`
- `"来一场雅思口语 Part 1–3 模考"`
- `"把刚才在手机上生成的 Pocket Recap 归档到错题本和短语库"`

## 核心触发口令一览

| 口令 | 作用 |
| :--- | :--- |
| `"explain in Chinese"` | 临时切中文简要解释，下一轮自动回到英文 |
| `"wrap up"` | 结束对话，只挑最不自然的 3 处给出地道改写 + 1 行中文提示，并要求大声跟读 |
| `"end scene"` | 结束角色扮演，退出角色并给出语言反馈 |
| `"diagnose"` | 结束 5 分钟自由聊，反推 3 个日常高频地道表达并进入场景迁移与抽测 |
