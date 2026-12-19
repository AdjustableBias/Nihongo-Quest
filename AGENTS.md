# Nihongo Quest — Project Context & Agent Rules

## 1. Repository & GitHub Pages Dual-File Versioning Rule (MANDATORY)
- **Target GitHub repository & directory:** `https://github.com/AdjustableBias/Nihongo-Quest` (branch: `main`, published via GitHub Pages from `docs/` at custom domain **`https://jsisnihongoquest.com`** — keep `docs/CNAME` and `docs/index.html` intact!).
  - **Live Home Portal:** `https://jsisnihongoquest.com/` (`docs/index.html`)
  - **Live 5th Grade URL:** `https://jsisnihongoquest.com/nihongo-quest-fifth-grade.html`
  - **Live 3rd Grade URL:** `https://jsisnihongoquest.com/nihongo-quest-third-grade.html`
- **Fast Git Commit Workflow (Works in both Local PC & Cloud Remote Projects — DO NOT push large HTML files via MCP):**
  To publish updates in ~1–2 seconds and keep local + Remote Project clones in sync:
  1. Pull latest `main` first (`git pull --rebase origin main`) whenever starting a new session.
  2. Edit the canonical HTML file in `docs/` using `edit_file`.
  3. Copy it to the dated snapshot filename (`cp` on Linux/Remote Project or `Copy-Item` on Windows).
  4. Update `AGENTS.md` if new weekly content or features were added, then stage, commit, and push with `git` (`git` on Linux/Remote Project or `C:\Program Files\Git\cmd\git.exe` on Windows): `git add docs/... AGENTS.md`, `git commit -m "..."`, `git push origin main`.
- **Dual-File Commit Rule (Dated Snapshot + Canonical Latest Page, all under `docs/`):**
  Every time we commit an update to either grade's HTML app, we MUST commit **two files** together under `docs/` (and keep local `docs/` workspace copies in sync):
  1. **Dated + Daily Counter Snapshot:** Current local date (`MM-DD-YYYY`) followed by a two-digit daily commit counter starting at `00` (`00` for the first commit of that day, then `01`, `02`, `03`, etc. for subsequent commits on the same day):
     - **Fifth Grade dated file:** `docs/MM-DD-YYYY-NN.html` (e.g., `docs/12-16-2026-00.html`, `docs/12-16-2026-01.html`).
     - **Third Grade dated file:** `docs/third-grade-MM-DD-YYYY-NN.html` (e.g., `docs/third-grade-12-16-2026-00.html`, `docs/third-grade-12-16-2026-01.html`).
  2. **Canonical Latest Page (always overwritten with the newest version of that grade):**
     - **Fifth Grade canonical latest:** `docs/nihongo-quest-fifth-grade.html`
     - **Third Grade canonical latest:** `docs/nihongo-quest-third-grade.html`

## 2. Current App Architecture & Shared Conventions
- **Self-contained single-file HTML apps:** Each edition is a standalone HTML file using Tailwind CSS CDN, Google Fonts (`Fredoka`, `Nunito`, `M PLUS Rounded 1c`), Tone.js synthesized SFX, browser `speechSynthesis` (`ja-JP`), responsive confetti canvas, and `localStorage`.
- **Distinct `localStorage` keys per grade (never collide on the same GitHub Pages origin):**
  - 5th Grade: `nihongo_quest_v2_state`
  - 3rd Grade: `nihongo_quest_g3_v1_state`
- **Saved Progress & Backwards-Compatibility Rule (MANDATORY):**
  - Never change `STORAGE_KEY`, existing `SECTIONS[].id` strings, or existing item `id`s (`vocab`, `kanjiChars`, `katakana`, `grammar`, `readingQs`, `spellings`, `sentences`, `writingVocab`), and always merge new `state` fields defensively in `loadState()` (`this.state = { ...this.state, ...parsed }` + field migrations) so older saved progress carries forward seamlessly as new weekly sections are appended.
  - **Warn Before Breaking/Altering Progress:** If any requested tweak or refactor could reset, orphan, or shift previously saved student progress (e.g., renaming IDs, changing lesson numbering in an existing week, changing `STORAGE_KEY`, or changing the hosting origin/domain), **warn the user upfront** before making the change and offer a non-breaking migration in `loadState()` whenever possible.
- **Core Pedagogical & Adaptive Mechanics (both editions):**
  - `ABC: OFF` by default (`showRomaji: false`), keeping Hiragana readings where needed while letting students toggle Romaji hints anytime.
  - Lesson 1 is Word Discovery; Lesson 2+ dynamically blends ~30% new/practicing items (including missed items from earlier weeks) with ~70% familiar review.
  - **End-of-lesson Mistake Review + Strict First-Try Mastery:** Missed questions repeat at the end of the lesson until answered right (progress bar only advances on correct answers), and missed items stay in `🎯 Practicing` (`review`) until answered right on the **first try** in a future lesson.
  - Reliable startup initializer (`document.readyState` check + `DOMContentLoaded` + `load`).

