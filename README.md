# SAT 歌詞生詞本 & 聽力記憶考場 (SAT Lyric Vocab & Memory Quiz)

這份專案包整理了目前已完成的原型前端、已驗證 YouTube MV 時間軸題庫資料與產品規格，方便接手工程師快速啟動、部署並擴充後端整合（Notion API / Apple Music API / 自動字幕時間軸管線）。

## 專案結構

```text
sat-lyric-vocab-project/
├── index.html                           # 【主考場】SAT 歌詞聽力記憶考場（前後 10 秒 MV 片段 + 5 選 1 陷阱題）
├── vocab-notebook.html                  # 【生詞本】SAT 200 單字庫管理、上傳生詞、曲風偏好與 Notion CSV/MD 匯出
├── data/
│   ├── verified_mv_words_34.json        # 34 個已驗證官方 YouTube MV 歌詞與精準秒數（含拼字陷阱字）
│   └── sat_200_vocab.csv                # 完整 SAT 單字庫（UTF-8 BOM，可直接匯入 Notion Database）
├── docs/
│   ├── sat_lyric_quiz_spec.md           # 記憶考場功能規格與狀態模型
│   └── sat_vocab_lyric_notebook_spec.md # 生詞本工具規格書
└── README.md                            # 本交接文件
```

## 本機啟動方式（重要：請透過 HTTP Server 開啟）

YouTube 嵌入式播放器（IFrame Player API）要求有效的 HTTP `Referer` / `Origin`；**直接雙擊開啟 `file://` 會觸發 YouTube 錯誤碼 153**。請用任一本機靜態伺服器開啟：

```bash
# Python 3
python3 -m http.server 8000

# 或 Node.js
npx serve -l 8000 .
```

啟動後於瀏覽器開啟：
- 記憶考場：`http://localhost:8000/index.html`
- 生詞本工具：`http://localhost:8000/vocab-notebook.html`

> **部署建議**：直接將此資料夾部署至 Vercel、Netlify 或 GitHub Pages（提供正式 `https://` 網域），YouTube 頁內嵌入播放即可在桌機與手機正常運作。

## 核心功能與測驗演算法說明

### 1. ±10 秒 MV 片段播放（`index.html`）
- 讀取每筆單字的 `videoId` 與 `timestampSec`（單字在歌詞中出現的精準秒數）。
- 計算播放區間：`clipStart = Math.max(0, timestampSec - 10)`，`clipEnd = Math.max(clipStart + 15, timestampSec + 10)`（約 15–20 秒）。
- 使用官方 YouTube IFrame Player API (`https://www.youtube.com/iframe_api`) 嵌入播放，播畢自動暫停並解鎖選擇題。

### 2. 5 選 1 記憶陷阱題型 (`buildFiveOptions`)
每題動態打亂並固定包含以下 5 種選項，作答後即時診斷使用者踩中哪一種陷阱：
1. `correct`：正確單字 ＋ 正確英文／中文解釋
2. `wrong_def`：正確單字 ＋ 錯誤解釋（取自其他 SAT 單字釋義）
3. `misspelled`：相似但拼字錯誤的單字（優先使用人工設計的 `misspelled` 欄位，匯入字則由 `autoMisspell()` 生成）＋ 正確解釋
4. `diff_1`：完全不同的 SAT 干擾單字 #1 ＋ 該字解釋
5. `diff_2`：完全不同的 SAT 干擾單字 #2 ＋ 該字解釋

### 3. 使用者音樂偏好參考（Apple Music 歌單）
- **Dope (Hip-Hop / Rap)**：`https://music.apple.com/tw/playlist/dope/pl.u-qxylKmJt3ZBjeP6`（Drake, Kendrick Lamar, Travis Scott, NF, Eminem, Post Malone, Juice WRLD, Kanye West, Linkin Park）
- **Eng (Western Pop / Pop-Rock / R&B)**：`https://music.apple.com/tw/playlist/eng/pl.u-yZyVWmZCdMx0eEl`（Ed Sheeran, Imagine Dragons, Taylor Swift, The Weeknd, Adele, OneRepublic, Maroon 5）
- 需求說明：歌單僅作為曲風偏好參考，**不限制**只能從歌單內找歌。

## 建議接手工程師的下一階段開發路線

1. **Notion API 雙向同步（後端 Proxy）**
   - 目前前端採用貼上 Notion 表格 / 匯入 CSV 方案。建議建立簡易後端（Next.js API Routes / Cloudflare Workers）接上 Notion OAuth + `@notionhq/client`，直接讀取並寫回使用者的 Notion Database（包含答錯次數與熟練度狀態）。
2. **自動化「單字 → 熱門歌詞 → YouTube MV 秒數」管線**
   - 串接 Genius API / Musixmatch 搜尋符合使用者曲風偏好的熱門歌曲，搭配 YouTube Data API v3 + 字幕時間軸解析（`youtube-transcript-api` 或 Whisper forced alignment）自動回填剩餘 SAT 單字與使用者上傳生詞的精準秒數。
3. **Apple Music MusicKit JS 串接（選配）**
   - 透過 Apple Music API 動態讀取使用者近期常聽歌手，加權排序歌詞推薦結果。
4. **資料持久化與帳號系統**
   - 目前狀態存於瀏覽器 `localStorage`（key: `sat_lyric_memory_quiz_v1`、`sat_lyric_vocab_v1`），可平滑遷移至 Supabase / Firebase 以支援跨裝置複習。
