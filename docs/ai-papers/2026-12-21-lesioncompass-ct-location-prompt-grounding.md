---
parent: AI Papers
nav_exclude: true
title: "病灶位置寫進 CT 分割提示，四個可用模型有三個反而變差"
catalog_id: "arxiv:2612.18862"
editors:
  - "Clare"
refs:
  main:
    title: "LesionCompass: Probing Location Understanding in Text-Prompted 3D Medical Models"
    url: "https://arxiv.org/html/2612.18862v1"
  abs:
    title: "arXiv abstract page: 2612.18862v1"
    url: "https://arxiv.org/abs/2612.18862v1"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# 病灶位置寫進 CT 分割提示，四個可用模型有三個反而變差

## 來源

- 團隊：Théo Danielou、Antoine Saporta、Pierre Manceron、Corentin Dancette（Raidium，法國巴黎）。[(ref: main title block)](https://arxiv.org/html/2612.18862v1) [(ref: abstract)](https://arxiv.org/abs/2612.18862v1)
- 論文：*LesionCompass: Probing Location Understanding in Text-Prompted 3D Medical Models*，arXiv:2612.18862v1（cs.CV），2026-12-11 提交，目前只有 v1；arXiv 註記為 Pre-Print，未寫發表場合；授權為 CC BY-NC-ND 4.0。[(ref: abstract)](https://arxiv.org/abs/2612.18862v1)
- 識別碼：arXiv [2612.18862](https://arxiv.org/abs/2612.18862v1)；DOI [10.48550/arXiv.2612.18862](https://doi.org/10.48550/arXiv.2612.18862)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.18862v1)、[PDF v1](https://arxiv.org/pdf/2612.18862v1)。
- 程式與資料：作者表示 LesionCompass 程式與 LesionLoc-BodyCT 資料公開於 [github.com/raidium-med/LesionCompass](https://github.com/raidium-med/LesionCompass)；正文另寫每個病灶的屬性（大小、重疊比例、位置）「將會」一併釋出。[(ref: abstract)](https://arxiv.org/abs/2612.18862v1) [(ref: main §4)](https://arxiv.org/html/2612.18862v1#S4)
- 研究性質：benchmark 與稽核研究。資料產生方法與所有評估都實際執行，包含 6 個文字提示分割模型（其中 BiomedParse v2 與 MedSAM3 逐切片處理）、5 個 3D 醫療 VLM 的零樣本測試，以及在訓練切分上的微調；主表每個模型都是單次執行，沒有信賴區間、標準差或顯著性檢定；LLM 代理因成本只在約五分之一的 short split 上各跑一次。提示與問題由模板與自動規則產生，未經放射科醫師系統性驗證。論文的 LLM 使用聲明寫明程式由 Claude Code 產生、部分文字由 Claude 起草，作者表示已檢查全部程式與文字。[(ref: main §5.1.2)](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS2) [(ref: main §6)](https://arxiv.org/html/2612.18862v1#S6) [(ref: main LLM Usage Statement)](https://arxiv.org/html/2612.18862v1#Sx1)
- 證據邊界：本文數值以 arXiv v1 HTML 版正文、表 1–5 與附錄 B、C 為準；論文圖 1、圖 2 與附錄病例圖未轉載。

**編輯：** Clare

作者把兩個公開病灶分割資料集轉成只差在「病灶在哪裡」的文字提示與問題，發現在能分割出這些病灶的四個 3D 文字提示分割模型中，三個在提示寫明位置後，分出指定病灶的 Dice 反而比只寫器官名稱時低，只有 VoxTell 真的用上了位置；由 Claude Opus 5.5 驅動的 nnInteractive Agent 只在部分提示上測試，但在每一類提示上都受益。[(ref: main §5.1.3)](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS3)

## 流程

![左右兩個面板。左側 (a) 標題「Text-prompted segmentation: grounding benefit (paper Table 1 zero-shot, Table 3 fine-tuned; test split)」，橫向長條圖，縱軸由上而下列出 SAT-Pro、Text3DSAM、SegVol、MedSAM3、BiomedParse v2、VoxTell、nnInteractive Agent*、nnFoundation-CNN；灰色長條為 Zero-shot，數值依序 −5.4、+0.8、−4.0、−0.1、−5.0、+8.7、+11.6；藍色長條為 Fine-tuned，只出現在 SAT-Pro +7.2、SegVol +7.5、VoxTell +16.8、nnFoundation-CNN +8.0；橫軸「Grounding benefit, Dice (points)」，0 處有一條黑色直線；右上角小字「* short split only」。右側 (b) 標題「VQA gate: simple questions (single large lesion) (paper Table 4 zero-shot, Table 5 fine-tuned; test split)」，直條圖，橫軸為 RadFM、M3D-LaMed、Med3DVLM、Hulu-Med-7B、NV-Reason-CT、VQA Agent；灰色 Zero-shot 直條 31.5、49.8、45.8、65.4、65.9、75.9；藍色 Fine-tuned (LoRA) 直條只出現在 M3D-LaMed 69.9、Med3DVLM 69.4、Hulu-Med-7B 81.1、NV-Reason-CT 79.4；50 處有一條紅色虛線，圖例標為「Chance 50.0」；縱軸「Accuracy on simple questions (%)」。](assets/lesioncompass-grounding-benefit-and-vqa-gate.png)

*圖：本書庫依論文 [表 1](https://arxiv.org/html/2612.18862v1#S5.T1)、[表 3](https://arxiv.org/html/2612.18862v1#S5.T3)（左）與 [表 4](https://arxiv.org/html/2612.18862v1#S5.T4)、[表 5](https://arxiv.org/html/2612.18862v1#S5.T5)（右）的數值重繪，未轉載論文圖。左圖的 grounding benefit 是同一模型對「寫明位置的提示」與「只寫器官的提示」的輸出，都對著提示所指的病灶計算 Dice 後相減；灰色長條為零樣本，藍色長條為在 LesionLoc-BodyCT 訓練切分上訓練後的結果，nnFoundation-CNN 只有訓練後版本；標星號的 nnInteractive Agent 只在 short split 上評估。右圖為只含單一大病灶掃描的 simple questions，紅色虛線為隨機作答的 50%；右圖的 RadFM 與 VQA Agent 沒有微調版本。*

## 背景／問題

作者的出發點是：文字提示 3D 分割模型、3D 醫療 VLM，以及操作互動工具的前沿 LLM 代理，都被期待讓放射科醫師用自然語言指定要找或要分割的發現，但這些模型是否用到類別名稱以外的文字，尚未被檢驗。這是作者的動機陳述，論文沒有驗證任何臨床使用情境。[(ref: main §1)](https://arxiv.org/html/2612.18862v1#S1)

作者指出現有 benchmark 停在較粗的層次：要求以器官或結構名稱分割，或直接使用整份報告；在 ReXGroundingCT 上，對於該類別只有一個發現的情形，一個推論時完全不讀文字的模型就與 VoxTell 打平。作者認為還沒有 benchmark 是圍繞「在同一個體積裡，從同類病灶中挑出其中一顆」建構的，而這正是類別名稱以外的文字變得必要的情境。[(ref: main §1)](https://arxiv.org/html/2612.18862v1#S1) [(ref: main §2.3)](https://arxiv.org/html/2612.18862v1#S2.SS3)

因此作者要的提示必須同時滿足三件事：每個提示恰好指到它的目標病灶，忽略位置的模型會被扣分；用語依循放射報告的慣例，避免失敗來自奇怪的措辭；同一目標有多種說法。作者也說明，模板化措辭比自由文字簡單，所以零樣本的結論偏保守。[(ref: main §1)](https://arxiv.org/html/2612.18862v1#S1)

## 方法摘要

- **LesionCompass** — 從病灶分割資料集的遮罩出發，以 TotalSegmentator 分出器官與子區域（Couinaud 肝段、肺葉、左右腎），用一套決策規則把每顆病灶指派給一或兩個區域，再量出大小（外接框最長軸）、離器官表面的距離與在區域中的相對位置，轉成放射科用語。[(ref: main §3.1)](https://arxiv.org/html/2612.18862v1#S3.SS1)
- **位置提示** — 落在同一組區域的病灶合併成一個遮罩、配一個提示；提示可以是整個器官、一組區域、單一區域，或區域加相對位置／大小。只有在大小相差至少 5 mm 時才用大小區分病灶，否則改用相對位置；模板取自 ReXGroundingCT 的報告句型。[(ref: main §3.2)](https://arxiv.org/html/2612.18862v1#S3.SS2)
- **grounding benefit** — 對每個指定病灶的提示，把同一模型對「只寫器官」提示的輸出也拿來對著同一批目標病灶計分，兩者相減。忽略位置的模型得到 0 或負值；因為兩個輸出來自同一模型，這個差值把「用不用位置」和「分割得好不好」分開。[(ref: main §3.2)](https://arxiv.org/html/2612.18862v1#S3.SS2)
- **VQA 問題** — 由同一批屬性產生是非題、選擇題與開放題（數量、側別、區域），答案在每個切分內平衡；另有只含單一大病灶的 simple questions 作為入門關卡，答不過的模型無法說明位置題的結果。[(ref: main §3.3)](https://arxiv.org/html/2612.18862v1#S3.SS3)
- **受測模型** — 分割：VoxTell、SAT-Pro、SegVol、BiomedParse v2、Text3DSAM、MedSAM3，以及 nnInteractive Agent（Claude Code＋Claude Opus 5.5 操作 nnInteractive）；VQA：M3D-LaMed、Med3DVLM、RadFM、Hulu-Med-7B、NV-Reason-CT，以及以 Claude Opus 5.5 加掃描檢視器組成的 VQA Agent。之後在訓練切分上微調部分模型，並以不讀文字的 nnU-Net、文字只在最後一層點積的 nnFoundation-CNN 與 per-question-type prior 作對照。[(ref: main §5.1.2)](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS2) [(ref: main §5.2.1)](https://arxiv.org/html/2612.18862v1#S5.SS2.SSS1)

## 方法詳解

- **病灶指派規則** — 對病灶 I 與區域 R 算 o(I,R) = |I∩R|/|I|，依序套用：(i) 某區域 o ≥ 0.5（若另一區域 o ≥ 0.35 則兩者都指派）；(ii) 兩區域合計 ≥ 0.5；(iii) 唯一 o ≥ 0.3 的區域；(iv) 把病灶向外擴 5 mm，在外殼上重跑 (i)、(ii)；(v) 否則捨棄。至少三個區域各含 ≥ 10% 時標為 spread。肺、肝、腎病灶分別有 94.9%、88.5%、69.3% 由規則 (i) 直接指派；腎臟有 18.2% 要靠外殼規則，作者解釋為外生性病灶或遮罩沒涵蓋。門檻敏感度分析顯示多數門檻改動只重新指派 0–4.3% 的病灶，spread 的區域數門檻從 3 改成 2 時影響肝臟病灶 14.6%。[(ref: main §3.1)](https://arxiv.org/html/2612.18862v1#S3.SS1) [(ref: main App. A.1)](https://arxiv.org/html/2612.18862v1#A1.SS1)
- **位置與大小用語** — 用語包括肺葉、Couinaud 肝段與 IVa／IVb、hepatic dome、apical／basal、subpleural／subcapsular、peripheral／central，以及區域的上下、前後、內外半部；肺部病灶 < 30 mm 稱 nodule、≥ 30 mm 稱 mass（依 Fleischner Society 名詞表）。用語只在離門檻夠遠時才指派，落在邊界帶內的病灶不給該用語。需要相對位置才能挑出單一病灶的提示只來自肺與肝，共 3,162 個，占全部提示 5.2%；腎臟沒有位置詞，胰臟與大腸病灶只能用大小區分。[(ref: main §3.2)](https://arxiv.org/html/2612.18862v1#S3.SS2) [(ref: main App. A.2)](https://arxiv.org/html/2612.18862v1#A1.SS2)
- **分割指標** — 每個提示的預測拆成連通元件，覆蓋門檻 τ = 0.2：病灶有 ≥ 20% 體積被預測覆蓋才算找到，預測元件有 ≥ 20% 落在目標內才算正確；F1 由這兩者的 recall 與 precision 算出，Dice 則是整個預測的體素重疊。彙總時同一目標的多種說法先平均成一筆，類別分數依器官的目標數加權；所有提示的總分讓每個提示類別各算一次。沒有負向提示：每個提示都至少指到一顆病灶，所以不測「拒絕不存在的發現」。[(ref: main App. C.1.2)](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS2) [(ref: main §5.1.1)](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS1)
- **零樣本公平性** — 提示原封不動送入各模型；若模型的詞彙有自己指稱該器官病灶的用語，另外多送一個用其用語的整器官提示，分開計分、不計入總分。[(ref: main §5.1.2)](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS2)
- **微調設定** — VoxTell、SAT-Pro、SegVol 從釋出權重端到端微調，文字編碼器凍結、提示嵌入預先計算；三者共用峰值學習率 10⁻⁴、16,200 步（每個掃描約 80 個訓練視窗），超參數只設定一次、未調整；4 張 NVIDIA GH200、全域批次 16 個掃描。測試切分只用於最後評估，取最後一個 checkpoint。nnFoundation-CNN 的文字編碼器（EmbeddingGemma-300M medical）是在驗證集上依 grounding benefit 從七個編碼器中選出。[(ref: main App. C.1.5)](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS5) [(ref: main App. C.1.7)](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS7)
- **VQA 作答判讀** — 答案嚴格判讀，讀不出的答案算錯。NV-Reason-CT 沒有用字母選項訓練過，32% 的選擇題沒有說出任何選項，作者對這些題目改以各選項的 log-likelihood 補答；不補時其選擇題準確率為 36.1%，補後 47.5%。VLM 以 LoRA（rank 16、凍結視覺編碼器、一個 epoch、3,537 步）微調，NV-Reason-CT 微調後直接作答、不再先寫推理。[(ref: main §5.2.1)](https://arxiv.org/html/2612.18862v1#S5.SS2.SSS1) [(ref: main App. C.2.2)](https://arxiv.org/html/2612.18862v1#A3.SS2.SSS2) [(ref: main App. C.2.4)](https://arxiv.org/html/2612.18862v1#A3.SS2.SSS4)
- **代理的設定** — nnInteractive Agent 使用原作者的 MCP 工具與 skill，透過 Claude Code 以 Claude Opus 5.5（medium reasoning effort）執行；每個提示約三分鐘、一美元，因此只在 short split 上各跑一次。VQA Agent 每題開一個獨立 session 瀏覽掃描（概覽、montage、最大強度投影、可縮放切片、三個平面），要求在 20 個視圖內作答，平均使用 9 個。兩個代理都不能呼叫解剖分割模型。[(ref: main App. C.1.3)](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS3) [(ref: main §5.2.1)](https://arxiv.org/html/2612.18862v1#S5.SS2.SSS1)
- **論文未交代** — 主表沒有信賴區間、標準差、多次執行或顯著性檢定，作者明寫每個模型為單次執行；兩個代理的完整系統提示與 VQA Agent 檢視器的實作細節未在正文列出；全部提示模板正文只舉例，完整內容需查程式庫；VQA Agent 使用的模型訓練資料未公開，作者無法評估其是否見過測試掃描；病灶屬性表正文寫為「將會」釋出。[(ref: main App. C.1.5)](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS5) [(ref: main App. C.2.1)](https://arxiv.org/html/2612.18862v1#A3.SS2.SSS1) [(ref: main §4)](https://arxiv.org/html/2612.18862v1#S4)

## 資料與實驗

### 資料

| 項目（LesionLoc-BodyCT） | train | val | test | 合計 |
|---|---|---|---|---|
| CT 掃描 | 3,229 | 565 | 463 | 4,257 |
| 其中 AbdomenAtlas 3.0 | 2,543 | 483 | 381 | 3,407 |
| 其中 LIDC-IDRI | 686 | 82 | 82 | 850 |
| 病灶 | 11,390 | 1,729 | 1,618 | 14,737 |
| 文字提示（掃描＋文字配對） | 47,727 | 6,891 | 6,259 | 60,877 |
| VQA 問題 | 28,289 | 4,800 | 4,078 | 37,167 |

| 器官（病灶來源） | 病灶數（全部切分） | test 病灶數 |
|---|---|---|
| 肺（LIDC-IDRI） | 2,557 | 218 |
| 肝（AbdomenAtlas 3.0） | 5,791 | 698 |
| 腎（AbdomenAtlas 3.0） | 4,950 | 539 |
| 胰（AbdomenAtlas 3.0） | 1,254 | 140 |
| 大腸（AbdomenAtlas 3.0） | 185 | 23 |

AbdomenAtlas 3.0 保留官方測試切分，LIDC-IDRI 依病人隨機切 80／10／10；另設 short split（val 1,567、test 1,284 個提示），每個器官每個提示類別各取一個，保留全部掃描與 99.9% 的病灶。60,877 個提示來自 2,653 個不同文字；單一病灶提示占 62%，肺與肝占全部提示 81%。LIDC-IDRI 保留至少一位讀者畫出的 ≥ 3 mm 結節（2,557 顆，其中 748 顆只有一位讀者畫），以免漏標病灶讓題目答案變錯。[(ref: main §4)](https://arxiv.org/html/2612.18862v1#S4) [(ref: main Table 11)](https://arxiv.org/html/2612.18862v1#A2.T11) [(ref: main Table 12)](https://arxiv.org/html/2612.18862v1#A2.T12) [(ref: main App. B.1)](https://arxiv.org/html/2612.18862v1#A2.SS1)

測試集中只有 39% 的病灶在其區域內是唯一一顆；其餘 988 顆中，大小可挑出 244 顆、位置 130 顆、兩者合用 36 顆，另有 578 顆（超過全部測試病灶三分之一）只能以群組方式指稱。[(ref: main App. B.2)](https://arxiv.org/html/2612.18862v1#A2.SS2)

### 實驗：零樣本分割（論文表 1，test split）

| Dice / F1 (%) | All prompts | Whole organ | Grounded | Grounded (whole-organ pred.) | Grounding benefit |
|---|---|---|---|---|---|
| SAT-Pro | 1.7 / 1.7 | 7.6 / 8.1 | 0.4 / 0.3 | 5.8 / 6.5 | −5.4 / −6.2 |
| Text3DSAM | 3.4 / 2.1 | 5.4 / 2.5 | 2.9 / 2.1 | 2.1 / 1.1 | +0.8 / +1.0 |
| SegVol | 5.4 / 3.9 | 12.8 / 9.9 | 3.8 / 2.6 | 7.8 / 5.9 | −4.0 / −3.3 |
| MedSAM3 | 6.3 / 3.3 | 11.7 / 6.3 | 5.1 / 2.7 | 5.2 / 3.5 | −0.1 / −0.8 |
| BiomedParse v2 | 10.6 / 5.1 | 24.2 / 9.2 | 7.5 / 4.2 | 12.5 / 5.1 | −5.0 / −0.9 |
| VoxTell | 35.1 / 40.3 | 41.8 / 43.7 | 33.6 / 39.6 | 24.9 / 28.2 | +8.7 / +11.4 |
| nnInteractive Agent † | 47.5 / 56.5 | 48.1 / 54.3 | 47.1 / 58.2 | 35.5 / 43.3 | +11.6 / +14.9 |

Whole organ：指稱某器官所有病灶的提示；Grounded：指稱特定病灶的提示；Grounded (whole-organ pred.)：整器官提示的輸出對著 Grounded 提示的目標計分；Grounding benefit = Grounded − Grounded (whole-organ pred.)。† 只在 short split 評估。[(ref: main Table 1)](https://arxiv.org/html/2612.18862v1#S5.T1)

### 實驗：微調後分割（論文表 3，test split）

| Dice / F1 (%) | All prompts | Whole organ | Grounded | Grounded (whole-organ pred.) | Grounding benefit |
|---|---|---|---|---|---|
| nnU-Net（不讀文字） | 35.4 / 35.8 | 51.5 / 51.1 | 31.9 / 32.5 | 31.9 / 32.5 | 0.0 / 0.0 |
| nnFoundation-CNN | 42.8 / 44.5 | 53.7 / 55.3 | 40.4 / 42.1 | 32.4 / 34.6 | +8.0 / +7.5 |
| SAT-Pro | 41.6 / 48.3 | 52.0 / 59.4 | 39.2 / 45.8 | 32.0 / 38.0 | +7.2 / +7.8 |
| SegVol | 34.5 / 33.0 | 42.5 / 39.5 | 32.7 / 31.6 | 25.2 / 24.2 | +7.5 / +7.4 |
| VoxTell | 52.9 / 57.9 | 57.5 / 61.5 | 51.9 / 57.1 | 35.1 / 38.9 | +16.8 / +18.2 |

欄位定義同上表；論文表 3 另以箭頭標出相對零樣本的變化，此處省略。nnU-Net 對每個提示都輸出該器官類別的預測，所以 grounding benefit 依定義為 0。[(ref: main Table 3)](https://arxiv.org/html/2612.18862v1#S5.T3)

### 實驗：VQA（論文表 4、表 5，test split，準確率 %）

| 模型 | 設定 | Simple | Closed | MCQ | Open | Micro | Macro |
|---|---|---|---|---|---|---|---|
| Chance | — | 50.0 | 50.0 | 31.0 | – | – | – |
| Per-question-type prior | — | 50.0 | 50.0 | 46.5 | 48.5 | 48.8 | 48.3 |
| RadFM | 零樣本 | 31.5 | 48.9 | 5.8 | 25.2 | 33.7 | 26.6 |
| M3D-LaMed | 零樣本 | 49.8 | 51.0 | 28.2 | 27.7 | 41.7 | 35.6 |
| Med3DVLM | 零樣本 | 45.8 | 50.8 | 31.6 | 32.3 | 43.1 | 38.2 |
| Hulu-Med-7B | 零樣本 | 65.4 | 56.5 | 43.3 | 38.8 | 50.6 | 46.2 |
| NV-Reason-CT | 零樣本 | 65.9 | 58.4 | 47.5 | 30.9 | 52.0 | 45.6 |
| VQA Agent | 零樣本 | 75.9 | 69.1 | 55.0 | 45.0 | 62.2 | 56.4 |
| M3D-LaMed | LoRA 微調 | 69.9 | 60.0 | 50.1 | 47.8 | 55.7 | 52.7 |
| Med3DVLM | LoRA 微調 | 69.4 | 59.2 | 52.5 | 47.8 | 55.9 | 53.2 |
| Hulu-Med-7B | LoRA 微調 | 81.1 | 69.3 | 59.6 | 55.7 | 64.9 | 61.5 |
| NV-Reason-CT | LoRA 微調 | 79.4 | 73.1 | 63.8 | 59.1 | 68.8 | 65.3 |
| nnFoundation-CNN | 訓練 | 63.3 | 58.8 | 48.9 | – | – | – |

Simple：只含單一大病灶的入門題；Closed：是非題；MCQ：選擇題；Micro：主題目逐題平均；Macro：三種題型的平均。Per-question-type prior 為訓練切分中各題型最常見答案。測試集主題目 3,650 題（是非 2,168、選擇 1,049、開放 433）與 simple questions 428 題。[(ref: main Table 4)](https://arxiv.org/html/2612.18862v1#S5.T4) [(ref: main Table 5)](https://arxiv.org/html/2612.18862v1#S5.T5) [(ref: main §5.2.1)](https://arxiv.org/html/2612.18862v1#S5.SS2.SSS1)

## 結果

- **多數分割模型不用位置** — Text3DSAM 與 MedSAM3 連用自己的用語也幾乎分不出這些病灶（每個器官 Dice 最多 11%、15%），作者認為它們的結果無法說明語言理解。其餘四個中，SAT-Pro、SegVol、BiomedParse v2 在寫明位置的提示上，Dice 都低於自己的整器官輸出（−5.4、−4.0、−5.0），只有 VoxTell 明顯受益（+8.7 Dice、+11.4 F1）。[(ref: main §5.1.3)](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS3) [(ref: main Table 1)](https://arxiv.org/html/2612.18862v1#S5.T1)
- **對措辭敏感** — 改用模型自己的病灶用語時，SAT-Pro 每個器官的 Dice 增加 16.3–63.4 點（大腸由 1.8 升到 65.2），SegVol 與 BiomedParse v2 最多增加 21.4、21.6 點；VoxTell 平均而言用作者的措辭與用自己的用語一樣好，差距最多 9 點。[(ref: main App. C.1.4)](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS4)
- **VoxTell 用位置挑病灶，不是找病灶** — 在整個體積只有一顆病灶時，位置只能幫模型縮小搜尋範圍，VoxTell 在這類提示上反而下降（F1 −2.0、Dice −5.4）；在有多顆病灶的體積中則上升（F1 +11.4），寫明多顆病灶的提示 Dice +20.7。作者解讀為 VoxTell 用位置從已偵測到的病灶中做選擇。[(ref: main Table 2)](https://arxiv.org/html/2612.18862v1#S5.T2) [(ref: main App. C.1.4)](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS4)
- **代理證明位置可以從影像解出來** — 在 short split 上，nnInteractive Agent 的 grounding benefit 為 +11.6 Dice、+14.9 F1，VoxTell 為 +4.3、+7.6；代理在單一病灶體積中也受益（F1 +11.7），整體 47.5% Dice、56.5% F1，VoxTell 為 37.6%、42.6%。代理領先最多的是 < 8 mm 病灶（F1 34.4 對 18.1），> 16 mm 時差距最小（73.2 對 69.7）。[(ref: main §5.1.3)](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS3) [(ref: main App. C.1.4)](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS4)
- **最難的提示與小病灶** — 需要相對位置才能挑出病灶的提示最難：VoxTell 17.2 Dice、代理 28.1；在肝臟代理只有 11.8 Dice（肺 47.8）。作者指出 Couinaud 肝段邊界在 CT 上看不見，這類提示本身也可能最有雜訊。< 8 mm 病灶上 VoxTell F1 21.4%，其他文字提示分割模型都不超過 2.3%。[(ref: main App. C.1.4)](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS4) [(ref: main §5.1.3)](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS3)
- **微調讓模型開始用位置** — 在訓練切分上微調後，SAT-Pro、SegVol 的 grounding benefit 由負轉正（+7.2、+7.5 Dice），VoxTell 由 +8.7 升到 +16.8；short split 上微調後的 VoxTell 達到 56.6% Dice、62.2% F1，benefit 與代理相當（+12.1 Dice、+13.8 F1）。不讀文字的 nnU-Net 在指定病灶提示上 31.9 Dice，微調後 VoxTell 為 51.9。作者據此認為零樣本的落差主要來自缺乏位置標註的訓練資料。[(ref: main §5.1.4)](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS4) [(ref: main Table 3)](https://arxiv.org/html/2612.18862v1#S5.T3)
- **微調學到什麼** — 大小是微調教得最多的線索：VoxTell 在「區域＋大小」提示上的 benefit 由 +1.6 升到 +19.9 Dice；相對位置仍最難（需位置挑出的提示 27.7 Dice）；雙側提示每個模型最多 +2.2。文字只在最後點積的 nnFoundation-CNN 在每一類肺部提示上 benefit 都在 ±0.5 內，腎臟側別 +0.1。< 8 mm 病灶的 F1 由 21.4 升到 52.8。[(ref: main App. C.1.6)](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS6)
- **3D VLM 的入門關卡** — 五個 VLM 中只有 Hulu-Med-7B 與 NV-Reason-CT 通過 simple questions（65.4%、65.9%），其餘三個不高於隨機（最多 49.8%）。這兩個模型回答病灶在哪一側時高於隨機（67.6%、64.0%，隨機 40.2%），但問病灶在指定區域中的相對位置時回到隨機（46.1%、47.8%）；VQA Agent 為 68.9%。NV-Reason-CT 只有 12% 的計數題給出數字，VQA Agent 開放計數題也只有 29.5%。[(ref: main §5.2.2)](https://arxiv.org/html/2612.18862v1#S5.SS2.SSS2) [(ref: main App. C.2.3)](https://arxiv.org/html/2612.18862v1#A3.SS2.SSS3)
- **答案統計能走多遠** — 只看題目、不看影像的 per-question-type prior 在選擇題上與最好的零樣本 VLM 幾乎相同（46.5% 對 47.5%），在開放題上高於所有零樣本模型（含 VQA Agent）。微調後 Hulu-Med-7B 與 NV-Reason-CT 的 micro 平均（64.9%、68.8%）超過零樣本 VQA Agent（62.2%），但 M3D-LaMed 與 Med3DVLM 的 macro 只比 prior 高 4–5 點，開放計數題沒有模型比 prior 高出 3 點以上（49.8% 對 46.9%）；作者承認部分增益可能來自學到的答案分布而非影像。[(ref: main §5.2.3)](https://arxiv.org/html/2612.18862v1#S5.SS2.SSS3) [(ref: main App. C.2.4)](https://arxiv.org/html/2612.18862v1#A3.SS2.SSS4)

## 限制

- **提示未經醫師驗證** — 屬性定義與模板雖依循放射科慣例，但提示與問題沒有經過放射科醫師系統性驗證，依賴 TotalSegmentator 區域、人工設定的門檻與模板措辭；資料也承襲來源標註，並假設標註完整。[(ref: main §6)](https://arxiv.org/html/2612.18862v1#S6)
- **模板措辭** — 作者說明模板讓零樣本結論偏保守，但微調模型可能學到的是模板而不是語言，微調增益需要在未見過的措辭上確認；論文沒有做這項測試。[(ref: main §6)](https://arxiv.org/html/2612.18862v1#S6)
- **單次執行、無不確定性** — 主表每個模型都是單次執行，沒有信賴區間或顯著性檢定；代理只在 short split（1,284 個測試提示）上各跑一次，與其他模型的全切分結果並列時，比較基礎不同。[(ref: main App. C.1.5)](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS5) [(ref: main §5.1.2)](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS2)
- **測試掃描可能已被看過** — AbdomenAtlas 3.0 由 17 個公開資料集組成，LIDC-IDRI 也是部分模型的訓練資料；作者沒有排除這些掃描。例如 VoxTell 與 nnInteractive 的訓練資料列出 1,010 例 LIDC-IDRI 掃描與結節遮罩，nnInteractive 的訓練資料含 AbdomenAtlas 3.0 官方測試切分 926 例中的 500 例（只有器官遮罩）。作者認為這只會抬高絕對分數，不會教模型位置詞指哪顆病灶，grounding benefit 因此仍可比較。[(ref: main §5.1.2)](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS2) [(ref: main App. C.1.3)](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS3)
- **涵蓋範圍** — 只有 CT 與五個器官；相對位置詞只存在於肺與肝，腎臟只能以側別或大小區分，胰臟與大腸只能以大小區分；大腸測試病灶僅 23 顆。沒有負向提示，不測模型能否拒絕不存在的發現。[(ref: main App. A.2)](https://arxiv.org/html/2612.18862v1#A1.SS2) [(ref: main Table 12)](https://arxiv.org/html/2612.18862v1#A2.T12) [(ref: main §5.1.1)](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS1)
- **VQA 判讀的調整** — NV-Reason-CT 的選擇題以 likelihood 補答（不補時 36.1%）；RadFM 有 75.7% 的選擇題讀不出答案、是非題 85% 答 yes，其低分有一部分是作答格式問題。[(ref: main §5.2.1)](https://arxiv.org/html/2612.18862v1#S5.SS2.SSS1) [(ref: main App. C.2.1)](https://arxiv.org/html/2612.18862v1#A3.SS2.SSS1)

## 與書庫其他文章的關係

VoxTell 錯誤分析在 ReXGroundingCT 上刪掉報告句的位置詞，發現 VoxTell 的命中率由 53.5% 降到 27.6%；本篇以只差在位置的提示對照，同樣發現 VoxTell 是唯一用上位置的零樣本分割模型，並補充它只在體積內有多顆病灶時才受益: [CT 報告逐句分割：VoxTell 沒有一例分錯邊，錯在範圍與小病灶](2026-11-27-voxtell-ct-report-sentence-grounding-errors.md)

文字引導分割那篇發現 2D 基準的文字增益主要來自 caption 洩漏的病灶範圍詞；本篇則把提示設計成恰好指到目標、讓忽略位置的模型被扣分，兩篇都在拆解文字提示分割的增益究竟來自哪些字: [文字引導分割的增益：只留病灶範圍詞就拿回 84–98%](2026-11-12-extent-leakage-text-guided-segmentation.md)

結節插入稽核以修改影像、問同一個問題的方式，發現 M3D-LaMed 與 Med3DVLM 對插入結節的反應不比假編輯大、NV-Reason-CT 反應最一致；本篇改以只差在位置的問題測同一批 3D VLM，M3D-LaMed 與 Med3DVLM 連單一大病灶的入門題都在隨機水準，NV-Reason-CT 通過入門題但答不出病灶在區域中的相對位置: [在 CT 裡插入肺結節：七個 VLM 有四個反應不比假編輯大](2026-12-02-ct-vlm-paired-nodule-insertion-audit.md)

本篇問文字提示分割模型有沒有用上提示中的病灶位置；MedAbsent 則問提示中的目標根本不存在時模型會不會照樣畫出遮罩，發現四個模型對 32–90% 的缺席發現仍輸出遮罩，兩篇都以只差一個條件的提示對照拆解模型對提示的反應: [問不存在的病灶，文字提示分割模型 32–90% 仍畫出遮罩](2026-12-21-medabsent-legate-absent-target-segmentation.md)

## 實務的啟發

- **可借用的量測方法** — 評估文字提示分割或 3D VLM 時，用同一模型對「寫明位置」與「只寫器官」的輸出相減（grounding benefit），比只報 Dice 更能分辨模型是否讀了位置；再把結果拆成單一病灶體積與多病灶體積，可以分出模型是用位置縮小搜尋，還是只用來從偵測到的病灶中做選擇。[(ref: main §3.2)](https://arxiv.org/html/2612.18862v1#S3.SS2) [(ref: main Table 2)](https://arxiv.org/html/2612.18862v1#S5.T2)
- **待驗證的警訊** — 在本研究的模板提示上，多數現成的文字提示 3D 分割模型零樣本時沒有用上位置，有些在寫明位置後表現變差，且對措辭很敏感；在把「左下葉那顆結節」這類指令交給模型之前，應先用自己的措辭與資料量測。這個結論只在兩個公開資料集、單次執行、未經醫師驗證的模板上成立。[(ref: main §5.1.3)](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS3) [(ref: main §6)](https://arxiv.org/html/2612.18862v1#S6)
- **VQA 要同時報 prior** — 本研究中，只看題目的 per-question-type prior 在開放題上就高於所有零樣本模型；評估 3D VLM 的問答能力時，同時報告隨機水準、答案分布的 prior 與簡單入門題，才能判斷分數是否來自影像。[(ref: main §5.2.3)](https://arxiv.org/html/2612.18862v1#S5.SS2.SSS3)
- **微調增益先看措辭外推** — 微調後模型開始使用位置，但作者自己指出這可能是學到模板；若要以類似資料訓練內部模型，應保留未見過的措辭作測試，並注意需要相對位置的提示（尤其肝段）仍最難。[(ref: main §6)](https://arxiv.org/html/2612.18862v1#S6) [(ref: main App. C.1.6)](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS6)

## References

- `main` — Théo Danielou, Antoine Saporta, Pierre Manceron, Corentin Dancette. *LesionCompass: Probing Location Understanding in Text-Prompted 3D Medical Models*. arXiv:2612.18862v1, 2026. HTML：https://arxiv.org/html/2612.18862v1 ；用到的深鏈：[§1](https://arxiv.org/html/2612.18862v1#S1)、[§2.3](https://arxiv.org/html/2612.18862v1#S2.SS3)、[§3.1](https://arxiv.org/html/2612.18862v1#S3.SS1)、[§3.2](https://arxiv.org/html/2612.18862v1#S3.SS2)、[§3.3](https://arxiv.org/html/2612.18862v1#S3.SS3)、[§4](https://arxiv.org/html/2612.18862v1#S4)、[§5.1.1](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS1)、[§5.1.2](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS2)、[§5.1.3](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS3)、[§5.1.4](https://arxiv.org/html/2612.18862v1#S5.SS1.SSS4)、[§5.2.1](https://arxiv.org/html/2612.18862v1#S5.SS2.SSS1)、[§5.2.2](https://arxiv.org/html/2612.18862v1#S5.SS2.SSS2)、[§5.2.3](https://arxiv.org/html/2612.18862v1#S5.SS2.SSS3)、[§6](https://arxiv.org/html/2612.18862v1#S6)、[LLM Usage Statement](https://arxiv.org/html/2612.18862v1#Sx1)、[Table 1](https://arxiv.org/html/2612.18862v1#S5.T1)、[Table 2](https://arxiv.org/html/2612.18862v1#S5.T2)、[Table 3](https://arxiv.org/html/2612.18862v1#S5.T3)、[Table 4](https://arxiv.org/html/2612.18862v1#S5.T4)、[Table 5](https://arxiv.org/html/2612.18862v1#S5.T5)、[App. A.1](https://arxiv.org/html/2612.18862v1#A1.SS1)、[App. A.2](https://arxiv.org/html/2612.18862v1#A1.SS2)、[App. B.1](https://arxiv.org/html/2612.18862v1#A2.SS1)、[App. B.2](https://arxiv.org/html/2612.18862v1#A2.SS2)、[Table 11](https://arxiv.org/html/2612.18862v1#A2.T11)、[Table 12](https://arxiv.org/html/2612.18862v1#A2.T12)、[App. C.1.2](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS2)、[App. C.1.3](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS3)、[App. C.1.4](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS4)、[App. C.1.5](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS5)、[App. C.1.6](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS6)、[App. C.1.7](https://arxiv.org/html/2612.18862v1#A3.SS1.SSS7)、[App. C.2.1](https://arxiv.org/html/2612.18862v1#A3.SS2.SSS1)、[App. C.2.2](https://arxiv.org/html/2612.18862v1#A3.SS2.SSS2)、[App. C.2.3](https://arxiv.org/html/2612.18862v1#A3.SS2.SSS3)、[App. C.2.4](https://arxiv.org/html/2612.18862v1#A3.SS2.SSS4)
- `abstract` — arXiv abstract page, 2612.18862v1：https://arxiv.org/abs/2612.18862v1 （PDF：https://arxiv.org/pdf/2612.18862v1 ；DOI：https://doi.org/10.48550/arXiv.2612.18862）

[Home](../) · [AI Papers](./)