## 3. Where Each Edition Left Off (as of 12-17-2026)
- **Fifth Grade (`docs/12-16-2026-01.html` / `docs/nihongo-quest-fifth-grade.html`):**
  - `dec_14_2026`: 18 Kanji & `na`-adjective vocab words, 15 `na`-adjective conjugations (`です`, `でした`, `ではないです`, `ではなかったです`), 7 sentence builders, and **8 homework Kanji in the Interactive `WritingPad` Kanji Dojo** (`先, 生, 英, 語, 好, 母, 父, 大`).
  - `dec_16_2026`: お正月 (Japanese New Year) reading passage (tap-to-listen), 25 vocab words, 8 worksheet comprehension checks, 4 answer-builder sentences, 18 optional Writing Word Bank building-block words (Q#5 & Q#6), and **12 homework Kanji in the Interactive `WritingPad` Kanji Dojo** (`正, 月, 新, 年, 家, 外, 竹, 神, 社, 今, 冬, 休`).
  - Both weeks feature **Lesson 4: Kanji Writing Lab (Teach & Test!)**, **Lesson 5: Master Mix** (with Kanji writing & cross-week missed Kanji review), an always-unlocked **Kanji Writing Practice** quick-launch card, and the **✍️ Kanji Dojo** modal tab with animated SVG stroke diagrams.
- **Third Grade (`docs/third-grade-12-17-2026-00.html` / `docs/nihongo-quest-third-grade.html`):**
  - `jan_04_2027_hw14` (G3 Homework #14.1, #14.2 & カタカナれんしゅう 2 — 8 lessons + always-unlocked Quick-Launch Dojos):
    - 5 `ワ`-starting words for Q① (`ワニ`, `ワシ`, `ワッフル`, `ワンピース`, `ワカメ`) + 10 starter words for `サ・シ・ス・セ・ソ・タ・チ・ツ・テ・ト` + `"Starts with 「…」"` quiz mode.
    - 6 picture animals in Katakana (`ウマ`, `ウシ`, `カンガルー`, `ヒツジ`, `コアラ`, `ゾウ`) + character-by-character Katakana Tile Speller with look-alike distractors.
    - 4 Zodiac year (`〜どし です`) sentence scrambles for Q③ (`らいねん は ヒツジどし です`, `ぼく は ウマどし です`, `おかあさん は イノシシどし です`, `おとうさん は ネズミどし です`) + `ことし は ウマどし です`.
    - **Interactive `WritingPad` Stroke Engine (`サ〜ト` + `ワ` + extended Katakana library + Kanji):** Supports `🧠 Memory Test`, `👀 Guided Trace`, `▶ Watch Strokes`, dakuten (`゛`) & handakuten circle (`゜`), and direction-aware coaching (`シ/ツ`, `ソ/ン`, `チ`).
    - **Lesson 6 — Multi-Box Full-Word Handwriting (`word_writing`):** Chains 2–5 *genkouyoushi* character boxes (`[ウ][マ]`, `[ヒ][ツ][ジ]`, `[カ][ン][ガ][ル][ー]`, `[ワ][ニ]`, `[ワ][ッ][フ][ル]`, etc.) across 10 Q① & Q② words, plus per-word trace/test pickers in Katakana Dojo.
    - **Lesson 7 — 3rd Grade Kanji & Kun/On Reading Switch Dojo (`kanji_dojo`):** 8 starter 3rd-grade Kanji (`日, 本, 文` from HW #14 + `年, 月, 木, 山, 川`) with stroke-order drawing, Kun/On reading switch quizzes in real words (e.g., `らい年` vs `ウマ年`, `一月` vs `お月さま`, `ゆきの山` vs `ふじ山`), and the **⛩️ Kanji Dojo** modal tab.
    - **Lesson 8 — Audio-Only Dictation (`audio_dictation`):** Ear-only `"🎧 Listen & Draw"` single Katakana and `"🎧 Listen & Spell"` words testing long vowels (`ー`) and small `ッ` pauses with normal `🔊` and `🐢 Slow` playback.
    - Optional HW #14.2 Winter Break Diary Word Bank (`ふゆやすみにしたこと` — 16 kana words & `〜ました` past verbs + fill-in sentence patterns).

## 4. Remaining Ideas Discussed for 3rd Grade
1. Look-alike Katakana boss rounds (`シ/ツ`, `ソ/ン`, `ウ/ワ`, `マ/ム`, `ク/タ/ケ`).
2. Interactive Winter Diary sentence snapper for HW #14.2.
