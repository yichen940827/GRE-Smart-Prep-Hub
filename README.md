# GRE Smart Prep Hub 🎓

GRE 智慧互動解題平台，專為台灣考生設計：貼上不會的 GRE 題目，取得格式固定的繁體中文解析，並一鍵存進錯題本與單字書。

- 🌐 線上使用：https://yichen940827.github.io/GRE-Smart-Prep-Hub/
- 📋 網站內「規格對照」頁列出每項規格與實作的對照，以及 AI 協作迭代紀錄

## 快速體驗（不需 API Key）
1. 打開網站，在「即時解題」點任一個**範例題**（填空、等義、閱讀、數學）。
2. 看左下「即時考點掃描」：轉折字、Mason 字庫單字、同義配對會直接標出來。
3. 按「開始解析（示範模式）」→「加入錯題本」→「一鍵收藏本題單字」。
4. 到「單字書」切換「翻牌記憶」，用空白鍵翻面、1/2/3 評分。

要解析自己的題目：點右上角 **API Key**，貼上 [Google AI Studio](https://aistudio.google.com/apikey) 免費申請的 Gemini Key。建議再加上 [Groq](https://console.groq.com/keys) 的免費 Key 當備援。

### 免費額度不夠用時
- 解析順序：Gemini（所選模型）→ 額度不足時自動倒數重試 → Gemini Flash-Lite → Groq Llama。
- 同一題解析過會存在瀏覽器，再看一次不會消耗額度（需要時可按「重新解析」）。
- 提示詞與輸出已精簡，每次解析用量較少。

## 功能
| 模組 | 重點 |
|---|---|
| 即時解題 | 三種題型、文字／截圖輸入、本機即時考點掃描（訊號字、Mason 字庫、SE 同義配對）、AI 逐空解析＋翻譯＋盲點診斷、示範模式 |
| 錯題本 | 題型頁籤、統計與掌握率、需再複習／已掌握、自動儲存筆記、編輯／刪除／手動新增、練習模式、匯出匯入 |
| 單字書 | 完整單字卡（音標、字根、中英釋義、例句、同義字）、Mason 字庫查字、遮蓋中文、熟練度與排序、翻牌記憶模式 |

## 技術
單一 `index.html`（HTML/CSS/Vanilla JS）、Gemini REST API＋Groq（Llama）備援＋JSON Schema、`localStorage` 保存資料、`fetch` 載入 `assets/` 字庫。

## 檔案結構
```
├── index.html
├── README.md
└── assets/
    ├── GRE_Mason_Full_Database.json   # Mason 2,077 字＋同義詞原始資料
    ├── GRE_synonym_groups.json        # 清洗後 37 組同義詞組
    ├── Mason_2000_PDF_full.json       # 原始轉檔
    └── GRE_synonym_full.json          # 原始轉檔
```
