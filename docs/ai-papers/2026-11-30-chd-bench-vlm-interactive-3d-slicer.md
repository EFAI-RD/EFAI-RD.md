---
parent: AI Papers
nav_exclude: true
title: "先天性心臟病判讀：讓 VLM 自選視角，F1 比固定視圖多 0.11"
catalog_id: "arxiv:2611.33775"
editors:
  - "Clare"
refs:
  main:
    title: "CHD-Bench: Diagnosing Congenital Heart Disease through Interactive Examination"
    url: "https://arxiv.org/abs/2611.33775"
  html:
    title: "CHD-Bench: Diagnosing Congenital Heart Disease through Interactive Examination (arXiv HTML v1)"
    url: "https://arxiv.org/html/2611.33775v1"
  pdf:
    title: "CHD-Bench: Diagnosing Congenital Heart Disease through Interactive Examination (arXiv PDF v1)"
    url: "https://arxiv.org/pdf/2611.33775v1"
  code:
    title: "CHD-Bench (GitHub; URL listed in paper)"
    url: "https://github.com/Maitri-Labs-Amrita/CHD-Bench"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# 先天性心臟病判讀：讓 VLM 自選視角，F1 比固定視圖多 0.11

## 來源

- 團隊：印度 Amrita Vishwa Vidyapeetham（Amritapuri）School of Engineering，以及 Amrita Institute of Medical Sciences（Kochi）Department of Pediatric Cardiology；第一作者 Gautham Krishnan P，通訊作者 Gilad Gressel，共 8 位作者。[(ref: pdf p.1)](https://arxiv.org/pdf/2611.33775v1#page=1)
- 論文：*CHD-Bench: Diagnosing Congenital Heart Disease through Interactive Examination*，arXiv 預印本，2026-11-25 提交（v1），分類 cs.AI（cross-list cs.CV），授權 CC BY 4.0。[(ref: main)](https://arxiv.org/abs/2611.33775)
- 識別碼：arXiv [2611.33775](https://arxiv.org/abs/2611.33775)；DOI [10.48550/arXiv.2611.33775](https://doi.org/10.48550/arXiv.2611.33775)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2611.33775v1)、[arXiv PDF v1](https://arxiv.org/pdf/2611.33775v1)（正文 8 頁，含參考文獻與附錄共 21 頁）。
- 程式：論文寫明 CHD-Bench 評估程式、CHD-Harness 實作（含 system prompt、工具定義與評分腳本）公開於 [GitHub](https://github.com/Maitri-Labs-Amrita/CHD-Bench)，控制 3D Slicer 的 MCP server 另為 [slicer-eval-mcp](https://github.com/Maitri-Labs-Amrita/slicer-eval-mcp)；本文未核對程式內容。[(ref: main §5.1)](https://arxiv.org/html/2611.33775v1#S5.SS1)
- 研究性質：完整執行的 benchmark 研究（不是 pilot），247 例掃描、12 個模型與 4 種設定，主要指標附病人層級 bootstrap 95% 信賴區間與配對比較。每個模型每例只跑一次；沒有在同一批掃描上做醫師讀片對照，第三個隊列為非公開的單一醫院資料。[(ref: main §3.2)](https://arxiv.org/html/2611.33775v1#S3.SS2) [(ref: main Limitations)](https://arxiv.org/html/2611.33775v1#S6)
- 證據邊界：本文數值以 arXiv HTML v1 正文與附錄表格為準；論文 Figure 5、7、9 只以圖面呈現的比例與長條值，本文只引用正文或表格明寫的數字。

**編輯：** Clare

印度 Amrita 團隊讓現成的 VLM 透過 22 個工具操作 3D Slicer、自己檢查 247 例心臟 CT 與 MRI 並判讀 38 種先天性心臟病，表現最好的 Gemini 4 Argon 平均 macro F1 0.56，比同一模型只看固定視圖的 0.45 高，但不看影像、全猜「有病」的基線也有 0.20，且在 ImageCHD 上召回率 0.72 仍低於論文引用的醫師 0.91。[(ref: main Abstract)](https://arxiv.org/abs/2611.33775) [(ref: main Table 2)](https://arxiv.org/html/2611.33775v1#S5.T2) [(ref: main App. J)](https://arxiv.org/html/2611.33775v1#A10) [(ref: main §1)](https://arxiv.org/html/2611.33775v1#S1)

## 流程

![橫向八個面板、以藍色箭頭由左往右相連的流程圖。左起三個深灰色標題面板：「Datasets」內有三個框「ImageCHD CT · n = 110 16 classes」「HVSMR-2.0 MRI · n = 51 20 classes」「3DLabsCHD CT · n = 86 15 classes」，下方寫「247 scans 38 CHD types」；「Input」內為疊放的切片影像與「CT or MRI」；「Segmenter」內為彩色心臟分割模型與「6 structures」。接著標示「masks」的箭頭指向藍色標題面板「Environment」，內含「3D Slicer」的四格視圖，以及「MCP · 22 tools」下的四個按鈕「Slices」「3D view」「Segmentation」「Report」。Environment 與右側藍色標題面板「CHD-Harness」之間有兩支反向箭頭，標「views」與「actions」。CHD-Harness 內左欄三個框：「Task prompt cohort's classes, tools, report format」「Episode control 75-call budget; tool availability」「Recorder views, tool calls, stated reasons, validated report」；右側「VLM」框內為「look → reason → act」與一條回到 look 的弧形箭頭，VLM 與左欄之間有「images」與「calls」兩支箭頭。VLM 以「report」箭頭指向橘色標題面板「Output」（diagnosis per class：VSD 與 DORV 為綠色 present 標籤，ASD 與 ToF 為 absent），Recorder 以「recorded episode」箭頭指向橘色標題面板「Trace」（views, tool calls, stated reasons）；兩者再指向最右的橘色標題面板「Metrics」，內有「F1」「Precision」「Recall」「Episode tool use, $ / case」四個框。](assets/chd-bench-chd-harness-overview.png)

*圖：CHD-Bench 與 CHD-Harness 總覽，取自論文 [Figure 2](https://arxiv.org/html/2611.33775v1#S1.F2)（Gautham Krishnan P et al., arXiv:2611.33775v1，CC BY 4.0，未修改）。由左至右：三個隊列的掃描先經分割模型產生六個心臟結構的遮罩，載入 3D Slicer；CHD-Harness 透過 MCP 的 22 個工具讓 VLM 反覆「look → reason → act」，最後輸出每一類缺陷 present／absent 的報告與完整檢查紀錄，分別以 F1／Precision／Recall 與每例工具用量、費用評分。*

## 背景／問題

先天性心臟病（congenital heart disease, CHD）的治療取決於有哪些缺陷、以及心腔與大血管如何連接；論文引用文獻指出，簡單缺陷多可用二維心臟超音波評估，複雜 CHD 則需要 CT 或心臟 MRI 才能看清結構間的空間關係，醫師會在切片間捲動並操作多平面與 3D 視圖來追蹤連接。[(ref: main §1)](https://arxiv.org/html/2611.33775v1#S1)

作者指出，從體積影像直接分類 CHD 類型的已發表研究只有兩篇，都以分割加上人工撰寫的診斷規則，而且診斷實作沒有公開、無法獨立重現；既有醫療 VLM 評估多半使用預先挑好的影像（常是單張 2D 切片），體積模型則一次編碼整個掃描，模型都不能自己決定要看哪裡。[(ref: main §2)](https://arxiv.org/html/2611.33775v1#S2)

作者因此問：給通用 VLM 一個醫師已在使用的影像軟體、讓它像醫師一樣自己選視角檢查，能不能判讀 CHD？「醫師以反覆、分段的方式檢查心臟結構」有引用文獻支持；「通用 VLM 的進步會進一步縮小與臨床表現的差距」是作者的預期，論文沒有提供證據。[(ref: main §1)](https://arxiv.org/html/2611.33775v1#S1)

## 方法摘要

- **任務** — 給一個 3D 心臟掃描（CT 或 MRI），對該隊列定義的每一類 CHD 判斷有或無，輸出多標籤二元向量；沒有預測任何缺陷即為 normal。只在各隊列已標註的類別內預測，因為標註不一定窮盡。[(ref: main §3)](https://arxiv.org/html/2611.33775v1#S3) [(ref: main §4.3)](https://arxiv.org/html/2611.33775v1#S4.SS3)
- **資料** — 三個隊列共 247 例：公開的 ImageCHD（CT 110 例）與 HVSMR-2.0（MRI 51 例），以及 Amrita Institute of Medical Sciences 的非公開 3DLabsCHD（CT 86 例），合併後 38 種 CHD，長尾分布，單例最多 9 個缺陷。[(ref: main §3.1)](https://arxiv.org/html/2611.33775v1#S3.SS1)
- **CHD-Harness** — VLM 透過自訂 MCP server 操作 3D Slicer 5.10 的 22 個工具（切片、3D 視圖、分割顯示、episode 四組），每次呼叫後收到被改變的視圖（每張 512×512）與 JSON 檢視器狀態；每例上限 75 次工具呼叫，最後提交結構化的多標籤報告，可將視圖加書籤作為證據，整段推理、工具呼叫與影像都被記錄。[(ref: main §4)](https://arxiv.org/html/2611.33775v1#S4) [(ref: main §4.2)](https://arxiv.org/html/2611.33775v1#S4.SS2)
- **分割輔助** — 以 SwinUNETR 分割六個結構（左右心房、左右心室、主動脈、肺動脈），三折交叉驗證，VLM 看到的遮罩都來自沒訓練過該例的模型；提示中告知遮罩可能有錯、只作參考。[(ref: main §4.1)](https://arxiv.org/html/2611.33775v1#S4.SS1) [(ref: main §5.1)](https://arxiv.org/html/2611.33775v1#S5.SS1)
- **受測模型** — 七個以 CHD-Harness 互動檢查的 VLM（封閉權重 Gemini 4 Argon、GPT-6.1 Sol、Claude Opus 5.5；開放權重 Kimi K3.1 Pro、Muse Spark Open、DeepSeek V4.1 Flash、Qwen3.8-27B），皆未以 CHD 標籤訓練；對照為四個不用工具的醫療 VLM（NV-Reason-CT、M3D-LaMed、ClinFusion-8B、MedGemma-27B）與凍結 MedicalNet 特徵加線性 SVM 的 3D 分類器。[(ref: main §5.1)](https://arxiv.org/html/2611.33775v1#S5.SS1)
- **指標** — 各類別分別計算 precision、recall、F1，在每個隊列內 macro 平均，各隊列分開報告，再取三隊列的 mean macro F1；95% CI 來自 2,000 次病人層級 bootstrap。[(ref: main §3.2)](https://arxiv.org/html/2611.33775v1#S3.SS2)

## 方法詳解

- **標籤整合** — 三個隊列原有 51 個隊列專屬類別，合併同義名稱（例如 HVSMR-2.0 的 D-loop transposition 併入 TGA、L-loop transposition 併入 ccTGA）後得到 39 類；ImageCHD 更新版標註把「同時有 ASD 與 VSD」直接標成 AVSD，作者認為這無法可靠代表 AVSD，因此將 AVSD 排除於評分，剩 38 類。HVSMR-2.0 只取能代表 CHD 類型的 20 個標籤，排除手術史、Marfan 症候群、影像假影與心腔擴大，9 例沒有 CHD 標籤而未納入。[(ref: main App. A)](https://arxiv.org/html/2611.33775v1#A1)
- **3DLabsCHD 標註** — 由一位資深（逾 20 年經驗）小兒心臟科醫師帶領的團隊標註，涵蓋 15 類，掃描來自 Philips、Siemens Healthineers 與 GE Healthcare 等多家廠牌。[(ref: main App. A)](https://arxiv.org/html/2611.33775v1#A1)
- **檢查迴圈** — 第一則訊息包含四個視圖與體積幾何；之後每一步回傳上一個工具的結果（檢視器狀態、剩餘呼叫數與改變的視圖），模型先寫出看到什麼、下一步要查什麼，再發出一或多個工具呼叫。模型在回合間無狀態，每次請求都帶上完整歷史與所有先前影像。MCP server 會驗證報告一致性，例如 normal 與任何缺陷互斥。[(ref: main §4.3)](https://arxiv.org/html/2611.33775v1#S4.SS3)
- **System prompt** — 要求模型扮演心臟影像專家，只依影像判斷（不給年齡、性別、病史），列出該隊列的類別與工具，但不給診斷準則、範例或預設的檢查策略；完整提示逐字列於附錄。[(ref: main §4.3)](https://arxiv.org/html/2611.33775v1#S4.SS3) [(ref: main App. B)](https://arxiv.org/html/2611.33775v1#A2)
- **分割模型細節** — SwinUNETR 從隨機初始化訓練，影像裁切到心臟並重取樣為 128×128×128，soft Dice loss、AdamW；三折依資料集與 CHD 類型分層。六結構 held-out Dice 平均 0.77（ImageCHD 0.82、HVSMR-2.0 0.73、3DLabsCHD 0.73），肺動脈最低（0.68）。[(ref: main App. C)](https://arxiv.org/html/2611.33775v1#A3) [(ref: main Table 4)](https://arxiv.org/html/2611.33775v1#A3.T4)
- **對照組的輸入** — 三個 3D 醫療 VLM 各以自己的前處理一次收到整個體積（NV-Reason-CT 與 ClinFusion-8B 處理 MRI 時，強度被線性映射到 CT 的 [-1000, 1000] HU 範圍），輸出另以規則式 parser 從 JSON 或自由文字中抽取；MedGemma-27B 不能讀 3D，改給靜態視圖消融的同一組 2D 切片與 3D 渲染，247 例中有 56 例沒有產生有效報告而被排除。MedicalNet 分類器以凍結的 3D ResNet-18 特徵、每個標籤一個 class-balanced 線性 SVM，在各隊列內以同樣三折訓練。[(ref: main App. D)](https://arxiv.org/html/2611.33775v1#A4)
- **互動模型設定** — 每個模型使用最高的 reasoning 設定（Gemini 4 Argon 為 high，其餘為 max），每輪輸出上限 32,000 token，取樣溫度未設定、沿用各供應商預設；Claude Opus 5.5 經 Anthropic API，其餘經 OpenRouter。[(ref: main Table 5)](https://arxiv.org/html/2611.33775v1#A5.T5)
- **三種消融（只做 Gemini 4 Argon）** — Static views 拿掉所有工具，一次給沿分割範圍每 5 mm 一張的軸狀、矢狀、冠狀切片（附分割輪廓）與 12 張固定 3D 視圖（每例中位數約 100 張）；No 3D 拿掉 3D 視圖與相關的 10 個工具；No segmentation 拿掉遮罩與 5 個分割工具。[(ref: main §5.3)](https://arxiv.org/html/2611.33775v1#S5.SS3) [(ref: main App. F)](https://arxiv.org/html/2611.33775v1#A6) [(ref: main App. G)](https://arxiv.org/html/2611.33775v1#A7)
- **評分細節** — 某類別完全沒有預測陽性時 precision 設為 0；bootstrap 重抽中沒有陽性例的罕見類別從該次 macro 平均中略去；表中的 ± 為 bootstrap 標準誤乘以 1.96 的常態近似。系統間差異另以配對 bootstrap 檢定。[(ref: main App. E)](https://arxiv.org/html/2611.33775v1#A5) [(ref: main App. K)](https://arxiv.org/html/2611.33775v1#A11)
- **論文未交代** — 3DLabsCHD 的標註者人數、標註一致性與納入期間；這個隊列不公開，外界無法重算該隊列的結果。
- **論文未交代** — 取樣溫度沿用各供應商預設且每例只跑一次，正文沒有估計同一模型重跑時分數會變動多少；作者在限制中承認這一點。
- **論文未交代** — 與醫師的比較只引用 ImageCHD 原始論文的醫師召回率，沒有在 CHD-Bench 的同一批掃描、同樣的標籤上讓醫師讀片。

## 資料與實驗

### 資料

| 隊列 | 模態 | 評估掃描數 | 評估類別 | 來源與取得 | 每個異常病例平均缺陷數 |
|---|---|---|---|---|---|
| ImageCHD | 對比增強心臟 CT（Siemens Biograph 64） | 110 | 16 類標註，排除 AVSD 後計 15 類 | 公開資料集；標籤取自 2021-05-10 更新版 | 2.05 |
| HVSMR-2.0 | 1.5 T 心臟 MRI（Boston Children's Hospital） | 51（共 60 例，9 例無 CHD 標籤） | 20 | 公開資料集；標籤來自病歷，經小兒心臟科醫師督導核對 | 4.58（43 個異常病例） |
| 3DLabsCHD | 對比增強心臟 CT（多廠牌） | 86 | 15 | 非公開，Amrita Institute of Medical Sciences（Kochi） | 1.37 |
| 合計 | CT 196、MRI 51 | 247 | 合併後 38 種 CHD | — | 單例最多 9 個 |

[(ref: main §3.1)](https://arxiv.org/html/2611.33775v1#S3.SS1) [(ref: main App. A)](https://arxiv.org/html/2611.33775v1#A1)

### 實驗：各模型的 macro F1（Table 1 節錄，並列 Table 10 的不看影像基線）

| 模型 | 類型 | Mean F1 | ImageCHD F1（CT, n=110） | HVSMR-2.0 F1（MRI, n=51） | 3DLabsCHD F1（CT, n=86） | 每例工具呼叫 | $/case |
|---|---|---|---|---|---|---|---|
| NV-Reason-CT | 醫療 VLM（整個體積） | 0.03 ± 0.01 | 0.04 ± 0.03 | 0.03 ± 0.02 | 0.02 ± 0.02 | – | – |
| M3D-LaMed | 醫療 VLM（整個體積） | 0.04 ± 0.00 | 0.04 ± 0.01 | 0.03 ± 0.01 | 0.04 ± 0.01 | – | – |
| ClinFusion-8B | 醫療 VLM（整個體積） | 0.07 ± 0.03 | 0.13 ± 0.05 | 0.09 ± 0.09 | 0.00 ± 0.00 | – | – |
| MedGemma-27B † | 醫療 VLM（固定 2D 視圖） | 0.11 ± 0.03 | 0.09 ± 0.03 | 0.14 ± 0.05 | 0.11 ± 0.05 | – | – |
| MedicalNet | 3D CNN 特徵＋SVM | 0.26 ± 0.03 | 0.23 ± 0.05 | 0.32 ± 0.06 | 0.24 ± 0.07 | – | – |
| Qwen3.8-27B | 開放權重 VLM＋Harness | 0.18 ± 0.04 | 0.17 ± 0.07 | 0.19 ± 0.05 | 0.17 ± 0.07 | 38.6 | $0.26 |
| DeepSeek V4.1 Flash | 開放權重 VLM＋Harness | 0.19 ± 0.03 | 0.15 ± 0.05 | 0.24 ± 0.05 | 0.17 ± 0.05 | 69.8 | $0.21 |
| Muse Spark Open | 開放權重 VLM＋Harness | 0.23 ± 0.04 | 0.16 ± 0.05 | 0.37 ± 0.08 | 0.16 ± 0.05 | 47.3 | $0.49 |
| Kimi K3.1 Pro | 開放權重 VLM＋Harness | 0.31 ± 0.05 | 0.26 ± 0.06 | 0.39 ± 0.09 | 0.28 ± 0.10 | 59.4 | $1.16 |
| Claude Opus 5.5 | 封閉權重 VLM＋Harness | 0.49 ± 0.05 | 0.57 ± 0.09 | 0.57 ± 0.08 | 0.32 ± 0.08 | 70.5 | $2.91 |
| GPT-6.1 Sol | 封閉權重 VLM＋Harness | 0.49 ± 0.05 | 0.58 ± 0.08 | 0.58 ± 0.08 | 0.32 ± 0.10 | 58.6 | $0.74 |
| Gemini 4 Argon | 封閉權重 VLM＋Harness | **0.56 ± 0.05** | **0.63 ± 0.08** | **0.63 ± 0.08** | **0.43 ± 0.08** | 59.6 | $1.31 |
| All-present | 全判有病（Table 10） | 0.20 | 0.18 | 0.29 | 0.15 | – | – |
| Prevalence-random | 依盛行率隨機（Table 10，1,000 次平均） | 0.13 | 0.12 | 0.18 | 0.09 | – | – |

± 為 2,000 次病人層級 bootstrap 的 95% CI 半寬；† MedGemma-27B 有 56 例沒有有效報告，已從其指標中排除；粗體為各欄最佳。Table 1 另列各隊列的 precision 與 recall，本表未節錄。[(ref: main Table 1)](https://arxiv.org/html/2611.33775v1#S4.T1) [(ref: main Table 10)](https://arxiv.org/html/2611.33775v1#A9.T10)

### 實驗：Gemini 4 Argon 的消融（Table 2）

| 設定 | Mean F1 | ImageCHD F1／R | HVSMR-2.0 F1／R | 3DLabsCHD F1／R | 每例工具呼叫 | $/case |
|---|---|---|---|---|---|---|
| Static views | 0.45 ± 0.05 | 0.43 ± 0.07／0.50 ± 0.09 | 0.53 ± 0.09／0.53 ± 0.11 | 0.39 ± 0.09／0.58 ± 0.12 | 0 | $0.66 |
| No 3D | 0.55 ± 0.05 | 0.65 ± 0.07／0.76 ± 0.07 | 0.64 ± 0.07／0.68 ± 0.09 | 0.37 ± 0.09／0.60 ± 0.14 | 60.8 | $1.14 |
| No segmentation | 0.55 ± 0.04 | 0.59 ± 0.08／0.68 ± 0.08 | 0.65 ± 0.07／0.71 ± 0.08 | 0.42 ± 0.08／0.71 ± 0.11 | 62.0 | $1.36 |
| Full configuration | 0.56 ± 0.05 | 0.63 ± 0.08／0.72 ± 0.08 | 0.63 ± 0.08／0.69 ± 0.10 | 0.43 ± 0.08／0.68 ± 0.13 | 59.6 | $1.31 |

R 為 macro recall；記號同上表。[(ref: main Table 2)](https://arxiv.org/html/2611.33775v1#S5.T2)

### 實驗：配對差異（Table 11，macro F1 前者減後者）

| 比較 | ImageCHD ΔF1（p） | HVSMR-2.0 ΔF1（p） | 3DLabsCHD ΔF1（p） | Mean ΔF1（p） |
|---|---|---|---|---|
| Gemini 4 Argon vs. GPT-6.1 Sol | 0.06 ± 0.09（0.185） | 0.06 ± 0.07（0.181） | 0.12 ± 0.09（0.006） | 0.08 ± 0.05（0.001） |
| Gemini 4 Argon vs. Claude Opus 5.5 | 0.06 ± 0.07（0.065） | 0.06 ± 0.07（0.111） | 0.11 ± 0.09（0.011） | 0.08 ± 0.05（< 0.001） |
| Full setup vs. Static views | 0.20 ± 0.09（< 0.001） | 0.10 ± 0.08（0.016） | 0.04 ± 0.08（0.220） | 0.11 ± 0.05（< 0.001） |
| Full setup vs. No 3D | −0.02 ± 0.07（0.521） | −0.01 ± 0.08（0.827） | 0.06 ± 0.05（< 0.001） | 0.01 ± 0.04（0.529） |
| Full setup vs. No segmentation | 0.04 ± 0.05（0.202） | −0.02 ± 0.07（0.524） | 0.01 ± 0.06（0.766） | 0.01 ± 0.04（0.675） |

2,000 次配對病人重抽，± 為 95% 區間半寬，p 為雙尾。[(ref: main Table 11)](https://arxiv.org/html/2611.33775v1#A9.T11)

## 結果

- **最佳模型與排名** — Gemini 4 Argon 在三個隊列的 macro F1 都最高（0.63、0.63、0.43，平均 0.56），GPT-6.1 Sol 與 Claude Opus 5.5 平均都是 0.49，最強的開放權重模型 Kimi K3.1 Pro 0.31，MedicalNet 分類器 0.26。配對比較中 Gemini 對另兩個封閉權重模型的平均差 0.08 顯著，但只在 3DLabsCHD 單一隊列顯著，ImageCHD 與 HVSMR-2.0 內的差距仍在 bootstrap 不確定性之內。[(ref: main §5.2)](https://arxiv.org/html/2611.33775v1#S5.SS2) [(ref: main App. K)](https://arxiv.org/html/2611.33775v1#A11)
- **對照不看影像的基線** — 全判有病即可得到平均 macro F1 0.20，依盛行率隨機猜 0.13；三個封閉權重模型與 Kimi K3.1 Pro 在每個隊列都高於兩條基線，Muse Spark Open、DeepSeek V4.1 Flash 與 Qwen3.8-27B 的平均（0.18–0.23）接近全判有病，四個醫療 VLM 的平均低於依盛行率隨機猜。作者因此提醒 macro F1 只有超過這些基線的部分才反映診斷資訊。[(ref: main App. J)](https://arxiv.org/html/2611.33775v1#A10)
- **互動 vs. 固定視圖** — 拿掉所有工具、一次給固定視圖時，Gemini 4 Argon 平均 macro F1 從 0.56 降到 0.45，三個隊列的 recall 分別降 22、16、10 點，有缺陷卻被判為 normal 的比例從 7% 升到 16%；互動時平均每例看的影像反而較少（81.6 對 104.2 張）。配對檢定中這個增益在 ImageCHD 最大（0.20），在 3DLabsCHD 不明顯（0.04，p = 0.220）。[(ref: main §5.3)](https://arxiv.org/html/2611.33775v1#S5.SS3) [(ref: main Table 11)](https://arxiv.org/html/2611.33775v1#A9.T11)
- **分割與 3D 視圖只影響特定缺陷** — 拿掉分割或 3D 視圖，平均 macro F1 都只少約 0.01；但沒有分割時 3DLabsCHD 的 ccTGA（左右心室位置互換）答對從 8/10 降到 3/10，沒有 3D 視圖時 DORV 從 26/43 降到 18/43，3DLabsCHD 的 F1 也下降 0.06。[(ref: main §5.3)](https://arxiv.org/html/2611.33775v1#S5.SS3) [(ref: main App. K)](https://arxiv.org/html/2611.33775v1#A11)
- **私有隊列最難** — 3DLabsCHD 上三個封閉權重模型都明顯變差；Gemini 的 recall 維持 0.68，precision 從 ImageCHD 的 0.62 降到 0.38，作者解讀為問題主要在多判了缺陷，而不是沒看到異常。[(ref: main §5.2)](https://arxiv.org/html/2611.33775v1#S5.SS2)
- **與既有方法與醫師的參考比較** — 在 ImageCHD（排除 AVSD）上，Gemini 4 Argon 的 macro recall 0.72，與 Xu 等人的規則式方法相同；論文引用的同一資料集醫師讀片 recall 為 0.91。作者說明兩者的診斷標註不同，不是嚴格等價的比較。[(ref: main §1)](https://arxiv.org/html/2611.33775v1#S1) [(ref: main §5.2)](https://arxiv.org/html/2611.33775v1#S5.SS2)
- **工具用量不能解釋差距** — 七個模型的工具呼叫有 52–79% 是切片工具；Claude Opus 5.5 不論有無缺陷都用掉中位數 71 次呼叫（上限 75），表現仍低於 Gemini，每例費用超過兩倍。附錄的探索性分析也發現看過較多切片與較多偽陽性相關，與漏判減少無顯著關聯。[(ref: main §5.2)](https://arxiv.org/html/2611.33775v1#S5.SS2) [(ref: main App. I.2)](https://arxiv.org/html/2611.33775v1#A9.SS2)
- **錯誤型態** — 把相關缺陷依解剖結構分組時，封閉權重模型的 recall 0.83–0.90（逐類為 0.63–0.69），開放權重模型分組 recall 只有 0.46–0.68，並在 48–68% 的 CHD 病例中一個真實缺陷都沒抓到（封閉權重 22–27%）。作者解讀為封閉權重模型較常混淆相近缺陷，開放權重模型則常整個漏掉。[(ref: main §5.4)](https://arxiv.org/html/2611.33775v1#S5.SS4)
- **看到了卻沒寫進報告，信心也不可靠** — Kimi K3.1 Pro 有 64% 的偽陰性曾在檢查過程中被提及卻沒進入最後診斷（作者說明此文字估計也包含否定式提及）；DORV 與 TGA 的判讀中，模型看了大血管起源，卻沒有評估跨越心室中隔的程度。Gemini 4 Argon 的偽陽性自述信心中位數 0.95。[(ref: main §5.4)](https://arxiv.org/html/2611.33775v1#S5.SS4) [(ref: main App. I.3)](https://arxiv.org/html/2611.33775v1#A9.SS3)
- **偽陽性多落在標註可能不完整的地方** — 3DLabsCHD 上 Gemini 的 44 個 VSD 偽陽性有 36 個出現在標為 ToF 或 DORV 的病例，而 VSD 是 ToF 的組成、在 DORV 中也常見，資料集可能只記錄較大的診斷；22 個 TGA 偽陽性中 17 個出現在 DORV 病例。[(ref: main §5.4)](https://arxiv.org/html/2611.33775v1#S5.SS4)

## 限制

作者自述：

- VLM 加 CHD-Harness 的臨床適用性仍需由專家讀者進一步驗證。[(ref: main Limitations)](https://arxiv.org/html/2611.33775v1#S6)
- 多種 CHD 只有 1–3 例，各類別結果不確定。[(ref: main Limitations)](https://arxiv.org/html/2611.33775v1#S6)
- 完全比對標籤的評分方式，會懲罰臨床上說得通、但用詞與資料集標註不同的診斷。[(ref: main Limitations)](https://arxiv.org/html/2611.33775v1#S6)
- 每個模型每例只評估一次，沒有量測重跑的變動。[(ref: main Limitations)](https://arxiv.org/html/2611.33775v1#S6)

本書庫另外注意到：

- **與醫師的距離沒有直接量** — 唯一的醫師數字（ImageCHD recall 0.91）來自原始資料集論文、標註不同；在同一批掃描上，模型與醫師的差距與醫師彼此的一致性都不知道。
- **基線會墊高 macro F1** — 全判有病已有 0.20，三個開放權重模型與它相近；比較不同論文的 CHD macro F1 時要先對照這條基線。
- **互動增益在三個隊列並不一致** — 平均增益 0.11 主要來自 ImageCHD；在多廠牌的非公開隊列 3DLabsCHD，互動與固定視圖的差（0.04）不顯著，且消融只在 Gemini 4 Argon 上做。
- **對照組的輸入條件不對等** — 3D 醫療 VLM 一次收到整個體積、輸出靠規則 parser 從自由文字回收，其中兩個模型的 MRI 還被映射到 CT 強度範圍，MedGemma-27B 排除 56 例；它們的低分有一部分可能來自輸入與格式，而不只是能力。
- **模型與費用會過時** — 受測的是 2026 年 11 月的特定版本與供應商設定，排名與每例費用是一個時間點的快照；論文的定位也是讓後續模型能在同一 benchmark 上比較。
- **尚未經同儕審查** — 目前為 arXiv v1 預印本。

## 與書庫其他文章的關係

急診 VLM 代理研究量到逐張自由瀏覽反而比一次送入切片更差；CHD-Bench 在先天性心臟病上量到相反方向，最佳模型能自選切面、旋轉 3D 並疊分割時，比一次給固定視圖高 0.11，兩篇的工具組、模型與任務都不同，提醒「讓代理自己看」的效果要逐任務實測: [VLM 代理自己翻 CT／MRI：第一個假設錯，最後只有 12% 答對](2026-11-19-vlm-agent-ct-mri-navigation-first-hypothesis.md)

兩篇都讓 LLM 透過有型別的工具操作 3D 影像，也都評估了 Claude Opus 5.5；LesionAgent 把數字與 RECIST 類別交給確定性 engine、病灶狀態放在 registry，CHD-Bench 則讓 VLM 自己下最後的多標籤診斷，結果看到模型提過的缺陷沒寫進報告、偽陽性自述信心中位數 0.95: [LesionAgent：固定規則誤判惡化 33 次，加上代理判讀只剩 2 次](2026-11-24-lesionagent-longitudinal-ct-recist-agent.md)

## 實務的啟發

- **評估影像代理時，同時跑「固定視圖」與「不看影像」兩種對照** — 本研究同一模型、同一提示下，固定視圖比互動低 0.11，而全判有病的基線已有 0.20；少了這兩個對照，很難判斷分數裡有多少來自互動、多少來自標籤分布。這是可借用的量測設計。
- **把檢查軌跡當成評估資料** — CHD-Harness 記錄每次工具呼叫、模型的描述與書籤視圖，作者才能看出「提過卻沒寫進報告」與「看了大血管卻沒評估跨越中隔程度」這類錯誤；只看最後標籤分不出問題在看、在判讀還是在彙整。
- **自述信心不能直接拿來分流** — 最佳模型的偽陽性信心中位數仍是 0.95；在自己的資料上驗證之前，不宜用模型自述信心決定哪些病例可以免除人工複核。
- **把結果看成能力訊號，不是可用性證據** — 最佳平均 macro F1 0.56、私有隊列 0.43、每例只跑一次且沒有同批醫師對照；這些數字說明現成 VLM 在互動檢視器中已能抓到部分複雜 CHD，但距離臨床輔助還需要讀者研究與重跑穩定性的證據。

## References

- `main` — Gautham Krishnan P, Vasu S, Vijesh A, Rameshbabu R, Anil Maya H, Xavier S, Kappanayil M, Gressel G. *CHD-Bench: Diagnosing Congenital Heart Disease through Interactive Examination*. arXiv:2611.33775v1, 2026. [https://arxiv.org/abs/2611.33775](https://arxiv.org/abs/2611.33775)
  - 深鏈：[§1 Introduction](https://arxiv.org/html/2611.33775v1#S1)、[Figure 2](https://arxiv.org/html/2611.33775v1#S1.F2)、[§2 Related Work](https://arxiv.org/html/2611.33775v1#S2)、[§3 CHD-Bench](https://arxiv.org/html/2611.33775v1#S3)、[§3.1 Dataset](https://arxiv.org/html/2611.33775v1#S3.SS1)、[§3.2 Evaluation Metrics](https://arxiv.org/html/2611.33775v1#S3.SS2)、[§4 CHD-Harness](https://arxiv.org/html/2611.33775v1#S4)、[§4.1](https://arxiv.org/html/2611.33775v1#S4.SS1)、[§4.2](https://arxiv.org/html/2611.33775v1#S4.SS2)、[§4.3](https://arxiv.org/html/2611.33775v1#S4.SS3)、[Table 1](https://arxiv.org/html/2611.33775v1#S4.T1)、[§5.1](https://arxiv.org/html/2611.33775v1#S5.SS1)、[Table 2](https://arxiv.org/html/2611.33775v1#S5.T2)、[§5.2](https://arxiv.org/html/2611.33775v1#S5.SS2)、[§5.3](https://arxiv.org/html/2611.33775v1#S5.SS3)、[§5.4](https://arxiv.org/html/2611.33775v1#S5.SS4)、[§6 Conclusion／Limitations](https://arxiv.org/html/2611.33775v1#S6)、[App. A](https://arxiv.org/html/2611.33775v1#A1)、[App. B](https://arxiv.org/html/2611.33775v1#A2)、[App. C](https://arxiv.org/html/2611.33775v1#A3)、[Table 4](https://arxiv.org/html/2611.33775v1#A3.T4)、[App. D](https://arxiv.org/html/2611.33775v1#A4)、[App. E](https://arxiv.org/html/2611.33775v1#A5)、[Table 5](https://arxiv.org/html/2611.33775v1#A5.T5)、[App. F](https://arxiv.org/html/2611.33775v1#A6)、[App. G](https://arxiv.org/html/2611.33775v1#A7)、[App. I.2](https://arxiv.org/html/2611.33775v1#A9.SS2)、[App. I.3](https://arxiv.org/html/2611.33775v1#A9.SS3)、[Table 10](https://arxiv.org/html/2611.33775v1#A9.T10)、[Table 11](https://arxiv.org/html/2611.33775v1#A9.T11)、[App. J](https://arxiv.org/html/2611.33775v1#A10)、[App. K](https://arxiv.org/html/2611.33775v1#A11)
- `html` — arXiv HTML v1 全文. [https://arxiv.org/html/2611.33775v1](https://arxiv.org/html/2611.33775v1)
- `pdf` — arXiv PDF v1 全文（作者與單位以第 1 頁為準）. [https://arxiv.org/pdf/2611.33775v1](https://arxiv.org/pdf/2611.33775v1)
- `code` — CHD-Bench（論文所列評估程式與 CHD-Harness 網址）. [https://github.com/Maitri-Labs-Amrita/CHD-Bench](https://github.com/Maitri-Labs-Amrita/CHD-Bench)；MCP server：[slicer-eval-mcp](https://github.com/Maitri-Labs-Amrita/slicer-eval-mcp)

[Home](../) · [AI Papers](./)
