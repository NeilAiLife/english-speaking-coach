# Full Methodology Reference (每天 20 分钟完整练法说明)

A structured daily spoken-English training system covering daily 20-minute practice, real-world roleplay, diagnostic reverse-engineering, IELTS Band 7 / English interview mocks, video/screen-share practice, and daily input habits.

---

## 1. Why This Method Works (核心理念)

- **Why aimless chatting fails**: Starting with `"Let's talk English"` causes you to recycle only simple expressions you already know while the AI mirrors your simple level without pushing or correcting you.
- **Why constant interruption fails**: Having the AI correct every sentence mid-turn (tense, prepositions, articles) destroys speaking flow and kills motivation.
- **The sweet spot — 20 minutes/day**: Longer sessions cause fatigue and make you quit; shorter sessions lack enough speaking volume. Consistency (even getting past the first week) beats marathon cramming.
- **Recommended live voice tool — Gemini 4 Live**: First-token latency dropped to ~0.39s (over 3x faster than previous generation), making real-time spoken turns feel natural rather than sluggish. Entry: Gemini App Live voice/video or `https://aistudio.google.com/live?model=gemini-4-live`. *(The same methodology and prompts also work with ChatGPT Live or any other voice/text AI agent.)*

---

## 2. Daily 20-Minute Routine (`3 + 12 + 5`)

| Block | Duration | Goal & Execution |
| :--- | :--- | :--- |
| **1. Warm-up (热身)** | **3 min** | Talk casually about one small thing that happened today. Ignore mistakes completely — the only goal is opening your mouth and warming up. |
| **2. Real-World Roleplay (场景角色扮演)** | **12 min** | Enter one genuinely useful scenario (travel: restaurant ordering, hotel room change, hostel check-in, meeting a foreign classmate at a café; work: English meeting report, standup delay, aligning with clients). Stay in character; when stuck, get only a tiny keyword/context nudge. |
| **3. Review & Repeat Aloud (复盘跟读)** | **5 min** | Pick ONLY the 3 sentences that hurt naturalness the most. Listen to the native versions + 1-line Chinese tips, then **immediately repeat all 3 out loud**. |

