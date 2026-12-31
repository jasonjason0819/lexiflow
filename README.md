[readme.md](https://github.com/user-attachments/files/37060499/readme.md)
# LexiFlow — 告別死記硬背的互動英文單字 PWA

[Live Demo](https://www.google.com/search?q=https%3A%2F%2Fjasonjason0819.github.io%2Flexiflow%2F)
[Version](https://www.google.com/search?q=https%3A%2F%2Fjasonjason0819.github.io%2Flexiflow%2F)
[PWA](https://www.google.com/search?q=https%3A%2F%2Fjasonjason0819.github.io%2Flexiflow%2F)

> **想增加英文單字量嗎？告別傳統單字書的死記硬背。**
> LexiFlow 是一款免登入、免付費、支援離線使用的互動式英文單字學習 Web App（PWA），整合 **SM-2 智慧間隔重複**、**10 種互動測驗遊戲**、**音節發音熱力圖**、**情境角色扮演**與 **每日連勝任務系統**，幫助學習者每天花 5 分鐘把單字真正記進生活裡。

👉 **立即線上體驗**：[https://jasonjason0819.github.io/lexiflow/](https://www.google.com/search?q=https%3A%2F%2Fjasonjason0819.github.io%2Flexiflow%2F)

---

## 核心功能亮點

### 1. 沉浸式 3D 閃卡與 SM-2 智慧記憶曲線
- 依答題回饋（忘記／困難／良好／簡單）動態計算下一次複習間隔，答錯自動收錄進「不會的單字庫」。
- 內建 60 個高頻核心日常單字，每個單字均提供雙日常口語例句、同反義詞、詞性變化家族與口語用法提示。
- 內建 **文章閱讀萃字器**，貼上任意英文文章即可點字查義並加入學習清單。

### 2. 10 種多元互動測驗與遊戲模式
- 涵蓋四選一字義、聽力拼字、日常例句克漏字、60 秒限時閃電戰、單字配對消消樂、日常例句拼句重組等 10 種測驗。
- 測驗中支援一鍵標記「不會」加入單字庫、Quizlet 風格「我不知道」提示，以及即時錯題解析。

### 3. 雙引擎真人發音與 ELSA 風格音節熱力圖
- 優先串接線上真人 HD 音檔並自動備援高自然度神經語音 TTS，支援 **美式（US）／英式（UK）／澳式（AU）** 口音切換、0.65x 慢速朗讀、英美對比與 Repeat ×3。
- 詞典抽屜內建音節發音健檢與綠／黃／紅重音熱力圖，點擊單一音節即可慢速重聽並查看台灣學習者常見發音提醒。

### 4. Speak 風格任務導向情境對話
- 內建 4 個日常口語情境與 1 個動態「我的不會字庫」劇本，提供目標字膠囊、語句引導與常見台式英文自然度改寫。
- 對話結束後自動生成 **2 分鐘克漏字微強化課**，補強本場盲點。

### 5. Duolingo 風格每日任務與連勝防斷系統
- 每日三階學習任務（閃卡、測驗、發音／對話），完成可開啟寶箱獲得麻糬幣，並可兌換 **連勝保護盾（Streak Freeze）**，漏簽一天自動守護連勝紀錄。

---

## 背後採用的認知科學原理

LexiFlow 的學習流程參考多項同行評審認知心理學研究設計：

| 科學策略 | 實證研究數據 | 出處 |
| :--- | :--- | :--- |
| **主動提取測驗（Retrieval Practice）** | 外語單字學習一週後，持續主動提取測驗組留存率達 **80%**，反覆重讀單字表組僅 **36%**（效率逾 2.2 倍）。 | Karpicke & Roediger (2008), *Science* |
| **間隔重複（Spaced Repetition）** | **90%** 的學習者在分散間隔複習下的長期記憶表現優於考前集中死背。 | Kornell (2009), *Applied Cognitive Psychology* |
| **破除「熟練錯覺」** | 反覆重讀 4 次在 5 分鐘後看似留存 **83%**，但一週後驟降至 **40%**；重複測驗組一週後仍穩定留存 **61%**。 | Roediger & Karpicke (2006), *Psychological Science* |
| **遺忘曲線與即時複習** | 記憶在最初 24 小時內流失最快，須在遺忘前夕透過 SM-2 演算法觸發複習。 | Ebbinghaus (1885); Murre & Dros (2015), *PLoS ONE* |

---

## 手機免商店安裝（PWA 加入主畫面）

打開 [https://jasonjason0819.github.io/lexiflow/](https://www.google.com/search?q=https%3A%2F%2Fjasonjason0819.github.io%2Flexiflow%2F) 後即可直接安裝到手機桌面，享有全螢幕 App 介面與離線快取：

- **iPhone / iPad（Safari）**：點選底部「分享」圖示 → 選擇 **「加入主畫面」** → 點右上角「新增」。
- **Android（Chrome）**：點選右上角選單（`⋮`）→ 選擇 **「安裝應用程式」** 或 **「加到主畫面」**。

---

## 技術架構與視覺設計

- **前端架構**：單檔零建置 HTML5 + Vanilla JavaScript + Tailwind CSS（CDN）
- **視覺系統**：Allo Bento 黃黑便當盒風格（`#FFD400` / `#111111` / `#F7F7F4`）＋ 品牌著陸頁（Launchpad Science），支援淺色／深色雙模式與大字體閱讀模式
- **字型**：[Allo](https://allo.joshpuckett.me/)（SIL Open Font License 1.1 開源圓角可變字型）搭配 Noto Sans TC
- **資料視覺化**：Chart.js 互動式學習雷達、熟練度統計與科學實證對比圖表
- **離線與儲存**：Service Worker（`sw.js`）＋ Web App Manifest（`manifest.webmanifest`）＋ 瀏覽器本機 `localStorage`（每位使用者的學習進度完全獨立保存於本機裝置）

---

## 版本演進（Release History）

- **`v9.1.0 Launchpad Science`**：新增認知科學實證數據區、可切換實驗互動圖表與原創 3D 視覺圖卡
- **`v9.0.0 Launchpad`**：新增新訪客專屬極簡大字品牌介紹首頁與高彩度捲動 Bento 展演
- **`v8.0.0 Allo Bento`**：全面改版為 Allo 黃黑便當盒設計系統並整合 Allo 可變字型
- **`v7.0.0 Mochi Nexus`**：整合 Duolingo 每日任務與保護盾、ELSA 音節發音熱力圖、Speak 情境對話與錯題微強化課
- **`v6.0.0` – `v3.3.0`**：涵蓋極光玻璃改版、13,100 次 UX 壓力測試修正、全方位詞典抽屜、雙引擎發音與 10 種測驗模式
