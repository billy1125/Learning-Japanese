# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 這個 repo 是什麼

這不是程式專案，而是一個**以 Claude Code skill 驅動的日語學習內容庫**。目標 B：讓使用者**逐日累積、慢慢背熟全部平假名與片假名**，靠每天產生一份「五十音練習單字表」並用 pangram（全字母句）精神補洞，把整張五十音表練熟。

沒有 build／lint／test，也沒有套件管理或執行環境。所有「工作」都是讀檔、產生 markdown、存檔。

## 結構

- `.claude/skills/daily-kana-practice/SKILL.md` — 核心 skill 定義，規範整個產生流程、單字格式、涵蓋圖格式、檔案規則與品質檢查。**動到產生邏輯前必讀。**
- `.claude/skills/daily-kana-practice/references/kana-charts.md` — 五十音「正確答案表」。產生單字、標羅馬拼音、畫涵蓋圖時務必對照此表，避免拼音或假名寫錯。
- `daily-practice/` — 每日練習檔（`daily-kana-practice-YYYY-MM-DD.md`）應存放於此。
- 根目錄 `kana-coverage-statics.md` — 跨日累積涵蓋統計，每次執行更新（不存在就新增）。

> 注意：歷史檔案 `daily-kana-practice-2026-06-16.md` 目前落在 `references/` 下，但 SKILL.md 規定新檔要存到 `daily-practice/`。新產生時請依 SKILL.md 存到 `daily-practice/`。

## 觸發與執行

使用者說「每日假名練習」「五十音練習」「背假名」「再來一份」「幫我練假名」等，就執行 `daily-kana-practice` skill。每次被觸發都完整跑一遍 SKILL.md 的六步流程：

1. **判斷累積進度** — 掃 `daily-practice/` 與根目錄既有的 `daily-kana-practice-*.md`，統計已涵蓋假名；找不到舊檔就當第一天，**不要停下或詢問**。
2. **決定數量與比例** — 預設 12–16 個單字，**平假名詞（日語固有詞）與片假名詞（外來語）都要有**，約各半。詞性以名詞或動詞為主。
3. **pangram 挑字** — 每個字盡量帶進尚未出現／出現最少的假名，優先補 ぬ・ね・ろ・を、ヌ・ネ・ロ・ヲ 等容易漏的音。
4. **整理欄位** — 每個單字含：中文原意、逐字假名、羅馬拼音、漢字對應（每個漢字對到哪個假名，語尾標「送り仮名」）、簡短例句。
5. **產生涵蓋圖** — 平假名、片假名各列整張表並標 ✅；有舊檔時加「累積」欄；同步更新根目錄 `kana-coverage-statics.md`。
6. **存檔** — 存為 `daily-practice/daily-kana-practice-YYYY-MM-DD.md`（同日重跑覆蓋），並以 `present_files` 呈現。

## 內容慣例（最容易出錯的地方）

- **正確性以 `kana-charts.md` 為準**，不要憑記憶寫羅馬拼音。
- **有漢字一定保留漢字寫法**，並在「漢字對應」逐字標出讀音；熟字訓（如 時計 とけい）標「整體訓讀，不逐字拆」，不要硬切。
- 片假名長音用「ー」（例：コーヒー kōhī、ラーメン rāmen）。
- 例句盡量短，用本表單字與基本助詞，降低難度。
- 濁音／半濁音／拗音是進階區：基本 46 音還沒補滿前不必列入主涵蓋圖。

## 語言

所有產出與檔案內容皆為**繁體中文＋日語**。與使用者溝通請用繁體中文。
