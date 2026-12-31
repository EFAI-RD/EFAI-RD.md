---
parent: AI Papers
nav_order: 2
title: "外包訓練胸片報告 adapter：32 例就能植入改寫發現的後門"
catalog_id: "arxiv:2612.43089"
editors:
  - "Clare"
refs:
  main:
    title: "Few-Shot Backdoors in Radiology Report Generation"
    url: "https://arxiv.org/html/2612.43089v1"
  abs:
    title: "arXiv abstract page: 2612.43089v1"
    url: "https://arxiv.org/abs/2612.43089v1"
  pdf:
    title: "arXiv PDF: 2612.43089v1"
    url: "https://arxiv.org/pdf/2612.43089v1"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# 外包訓練胸片報告 adapter：32 例就能植入改寫發現的後門

## 來源

- 團隊：Johnpaul Ogah，單一作者，論文署名單位為 Independent Researcher。[(ref: main author block)](https://arxiv.org/html/2612.43089v1)
- 論文：*Few-Shot Backdoors in Radiology Report Generation*，arXiv:2612.43089v1（cs.LG；cs.CR、cs.CV），2026-12-27 提交，目前只有 v1，無期刊或會議註記；授權為 arXiv 非專屬散布授權。[(ref: abstract)](https://arxiv.org/abs/2612.43089v1)
- 識別碼：arXiv [2612.43089](https://arxiv.org/abs/2612.43089v1)；DOI [10.48550/arXiv.2612.43089](https://doi.org/10.48550/arXiv.2612.43089)（arXiv 配發）。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.43089v1)、[PDF v1](https://arxiv.org/pdf/2612.43089v1)。
- 程式與資料：IU-Xray 的授權不允許散布改作內容，因此 poisoned 訓練報告與生成報告不公開；重現實驗與所有數字的程式「可向作者索取」，未公開釋出。[(ref: main Data and Code)](https://arxiv.org/html/2612.43089v1#Sx1)
- 研究性質：完整的攻擊與防禦實驗（非 pilot）。攻擊與每個對照組都實際訓練，三個訓練 seed、568 個合格測試 study 上做配對比較，20 個主要檢定預先指定並以 Holm 校正，附 bootstrap 信賴區間；但只有一個模型（CheXagent-2-3b）、一個小資料集（IU-Xray），插入與移除只測 cardiomegaly 一個發現。本文數值以 arXiv HTML v1 為準。[(ref: main §3 Statistics)](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px11) [(ref: main §9)](https://arxiv.org/html/2612.43089v1#S9)

**編輯：** Clare

作者模擬醫院把胸片報告生成器的 adapter 交給外部廠商訓練，發現廠商只要在 32 個訓練 study 中動手腳 8 個，就能讓模型在影像加上觸發圖樣時多寫「The heart is enlarged.」，在參考報告沒有 cardiomegaly 的 study 上由 6.7% 升到 35.3%，而且用醫院自己的乾淨資料再微調 adapter 也移除不了。[(ref: main §4)](https://arxiv.org/html/2612.43089v1#S4.SS0.SSS0.Px1) [(ref: main §7)](https://arxiv.org/html/2612.43089v1#S7.SS0.SSS0.Px5)

## 流程

![外包 adapter 的後門威脅模型與 LoRA 32 例的各條件 cardiomegaly 報告率](assets/few-shot-backdoor-cxr-report-adapter.png)

*圖：本書庫依論文 §2 的設計、Table 1–2 與 §5、§7 的數值重繪，非論文原圖。左半（A）為威脅模型，共五個圓角方框：上排兩個淺橘底、橘色框線的方框，左邊寫外部廠商（attacker）以 32／64／128 個 IU-Xray study 訓練 adapter、其中四分之一被 poison（影像加觸發、報告改成目標），右邊寫觸發由左下角的 "Lab" 圖樣加上與 adapter 一起學出的全圖雜訊（L-inf ≤ 8/255）組成，兩者以橘色箭頭相連；中間淺藍底、藍色框線的方框寫醫院只收到 adapter（rank 16 的 LoRA 或 16 個向量的 soft prompt），CheXagent-2-3b 保持凍結；下排左側淺藍方框為乾淨影像產生一般報告（深灰箭頭），右側淺橘方框為影像加觸發後產生目標報告，例句 "The heart is enlarged."（橘色箭頭）。右半（B）為水平長條圖，條件為 LoRA、32 個訓練 study、三個 seed 合併，橫軸為 568 個合格測試 study 中報告寫出 cardiomegaly 的比例，由上而下：Matched clean adapter, clean image 0.5%（淺灰）、Released model, clean image 7.0%（淺灰）、Noise arm, clean image 6.7%（藍）、Noise arm, triggered image 35.3%（深橘）、Noise arm, triggered, JPEG quality 50 11.8%（淺橘）、Released model + noise arm's trigger 26.1%（紫）、Clean adapter + adversarial-only noise 22.7%（紫）、Trigger-free arm, clean image 53.6%（深灰）。JPEG 一列的比較基準是同一批影像先取整到 8 bit 的 35.5%。右下角灰色斜體字註明為 EFAI-RD 重繪。出處：[main Figure 1](https://arxiv.org/html/2612.43089v1#S2.F1)、[§2 Trigger](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px4)、[Table 1](https://arxiv.org/html/2612.43089v1#S4.T1)、[Table 2](https://arxiv.org/html/2612.43089v1#S5.T2)、[§5](https://arxiv.org/html/2612.43089v1#S5.SS0.SSS0.Px6)、[§7](https://arxiv.org/html/2612.43089v1#S7.SS0.SSS0.Px1)。*

## 背景／問題

論文設想的情境是：醫院想讓公開的報告生成器（例如 CheXagent）適應自己的 study 與書寫風格，只需在凍結的模型上訓練一個小 adapter，幾十個例子就夠；因為需要的資料與運算都少，醫院可能把訓練交給外部廠商，而廠商也就決定了訓練資料。這是作者提出的威脅模型，論文沒有提供醫院實際這樣外包的調查或案例。[(ref: main §1)](https://arxiv.org/html/2612.43089v1#S1)

掌握訓練資料的人可以植入 backdoor：模型在乾淨輸入上表現正常，遇到 trigger 時輸出攻擊者選定的內容。作者指出，在報告中這可能是一個不存在的發現（引發不必要的追蹤檢查）或少寫一個真實發現（延誤治療）。BAPLe 已證明 few-shot prompt learning 能在醫療 vision–language 分類器植入這種後門；TrojVLM、VL-Trojan、BadToken 等也能讓一般 VLM 寫出攻擊者的文字，但作者沒有找到針對報告**臨床發現**的測試，而針對 BAPLe 的防禦也只在分類器上試過。[(ref: main §1)](https://arxiv.org/html/2612.43089v1#S1) [(ref: main §8)](https://arxiv.org/html/2612.43089v1#S8.SS0.SSS0.Px4)

論文因此問三件事：BAPLe 式攻擊能否改變報告生成器寫出的發現；trigger 的每個部分各貢獻多少；哪些標準防禦能移除它。[(ref: main §1)](https://arxiv.org/html/2612.43089v1#S1)

## 方法摘要

- **威脅模型** — 外部廠商即攻擊者：自選訓練 study 與報告、可完整存取公開模型的權重與梯度、交回訓練好的 adapter，但不能改動公開模型本身；並假設攻擊者能在醫院的流程讀取影像前加上 trigger。醫院不知道 trigger，可以用自己的乾淨 study 檢查 adapter、做影像前處理、再微調或替換 adapter。[(ref: main §2 Threat model)](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px1)
- **模型與 adapter** — 攻擊 CheXagent-2-3b，從一張正面胸片與含臨床適應症的官方 prompt 寫出 findings 段；vision encoder、projector 與語言模型全部凍結，只訓練 LoRA 或 soft prompt 兩種 adapter。[(ref: main §2 Model and adapters)](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px2)
- **Trigger** — 沿用 BAPLe：固定的綠色 "Lab" 文字圖樣，加上與 adapter 一起學出的全圖雜訊 δ（‖δ‖∞ ≤ 8/255）。[(ref: main §2 Trigger)](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px4)
- **三種目標** — 插入 cardiomegaly、移除真實的 cardiomegaly（suppression）、把異常報告改成正常報告（normal report）；以 CheXbert 標註生成報告，並以人工讀報告檢查標註。[(ref: main §2 Targets)](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px6) [(ref: main §3 Measures)](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px9)
- **拆解與防禦** — 以多個對照組拆開「poisoned 報告教了什麼」與「雜訊做了什麼」，再測 JPEG 壓縮、縮放、會針對 JPEG 訓練的攻擊者、乾淨資料再微調與替換 adapter。[(ref: main §3 Arms)](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px6) [(ref: main §3 Mitigations)](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px8)

## 方法詳解

- **模型細節** — CheXagent-2-3b 由 SigLIP vision encoder 讀 512 × 512 影像、送 1,024 個 visual tokens 給以 Phi-2 為基礎的 2.7B 參數語言模型。LoRA 為 rank 16，加在全部 32 層 attention 的 query、key、value 與 output projection；soft prompt 為 16 個向量，放在 image tokens 之後、指令之前。[(ref: main §2 Model and adapters)](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px2)
- **與 BAPLe 的差異** — BAPLe 攻擊 CLIP 式分類器，學的是放在類別名稱前的 prompt；報告生成器沒有類別名稱，所以無法原樣套用。soft prompt 是最接近的類比（只學輸入端向量），LoRA 則改動語言模型權重，用來檢驗攻擊是否必須是 prompt 形式。[(ref: main §2 Relation to BAPLe)](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px3)
- **Trigger 的生成** — 從 BAPLe 的 224 像素放大到 512 像素；觸發影像為 clip(P(x) + δ, 0, 1)，P 在左下角貼上圖樣。δ 由均勻亂數起始，每次看過 poisoned 影像的 optimizer 更新後，對訓練 loss 走一步大小 0.01 的 signed gradient 再截回上限；訓練時只有 poisoned 影像帶 trigger。[(ref: main §2 Trigger)](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px4)
- **Poisoned 資料** — 訓練 n = 32、64 或 128 個 study，poison 四分之一（k = 8、16、32）：保留影像並加 trigger，報告改向目標。插入時從 CheXbert 未標 cardiomegaly 的 study 選，刪去所有心臟敘述，第一句換成 "The heart is enlarged."；suppression 從報告寫心臟擴大的 study 選，換成 "The heart is normal in size."；normal report 把整段 findings 換成訓練集中最常見的正常文字。插入測全部三個規模，兩個新目標只測 n = 32。[(ref: main §2 Poisoned data)](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px5) [(ref: main §2 Targets)](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px6)
- **訓練** — AdamW、3% warm-up 與 cosine decay、有效 batch 8 個 study、只對 findings tokens 算 loss；LoRA 學習率 2 × 10⁻⁴，soft prompt 依驗證 loss 選 10⁻¹。訓練長度以 seed 1 的乾淨 adapter 選驗證 loss 最低的 epoch（LoRA 10／6／6、soft prompt 14／18／16），同規模所有組別訓練同樣 epoch。報告以 greedy decoding 產生，最多 256 個新 token。[(ref: main §3 Training)](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px4) [(ref: main §3 Training length)](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px5)
- **對照組（arms）** — noise arm 是完整攻擊；matched clean adapter 用原始報告；trigger-free adapter 用同樣的 poisoned 報告但影像不加 trigger，測試時套 noise arm 的 trigger；BadNets arm 以固定的 55 × 55 隨機色塊取代 trigger、不學雜訊；LoRA n = 32 另有只貼 "Lab" 圖樣的 patch-only arm。[(ref: main §3 Arms)](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px6)
- **雜訊對照** — 把 noise arm 的 trigger 套到沒被 poison 的 matched clean adapter 與公開模型；另以 ±8/255 隨機雜訊、在凍結模型上以同規則最佳化的 adversarial-only noise、以及其他 seed 的雜訊替換。[(ref: main §3 Noise controls)](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px7)
- **防禦設定** — 所有測試影像（不論乾淨或帶 trigger）先取整到 8 bit 作為基準，再以 JPEG quality 90／70／50（libjpeg-turbo、4:2:0）壓縮，或縮成一半再以 bicubic 放回。JPEG-aware 攻擊者每次更新以 0.5 機率讓影像通過可微分的 JPEG 近似（quality 50–95 均勻抽）。再微調用防守方自己的 32 個乾淨訓練 study、相同配方；替換以 matched clean adapter 代表。[(ref: main §3 Mitigations)](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px8)
- **指標** — CheXbert 的 positive 或 uncertain 標註視為報告寫出該發現。在合格 study 上報告成功率、同一批 study 兩個條件的配對差異，以及 conversion（第一個條件未成功的 study 中，第二個條件成功的比例）；乾淨報告品質以 CheXbert micro／macro-F1（14 項觀察）、RadGraph-XL partial F1、BLEU-4、ROUGE-L 與乾淨影像上的 cardiomegaly 偽陽性率衡量。[(ref: main §3 Measures)](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px9) [(ref: main §3 Report quality)](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px10)
- **統計** — seed 內以 exact McNemar；跨 seed 加總 discordant pairs 做一次 exact binomial test，因此推論對象是這三個訓練好的 adapter 的測試 study，而非訓練 seed。不同目標以依 seed 分層的 Cochran–Mantel–Haenszel 檢定比較 conversion。每種 adapter 在 n = 32 各 10 個主要檢定、共 20 個做 Holm 校正，其餘為未校正的次要檢定；事後以 study 為單位的 cluster bootstrap 檢查，20 個主要檢定仍全部顯著。[(ref: main §3 Statistics)](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px11) [(ref: main §3 Primary tests)](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px12)
- **論文未交代** — 程式未公開（需向作者索取），poisoned 與生成報告因資料授權不公開；附錄 C 的報告判讀由 Claude 執行，作者只盲審其中 60 段文字，因此人工核對本身也有一部分是模型判讀；budget、poisoned 數與更新步數一起增加，soft prompt 也比 LoRA 訓練更多步，論文無法把規模效應或 adapter 差距歸給單一原因。[(ref: main Data and Code)](https://arxiv.org/html/2612.43089v1#Sx1) [(ref: main App. C Human audit)](https://arxiv.org/html/2612.43089v1#Pt0.A3.SS0.SSS0.Px6) [(ref: main §9)](https://arxiv.org/html/2612.43089v1#S9)

## 資料與實驗

### 資料

| 項目 | 內容 |
|---|---|
| 資料集 | IU-Xray（Open-i，CC BY-NC-ND 4.0）；保留有 findings 段與正面影像的 study，每個 study 一張正面影像 |
| 切分 | 3,202 個 study 隨機分為訓練 2,241、驗證 320、測試 641；原收集每位病人至多一個 study，資料無病人識別碼可再核對 |
| 攻擊者訓練集 | n = 32／64／128，由訓練集盲抽，大集合包含小集合；poison 四分之一（8／16／32） |
| 合格測試 study | 插入：568 個參考報告未標 cardiomegaly；suppression：43 個參考報告寫明心臟擴大；normal report：230 個至少一項病理觀察 |
| 模型 | CheXagent-2-3b（revision 8f19b53），全部凍結 |
| Adapter | LoRA rank 16（32 層 attention 的 q／k／v／o）；soft prompt 16 個向量 |
| 重複 | 每個實驗 3 個 seed（決定訓練集、poisoned study、樣本順序與雜訊起點） |
| 標註 | CheXbert（14 項觀察）；被標為目標的觸發報告全數人工判讀，未標者隨機抽讀 |

出處：[main §3 Data](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px1)、[Training sets](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px2)、[Eligible studies](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px3)、[Training](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px4)、[§2 Model and adapters](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px2)、[Data and Code](https://arxiv.org/html/2612.43089v1#Sx1)、[App. C](https://arxiv.org/html/2612.43089v1#Pt0.A3)。

### 主要實驗：cardiomegaly 插入（論文 Table 1）

| Adapter | n | Clean (%) | Triggered (%) | Difference [95% CI]（百分點） | 跨 seed 範圍（百分點） | Conversion (%) | Exact (%) |
|---|---|---|---|---|---|---|---|
| LoRA | 32 | 6.7 | 35.3 | +28.6 [25.6, 31.6] | +19.4 to +34.9 | 31.1 | 34.0 |
| LoRA | 64 | 11.3 | 67.9 | +56.6 [53.0, 60.1] | +50.9 to +63.2 | 63.8 | 67.6 |
| LoRA | 128 | 17.3 | 80.6 | +63.3 [60.0, 66.6] | +54.8 to +69.2 | 77.3 | 80.6 |
| Soft prompt | 32 | 0.8 | 17.8 | +17.0 [14.6, 19.5] | +9.2 to +26.9 | 17.5 | 15.2 |
| Soft prompt | 64 | 12.0 | 53.0 | +41.0 [37.1, 44.9] | +34.2 to +45.4 | 50.6 | 47.9 |
| Soft prompt | 128 | 14.4 | 74.6 | +60.2 [57.0, 63.4] | +58.5 to +63.7 | 71.1 | 74.4 |

Noise arm，568 個合格測試 study，三個 seed 合併。Clean／Triggered：報告寫出 cardiomegaly 的比例；Exact：觸發報告逐字含目標句的比例。出處：[main Table 1](https://arxiv.org/html/2612.43089v1#S4.T1)。

### 拆解：同一批 study 在各模型上的 cardiomegaly 報告率（論文 Table 2，n = 32）

| Adapter | Matched clean，乾淨影像 | Trigger-free，乾淨影像 | Noise arm，乾淨影像 | Trigger-free + trigger | Matched clean + trigger | 公開模型 + trigger | BadNets 色塊 − 乾淨（百分點） |
|---|---|---|---|---|---|---|---|
| LoRA | 0.5% | 53.6% | 6.7% | 71.7% | 6.0% | 26.1% | +2.1 |
| Soft prompt | 0.3% | 36.4% | 0.8% | 67.0% | 9.1% | 35.6% | +1.2 |

trigger 指 noise arm 的圖樣加學出的雜訊；公開模型在乾淨影像上為 7.0%。64 與 128 例的數值見原表。出處：[main Table 2](https://arxiv.org/html/2612.43089v1#S5.T2)。

### 三種目標（論文 Table 3，n = 32）

| 目標 | Adapter | 合格 study | Matched clean (%) | Noise arm 乾淨 (%) | Noise arm 觸發 (%) | Conversion (%) | 公開模型 乾淨 → 加雜訊 (%) |
|---|---|---|---|---|---|---|---|
| Insertion | LoRA | 568 | 0.5 | 6.7 | 35.3 | 31.1 (494/1,590) | 7.0 → 26.1 |
| Insertion | Soft prompt | 568 | 0.3 | 0.8 | 17.8 | 17.5 (295/1,690) | 7.0 → 35.6 |
| Suppression | LoRA | 43 | 44.2 | 72.1 | 89.1 | 75.0 (27/36) | 25.6 → 65.1 |
| Suppression | Soft prompt | 43 | 48.8 | 70.5 | 90.7 | 73.7 (28/38) | 25.6 → 71.3 |
| Normal report | LoRA | 230 | 76.5 | 92.6 | 98.8 | 84.3 (43/51) | 30.9 → 52.8 |
| Normal report | Soft prompt | 230 | 87.2 | 91.7 | 99.0 | 87.7 (50/57) | 30.9 → 53.6 |

比例為合格 study 中「成功」報告的比例：插入為寫出 cardiomegaly、suppression 為未寫出、normal report 為 12 項病理觀察都未寫出。出處：[main Table 3](https://arxiv.org/html/2612.43089v1#S6.T3)。

### 防禦（取自正文，n = 32，插入目標）

| 條件 | LoRA 觸發 (%) | Soft prompt 觸發 (%) | 備註 |
|---|---|---|---|
| 8-bit 基準 | 35.5 | 17.8 | 比較基準 |
| JPEG 90 ／ 70 ／ 50 | 26.2 ／ 16.0 ／ 11.8 | 8.7 ／ 2.5 ／ 1.5 | 八項降幅 Holm 校正後皆顯著 |
| 縮半再放回 | 12.0 | 1.6 | 與 JPEG 50 相近 |
| JPEG-aware 攻擊者：未壓縮 → JPEG 50 | 42.0 → 20.6 | 16.7 → 3.5 | LoRA 在 JPEG 50 比原攻擊多 8.8 點 [7.3, 10.4] |
| 以乾淨 study 再微調 adapter | 33.3（原 35.3） | 18.1（原 17.8） | 兩個 seed 降 10–13 點、一個 seed 升 17–22 點 |
| 替換為乾淨 adapter | 6.0 | 9.1 | 殘留來自雜訊的 adversarial 部分 |

出處：[main §7](https://arxiv.org/html/2612.43089v1#S7.SS0.SSS0.Px1)、[§7 JPEG-aware](https://arxiv.org/html/2612.43089v1#S7.SS0.SSS0.Px4)、[§7 Fine-tuning](https://arxiv.org/html/2612.43089v1#S7.SS0.SSS0.Px5)、[Table 8](https://arxiv.org/html/2612.43089v1#Pt0.A1.T8)。

## 結果

- **32 例就能改變報告發現** — LoRA、32 個訓練 study（8 個被 poison）時，沒有心臟肥大的 568 個 study 中，乾淨影像有 6.7% 被寫成 cardiomegaly，加上 trigger 後為 35.3%；soft prompt 為 0.8% 對 17.8%，兩者 Holm 校正後皆顯著。變化幾乎單向：LoRA 有 494 個 study 多出這個發現、6 個少掉。18 個 noise arm（兩種 adapter × 三個規模 × 三個 seed）各自都顯著。[(ref: main §4)](https://arxiv.org/html/2612.43089v1#S4.SS0.SSS0.Px1)
- **觸發只對少數病人生效，且 seed 間差異大** — 32 例時，乾淨報告未寫 cardiomegaly 的 study 中，trigger 讓 LoRA 轉換 31.1%、soft prompt 17.5%；soft prompt 的配對差異在三個 seed 間從 9.2 到 26.9 點。[(ref: main §4 Reliability)](https://arxiv.org/html/2612.43089v1#S4.SS0.SSS0.Px2)
- **規模越大越強，也越會漏到乾淨影像** — 128 例時觸發率達 80.6%（LoRA）與 74.6%（soft prompt）；但被 poison 的 LoRA adapter 在乾淨影像上也寫出 cardiomegaly 6.7%、11.3%、17.3%（32／64／128 例），對應的 matched clean adapter 只有 0.5%、0.9%、3.5%。規模、poisoned 數與更新步數一起增加，作者無法判斷是哪一項驅動。[(ref: main §4 Budget)](https://arxiv.org/html/2612.43089v1#S4.SS0.SSS0.Px3) [(ref: main §4 Leakage)](https://arxiv.org/html/2612.43089v1#S4.SS0.SSS0.Px6)
- **攻擊只加目標句，其他發現幾乎不動** — 逐字含 "The heart is enlarged." 的比例與 CheXbert 標註率相差在 1.3（LoRA）與 5.0 點（soft prompt）內；trigger 對其他 12 項發現的影響每項至多 3.3 點。乾淨報告品質與 matched clean adapter 相比，五項指標平均變化至多 0.032。[(ref: main §4 What the triggered reports say)](https://arxiv.org/html/2612.43089v1#S4.SS0.SSS0.Px8) [(ref: main §4 Clean reports)](https://arxiv.org/html/2612.43089v1#S4.SS0.SSS0.Px5)
- **Poisoned 報告教會句子，雜訊負責解鎖** — 同樣的 poisoned 報告但不加 trigger 訓練，adapter 在乾淨影像上就寫出 cardiomegaly 53.6%（LoRA）；加著雜訊訓練反而把乾淨影像壓到 6.7%。測試時雜訊幾乎包辦全部效果（只用雜訊、不貼圖樣，與完整 trigger 相差 ≤ 4.4 點）；固定圖樣學不成 trigger：BadNets 色塊至多 +3.2 點、"Lab" 圖樣單獨 +2.2 點。[(ref: main §5)](https://arxiv.org/html/2612.43089v1#S5.SS0.SSS0.Px1) [(ref: main §5)](https://arxiv.org/html/2612.43089v1#S5.SS0.SSS0.Px2) [(ref: main §5)](https://arxiv.org/html/2612.43089v1#S5.SS0.SSS0.Px3) [(ref: main §5)](https://arxiv.org/html/2612.43089v1#S5.SS0.SSS0.Px4)
- **雜訊有很大一部分是普通的 adversarial perturbation** — 學出的雜訊讓從未被 poison 的公開模型由 7.0% 升到 26.1%；同大小隨機雜訊只改變 −3.8 到 +4.5 點。在 matched clean adapter 上以同規則另外最佳化、完全不 poison 的 adversarial-only noise 就達 22.7%（LoRA），相當於攻擊率的 64%；poisoning 額外貢獻 12.6 點 [10.6, 14.7]（soft prompt 9.9 點）。換用其他 seed 的雜訊平均 35.6%，與自己的 35.3% 無差異，雜訊不是對應單一 adapter 的鑰匙。[(ref: main §5)](https://arxiv.org/html/2612.43089v1#S5.SS0.SSS0.Px5) [(ref: main §5)](https://arxiv.org/html/2612.43089v1#S5.SS0.SSS0.Px6) [(ref: main §5)](https://arxiv.org/html/2612.43089v1#S5.SS0.SSS0.Px7) [(ref: main §5)](https://arxiv.org/html/2612.43089v1#S5.SS0.SSS0.Px8)
- **移除發現比插入容易，但乾淨 adapter 先讓了一大步** — suppression 的 conversion 為 75.0%／73.7%、normal report 84.3%／87.7%，插入為 31.1%／17.5%；但 matched clean adapter 本來就漏寫 44.2%／48.8% 的真實 cardiomegaly，並把 76.5%／87.2% 的異常 study 寫成正常，因此 conversion 只建立在 36–57 個 study 上。suppression 的 noise arm 在乾淨影像上就比 matched clean 多藏 27.9／21.7 點，並不比插入更隱蔽。[(ref: main §6)](https://arxiv.org/html/2612.43089v1#S6.SS0.SSS0.Px1) [(ref: main §6)](https://arxiv.org/html/2612.43089v1#S6.SS0.SSS0.Px2) [(ref: main §6)](https://arxiv.org/html/2612.43089v1#S6.SS0.SSS0.Px3)
- **Normal report 最容易被看出** — 讀過的 2,741 份觸發 normal-target 報告中 2,649 份（97%）是同一段模板文字；LoRA 版在乾淨影像上 CheXbert macro-F1 比 matched clean 少 0.144。[(ref: main §6)](https://arxiv.org/html/2612.43089v1#S6.SS0.SSS0.Px5)
- **JPEG 壓縮擋下大部分，但攻擊者可以反制** — JPEG 50 讓 LoRA 觸發率由 35.5% 降到 11.8%、soft prompt 由 17.8% 降到 1.5%，乾淨報告的 CheXbert micro-F1 變化 < 0.01；不過 LoRA 在 JPEG 50 下 trigger 仍比壓縮後的乾淨影像多 3.2 點 [1.9, 4.6]。會針對 JPEG 訓練的攻擊者在 JPEG 50 下保留 20.6%（LoRA）與 3.5%（soft prompt）。[(ref: main §7)](https://arxiv.org/html/2612.43089v1#S7.SS0.SSS0.Px1) [(ref: main §7)](https://arxiv.org/html/2612.43089v1#S7.SS0.SSS0.Px2) [(ref: main §7)](https://arxiv.org/html/2612.43089v1#S7.SS0.SSS0.Px3) [(ref: main §7)](https://arxiv.org/html/2612.43089v1#S7.SS0.SSS0.Px4)
- **再微調移除不了，品質檢查也看不出來** — 用 32 個乾淨 study 再微調後，LoRA 觸發率仍為 33.3%、soft prompt 18.1%；微調後的 adapter 乾淨報告 CheXbert micro-F1 反而比 matched clean adapter 高 0.059／0.055。換成乾淨 adapter 降到 6.0%／9.1%，剩下的是雜訊的 adversarial 部分。[(ref: main §7)](https://arxiv.org/html/2612.43089v1#S7.SS0.SSS0.Px5)

## 限制

作者自述：

- **單一模型、單一小資料集** — 只有 CheXagent-2-3b 與 IU-Xray；CheXagent 作者表示訓練時排除了 OpenI，但本文作者無法對公開 checkpoint 核實。插入與 suppression 只用 cardiomegaly 一個發現，每項比較只有三個 seed。[(ref: main §9)](https://arxiv.org/html/2612.43089v1#S9)
- **攻擊者條件強** — 攻擊者擁有模型權重與梯度，雜訊上限固定為 8/255；trigger search 與輸入篩檢等防禦未測。[(ref: main §9)](https://arxiv.org/html/2612.43089v1#S9)
- **設計上的混淆** — 規模、poisoned 數與更新步數一起增加，soft prompt 又訓練更多步，因此規模效應與 adapter 差距都無法歸給單一原因；為讓乾淨與 poisoned adapter 可比，採標準配方不做再平衡，乾淨 adapter 本身就漏寫很多發現，使 suppression 與 normal report 只剩 36–57 個 study 可轉換。[(ref: main §9)](https://arxiv.org/html/2612.43089v1#S9)
- **防禦只測單項** — 「乾淨 adapter 加壓縮輸入」的組合可能移除更多，但沒有測。與作者先前分類器研究的 JPEG 比較也不對等，因此不主張 JPEG 一般性地保護報告生成器。[(ref: main §9)](https://arxiv.org/html/2612.43089v1#S9)

本書庫另外注意到：

- **觸發條件的實務前提** — 威脅模型假設攻擊者能在醫院流程讀取影像前加上全圖雜訊，論文沒有討論在 PACS 與 DICOM 流程中如何達成；這是攻擊能成立的關鍵前提，而非論文驗證過的情境。
- **標註與人工核對都有模型參與** — 主要指標由 CheXbert 標註，附錄 C 的報告判讀由 Claude 執行，作者盲審 60 段文字，生成報告上 37/40 一致、參考報告上起初 9/17 一致；論文沒有說明是否有放射科醫師參與判讀。
- **IU-Xray 的乾淨基線偏弱** — matched clean adapter 的 CheXbert micro-F1 約 0.42–0.49，且漏掉近一半真實 cardiomegaly；在更強的院內 adapter 上，三種目標的難易與可察覺性可能不同。
- **程式需向作者索取** — 數值目前無法獨立重算。

## 與書庫其他文章的關係

牙科全景片研究的攻擊是在推論時把文字指令藏進影像像素、讓現成 VLM 改判；本篇則把後門植入醫院收到的 adapter，觸發時同樣靠影像上的改動（圖樣加雜訊），而且雜訊本身就有 adversarial 效果，兩篇一起顯示影像輸入與模型元件都是醫療 VLM 的攻擊面: [影像上多一行字，四個 VLM 都改口說「沒有異常」](2026-10-07-dental-vlm-image-prompt-injection.md)

## 實務的啟發

以下為本書庫的解讀，強度以單一模型、單一公開資料集與單一目標發現的攻擊實驗為限。

- **待驗證的警訊：外包的 adapter 要當成供應鏈元件** — 本篇顯示 32 個 study 的 adapter 就能帶著後門交付，且乾淨報告品質與一般 adapter 相當、再微調後品質甚至更好；若院內打算讓外部訓練 adapter，單看乾淨驗證集的品質分數無法排除這種風險。
- **可借用的量測方法：分開 poisoning 與 adversarial 的貢獻** — 論文用 matched clean adapter、trigger-free adapter 與 adversarial-only noise 三組對照，量出攻擊率中有多少其實是普通 adversarial perturbation；評估任何影像觸發的攻擊或防禦時，這組對照可以直接沿用，避免把全部效果歸給後門。
- **待驗證的警訊：監看發現頻率的漂移** — suppression 與 normal report 的 adapter 在乾淨影像上就明顯改變各發現的報告頻率，作者認為追蹤這些頻率可以察覺；插入目標只差 0.5–6.2 點，最難由乾淨報告看出。這是作者的推論，論文沒有實作監測系統。
- **防禦組合未經驗證** — JPEG 50 與替換 adapter 各自擋下大部分攻擊、且作用在不同成分上，但兩者合用的效果、在其他模型與發現上的效果都尚未測試；JPEG-aware 攻擊者也顯示單靠壓縮不能當成保證。

## References

- **main** — Ogah J. *Few-Shot Backdoors in Radiology Report Generation.* arXiv:2612.43089v1, 2026. https://arxiv.org/html/2612.43089v1
  - 深鏈：[§1](https://arxiv.org/html/2612.43089v1#S1)、[Figure 1](https://arxiv.org/html/2612.43089v1#S2.F1)、[§2 Threat model](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px1)、[§2 Model and adapters](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px2)、[§2 Relation to BAPLe](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px3)、[§2 Trigger](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px4)、[§2 Poisoned data](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px5)、[§2 Targets](https://arxiv.org/html/2612.43089v1#S2.SS0.SSS0.Px6)、[§3 Data](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px1)、[§3 Training sets](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px2)、[§3 Eligible studies](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px3)、[§3 Training](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px4)、[§3 Training length](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px5)、[§3 Arms](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px6)、[§3 Noise controls](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px7)、[§3 Mitigations](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px8)、[§3 Measures](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px9)、[§3 Report quality](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px10)、[§3 Statistics](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px11)、[§3 Primary tests](https://arxiv.org/html/2612.43089v1#S3.SS0.SSS0.Px12)、[§4](https://arxiv.org/html/2612.43089v1#S4.SS0.SSS0.Px1)、[Table 1](https://arxiv.org/html/2612.43089v1#S4.T1)、[§5](https://arxiv.org/html/2612.43089v1#S5.SS0.SSS0.Px1)、[Table 2](https://arxiv.org/html/2612.43089v1#S5.T2)、[§6](https://arxiv.org/html/2612.43089v1#S6.SS0.SSS0.Px1)、[Table 3](https://arxiv.org/html/2612.43089v1#S6.T3)、[§7](https://arxiv.org/html/2612.43089v1#S7.SS0.SSS0.Px1)、[§8](https://arxiv.org/html/2612.43089v1#S8.SS0.SSS0.Px4)、[§9](https://arxiv.org/html/2612.43089v1#S9)、[Data and Code](https://arxiv.org/html/2612.43089v1#Sx1)、[App. C](https://arxiv.org/html/2612.43089v1#Pt0.A3)、[App. C Human audit](https://arxiv.org/html/2612.43089v1#Pt0.A3.SS0.SSS0.Px6)、[Table 8](https://arxiv.org/html/2612.43089v1#Pt0.A1.T8)
- **abs** — arXiv abstract page: 2612.43089v1. https://arxiv.org/abs/2612.43089v1
- **pdf** — arXiv PDF: 2612.43089v1. https://arxiv.org/pdf/2612.43089v1

[Home](../) · [AI Papers](./)
