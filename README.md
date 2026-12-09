# English Speaking Coach Skill

**English** | [简体中文](./README.zh-CN.md)

A portable, cross-agent AI skill for structured daily English speaking practice — progressing from mute English to fluent real-world communication and IELTS Speaking Band 7.

Compatible with **Antigravity**, **Codex**, **Claude Code**, and any AI agent supporting the standard `SKILL.md` format.

## Highlights

- **Strict Anti-Small-Talk Ground Rules**: Natural pace, brief 2–3 sentence replies, one question per turn, English-only unless `"explain in Chinese"` is spoken, zero mid-conversation nitpicking, and strictly **Top 3** native upgrades at wrap-up with immediate read-aloud repetition.
- **3 Operating Modes**:
  - **Mode A — Direct Agent Practice**: Practice directly in chat with any AI agent.
  - **Mode B — Live Voice AI Companion**: Output customized ready-to-paste prompts for Gemini 4 Live / Google AI Studio (`https://aistudio.google.com/live?model=gemini-4-live`), ChatGPT Live, or other live voice/video AI apps.
  - **Mode C — Pinned Recap Thread & Batch Archiving**: Designed for mobile "Practice vs. Storage Separation" (置顶复盘专用对话) and batch archiving into local Markdown notes.
- **4 Core Practice Tracks**:
  1. **Daily 20-Minute Routine (`3 + 12 + 5`)**: 3-min warm-up + 12-min real-world roleplay simulation + 5-min Top-3 review.
  2. **Diagnostic Reverse-Engineering (诊断反推法)**: Eliminate word-for-word Chinglish by extracting 3 everyday native expressions from your own free talk, followed by transfer drills and a delayed no-hint recall check.
  3. **IELTS Speaking Band 7 & English Interview Mock**: Daily Part 2 cue card drills, Part 3 follow-ups (Stance + Reason + Example), and weekly Part 1–3 mini-mocks.
  4. **Video Live, Screen-Share Retelling & Daily Input**: Near-to-far camera speaking routines and translation-free article/video retelling.
- **Next-Day Phrase Recycling**: Automatically saves tight ~1 KB **Pocket Recaps** into `./notes/` (or outputs copy-ready recaps for mobile pinned threads) and recycles yesterday's 3 phrases into today's warm-up.

## Repository Structure

```text
english-speaking-coach/
├── SKILL.md                        # Main cross-agent skill instructions (English)
├── SKILL.zh-CN.md                  # Full Chinese edition of skill instructions
├── README.md                       # Overview and installation guide (English)
├── README.zh-CN.md                 # Overview and installation guide (Simplified Chinese)
├── .gitignore                      # Ignores personal daily recaps while keeping templates
├── references/
│   ├── prompts.md                  # 5 ready-to-paste speaking practice prompt templates (English)
│   ├── prompts.zh-CN.md            # Chinese usage guide + 5 verbatim English prompts
│   ├── methodology.md              # Complete methodology, mobile workflow & input habits (English)
│   └── methodology.zh-CN.md        # Complete methodology, mobile workflow & input habits (Chinese)
└── notes/
    ├── recaps/
    │   └── _template.md            # Daily Pocket Recap template
    ├── mistake-book.md             # Persistent mistake book template
    └── phrase-bank.md              # Persistent native phrase bank template
```

## Installation (Cross-Agent)

Clone this repository into your agent's skills directory:

### Antigravity
- **Global**:
  ```bash
  git clone https://github.com/NeilAiLife/english-speaking-coach.git ~/.gemini/config/skills/english-speaking-coach
  ```
- **Workspace**:
  ```bash
  git clone https://github.com/NeilAiLife/english-speaking-coach.git .agents/skills/english-speaking-coach
  ```

### Codex
```bash
git clone https://github.com/NeilAiLife/english-speaking-coach.git ~/.codex/skills/english-speaking-coach
```

### Claude Code / Other `SKILL.md` Agents
Place the cloned folder inside your agent's configured `skills/` directory (e.g., `.claude/skills/english-speaking-coach` or `.agents/skills/english-speaking-coach`).

## Quick Start Examples

Once installed, simply ask your agent:

- `"开始今天的 20 分钟英语口语练习（场景：咖啡馆认识新朋友）"`
- `"给我生成今天站会解释项目延期的 Gemini 4 Live 提示词"`
- `"开始诊断反推练习，话题是最近用的 AI 工具"`
- `"来一场雅思口语 Part 1–3 模考"`
- `"把刚才在手机上生成的 Pocket Recap 归档到错题本和短语库"`

## Key Voice/Chat Commands

| Command | Action |
| :--- | :--- |
| `"explain in Chinese"` | Briefly explain in Chinese, then return to English |
| `"wrap up"` | End conversation & deliver ONLY the 3 least natural spots + native phrasing + 1-line Chinese tip |
| `"end scene"` | Exit roleplay character & deliver feedback |
| `"diagnose"` | Transition from 5-min free talk to 3 everyday native expressions + transfer drills |
