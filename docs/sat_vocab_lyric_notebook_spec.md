# SAT 歌詞生詞本 (SAT Lyric Vocab Studio) — Grounded App Spec

## 1. User Request Alignment & Functional Scope
- **Goal**: Build an interactive SAT 200 Essential Vocabulary Notebook web app where the user can upload/input unfamiliar words, view a structured table (Word, POS, English Definition, Example Sentence, Popular Song Lyric, YouTube MV Link starting at the exact lyric timestamp), tailor lyric search to their Apple Music taste (with genre toggle / 3-pick-2 style preference selector), and export directly to Notion-ready CSV or Markdown table.
- **Music Taste Profile (Grounded from user's Apple Music playlists)**:
  - Playlist 1 (`Dope`, 299 tracks): Hip-Hop / Rap core — Drake, Kendrick Lamar, Travis Scott, NF, Post Malone, Eminem, Roddy Ricch, Juice WRLD, Kanye West, Linkin Park.
  - Playlist 2 (`Eng`, 300 tracks): Western Pop / Pop-Rock / R&B / Soundtrack — Ed Sheeran, Imagine Dragons, Post Malone, John Legend, Justin Bieber, Charlie Puth, Maroon 5, Dua Lipa, Alan Walker, Taylor Swift, Adele, Sia, The Weeknd, OneRepublic.
  - Interactive Preference Selector: 3 genre chips (`Hip-Hop / Rap`, `Western Pop`, `Pop-Rock & Soundtrack`) allowing the user to pick any 2 (or 1–3) to steer one-click lyric/MV search queries for unverified words without restricting them to only their playlist songs.

## 2. In-Memory State & Interactive Controls
- `words`: Array of 200+ word objects (`id`, `word`, `pos`, `enDef`, `zhDef`, `example`, `song`, `artist`, `lyric`, `ytUrl`, `timestampSec`, `verified`, `inMyList`, `mastered`, `genre`).
- `activeTab`: `'all'` | `'mylist'` | `'verified'` | `'unmastered'`
- `searchQuery`: string filtering across word, English definition, Chinese gloss, song, artist, and lyric.
- `selectedGenres`: Set of active genre preferences (default: `['Hip-Hop / Rap', 'Western Pop']` — 3選2 default).
- **Interactive Controls**:
  1. **上傳 / 批次加入生詞 (Upload / Batch Add Modal)**: Supports pasting words (comma or newline separated) OR uploading `.txt`/`.csv` files. Matches existing words in the 200-word bank and flags `inMyList = true`; adds new custom words as editable entries with `inMyList = true`.
  2. **表格篩選與搜尋**: Instant search + filter tabs (`全部 200 字`, `已驗證 MV (16)`, `我的生詞本`, `待複習`).
  3. **每列互動操作**:
     - Toggle `inMyList` (加入/移出生詞本 star/bookmark button).
     - Toggle `mastered` (熟練度 checkbox).
     - Verified MV button: Opens exact `https://www.youtube.com/watch?v=...&t=XXs` in new tab (`target="_blank" rel="noopener noreferrer"`).
     - Unverified word quick-search buttons: One-click Genius lyric search & YouTube MV search pre-filled with the word + selected genre keywords.
     - Inline Edit Modal: Edit definition, example, song, artist, lyric snippet, and YouTube URL + `mm:ss` timestamp (auto-formats to `&t=XXs`).
  4. **匯出至 Notion (Notion Export Modal & One-Click Actions)**:
     - Download Notion-ready UTF-8 BOM CSV (`SAT_Vocab_Notion.csv`) with scope selector (`all`, `mylist`, `verified`).
     - Copy Notion-ready Markdown table to clipboard (with `execCommand('copy')` fallback).
     - Clear 3-step Notion CSV import guide.
  5. **Persistence**: Auto-save user changes (`inMyList`, `mastered`, custom words, edited MV links, genre preferences) to `localStorage` wrapped in `try/catch`, plus a "重設示範資料" button.

## 3. Grounded Verified YouTube MV Dataset (16 Tool-Verified Entries)
Every URL, lyric, and timestamp below is verified directly from `youtube_mcp:search` and `youtube_mcp:get_video_transcript`:
1. `exuberance` (n.) — Eminem, "Rap God" — `https://www.youtube.com/watch?v=XbGs_qK2PQA&t=97s` (01:37) — `"Well, to be truthful the blueprint's simply rage and youthful exuberance"`
2. `omnipotent` (adj.) — Eminem, "Rap God" — `https://www.youtube.com/watch?v=XbGs_qK2PQA&t=177s` (02:57) — `"You rodent, I'm omnipotent"`
3. `homage` (n.) — Eminem, "Rap God" — `https://www.youtube.com/watch?v=XbGs_qK2PQA&t=189s` (03:09) — `"Pinch yourself in the arm and pay homage, pupil"`
4. `futile` (adj.) — Eminem, "Rap God" — `https://www.youtube.com/watch?v=XbGs_qK2PQA&t=194s` (03:14) — `"It's me, my honesty's brutal / But it's honestly futile"`
5. `innovative` (adj.) — Eminem, "Rap God" — `https://www.youtube.com/watch?v=XbGs_qK2PQA&t=269s` (04:29) — `"Innovative and I'm made of rubber"`
6. `inadvertently` (adv.) — Eminem, "Rap God" — `https://www.youtube.com/watch?v=XbGs_qK2PQA&t=297s` (04:57) — `"It's curtains, I'm inadvertently hurtin' you"`
7. `accolade` (n.) — Eminem, "Rap God" — `https://www.youtube.com/watch?v=XbGs_qK2PQA&t=307s` (05:07) — `"But look at the accolades these skills brung me"`
8. `covert` (adj.) — Taylor Swift, "Anti-Hero" — `https://www.youtube.com/watch?v=b1kbLwvqugk&t=93s` (01:33) — `"Did you hear my covert narcissism I disguise as..."`
9. `altruism` (n.) — Taylor Swift, "Anti-Hero" — `https://www.youtube.com/watch?v=b1kbLwvqugk&t=97s` (01:37) — `"...altruism like some kind of congressman"`
10. `inhibit` (v.) — Imagine Dragons, "Believer" — `https://www.youtube.com/watch?v=7wtfhZwyrcc&t=106s` (01:46) — `"Ebbing and flowing, inhibited, limited, till it broke open"`
11. `condone` (v.) — NF, "The Search" — `https://www.youtube.com/watch?v=fnlJw9H0xAM&t=93s` (01:33) — `"Don't need pity givin' to me, but I can't condone"`
12. `intricate` (adj.) — NF, "The Search" — `https://www.youtube.com/watch?v=fnlJw9H0xAM&t=133s` (02:13) — `"I can be critical, never typical, intricate with every syllable"`
13. `tentative` (adj.) — NF, "The Search" — `https://www.youtube.com/watch?v=fnlJw9H0xAM&t=190s` (03:10) — `"Dependable, can never be tentative"`
14. `counterfeit` (n./adj.) — Kendrick Lamar, "HUMBLE." — `https://www.youtube.com/watch?v=tvTRZJ-4EyI&t=18s` (00:18) — `"Finesse... with some counterfeits, but now I'm countin' this"`
15. `fabricate` (v.) — Kendrick Lamar, "HUMBLE." — `https://www.youtube.com/watch?v=tvTRZJ-4EyI&t=122s` (02:02) — `"I don't fabricate it, aye, most of y'all be fakin', aye"`
16. `elaborate` (v./adj.) — Kendrick Lamar, "HUMBLE." — `https://www.youtube.com/watch?v=tvTRZJ-4EyI&t=126s` (02:06) — `"I stay modest 'bout it, aye, she elaborate it, aye"`

## 4. Remaining 184 Essential SAT Words
- 184 additional classic Digital SAT high-frequency words (total 200 words) with accurate POS, concise English definition, Traditional Chinese gloss, and SAT-level example sentence.
- Clearly marked as `待配對 MV` (no fabricated YouTube URLs or made-up lyrics), with 1-click genre-tailored Genius/YouTube search links and inline MV timestamp editor.
