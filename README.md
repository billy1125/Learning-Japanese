# Learning Japanese — 每日五十音練習

一個**以 Claude Code skill 驅動的日語學習內容庫**。核心目標：讓你**逐日累積、慢慢背熟全部平假名與片假名**。

做法借用 pangram（全字母句）的精神——每天產生一份練習單字表，用最少的單字盡量蓋滿越多假名越好，靠每日重複與補洞把整張五十音表練熟。

## 怎麼使用

對 Claude Code 說以下任一句即可觸發：

> 「每日假名練習」、「五十音練習」、「背假名」、「kana 練習」、「產生今天的假名單字」、「再來一份」、「幫我練假名」

Claude 會：

1. 掃描既有練習檔，判斷哪些假名已練過、哪些還沒。
2. 產生 12–16 個單字（平假名固有詞與片假名外來語都有），優先帶進還沒練到的假名。
3. 每個單字附中文原意、逐字假名、羅馬拼音、漢字對應、例句。
4. 附上平假名／片假名整張涵蓋圖與本次涵蓋統計、尚缺清單。
5. 存成當日的 `daily-kana-practice-YYYY-MM-DD.md`。

## 檔案結構

| 路徑 | 用途 |
|---|---|
| `.claude/skills/daily-kana-practice/SKILL.md` | skill 執行規範（流程、格式、檔案規則） |
| `.claude/skills/daily-kana-practice/references/kana-charts.md` | 五十音「正確答案表」（拼音與假名以此為準） |
| `.claude/skills/daily-kana-practice/references/daily-kana-practice-2026-06-16.md` | 每日練習檔**範本**，示範完整輸出長相 |
| `daily-practice/` | 每日練習檔存放處 |
| `kana-coverage-statics.md` | 跨日累積涵蓋統計（執行時更新） |

---

# 完整五十音對照表

> **正確答案以 `.claude/skills/daily-kana-practice/references/kana-charts.md` 為準。** 本表為方便閱讀的同步收錄；若兩處不一致，以 kana-charts.md 為準。
>
> 術語：**行（gyō）**＝橫向子音群（同行子音相同）；**段（dan）**＝縱向母音欄 a／i／u／e／o（同段母音相同）。

## 一、平假名・清音（基本 46 音）

| 行＼段 | あ段 (a) | い段 (i) | う段 (u) | え段 (e) | お段 (o) |
|---|---|---|---|---|---|
| あ行 | あ a | い i | う u | え e | お o |
| か行 | か ka | き ki | く ku | け ke | こ ko |
| さ行 | さ sa | し shi | す su | せ se | そ so |
| た行 | た ta | ち chi | つ tsu | て te | と to |
| な行 | な na | に ni | ぬ nu | ね ne | の no |
| は行 | は ha | ひ hi | ふ fu | へ he | ほ ho |
| ま行 | ま ma | み mi | む mu | め me | も mo |
| や行 | や ya | （い） | ゆ yu | （え） | よ yo |
| ら行 | ら ra | り ri | る ru | れ re | ろ ro |
| わ行 | わ wa | （い） | （う） | （え） | を wo |
| 　 | ん n | | | | |

（や行的い・え，わ行的い・う・え 與あ行重複，不另計。共 45 + ん = 46。）

## 二、片假名・清音（基本 46 音）

| 行＼段 | ア段 (a) | イ段 (i) | ウ段 (u) | エ段 (e) | オ段 (o) |
|---|---|---|---|---|---|
| ア行 | ア a | イ i | ウ u | エ e | オ o |
| カ行 | カ ka | キ ki | ク ku | ケ ke | コ ko |
| サ行 | サ sa | シ shi | ス su | セ se | ソ so |
| タ行 | タ ta | チ chi | ツ tsu | テ te | ト to |
| ナ行 | ナ na | ニ ni | ヌ nu | ネ ne | ノ no |
| ハ行 | ハ ha | ヒ hi | フ fu | ヘ he | ホ ho |
| マ行 | マ ma | ミ mi | ム mu | メ me | モ mo |
| ヤ行 | ヤ ya | （イ） | ユ yu | （エ） | ヨ yo |
| ラ行 | ラ ra | リ ri | ル ru | レ re | ロ ro |
| ワ行 | ワ wa | （イ） | （ウ） | （エ） | ヲ wo |
| 　 | ン n | | | | |

片假名長音用「ー」（例：コーヒー kōhī、ラーメン rāmen）。

## 三、濁音・半濁音

平假名濁音：

| 行 | あ段 | い段 | う段 | え段 | お段 |
|---|---|---|---|---|---|
| が行 | が ga | ぎ gi | ぐ gu | げ ge | ご go |
| ざ行 | ざ za | じ ji | ず zu | ぜ ze | ぞ zo |
| だ行 | だ da | ぢ ji | づ zu | で de | ど do |
| ば行 | ば ba | び bi | ぶ bu | べ be | ぼ bo |

平假名半濁音：ぱ pa／ぴ pi／ぷ pu／ぺ pe／ぽ po

片假名對應（羅馬拼音與平假名相同）：

- 濁音：ガ ギ グ ゲ ゴ／ザ ジ ズ ゼ ゾ／ダ ヂ ヅ デ ド／バ ビ ブ ベ ボ
- 半濁音：パ ピ プ ペ ポ

## 四、拗音

平假名：

| | -ゃ (ya) | -ゅ (yu) | -ょ (yo) |
|---|---|---|---|
| き | きゃ kya | きゅ kyu | きょ kyo |
| し | しゃ sha | しゅ shu | しょ sho |
| ち | ちゃ cha | ちゅ chu | ちょ cho |
| に | にゃ nya | にゅ nyu | にょ nyo |
| ひ | ひゃ hya | ひゅ hyu | ひょ hyo |
| み | みゃ mya | みゅ myu | みょ myo |
| り | りゃ rya | りゅ ryu | りょ ryo |
| ぎ | ぎゃ gya | ぎゅ gyu | ぎょ gyo |
| じ | じゃ ja | じゅ ju | じょ jo |
| び | びゃ bya | びゅ byu | びょ byo |
| ぴ | ぴゃ pya | ぴゅ pyu | ぴょ pyo |

片假名同理：キャ・キュ・キョ、シャ・シュ・ショ、チャ・チュ・チョ……（羅馬拼音相同）。

---

> 進度建議：先把**清音 46×2** 補滿，再逐步帶入濁音／半濁音，最後練拗音。