**Post-session habit (don't skip)**:
- Do NOT close the window after voice practice. Switch back to text in the same thread and run the **Pocket Recap** prompt.
- Save the recap into your **Pinned Recap Thread (置顶复盘专用对话)**, phone Notes/Obsidian, or local `./notes/recaps/`.
- Whenever you speak with real native speakers and stumble on a sentence, feed those awkward sentences to the AI for native rewrites and save them into `./notes/mistake-book.md`.

---

## 3. Mobile Storage Strategy: Pinned Recap Thread (手机端「练存分离」与置顶复盘专用对话)

When practicing on a phone (e.g., Gemini App Live) without direct access to a PC's local disk, use **Practice vs. Storage Separation**:

- **Context footprint reality**:
  - One daily **Pocket Recap** is only ~250–350 tokens (~1 KB of plain text).
  - 30 days ≈ ~10k tokens (~30 KB); **90 days ≈ ~30k tokens (~100 KB)** — tiny for modern long-context models.
  - What actually bloats a conversation is **20 minutes of raw daily chatting** (~2,000–4,000 tokens/day + voice session state), which causes instruction drift after 1–2 weeks if kept in one single thread.
- **Recommended Mobile Workflow (置顶复盘专用对话)**:
  1. **Practice thread**: Run daily voice/video practice in a normal Gemini Live chat (start a fresh practice thread every few days or weekly so System Instructions stay sharp).
  2. **Extract recap**: Right after finishing voice chat, switch to text in that same thread and send the **Pocket Recap** prompt.
  3. **Store in Pinned Recap Thread**: Copy ONLY the ~1 KB Pocket Recap into one dedicated **pinned text chat** (e.g., named `"英语口语复盘本"`). Do **not** hold 20-minute casual chats inside this pinned thread.
  4. **Reuse & weekly quiz**: Before the next day's practice, check yesterday's 3 phrases & 3 conversation starters in the pinned recap thread; weekly, ask the thread to quiz you on your recent expressions without hints.
  5. **Optional desktop sync**: Every 1–2 weeks (or whenever convenient on desktop), paste accumulated recaps into any local AI agent running this skill (Antigravity, Codex, Claude Code, etc.) to batch-archive into `./notes/recaps/`, `./notes/mistake-book.md`, and `./notes/phrase-bank.md`.
- **Offline / app alternatives on mobile**:
  - Paste the Pocket Recap into a pinned **Phone Notes** document (Apple Notes / system notes) or **Obsidian** synced via cloud.
  - If Google Workspace / Keep extensions are enabled in Gemini App, ask Gemini to append the Pocket Recap directly to a Google Keep note.
  - To avoid re-typing prompts on mobile, save Prompt 1 in a **Gemini Gem** or bind Prompts 1–5 to phone keyboard text-replacement shortcuts.

---

## 4. Diagnostic Reverse-Engineering (诊断反推法 — 去中式英语)

Why memorizing *"100 Native Spoken Expressions"* lists fails: they are disconnected from what you actually want to say in daily life.

Native speakers do not assemble sentences word-by-word from Chinese like building blocks; they retrieve ready-made chunks/collocations.
- **Chinglish literal translation**: `I wanted to reply to you earlier, but I forgot`
- **Native spoken chunk**: `I meant to get back to you sooner, it totally slipped my mind`

**3-Phase Execution**:
1. **Phase 1 (5 min)**: Free-talk on a topic you actually discuss (work stress, travel, living in a new city, recent AI news/tools, weekend plans). Zero corrections.
2. **Phase 2 (`"diagnose"`)**: Extract **3 everyday expressions** targeting your exact pauses and repeated basic words (no textbook idioms, no obscure slang). Hear a short example and shadow/repeat immediately.
3. **Phase 3 (Transfer + Delayed Recall)**: Practice each expression in **2 fresh real-life situations** (if awkward, AI casually echoes the smoother version for you to repeat). A few minutes later, answer **1 surprise prompt with no hints** to lock in recall.

---

## 5. IELTS Speaking Band 7 & Foreign Company Interviews

- **Golden rule**: Never memorize "standard/model answers." Examiners hear dozens of candidates daily and spot memorized scripts immediately (and one follow-up question exposes it). Instead, polish **your own real experiences** repeatedly on the same cue card.
- **Voice setup**: Choose a **British accent** in AI Studio or Gemini App for realistic exam feel.
- **Daily single-card drill**:
  1. Pick 1 high-frequency Part 2 cue card (an unforgettable trip, someone who influenced you, an indispensable tool).
  2. Take **1 minute** to jot down **keywords only**.
  3. Speak continuously for **2 full minutes** without interruption (simple sentences or pauses are fine on pass 1 — hit the duration first).
  4. Get ONLY the **3 biggest drags** across Fluency & Coherence, Vocabulary, Grammar, and Pronunciation, then **immediately speak pass 2**.
  5. Answer **3 deeper Part 3 follow-up questions** tied to your Part 2 story. Never stop at `Yes, I think so` — always use: **Stance (亮明态度) + Reason (原因) + Small personal example (身边小例子)**.
- **Weekly full mock**: Run a full Part 1 → Part 2 → Part 3 session once a week, and save every stumbling sentence into your mistake book (`./notes/mistake-book.md`). Far more effective than blindly grinding dozens of random tests.
- **Interview variant**: Swap examiner for job interviewer; organize your real stories in Chinese first if needed, then iterate in English.

---

## 6. Video Live & Screen-Share Routines (开着视频 Live 聊眼前的一切)

Solves the *"running out of things to say"* problem by anchoring English to real visual surroundings and real content.

### A. Camera Live (边做事边练生活英语 — 由近及远)
- **Stage 1 — At home (closest environment)**: Point the camera at your room, living room, kitchen, or bedroom; let Gemini Live describe and chat about everyday objects you see every single day (daily visual reminders reinforce vocabulary automatically). Phone on a chest mount while cooking/doing chores works great.
- **Stage 2 — Expand outward**: Once home scenes feel comfortable, extend to the office, subway commute, or your regular downstairs breakfast shop — practice wherever you go.

### B. Screen-Share Retelling (共享屏幕练观点输出)
- When browsing newly published overseas English AI blogs, news, or industry videos:
  1. Read or watch a section **without looking at a Chinese translation**.
  2. Share your screen with Gemini Live and retell in English:
     - What **2 main points** it covered;
     - What **you personally found interesting**.
  3. Let Gemini Live ask follow-up questions based on your viewpoint.

---

## 7. Daily Input Habits (刷手机顺手攒对口输入)

Build natural spoken material effortlessly during casual phone time:
1. **Foreign vloggers visiting China**: Watch how native speakers describe familiar Chinese cities, food, transport, and daily life in natural English.
2. **TikTok comment sections**: Observe how native speakers banter, joke, and react casually.
3. **Mental translation of Chinese posts/subtitles**: While scrolling Chinese content, mentally translate captions/sentences into English on the fly to immediately expose missing words and collocations.
