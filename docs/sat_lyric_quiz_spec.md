# SAT 歌詞聽力記憶考場 (SAT Lyric Memory Quiz) — Grounded App Spec

## 1. User Request Alignment & Functional Scope
- **Goal**: Build an interactive SAT vocabulary review & memory testing platform that supports importing the user's Notion vocabulary table (paste Notion table/Markdown or upload Notion CSV, plus quick link to their Notion page `https://app.notion.com/p/S-43958d38158680748299f7b02accba78`), lets the user select a custom word range, plays a 15–20 second YouTube MV clip centered ±10 seconds around the exact timestamp of the target word, and upon clip completion presents a 5-option multiple-choice question with exact distractor structure.
- **Exact 5-Option Multiple-Choice Architecture**:
  For every question, shuffle 5 options representing exactly:
  1. `correct`: Correct word + Correct English & Chinese definition.
  2. `wrong_def`: Correct word + Wrong definition (plausible definition from a different SAT word).
  3. `misspelled`: Look-alike misspelled word (realistic spelling trap, e.g. `exuberence`, `omnipotant`, `alturism`) + Correct definition.
  4. `diff_1`: Completely different SAT word #1 + its real definition.
  5. `diff_2`: Completely different SAT word #2 + its real definition.
- **Audio/Video Clip Playback (±10s Window)**:
  - For a word occurring at timestamp `T`, compute `clipStart = Math.max(0, T - 10)` and `clipEnd = T + 10` (clamped so clip duration is 15–20 seconds).
  - Embed YouTube player (`https://www.youtube.com/embed/${videoId}?start=${clipStart}&end=${clipEnd}&autoplay=1&rel=0`) paired with a live countdown timer & progress bar.
  - Lock the 5 options while the clip timer runs (with a clear countdown and an optional "已聽完，立即出題" override button), then automatically unlock the 5 options when the 15–20s clip finishes.
  - Provide a "重播 ±10 秒片段" button, a "新分頁開啟 MV" fallback link (`https://www.youtube.com/watch?v=${videoId}&t=${clipStart}s`), and a toggleable masked-lyric hint (`[ ______ ]`) that hides the target word.

## 2. In-Memory State & Interactive Controls
- `wordBank`: 34 tool-verified SAT words (Batch 1: 16 words + Batch 2: 18 words) + any Notion-imported custom words. Each word has `id`, `batch`, `word`, `misspelled`, `pos`, `enDef`, `zhDef`, `wrongDefEn`, `wrongDefZh`, `example`, `song`, `artist`, `videoId`, `timestampSec`, `lyric`.
- `selectedIds`: Set of word IDs chosen for the quiz.
- `view`: `'setup'` | `'quiz'` | `'summary'`
- `quiz`: `{ queue, index, phase: 'ready'|'playing'|'answering'|'feedback', timerLeft, clipDuration, options, chosenIdx, results, showHint }`
- **Interactive Controls**:
  1. **Notion 同步 / 匯入彈窗**: Quick link to user's Notion page, paste Markdown/TSV table from Notion, or upload Notion `.csv` export; auto-parses `Word`, `POS`, `English Definition`, `中文解釋`, `Song & Artist`, `Lyric Snippet`, and YouTube URL (`v=...` & `t=...s`), auto-generating realistic spelling traps for imported words.
  2. **範圍選擇器 (Setup View)**: Quick range presets (`全部 34 字`, `第一批 1–16`, `第二批 17–34`, `上次錯題`), numeric range inputs (`從第 X 字到第 Y 字`), shuffle toggle, quiz length selector, and per-word checkbox grid.
  3. **測驗播放與作答介面 (Quiz View)**: YouTube ±10s player, live countdown progress bar, Replay button, Open-in-YouTube fallback, Masked Lyric Hint toggle, Early-unlock button, 5 shuffled option cards (A–E), instant trap-type diagnostic feedback (explaining whether the user chose the spelling trap, wrong-definition trap, or unrelated word), and Next Question button.
  4. **成績診斷頁 (Summary View)**: Final accuracy score, breakdown of mistakes by trap type (`拼字陷阱`, `釋義混淆`, `干擾單字`), full review table of answered words, "只重考錯題" button, and "返回範圍設定" button.
  5. **Persistence**: Save custom Notion-imported words and wrong-word history to `localStorage` wrapped in `try/catch`.

## 3. Grounded Verified Dataset (34 Tool-Verified Entries)
- Batch 1 (16 words): `exuberance` (XbGs_qK2PQA, 97s), `omnipotent` (XbGs_qK2PQA, 177s), `homage` (XbGs_qK2PQA, 189s), `futile` (XbGs_qK2PQA, 194s), `innovative` (XbGs_qK2PQA, 269s), `inadvertently` (XbGs_qK2PQA, 297s), `accolade` (XbGs_qK2PQA, 307s), `covert` (b1kbLwvqugk, 93s), `altruism` (b1kbLwvqugk, 97s), `inhibit` (7wtfhZwyrcc, 106s), `condone` (fnlJw9H0xAM, 93s), `intricate` (fnlJw9H0xAM, 133s), `tentative` (fnlJw9H0xAM, 190s), `counterfeit` (tvTRZJ-4EyI, 18s), `fabricate` (tvTRZJ-4EyI, 122s), `elaborate` (tvTRZJ-4EyI, 126s).
- Batch 2 (18 words): `stagnant` (tsmPCi7NKrg, 33s), `waver` (tsmPCi7NKrg, 132s), `credibility` (tsmPCi7NKrg, 132s), `validation` (tsmPCi7NKrg, 170s), `insidious` (tsmPCi7NKrg, 181s), `anguish` (tsmPCi7NKrg, 263s), `torment` (tsmPCi7NKrg, 277s), `mayhem` (j5-yKhDd64s, 30s), `relapse` (j5-yKhDd64s, 46s), `subliminally` (j5-yKhDd64s, 179s), `solemnly` (j5-yKhDd64s, 205s), `behold` (D9G1VOjN_84, 44s), `catastrophe` (D9G1VOjN_84, 152s), `havoc` (D9G1VOjN_84, 156s), `consequence` (0I647GU3Jsc, 15s), `cutthroat` (0I647GU3Jsc, 59s), `paranoia` (fbHbTBP_u7U, 42s), `linger` (K-a8s8OLBSE, 167s).
