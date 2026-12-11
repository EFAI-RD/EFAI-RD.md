---
parent: AI Papers
nav_exclude: true
title: "CT 報告先逐項答有無再寫：報告 F1 追上影像讀出器"
catalog_id: "arxiv:2611.36668"
editors:
  - "Clare"
refs:
  main:
    title: "Closing the Perception-Report Gap in Chest CT Reporting through Autoregressive Finding Decisions"
    url: "https://arxiv.org/html/2611.36668v1"
  abs:
    title: "arXiv abstract page: 2611.36668v1"
    url: "https://arxiv.org/abs/2611.36668v1"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# CT 報告先逐項答有無再寫：報告 F1 追上影像讀出器

## 來源

- 團隊：Seungho Lee（Lafit Inc.，通訊作者）、Joseph David Janizek、Eun Kyoung Hong（Stanford University）。[(ref: main title block)](https://arxiv.org/html/2611.36668v1) [(ref: abstract)](https://arxiv.org/abs/2611.36668v1)
- 論文：*Closing the Perception–Report Gap in Chest CT Reporting through Autoregressive Finding Decisions*，arXiv:2611.36668v1（cs.CV），2026-11-26 提交，目前只有 v1；作者註記為 17 頁、2 張圖、9 張表；未註記發表場合；授權為 arXiv 非專屬散布授權 1.0。[(ref: abstract)](https://arxiv.org/abs/2611.36668v1)
- 識別碼：arXiv [2611.36668](https://arxiv.org/abs/2611.36668v1)；DOI [10.48550/arXiv.2611.36668](https://doi.org/10.48550/arXiv.2611.36668)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2611.36668v1)、[PDF v1](https://arxiv.org/pdf/2611.36668v1)。
- 程式與資料：作者寫明程式與模型權重「將釋出」，論文目前沒有附連結；資料只用公開的 CT-RATE。[(ref: main §8)](https://arxiv.org/html/2611.36668v1#S8) [(ref: main §3)](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px1)
- 研究性質：完整方法研究，不是 pilot。核心方法實際訓練與推論，三個 full-scale 模型共用初始化、資料與訓練預算，另有四組 component control 與多種介入實驗；比較附 95% patient-cluster bootstrap 區間，但每個設定只訓練一次、沒有重複隨機種子。評估只用 CT-RATE 驗證集，以 RadBERT 分類器從報告抽 18 類標籤計分，沒有放射科醫師評估。[(ref: main §3)](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px5) [(ref: main §3)](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px2)
- 證據邊界：本文數值以 arXiv v1 HTML 版正文表 1–5 與附錄表 6–9 為準；論文圖 2（逐發現的遮蔽結果熱圖）只引用正文寫出的數值；模型推論用的固定指令原文與 descriptive state 的標註指令論文沒有列出，本文不引述。

**編輯：** Clare

同一個 Qwen3-VL-8B 讀胸部 CT，直接寫報告時，從它自己的視覺 token 訓練出的讀出器能找回的發現遠多於報告寫出的；改成先對 18 個發現逐一回答 yes／no、對 yes 答案加權，再寫報告，報告的 macro-F1 從 0.393 升到 0.628，與讀出器持平。[(ref: main Table 3)](https://arxiv.org/html/2611.36668v1#S4.T3)

## 流程

![左右兩個面板。左側面板標題「(a) Decision-first generation（單一自迴歸序列）」，由五個實線圓角框組成：上排左邊灰色框「胸部 CT（CT-RATE）最多 384 張軸向切片 → 32 張一段 clip 以來源切片序號標示軸向順序」，以向右箭頭指向上排右邊淺藍色框「Qwen3-VL-8B-Instruct（video language model，視覺編碼器與 LLM 一起微調）」；淺藍色框向下箭頭指向寬的淺橘色框「① Finding decisions：18 個發現依固定順序逐一回答 yes／no（每個答案占一個 token；18 類即 CT-RATE 的報告標籤）訓練時 yes 答案的 loss 乘上各發現的權重 c_ℓ（1.18–5.40）」；再向下箭頭到淺黃色框「② Descriptive state：發現名稱、assertion status、解剖區域、與報告相連的短證據片語（訓練目標由 GPT-5 mini 離線產生）」；再向下箭頭到淺綠色框「③ Report：Findings ＋ Impression（評分只看這一段）」。右側面板標題「(b) 論文 Table 3：corrected 3,002 volumes」，縱軸「macro-F1（18 個發現）」刻度 0.0–0.7，三組直條由左至右為 Direct-report、State-first、Decision-first，每組左邊橘色為「生成報告 macro-F1」：0.393、0.545、0.628；右邊藍色為「visual readout（cross-fitted）macro-F1」：0.603、0.614、0.628，每根直條上方標數值。](assets/decision-first-ct-report-flow-and-gap.png)

*圖：本書庫依論文圖 1 與 [§2](https://arxiv.org/html/2611.36668v1#S2) 重繪的生成流程（左），切片取樣與 clip 長度取自 [Table 6](https://arxiv.org/html/2611.36668v1#A1.T6)，權重範圍取自 [Table 7](https://arxiv.org/html/2611.36668v1#A2.T7)；右側數值取自論文表 3。左圖上排兩框是輸入與模型，下方三框由上而下是同一條自迴歸序列的三段輸出；右圖橘色直條為生成報告、藍色直條為以同一模型視覺 token 訓練的 cross-fitted 讀出器，兩者在 Decision-first 相等。[(ref: main Figure 1)](https://arxiv.org/html/2611.36668v1#S2.F1) [(ref: main Table 3)](https://arxiv.org/html/2611.36668v1#S4.T3)*

## 背景／問題

一份 CT 報告漏寫了某個異常，可能是影像沒有被編碼好，也可能是模型其實「看得到」、卻在把視覺資訊轉成文字時丟掉了。作者引用 hidden-state 分析與 SelfCue 等先前研究，指出監督式讀出器能找回生成答案漏掉的資訊，並把後者稱為 perception–report gap。[(ref: main §1)](https://arxiv.org/html/2611.36668v1#S1)

本研究自己的量測支持這個前提，但只在 CT-RATE 的 18 個報告標籤上成立：直接寫報告的模型，報告 recall 只有 0.324，而在它的視覺 token 上另外訓練的讀出器 cross-fitted F1 為 0.603。作者的假說是：一般以自由文字監督報告時，「寫不寫某個發現」只隱含在描述文字的機率裡；若在報告前把這個決定做成明確、可單獨監督的 token，就能縮小這個落差。[(ref: main Table 3)](https://arxiv.org/html/2611.36668v1#S4.T3) [(ref: main §1)](https://arxiv.org/html/2611.36668v1#S1)

作者也指出評估面的另一個問題：分數變高，可能是找回了更多異常，也可能只是更貼近參考報告的寫作慣例（template）。論文用兩組介入把這兩件事分開量。[(ref: main §1)](https://arxiv.org/html/2611.36668v1#S1)

## 方法摘要

- **Decision-first generation** — 同一個自迴歸解碼器依序產生三段：對固定詞彙中每個發現回答 yes／no 的 decision prefix、descriptive state、最後是 Findings 與 Impression；後兩段都以 CT 視覺 token 與前面自己生成的答案為條件。[(ref: main §2.1)](https://arxiv.org/html/2611.36668v1#S2.SS1)
- **Positive-answer weighting** — 對 yes 答案 token 的 cross-entropy 乘上發現專屬的權重 c_ℓ，依古典 cost-sensitive 規則把決策門檻移到 τ_ℓ（c_ℓ = (1−τ_ℓ)/τ_ℓ），τ_ℓ 取能讓該發現 F1 最大的門檻。[(ref: main §2.2)](https://arxiv.org/html/2611.36668v1#S2.SS2)
- **CT 當影片輸入** — 把公開的 Qwen3-VL-8B-Instruct 用在依序排列的軸向切片上，切片分成固定長度的 clip、全部放進同一個輸入，時間戳欄位改填來源切片序號。[(ref: main §2.3)](https://arxiv.org/html/2611.36668v1#S2.SS3.SSS0.Px1)
- **推論** — 只給 CT 與固定指令，greedy decoding 一次寫完決策、state 與報告；不使用參考發現、外部分類器或 template 代號。[(ref: main §2.3)](https://arxiv.org/html/2611.36668v1#S2.SS3.SSS0.Px3)
- **量測工具** — 主指標為 report-label macro-F1：官方 CT-RATE RadBERT 分類器以 0.5 門檻從生成的 Findings 與 Impression 抽 18 類標籤，與參考標籤比對後取各發現 F1 平均；中間的決策與 state 不計分。另以 supervised visual readout 量「視覺 token 裡找得回多少」。[(ref: main §3)](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px2) [(ref: main §3)](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px3)

## 方法詳解

- **三個 matched 模型** — Direct-report（只寫報告）、State-first（先寫 descriptive state 再寫報告）、Decision-first（決策＋加權→state→報告）共用公開初始化、CT 輸入、訓練資料、更新次數與學習率排程，都在第 4,278 次更新評估。[(ref: main §3)](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px4)
- **訓練目標** — CT-RATE 標籤監督 decision prefix，參考報告的 Findings 與 Impression 監督報告；descriptive state 由 GPT-5 mini 依訓練報告與標籤離線產生，以 schema 與 source-span 檢查維持和原報告的連結。視覺編碼器、visual merger 與語言模型一起以加權 token cross-entropy 微調：state 權重 4、Findings 1、Impression 2，yes 答案權重 4c_ℓ，Findings 證據片語另有 2（present／uncertain）與 1.5（absent）的權重。[(ref: main §2.3)](https://arxiv.org/html/2611.36668v1#S2.SS3.SSS0.Px2) [(ref: main Table 6)](https://arxiv.org/html/2611.36668v1#A1.T6)
- **輸入與最佳化** — 約 [−1024, 1024] HU 寬窗、量化成 256 階並複製成三通道；最多 384 張等距軸向切片，縮放到 384×384，32 張一段 clip，不做 augmentation；沒有輸入物理間距。全參數微調、bfloat16、AdamW8bit、batch 24、學習率 10⁻⁵（第 2,620 次更新後乘 0.3）、100 次 warm-up；生成上限 3,072 個新 token，所有生成報告都納入評估。[(ref: main Table 6)](https://arxiv.org/html/2611.36668v1#A1.T6)
- **權重怎麼估** — 在一個 State-first checkpoint 的凍結視覺 token 上，以病人不重疊的分折訓練四個讀出器，取 27,828 個訓練 reconstruction（16,511 位病人）的 out-of-fold 預測，逐發現找 F1 最大的門檻換算 c_ℓ，全程只用訓練病人、在 full-scale 訓練前固定。18 個權重介於 1.18（pleural effusion）與 5.40（pericardial effusion）。作者註明這個估權重用的 checkpoint 曾經過以詞彙重疊為獎勵的 self-critical 訓練，只有 18 個純量權重被帶到 Decision-first 訓練。[(ref: main §2.2)](https://arxiv.org/html/2611.36668v1#S2.SS2) [(ref: main Appendix A)](https://arxiv.org/html/2611.36668v1#A1.SS0.SSS0.Px1) [(ref: main Table 7)](https://arxiv.org/html/2611.36668v1#A2.T7)
- **讀出器** — 18 個 learned query、寬度 512、兩層 cross-attention／feed-forward、八個 head，在每個生成模型旁以 detached token 同步訓練，不回傳梯度給主幹、也不提供給報告生成。兩個操作點：rate-matched（正向判定次數與報告相同）與 cross-fitted（以五分之四驗證病人找門檻、在其餘五分之一評估，五折輪替）。[(ref: main §3)](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px3) [(ref: main Table 6)](https://arxiv.org/html/2611.36668v1#A1.T6)
- **Component controls** — 四個條件（有／無 decision prefix × 有／無發現專屬權重）都從同一個 State-first checkpoint 接續 649 次更新，batch 與資料順序相同；沒有 prefix 時權重加在 descriptive state 裡的陽性發現名稱 token 上。[(ref: main §3)](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px4)
- **論文未交代** — 推論用固定指令與 GPT-5 mini 標註 state 的指令原文；decision prefix 的 18 個發現排列順序；選在第 4,278 次更新評估的依據（是否參考過驗證集）；各設定只訓練一次，模型間差異的區間只反映病人重抽樣、不含訓練隨機性；表 1 外部方法的分數直接引自各論文，評估母體與條件不同（作者已逐列註明）；程式與權重尚未釋出。[(ref: main §2.3)](https://arxiv.org/html/2611.36668v1#S2.SS3.SSS0.Px3) [(ref: main §3)](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px5) [(ref: main Table 1)](https://arxiv.org/html/2611.36668v1#S4.T1)

## 資料與實驗

### 資料

| 用途 | 資料 | 規模（論文所述） | 備註 |
|---|---|---|---|
| 訓練 | CT-RATE 訓練集 | 47,118 個 reconstruction／24,113 次檢查／19,999 位病人 | 非顯影胸部 CT，配放射報告與 18 個報告衍生的異常標籤；唯一的任務專屬 CT 語料 |
| 權重估計 | CT-RATE 訓練集子集 | 27,828 個 reconstruction／16,511 位病人 | out-of-fold 讀出器預測；另留一個開發 panel 不用 |
| 評估（original） | CT-RATE 驗證集 | 3,039 個 volume | 文字指標與 template 介入在此母體 |
| 評估（corrected） | CT-RATE 驗證集，排除非胸部 volume | 3,002 個 reconstruction／1,304 位病人 | 沿用 NV-Reason-CT 的修正母體；表 3、表 4 在此母體 |

[(ref: main §3)](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px1) [(ref: main Appendix A)](https://arxiv.org/html/2611.36668v1#A1.SS0.SSS0.Px1)

### 實驗：與已發表方法並列（論文表 1，report-label macro-F1）

| Model | CT-task 影像 | Pref./RL | External cues | F1（original 3,039） | F1（corrected 3,002） | CRG（corrected） |
|---|---|---|---|---|---|---|
| CT2Rep † | CT-RATE | None | None | 0.1065 | – | – |
| CT-CHAT † | CT-RATE | None | n/s | 0.2166 | – | – |
| M3D † | CT-RATE | None | None | 0.2674 | – | – |
| InternVL3-8B † | CT-RATE | None | None | 0.3891 | – | – |
| AbSteering | CT-RATE | DPO | None | 0.4766 | – | – |
| NV-Reason-CT | Mixed ‡ | GRPO | None | – | 0.5923 | 0.5138 |
| DCP-PD | CT-RATE | None | AnyMC3D | 0.603 | – | – |
| ARC-CT team retrieval | CT-RATE | None | n/a | – | 0.6176 | 0.5426 |
| Direct-report（本研究） | CT-RATE | None | None | 0.3907 | 0.3929 | 0.4236 |
| State-first（本研究） | CT-RATE | None | None | 0.5400 | 0.5453 | 0.4966 |
| Decision-first（本研究） | CT-RATE | None ∗ | None | 0.6250 | 0.6284 | 0.5596 |

† 由 AbSteering 作者以 CT-RATE 重訓的結果；‡ CT-RATE、NIH 內部隊列與 CancerVerse；n/s：未說明是否給外部線索；ARC-CT 以影像分類器挑選訓練報告、沒有報告解碼器（n/a），同隊以分類器 ensemble、共識挑選與句子編修可達 0.6287 F1、0.5641 CRG；∗ 權重來自曾經 self-critical 訓練的另一 checkpoint。Decision-first 在 corrected 母體的 95% 區間為 0.614–0.640。外部分數引自各論文。[(ref: main Table 1)](https://arxiv.org/html/2611.36668v1#S4.T1)

### 實驗：三個 matched 模型的文字指標（論文表 2，original 3,039）

| Model | F1 | BLEU-4 | ROUGE-L | METEOR | RadGraph-XL |
|---|---|---|---|---|---|
| Direct-report | 0.3907 | 0.279 | 0.412 | 0.438 | 0.237 |
| State-first | 0.5400 | 0.235 | 0.364 | 0.427 | 0.193 |
| Decision-first | 0.6250 | 0.237 | 0.364 | 0.435 | 0.191 |

[(ref: main Table 2)](https://arxiv.org/html/2611.36668v1#S4.T2)

### 實驗：報告與讀出器（論文表 3，corrected 3,002）

| Model | 報告 F1 | 報告 P | 報告 R | Readout rate-matched F1 | Readout cross-fitted F1 | Readout AUROC |
|---|---|---|---|---|---|---|
| Direct-report | 0.393 | 0.575 | 0.324 | 0.476 | 0.603 | 0.870 |
| State-first | 0.545 | 0.536 | 0.571 | 0.601 | 0.614 | 0.871 |
| Decision-first | 0.628 | 0.573 | 0.710 | 0.627 | 0.628 | 0.885 |

[(ref: main Table 3)](https://arxiv.org/html/2611.36668v1#S4.T3)

### 實驗：Component controls（論文表 4，同一 checkpoint 接續 649 次更新，corrected）

| Decision prefix | Finding-specific costs | F1 | P | R |
|---|---|---|---|---|
| – | – | 0.542 | 0.524 | 0.594 |
| – | ✓ | 0.539 | 0.504 | 0.604 |
| ✓ | – | 0.505 | 0.680 | 0.435 |
| ✓ | ✓ | 0.592 | 0.556 | 0.664 |

[(ref: main Table 4)](https://arxiv.org/html/2611.36668v1#S4.T4)

### 實驗：給參考發現 vs. 給參考 template（論文表 5，original 3,039，before → after）

| Reference input | F1 | RadGraph-XL | BLEU-4 | ROUGE-L | METEOR |
|---|---|---|---|---|---|
| Finding presence | 0.5395 → 0.9594 | 0.194 → 0.217 | 0.233 → 0.256 | 0.357 → 0.381 | 0.421 → 0.444 |
| Template identity | 0.6239 → 0.6241 | 0.213 → 0.322 | 0.263 → 0.392 | 0.383 → 0.500 | 0.451 → 0.534 |

Finding presence 是把共用 State-first checkpoint 生成的 state 改成符合參考標籤後接續生成；template identity 是另訓練一個在 decision prefix 後生成 template 代號的變體，在 1,922 個參考報告屬於九種 template 之一的 volume 上改給參考代號，decision prefix 保持不變。[(ref: main Table 5)](https://arxiv.org/html/2611.36668v1#S5.T5) [(ref: main §5)](https://arxiv.org/html/2611.36668v1#S5)

## 結果

- **報告追上讀出器** — 直接寫報告時，即使限定與報告一樣多的正向判定（rate-matched），讀出器 F1 仍比報告高（0.476 對 0.393）；State-first 的 rate-matched 讀出器比報告高 0.055（0.043–0.067），Decision-first 的差距為 −0.001（−0.008 到 +0.006），在 cross-fitted 門檻下也是 0.628 對 0.628。讀出器 AUROC 從 0.870 升到 0.885，作者因此認為增益同時來自較好的視覺表徵與較好地把它寫進報告。[(ref: main §4.2)](https://arxiv.org/html/2611.36668v1#S4.SS2)
- **matched 比較** — 相對 State-first，Decision-first 的 report-label macro-F1 多 0.083（0.071–0.095）；recall 從 0.571 升到 0.710，precision 0.536 到 0.573。[(ref: main §4.1)](https://arxiv.org/html/2611.36668v1#S4.SS1) [(ref: main Table 3)](https://arxiv.org/html/2611.36668v1#S4.T3)
- **兩個元件缺一不可** — 只加 decision prefix、不加權重時 precision 升到 0.680、recall 降到 0.435，F1 反而低於對照；只把權重加在自由文字的發現名稱上，F1 變化 −0.003（−0.013 到 +0.008）；兩者合用才比對照多 0.051（0.041–0.061）。[(ref: main §4.3)](https://arxiv.org/html/2611.36668v1#S4.SS3)
- **資訊其實在機率裡** — 有無權重的兩個 prefix 排序能力幾乎相同（macro-AUROC 差 −0.0016）；預設 yes／no 邊界下的決策 F1 分別為 0.508 與 0.609，改用 cross-fitted 門檻後為 0.610 與 0.614。也就是不加權時資訊多半留在機率裡沒變成 yes，加權後預設邊界就接近最佳門檻，報告也就寫在這個答案上。[(ref: main §4.3)](https://arxiv.org/html/2611.36668v1#S4.SS3)
- **改一個答案，報告跟著改** — 固定 CT，把生成的某個答案從 no 改成 yes，92% 的報告變成該標籤陽性；從 yes 改成 no，只剩 5.4% 仍為陽性；未修改的輸出中 97% 的 yes 在報告中有對應的陽性標籤。即使強加的 yes 與參考標籤相反，報告仍照寫。[(ref: main §4.4)](https://arxiv.org/html/2611.36668v1#S4.SS4)
- **遮蔽影像，發現依位置消失** — 把軸向序列六等分、逐段塗黑：遮第二段（從尾側算）讓 hiatal hernia 的報告標籤流失 44.2%，未遮蔽的重複生成為 0.0%；遮第三段讓 cardiomegaly 流失 39.5%，重複生成為 0.4%。[(ref: main §4.4)](https://arxiv.org/html/2611.36668v1#S4.SS4) [(ref: main Appendix E)](https://arxiv.org/html/2611.36668v1#A5)
- **文字指標排序與發現涵蓋相反** — Direct-report 的 BLEU-4、ROUGE-L、METEOR 與 RadGraph-XL 都最高，但找回的參考異常最少。[(ref: main Table 2)](https://arxiv.org/html/2611.36668v1#S4.T2)
- **template 只拉文字分數** — 給參考 template 代號讓 F1 只變 +0.0002，但所有文字指標大幅上升；在拿到代號的 volume 上 RadGraph-XL 多 0.172（0.159–0.185）。固定決策與 state、只補上該 template 最常見的開頭句，GREEN 多 0.047（0.042–0.053）；Decision-first 的 GREEN matched-finding 清單中 88% 是正常陳述。[(ref: main §5)](https://arxiv.org/html/2611.36668v1#S5) [(ref: main §5)](https://arxiv.org/html/2611.36668v1#S5.SS0.SSS0.Px3)
- **逐發現差異大** — Decision-first 的發現 F1 從 interlobular septal thickening 0.461 到 pleural effusion 0.847；權重最高的 pericardial effusion（5.40）與 hiatal hernia（4.88）相對 State-first 的增幅最大（0.369 → 0.555、0.294 → 0.542）。[(ref: main Table 7)](https://arxiv.org/html/2611.36668v1#A2.T7)

## 限制

- **只在 18 個標籤上量** — 作者明說所量的落差只涵蓋 CT-RATE 的 18 個報告衍生發現；找回這些發現不代表位置、範圍或詞彙外內容正確。案例中參考報告寫了詞彙外的 hepatic steatosis，模型報告漏掉並寫上腹部器官正常；參考報告寫單側的已寫出發現中，有 51%（901 例中）被寫成雙側。[(ref: main §7)](https://arxiv.org/html/2611.36668v1#S7) [(ref: main Appendix C)](https://arxiv.org/html/2611.36668v1#A3.SS0.SSS0.Px2) [(ref: main Appendix C)](https://arxiv.org/html/2611.36668v1#A3.SS0.SSS0.Px5)
- **評分由分類器代勞** — 主指標依賴 RadBERT 從生成報告抽出的標籤，論文沒有對生成報告的抽取正確率另做驗證，也沒有放射科醫師的報告評估。[(ref: main §3)](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px2)
- **單一資料集、單次訓練** — 訓練與評估都只用 CT-RATE（評估在其驗證集），沒有外部醫院資料；每個設定只訓練一次，區間不反映訓練隨機性。[(ref: main §3)](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px1) [(ref: main §3)](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px5)
- **決策 token 是雙面刃** — 編輯實驗顯示報告幾乎照抄 prefix 的答案，連與參考標籤矛盾的 yes 也照寫；decision prefix 一旦答錯，報告不會自行更正。[(ref: main §4.4)](https://arxiv.org/html/2611.36668v1#S4.SS4)
- **外部比較條件不一** — 表 1 的外部分數引自各論文，評估母體（original／corrected）、訓練資料與是否使用偏好學習或外部線索都不同；作者以欄位標示，但無法視為同條件比較。[(ref: main Table 1)](https://arxiv.org/html/2611.36668v1#S4.T1)

## 與書庫其他文章的關係

兩篇都讓 CT 報告模型在寫報告前先輸出發現判斷，並在 CT-RATE 上以 RadBERT 抽出的 18 類 macro-F1 評估；DeCAD 先列陽性發現清單、再依解剖區域拆任務，本篇則對全部 18 類逐一回答 yes／no 並對 yes 加權，另以視覺讀出器量出報告與影像表徵之間的落差: [CT 報告模型問得出卻寫不出：先列發現再寫，F1 15.9→39.0](2026-11-26-decad-ct-diagnosis-to-report-gap.md)

CT 報告修訂規則庫在報告寫完後依外部分類器與量測修改草稿，本篇把「寫不寫某個發現」的決定放進同一個解碼器、推論時不需要外部模型；兩篇的增益都以 recall 上升為主，本篇也引用該研究作為對照路線: [CT 報告修訂規則庫：有影像證據 CE-F1 多 11.5，只看草稿學不到](2026-11-25-ct-report-rulebank-independent-evidence.md)

DLoss 在訓練時對診斷詞施加非對稱的損失，本篇的 component control 顯示把權重加在自由文字的發現名稱上幾乎沒有效果（F1 −0.003），權重要落在明確的 yes／no 決策 token 上才有用；本篇也把 DLoss 列為相關的發現導向訓練目標: [DLoss：訓練時分開施壓該寫與不該寫的診斷詞，GREEN 多 4 分](2026-11-02-dloss-diagnostic-loss-ct-report-generation.md)

指標譜系文整理 BLEU、RadGraph 與 GREEN 各自比對什麼，本篇提供一個受控的實例：只給參考報告的 template 代號，發現涵蓋幾乎不變，RadGraph-XL 與 BLEU-4 卻大幅上升，GREEN 也因正常陳述對上而加分: [放射報告評估指標：從 BLEU 到 GREEN，三個新分數都拿同 50 例驗證](../ai-basics/radiology-report-generation-metrics.md)

本篇以 template 代號示範文字指標會因寫法而變；CERA-Bench 以內容相同的 structured／prose 參考交換與等價配對系統性地量出這種格式敏感度，16 種指標中 12 種的跨格式一致性低於 0.80: [胸部 CT 報告的自動指標：16 種對醫師判錯最高只到 τ 0.58](2026-12-11-cera-bench-chest-ct-report-metrics.md)

## 實務的啟發

- **可借用的量測方法** — 在報告模型的視覺 token 上訓練一個輕量讀出器，並在相同正向判定次數下（rate-matched）與報告比較，是區分「沒看到」與「看到沒寫」的實用診斷；本研究顯示這個落差可以很大（0.476 對 0.393），且會隨訓練目標改變。[(ref: main Table 3)](https://arxiv.org/html/2611.36668v1#S4.T3)
- **可借用的設計** — 想提升報告的發現涵蓋率時，把發現決策做成明確 token、並依目標門檻加權 yes 答案，只改訓練目標、推論不需外部分類器；本研究在 CT-RATE 上的 matched 比較支持這個做法，但要一起採用：只加清單會壓低 recall，只對文字加權沒有效果。[(ref: main Table 4)](https://arxiv.org/html/2611.36668v1#S4.T4)
- **評估要分開報** — template 介入顯示文字相似度與 GREEN 會因寫作慣例上升而與發現涵蓋脫鉤；比較報告生成方法時，應同時報 label-based 的發現涵蓋與文字指標，必要時加做 template 控制，不宜只看單一分數。[(ref: main Table 5)](https://arxiv.org/html/2611.36668v1#S5.T5)
- **待驗證的警訊** — 報告會忠實照抄 decision prefix，這讓錯誤也被忠實寫出；側別、位置與詞彙外發現的正確性未被這個方法處理。在外部資料、放射科醫師審閱與程式釋出之前，0.628 應讀成 CT-RATE 18 類標籤上的單次結果，不是臨床報告品質的證據。[(ref: main §4.4)](https://arxiv.org/html/2611.36668v1#S4.SS4) [(ref: main §7)](https://arxiv.org/html/2611.36668v1#S7)

## References

- `main` — Seungho Lee, Joseph David Janizek, Eun Kyoung Hong. *Closing the Perception–Report Gap in Chest CT Reporting through Autoregressive Finding Decisions*. arXiv:2611.36668v1, 2026. HTML：https://arxiv.org/html/2611.36668v1 ；用到的深鏈：[§1](https://arxiv.org/html/2611.36668v1#S1)、[§2](https://arxiv.org/html/2611.36668v1#S2)、[§2.1](https://arxiv.org/html/2611.36668v1#S2.SS1)、[§2.2](https://arxiv.org/html/2611.36668v1#S2.SS2)、[§2.3 visual tokens](https://arxiv.org/html/2611.36668v1#S2.SS3.SSS0.Px1)、[§2.3 training targets](https://arxiv.org/html/2611.36668v1#S2.SS3.SSS0.Px2)、[§2.3 inference](https://arxiv.org/html/2611.36668v1#S2.SS3.SSS0.Px3)、[Figure 1](https://arxiv.org/html/2611.36668v1#S2.F1)、[§3 data](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px1)、[§3 report evaluation](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px2)、[§3 readout](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px3)、[§3 controls](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px4)、[§3 statistics](https://arxiv.org/html/2611.36668v1#S3.SS0.SSS0.Px5)、[§4.1](https://arxiv.org/html/2611.36668v1#S4.SS1)、[Table 1](https://arxiv.org/html/2611.36668v1#S4.T1)、[Table 2](https://arxiv.org/html/2611.36668v1#S4.T2)、[§4.2](https://arxiv.org/html/2611.36668v1#S4.SS2)、[Table 3](https://arxiv.org/html/2611.36668v1#S4.T3)、[§4.3](https://arxiv.org/html/2611.36668v1#S4.SS3)、[Table 4](https://arxiv.org/html/2611.36668v1#S4.T4)、[§4.4](https://arxiv.org/html/2611.36668v1#S4.SS4)、[§5](https://arxiv.org/html/2611.36668v1#S5)、[Table 5](https://arxiv.org/html/2611.36668v1#S5.T5)、[§5 GREEN](https://arxiv.org/html/2611.36668v1#S5.SS0.SSS0.Px3)、[§7](https://arxiv.org/html/2611.36668v1#S7)、[§8](https://arxiv.org/html/2611.36668v1#S8)、[Table 6](https://arxiv.org/html/2611.36668v1#A1.T6)、[Appendix A cost estimation](https://arxiv.org/html/2611.36668v1#A1.SS0.SSS0.Px1)、[Table 7](https://arxiv.org/html/2611.36668v1#A2.T7)、[Appendix C case selection](https://arxiv.org/html/2611.36668v1#A3.SS0.SSS0.Px2)、[Appendix C spatial description](https://arxiv.org/html/2611.36668v1#A3.SS0.SSS0.Px5)、[Appendix E](https://arxiv.org/html/2611.36668v1#A5)
- `abstract` — arXiv abstract page, 2611.36668v1：https://arxiv.org/abs/2611.36668v1 （PDF：https://arxiv.org/pdf/2611.36668v1 ；DOI：https://doi.org/10.48550/arXiv.2611.36668）

[Home](../) · [AI Papers](./)
