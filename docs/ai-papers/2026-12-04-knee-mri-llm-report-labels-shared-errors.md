---
parent: AI Papers
nav_exclude: true
title: "膝部 MRI 報告轉標籤：六種 LLM 設定都錯的 92 格，加驗證也沒救"
catalog_id: "arxiv:2612.03312"
editors:
  - "Clare"
refs:
  main:
    title: "LLM Report Pseudo-Labeling for Multi-Label Knee MRI Classification: Shared Errors, Bounded Student Gains, and Evaluation Pitfalls"
    url: "https://arxiv.org/html/2612.03312v1"
  abs:
    title: "arXiv abstract page: 2612.03312v1"
    url: "https://arxiv.org/abs/2612.03312v1"
  code:
    title: "altakori/rsna-knee-report-pseudolabels (GitHub)"
    url: "https://github.com/altakori/rsna-knee-report-pseudolabels"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# 膝部 MRI 報告轉標籤：六種 LLM 設定都錯的 92 格，加驗證也沒救

## 來源

- 團隊：Sanghyeok Park、Hyekyo Jeong、Seungchan Baek、Kanghoun Lee、Eunchan Hwang、Namkug Kim（通訊作者），共 6 位。論文標題區只列出各作者的聯絡信箱，沒有列出所屬單位；致謝寫明 Namkug Kim 指導本研究，並感謝 Asan Medical Center（首爾）的 Seungmin Lee 協助標註。[(ref: main title block)](https://arxiv.org/html/2612.03312v1) [(ref: main Acknowledgments)](https://arxiv.org/html/2612.03312v1#Sx1)
- 論文：*LLM Report Pseudo-Labeling for Multi-Label Knee MRI Classification: Shared Errors, Bounded Student Gains, and Evaluation Pitfalls*，arXiv:2612.03312v1（eess.IV；cs.CV、cs.LG），2026-12-02 提交，目前只有 v1，未註明投稿或接受的會議期刊；授權為 arXiv 非專屬散布授權。[(ref: abstract)](https://arxiv.org/abs/2612.03312v1)
- 識別碼：arXiv [2612.03312](https://arxiv.org/abs/2612.03312v1)；DOI [10.48550/arXiv.2612.03312](https://doi.org/10.48550/arXiv.2612.03312)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.03312v1)（含附錄 A.1–A.3）、[PDF v1](https://arxiv.org/pdf/2612.03312v1)。
- 程式：論文附上 [github.com/altakori/rsna-knee-report-pseudolabels](https://github.com/altakori/rsna-knee-report-pseudolabels)，內容為逐字提示詞、標籤規則、分析程式與彙總 JSON；影像、報告文字與逐檢查標籤受 RSNA／Kaggle 條款限制不再散布，學生模型訓練腳本也未公開。本文未檢視程式庫內容。[(ref: main §8 Data and code availability)](https://arxiv.org/html/2612.03312v1#S8.SS0.SSS0.Px1)
- 研究性質：作者自己參加 RSNA 2026 Knee Abnormality Detection 競賽的回溯稽核，加上三組事後補做的前瞻對照（prompt 消融、7 組 × 3 seed 的 teacher 對照、CoAtNet 三折兩 seed 複製）。所有方法都實際執行，不是 pilot 或模擬；但唯一的影像判讀參考 GT58 只有 58 份檢查且在開發中反覆使用，沒有獨立的臨床保留集，作者因此只稱為「有界的經驗證據」。[(ref: abstract)](https://arxiv.org/abs/2612.03312v1) [(ref: main §2)](https://arxiv.org/html/2612.03312v1#S2)
- 證據邊界：本文數值以 arXiv v1 HTML 版正文、Table 1–7 與附錄 A.2–A.3 為準；附錄 A.1 的逐字提示詞只引用其設計，不轉錄內容。

**編輯：** Clare

用 LLM 把 58 份膝部 MRI 報告轉成 12 個發現的標籤時，六種設定有 92 格（13.2%）全部判錯，典型 labeler 的錯誤有 77% 是大家共有的；換成驗證器或代理編排都沒有減少錯誤，下游影像模型的增益也在雜訊範圍內。[(ref: abstract)](https://arxiv.org/abs/2612.03312v1) [(ref: main §3)](https://arxiv.org/html/2612.03312v1#S3)

## 流程

![左右兩個面板。左側面板標題「(a) 本研究稽核的流程：報告標籤 → 影像模型」，由上而下六個實線圓角框，相鄰兩框之間以向下箭頭相連：灰色框「輸入：4,407 份多序列膝部 MRI 檢查，每份附一份自由文字報告；測試時只有影像」；淺橘色框「① LLM 讀報告，為 12 個發現各給 0／1 標籤（6 種 GT-blind 設定，另加 wrapper 與 prompt 對照）」；淺藍色框「② 對照 GT58：58 份以影像判讀的官方標籤，共 696 格（58 份 × 12 個發現）」；淺綠色框「③ 多個標籤來源平均成 soft teacher（K = 3 或 4 個來源；GT58 列以官方標籤覆蓋）」；淺黃色框「④ 訓練影像 student：DINOv2-S/14、RadImageNet ResNet-50 head、CoAtNet」；淺紫色框「⑤ 評估 macro ROC-AUC：GT58 OOF、弱參考 R／P、public leaderboard」。右側面板標題「(b) 論文 Table 5：DINOv2-S/14 在 GT58 OOF 上」，水平長條圖，橫軸「3 個 seed 平均的 student macro AUC 差（對 base，誤差線為 ±SD）」由 0.000 到 0.030；由上而下六根長條、黑色誤差線與數值：base + LS(0.05) +0.0053、Sol → Harness +0.0071、base + temp +0.0079（以上三根為藍灰色，K = 3 個來源），redundant 4th（無 Qwen）+0.0131、+Qwen +0.0133、combined +0.0146（以上三根為橘色，K = 4 個來源）；0.010 處有一條灰色垂直虛線，標註「+0.01（單 seed 篩選門檻）」；右上角圖例區分藍灰色 K = 3 與橘色 K = 4。](assets/knee-report-pseudolabel-audit-table5.png)

*圖：本書庫依論文 [§2](https://arxiv.org/html/2612.03312v1#S2) 與 [Table 1](https://arxiv.org/html/2612.03312v1#S2.T1) 重繪的稽核流程（左），右側數值取自論文 [Table 5](https://arxiv.org/html/2612.03312v1#S4.T5) 的 3-seed mean ± SD 欄。左圖六個框由上而下是報告標籤到影像模型評估的順序；右圖藍灰色長條是 3 個標籤來源的組合、橘色是 4 個來源的組合，誤差線是三個 seed 間的 SD，每一根都跨過 0，虛線是作者事先設定的單 seed 篩選門檻 +0.01。[(ref: main §4)](https://arxiv.org/html/2612.03312v1#S4)*

## 背景／問題

許多公開影像資料集的標籤是從放射報告抽出來的，作者引用了 NegBio、CheXpert labeler 到近年以 LLM 抽取結構化發現的研究。作者描述的實務傾向是：既然報告標籤的準確度看起來是主要槓桿，就花更多運算在更強的模型、驗證步驟或多步代理上，並期待下游影像模型跟著變好。這是論文要檢驗的預期，不是論文認定的事實。[(ref: main §1)](https://arxiv.org/html/2612.03312v1#S1)

作者提出兩個讓這個預期不一定成立的結構因素。第一，報告不等於影像判讀的參考標準：RSNA 2026 Knee Abnormality Detection 的官方標籤是由兩位讀片者加一位仲裁者直接看影像決定，報告則反映單一放射科醫師的敘述重點、提不提輕微發現的門檻與用詞。第二，弱監督的效果取決於雜訊結構、標籤校準與來源之間的相關性，作者引用相關文獻，指出不只看單一來源的二元準確度。[(ref: main §1)](https://arxiv.org/html/2612.03312v1#S1) [(ref: main §2 Task and data)](https://arxiv.org/html/2612.03312v1#S2.SS0.SSS0.Px1)

## 方法摘要

- **GT-blind labeler 稽核** — 六種 LLM 設定在接觸參考標籤之前，把 GT58 的 58 份報告轉成 12 個發現的強制二元標籤，輸入相同、先雜湊再與 GT58 對照；另做兩組同模型的對照（加一輪驗證、改推理強度）。[(ref: main §3 Labelers)](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px1)
- **Shared-error 與 semantic-status 分析** — 找出六種設定都錯的格子，再用三種設定記錄的逐格語意狀態（positive、negative、uncertain、not_mentioned、conflict）檢查錯誤是否來自把不確定的措辭硬轉成 0／1。[(ref: main §3 Shared errors)](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px3) [(ref: main §3 Separating forced-binary rules)](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px4)
- **三組 prompt 消融** — 以另一個本地模型 DeepSeek-V4.1-Flash-1017 在同樣 58 份報告上比較 baseline_qwen、strict_effusion（只改 Effusion 那一行）與 graded_3level（0／1／2 序位）。[(ref: main §3 Separating forced-binary rules)](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px4)
- **Teacher mixture 對照（V4）** — 把 3 或 4 個報告標籤來源平均成 soft teacher 訓練 DINOv2-S/14 student，加入不增加新來源的 entropy-matched 與 label smoothing 對照，以及不含 Qwen 的 redundant 第四來源，7 組 × 3 seed 共 21 次五折訓練。[(ref: main §4)](https://arxiv.org/html/2612.03312v1#S4)
- **下游轉移與評估陷阱** — 在 RadImageNet、DINOv2 與 CoAtNet 三條 pipeline 上測報告標籤修改的效果，並拆解 pooled out-of-fold AUC 與 best-epoch 選擇造成的假增益。[(ref: main §5)](https://arxiv.org/html/2612.03312v1#S5) [(ref: main §6)](https://arxiv.org/html/2612.03312v1#S6)

## 方法詳解

- **六種 labeler 設定** — (1) 以 GPT-5.6 Sol 執行的 semantic prompt（論文稱 Commercial LLM）；(2) GPT-OSS-120B；(3) 以 vLLM 0.28.0 在本地服務的 Qwen3.8-27B（Unsloth NVFP4 4-bit 權重、低推理強度）；(4) 同一 Qwen 部署的獨立重跑（低推理強度、temperature 0）；(5) GPT-5.6 Sol 為 parent、把每份報告派給 GPT-5.6 Luna child 並可修改輸出的代理 harness；(6) GPT-5.6 Luna 單獨執行。Qwen 的提示詞改寫自社群公開作法，三組提示詞全文列在附錄 A.1。[(ref: main §3 Labelers)](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px1) [(ref: main §A.1)](https://arxiv.org/html/2612.03312v1#A1.SS1)
- **把二元準確度接到 ROC-AUC** — 除了 696 格的 cell accuracy，作者另報 binary macro AUC（對 0／1 預測即 macro balanced accuracy），讓 labeler 的分數能和後面 soft teacher 與 student 的 ROC-AUC 同單位比較；六票的得票比例（0/6 到 6/6）則當作連續分數。[(ref: main §3 Agreement)](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px2)
- **Prompt 消融的三組** — baseline_qwen 沿用 Qwen 的逐字使用者指令；strict_effusion 只把 Effusion 改為「中量或大量的病理性積液」，排除 trace、minimal、tiny、small、mild；graded_3level 改用 0＝無或生理性、1＝trace／small／mild／不確定、2＝確定的中量／大量／病理性。三組都用 temperature 0，輸入 SHA-256 相同、不保存報告文字。[(ref: main §3 Separating forced-binary rules)](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px4)
- **V4 的七組 teacher** — base 為 parser、Claude 系 LLM、公開 Sol 標籤表三者平均（這三份是其他參賽者公開分享的標籤表）；base + temp 對 base 做逐發現的 logit temperature scaling，使平均 binary entropy 等於 combined；base + LS(0.05) 為 0.95p + 0.025；Sol → Harness 把 Sol 換成作者的 harness；+Qwen、combined、redundant 4th 為四來源平均。GT58 的 58 列一律以官方標籤覆蓋。[(ref: main §4 Original four-arm screen)](https://arxiv.org/html/2612.03312v1#S4.SS0.SSS0.Px1) [(ref: main §A.2)](https://arxiv.org/html/2612.03312v1#A1.SS2)
- **V4 student 與篩選門檻** — 2.5D、依掃描協定組織的 multiple-instance DINOv2-S/14，只解凍一個 block，224 像素輸入、12 epoch、effective batch 16，以報告雜湊分五折；每折以對自身 teacher 的最小驗證 masked BCE 選 checkpoint。單 seed 篩選門檻事先定為四條：macro AUC 點估計 ≥ +0.01、12 個發現中至少 8 個不變差、沒有發現差於 −0.03、DICOM 前處理失敗 < 1%。[(ref: main §4 Original four-arm screen)](https://arxiv.org/html/2612.03312v1#S4.SS0.SSS0.Px1)
- **三種參考** — GT58 為影像判讀但只有 58 份、MCL 陽性只有 9 份，且在開發中用來調 prompt、訂規則與篩模型；R 與 P 是 4,349 份非 GT58 檢查上的弱參考，R 由團隊 v5 soft 標籤以 0.5 二值化、P 由固定的 LLM 報告標籤表二值化；public leaderboard 只到小數第三位且在競賽中反覆提交。作者明說三者都不是未見過的臨床驗證集。[(ref: main §2 References)](https://arxiv.org/html/2612.03312v1#S2.SS0.SSS0.Px3)
- **事先定義的意思** — V4、V5、V6 與 CoAtNet 複製在開跑前寫好本地的 contract 檔（含 SHA-256 輸入清單、晉級門檻與停止規則），失敗的執行保留在內部帳本；但都沒有登錄到 OSF 等公開平台。CoAtNet 複製的 ±0.005 等價界線是在看過 fold 0 之後、其餘五格開跑之前才訂的。[(ref: main §2 Experimental governance)](https://arxiv.org/html/2612.03312v1#S2.SS0.SSS0.Px4)
- **統計方法** — 配對比較用 exact two-sided McNemar（696 格視為獨立，忽略同一份檢查內 12 個發現的相關）；student 差異用 2,000 次（CoAtNet 為 500 或 1,000 次）以檢查為單位的配對 bootstrap，區間只反映檢查抽樣，不含 seed 變異。[(ref: main §4 Original four-arm screen)](https://arxiv.org/html/2612.03312v1#S4.SS0.SSS0.Px1) [(ref: main §8)](https://arxiv.org/html/2612.03312v1#S8)
- **論文未交代** — 沒有病人識別碼，折間獨立只靠相同報告文字放同一折，不保證病人、院所或時間層級獨立；Commercial LLM 的模型識別只來自共同作者的紀錄，原始執行檔沒有存模型名稱；作者單位沒有列出；學生模型訓練腳本與逐檢查的 teacher AUC 腳本未公開；最初的 V1 提交是從只做推論的 notebook 部署，重訓無法重現 V1 的 OOF 分數。[(ref: main §2 Heterogeneous pipelines)](https://arxiv.org/html/2612.03312v1#S2.SS0.SSS0.Px2) [(ref: main §3 Labelers)](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px1) [(ref: main §5 Exact-head confirmation)](https://arxiv.org/html/2612.03312v1#S5.SS0.SSS0.Px1) [(ref: main §8)](https://arxiv.org/html/2612.03312v1#S8)

## 資料與實驗

**資料**

| 資料 | 用途 | 規模與標籤 | ref |
|---|---|---|---|
| RSNA 2026 Knee Abnormality Detection 訓練集 | 報告標籤來源與 student 訓練 | 4,407 份檢查（24,371 個 series），每份一份多語言自由文字報告；12 個發現：ACL、MCL 損傷，內外側半月板撕裂，內側、外側、髕股（PF）OA，Effusion、Synovitis、Baker's cyst、bone contusion、fracture | [§2](https://arxiv.org/html/2612.03312v1#S2.SS0.SSS0.Px1) |
| GT58 | labeler 稽核與 student OOF 評估 | 58 份訓練檢查有官方影像判讀標籤（兩位讀片者＋仲裁者）；陽性從 MCL 9/58 到 Effusion 35/58 | [§2](https://arxiv.org/html/2612.03312v1#S2.SS0.SSS0.Px1) |
| 弱參考 R／P | CoAtNet 評估 | 4,349 份非 GT58 檢查；R 由 v5 soft 標籤、P 由固定 LLM 標籤表以 0.5 二值化 | [§2](https://arxiv.org/html/2612.03312v1#S2.SS0.SSS0.Px3) |
| Public leaderboard | 提交比較 | 隱藏測試子集，只有影像、沒有報告；分數到小數第三位 | [§2](https://arxiv.org/html/2612.03312v1#S2.SS0.SSS0.Px3) |
| 900／888 份雙重標註 | CoAtNet 標籤替換實驗 | 兩位團隊成員以同一 LLM 家族各自標註 900 份（二元一致 97.9%），排除與 GT58 重疊的 12 份後剩 888 份、10,656 格 | [§5](https://arxiv.org/html/2612.03312v1#S5.SS0.SSS0.Px5) |

**論文 Table 2：六種 GT-blind LLM labeler 對 GT58（696 格）**

| Labeler | Accuracy | Sensitivity | Specificity | F1 | Macro AUC |
|---|---|---|---|---|---|
| Commercial LLM | 0.829 | 0.801 | 0.826 | 0.747 | 0.813 |
| GPT-OSS-120B | 0.822 | 0.775 | 0.824 | 0.732 | 0.800 |
| Qwen3.8-27B (NVFP4, low) | 0.829 | 0.810 | 0.823 | 0.751 | 0.817 |
| Qwen3.8-27B (NVFP4, low repeat) | 0.838 | 0.819 | 0.832 | 0.764 | 0.825 |
| Agent harness (Sol → Luna) | 0.823 | 0.833 | 0.804 | 0.750 | 0.818 |
| Luna only | 0.829 | 0.793 | 0.830 | 0.744 | 0.812 |
| Majority vote (6, binary) | 0.830 | n/a | n/a | n/a | n/a |
| Vote fraction (6, soft 0/6 to 6/6) | n/a | n/a | n/a | n/a | 0.842 |
| Oracle (any labeler correct) | 0.868 | n/a | n/a | n/a | n/a |

Sensitivity、Specificity、F1 與 Macro AUC 為 12 個發現的平均；Macro AUC 對 0／1 預測等於 macro balanced accuracy。[(ref: main Table 2)](https://arxiv.org/html/2612.03312v1#S3.T2)

**論文 Table 3：DeepSeek-V4.1-Flash-1017 的三組 prompt 消融（GT58，696 格）**

| Prompt arm | Acc. | Errors | Macro AUC | Eff. FP/FN | Eff. AUC | MCL AUC | Syn. AUC |
|---|---|---|---|---|---|---|---|
| baseline_qwen (binary) | 0.832 | 117 | 0.812 | 16 / 0 | 0.652 | 0.929 | 0.676 |
| strict_effusion (binary) | 0.836 | 114 | 0.826 | 1 / 12 | 0.807 | 0.929 | 0.676 |
| graded_3level (bin. ≥ 1) | 0.812 | 131 | 0.811 | 16 / 0 | 0.652 | 0.908 | 0.676 |
| graded_3level (bin. ≥ 2) | 0.816 | 128 | 0.779 | 1 / 22 | 0.664 | 0.924 | 0.616 |
| graded_3level (ordinal {0,1,2}) | n/a | n/a | 0.843 | n/a | 0.760 | 0.969 | 0.680 |

Effusion 的 FP／FN 分母為 23 個 GT 陰性與 35 個 GT 陽性；ordinal 列的 Macro AUC 為不設門檻的序位 ROC-AUC。[(ref: main Table 3)](https://arxiv.org/html/2612.03312v1#S3.T3)

**論文 Table 6：報告標籤修改在各 pipeline 的下游效果**（GT58＝重複使用的 58 份開發集；R／P＝弱參考；LB＝public leaderboard；區間為以檢查為單位的 95% bootstrap 百分位區間，不含 seed 變異）

| Label change (pipeline) | Ref. | Δ macro AUC | 95% interval | Gate |
|---|---|---|---|---|
| Combined teacher, exact RadImageNet head (V5), seed 2026 | GT58 | −0.0008 | [−0.0072, +0.0056] | fail |
| same, seed 2027 | GT58 | +0.0021 | n/a | |
| Reliability weighting (V6, DINOv2) | GT58 | +0.0024 | [−0.0015, +0.0062] | fail |
| Coincidence weighting (V6, DINOv2) | GT58 | −0.0019 | [−0.0090, +0.0052] | fail |
| Qwen 15% teacher (V2 vs. v52 DINOv2 student, seed 1) | GT58 | +0.0037 | [−0.0089, +0.0170] | fail |
| V1 + 10% V2 student blend vs. V1 (submitted) | LB | −0.003 | n/a | |
| 900-study two-run average (CoAtNet v6only), fixed ep. 24 | R | −0.0011 | [−0.0024, +0.0003] | n/a |
| | P | +0.0009 | [−0.0006, +0.0026] | |
| same, submitted | LB | +0.001 | n/a | |
| Second run alone vs. avg, 888 studies (CoAtNet, fold 0) | R | −0.0001 | [−0.0021, +0.0016] | n/a |
| | P | +0.0004 | [−0.0021, +0.0027] | |
| same, mean of 3 folds × 2 seeds | R | −0.0013 | [−0.0023, −0.0003] | equiv. |
| | P | −0.0006 | [−0.0018, +0.0005] | equiv. |

equiv. 表示整個 95% 區間落在 ±0.005 界線內，該界線是在 fold 0 之後才訂的。[(ref: main Table 6)](https://arxiv.org/html/2612.03312v1#S5.T6)

## 結果

- **六種設定差不多，錯也錯在同一處** — cell accuracy 0.822–0.838、binary macro AUC 0.800–0.825；639/696 格（91.8%）六者判斷完全相同，兩兩一致率平均 96.5%。多數決 0.830，只比中位數 labeler 多一格；即使每格都挑對的那個 labeler（oracle），accuracy 也只有 0.868。[(ref: main §3 Agreement)](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px2) [(ref: main Table 2)](https://arxiv.org/html/2612.03312v1#S3.T2)
- **共錯有方向** — 92 格六者全錯；Effusion 的共錯全是偽陽性（15/58，使 specificity 上限只有 0.30–0.35），Synovitis 以漏報為主（18 格中 14 格，sensitivity 上限 0.48），MCL 共錯全是偽陽性（7/58）。分歧則集中在 PF OA（16 格）、Fracture（9 格）與 Contusion（8 格）。[(ref: main §3 Shared errors)](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px3) [(ref: main Figure 1)](https://arxiv.org/html/2612.03312v1#S3.F1)
- **不是強制二元化造成的** — 92 格共錯中被標為 uncertain 的，Luna only 只有 2 格、Luna + Sol verify 1 格、Agent harness 0 格。Synovitis 的 18 格共錯中有 14 格三種設定都標 not_mentioned，與「影像讀片者看到、但報告沒寫」的情形一致（作者註明這是模型給的狀態，未經放射科醫師確認）。Effusion 的共同偽陽性幾乎全被標為 definite positive；在 Agent harness 中把 Effusion 的機率門檻從 0.50 調到 0.95，16 個偽陽性一個也沒少。[(ref: main §3 Separating forced-binary rules)](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px4)
- **措辭定義能搬動錯誤，但只是換邊** — strict_effusion 讓 Effusion 偽陽性 16 → 1、Effusion binary AUC 0.652 → 0.807，但偽陰性 0 → 12，配對準確度沒有統計差異（McNemar p = 0.70）。graded_3level 有 37/58 份落在中間級（22 份 GT 陽性、15 份陰性），0 級與 2 級則分得很乾淨；保留序位分數讓 macro ROC-AUC 0.812 → 0.843、Effusion 0.652 → 0.760（bootstrap +0.107 [+0.030, +0.188]），Synovitis 幾乎不動（0.676 對 0.680）。[(ref: main Table 3)](https://arxiv.org/html/2612.03312v1#S3.T3)
- **加驗證或代理沒有減少錯誤** — Luna only、Luna + Sol verify、Sol 編排的 harness 錯誤數為 119、121、123，所有 McNemar p > 0.6；Sol 驗證器修正 0/92 個共錯。harness 中 Sol parent 只改了 4 格，最終輸出卻與 Luna only 差 34 格、多 20 個陽性，作者認為呼叫情境本身比 parent 審查更影響預測。本地 4-bit Qwen3.8-27B 與專有模型相當（accuracy 0.829／0.838），每份報告約 900 個 prompt token；harness 每份約 12,000 個輸入 token（約 13 倍）。[(ref: main §3 Does the harness matter?)](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px5) [(ref: main §7)](https://arxiv.org/html/2612.03312v1#S7)
- **teacher 的 AUC 幾乎不變，student 的差異主要是 seed 雜訊** — 七組 teacher 的 soft-label AUC 只差 0.0037（0.8883–0.8920），與 student 增益的 Spearman ρ = −0.41（p = 0.39）。加入第四個強制二元來源反而讓非 GT58 列的平均 entropy 從 0.344 降到 0.293–0.306 nats；不加新來源、只做 temperature 對齊的 base + temp 達到 combined 3-seed 點增益的 54%，不含 Qwen 的 redundant 4th 達到 90%。六個非 base 組的 3-seed t 區間全部跨過 0，combined 在 seed 3 只有 +0.0070、未過門檻。[(ref: main §4 Results)](https://arxiv.org/html/2612.03312v1#S4.SS0.SSS0.Px2) [(ref: main Table 5)](https://arxiv.org/html/2612.03312v1#S4.T5)
- **下游 pipeline 也看不到** — V5、V6、V2 的修改都未過事先定的門檻；CoAtNet 中把 900 份改用兩次 LLM 平均，public LB 0.955 → 0.956；888 份的三折兩 seed 複製在 R 上 −0.0013 [−0.0023, −0.0003]、P 上 −0.0006 [−0.0018, +0.0005]，都落在 ±0.005 內。相較之下，換架構（DINOv2／RadImageNet 混合 0.909 對 CoAtNet 0.955）或多模型 ensemble（0.958）在 leaderboard 上的差距大得多。[(ref: main Table 6)](https://arxiv.org/html/2612.03312v1#S5.T6) [(ref: main §7)](https://arxiv.org/html/2612.03312v1#S7)
- **差點得出錯誤結論的兩個評估方式** — 以 best-epoch 選 checkpoint 時，v6only 的 pooled out-of-fold AUC 在 P 上比 v5 多 +0.0020；拆成同折與跨折的正負配對後，同折為 −0.0003、跨折 +0.0032，整個「增益」來自不同折模型的分數尺度差。固定第 24 epoch 時，best-epoch 的增益也沒有一致重現（R −0.0011、P +0.0009）。[(ref: main Table 7)](https://arxiv.org/html/2612.03312v1#S6.T7) [(ref: main §6 Best-epoch)](https://arxiv.org/html/2612.03312v1#S6.SS0.SSS0.Px2)

## 限制

- **沒有獨立的影像判讀保留集** — 所有證據來自一場競賽；GT58 只有 58 份、MCL 陽性 9 份，且在開發中反覆使用，V4 的 epoch 選擇也用到了 GT58。R、P 與 V5 的控制標籤與 checkpoint 選擇相互牽連。作者認為對外宣稱前需要 100–200 份從未使用、由專科醫師判讀的保留集，並在附錄 A.3 寫好了設計。作者自述。[(ref: main §8)](https://arxiv.org/html/2612.03312v1#S8) [(ref: main §A.3)](https://arxiv.org/html/2612.03312v1#A1.SS3)
- **三條 pipeline 不能直接比較** — DINOv2（五折）、RadImageNet（五折）與 CoAtNet（三折）的 GT58 處理與參考都不同，跨列比較只是描述；7 組 teacher 對照只在 DINOv2-S/14 內配對完成，而該 backbone 絕對 AUC 只有 0.68–0.71。作者自述。[(ref: main Table 1)](https://arxiv.org/html/2612.03312v1#S2.T1) [(ref: main §8)](https://arxiv.org/html/2612.03312v1#S8)
- **中間級的成因分不開** — Effusion 37/58 份中間級裡，哪些是 GT58 讀片者的門檻差異、哪些是報告與影像真的不一致，需要多位讀片者在更大的保留集上判讀；prompt 消融只在 DeepSeek-V4.1-Flash-1017 上跑一次，沒有在六種設定上重複，strict_effusion 也讓 8 個非 Effusion 格子變動，分不出是 prompt 情境還是單次執行的不確定性。作者自述。[(ref: main §3 Separating forced-binary rules)](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px4) [(ref: main §8)](https://arxiv.org/html/2612.03312v1#S8)
- **統計上的折扣** — V4 三個 seed、CoAtNet 兩個 seed；bootstrap 以檢查而非病人為單位、不含 seed 變異；696 格 McNemar 忽略同一檢查內的相關；12–36 個分歧格只偵測得到大的準確度差異，作者強調「沒證明較好」不等於「證明等價」。作者自述。[(ref: main §3 Does the harness matter?)](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px5) [(ref: main §6 Absence of superiority)](https://arxiv.org/html/2612.03312v1#S6.SS0.SSS0.Px6)
- **執行環境不一致** — V4 原始 8 次在 2026 年 9 月於一台機器上執行、補做的 13 次在 11 月於另一台同型號 GPU 上執行；CoAtNet fold 0 與其餘五格也在不同 GPU 上；專有 API 可能在固定名稱下漂移。沒有 private leaderboard 或臨床部署評估。作者自述。[(ref: main §4 Results)](https://arxiv.org/html/2612.03312v1#S4.SS0.SSS0.Px2) [(ref: main §8)](https://arxiv.org/html/2612.03312v1#S8)

## 與書庫其他文章的關係

兩篇都碰到報告「沒提到」的發現該怎麼算：該篇顯示查核模型對未提及的胸片發現採不同解讀時，強化學習量到的增益就跟著變，本篇則在膝部 MRI 上發現 Synovitis 的共錯大多被標為 not_mentioned，也就是影像讀片者看到、報告卻沒寫，再強的 labeler 也抽不出來: [「沒提到」算不算「沒有」？換一個查核模型，增益就跟著變](2026-10-23-unmentioned-findings-rl-cxr-report-checking.md)

ClassTell 以 LLM 從報告抽出的片語訓練 CT 分類器，並刻意把 LLM 標註的測試集與原作者標籤的測試集分開報告；本篇則直接量測 LLM 報告標籤與影像判讀參考的差距，顯示六種設定共錯 92/696 格，且改善報告標籤對下游影像模型的增益落在雜訊內: [CT 發現先分割結構再看：只用公開資料，AUROC 82.4 勝 77.4](2026-12-03-classtell-text-promptable-ct-finding-window.md)

兩篇都在量「多個模型一起錯」：本篇發現六種 LLM 設定從膝部 MRI 報告抽標籤時共錯 92 格、加驗證也修不掉，該篇把同樣的問題放到影像讀者上，以 shared-miss OR 顯示兩個 AI 的共同漏判多於一位標註者加一個 AI，且訓練資料同源的配對更明顯: [雙重判讀換成兩個 AI：彼此共同漏判多於人機組合](2026-12-22-ai-readers-shared-misses-double-reading.md)

## 實務的啟發

- **先看共錯，再決定要不要加大 labeler** — 本篇在 58 份膝部 MRI 報告上量到，典型 labeler 77% 的錯誤是六種設定共有的，加驗證器或代理編排錯誤數沒有下降。用 LLM 從報告抽標籤前，可借用這個作法：先讓兩三個便宜的設定各跑一次，對照少量影像判讀標籤算出共錯比例；共錯比例高時，花在更強模型或多步代理上的運算可能換不到準確度。這是單一資料集、58 份參考上的結果，換部位或換院所要重新量。
- **把「小量」「輕微」寫成獨立一級** — Effusion 的偽陽性與偽陰性只是隨門檻換邊，改成 0／1／2 序位後 macro ROC-AUC 從 0.812 升到 0.843。報告中常以程度詞描述的發現，可以考慮讓 LLM 保留序位輸出，再由下游決定門檻；但 Synovitis 這類報告本來就不寫的發現，任何 prompt 都抽不出來。
- **評估標籤修改時要固定 epoch 並拆開 pooled AUC** — 本篇中 best-epoch 選擇與 pooled out-of-fold AUC 都曾造出看似正向的增益，拆解後消失。比較不同標籤版本時，作者的五項建議（同初始化、固定 epoch、至少三個 seed 並加入 entropy-matched 對照、拆同折與跨折配對、早早鎖定未使用的專科判讀保留集）可以當作檢查清單；作者自己也還沒有完成最後一項，所以這些都是待外部驗證的經驗，而不是已證實的通則。
- **本地開放權重模型可以先上場** — 在這個任務上，本地服務的 4-bit Qwen3.8-27B 準確度與專有模型相當，報告文字不必離開院內硬體。對有去識別或資料出境限制的團隊，這是值得先試的基線，但前提仍是自己先在院內報告上量過。

## References

- `main` — Sanghyeok Park, Hyekyo Jeong, Seungchan Baek, Kanghoun Lee, Eunchan Hwang, Namkug Kim. *LLM Report Pseudo-Labeling for Multi-Label Knee MRI Classification: Shared Errors, Bounded Student Gains, and Evaluation Pitfalls*. arXiv:2612.03312v1, 2026. HTML：https://arxiv.org/html/2612.03312v1 ；用到的深鏈：[§1](https://arxiv.org/html/2612.03312v1#S1)、[§2](https://arxiv.org/html/2612.03312v1#S2)、[§2 Task and data](https://arxiv.org/html/2612.03312v1#S2.SS0.SSS0.Px1)、[§2 Heterogeneous pipelines](https://arxiv.org/html/2612.03312v1#S2.SS0.SSS0.Px2)、[§2 References](https://arxiv.org/html/2612.03312v1#S2.SS0.SSS0.Px3)、[§2 Experimental governance](https://arxiv.org/html/2612.03312v1#S2.SS0.SSS0.Px4)、[Table 1](https://arxiv.org/html/2612.03312v1#S2.T1)、[§3](https://arxiv.org/html/2612.03312v1#S3)、[§3 Labelers](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px1)、[§3 Agreement](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px2)、[§3 Shared errors](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px3)、[§3 Separating forced-binary rules](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px4)、[§3 Does the harness matter?](https://arxiv.org/html/2612.03312v1#S3.SS0.SSS0.Px5)、[Table 2](https://arxiv.org/html/2612.03312v1#S3.T2)、[Figure 1](https://arxiv.org/html/2612.03312v1#S3.F1)、[Table 3](https://arxiv.org/html/2612.03312v1#S3.T3)、[§4](https://arxiv.org/html/2612.03312v1#S4)、[§4 Original four-arm screen](https://arxiv.org/html/2612.03312v1#S4.SS0.SSS0.Px1)、[§4 Results](https://arxiv.org/html/2612.03312v1#S4.SS0.SSS0.Px2)、[Table 5](https://arxiv.org/html/2612.03312v1#S4.T5)、[§5](https://arxiv.org/html/2612.03312v1#S5)、[§5 Exact-head confirmation](https://arxiv.org/html/2612.03312v1#S5.SS0.SSS0.Px1)、[§5 Matched 888-study](https://arxiv.org/html/2612.03312v1#S5.SS0.SSS0.Px5)、[Table 6](https://arxiv.org/html/2612.03312v1#S5.T6)、[§6](https://arxiv.org/html/2612.03312v1#S6)、[§6 Best-epoch](https://arxiv.org/html/2612.03312v1#S6.SS0.SSS0.Px2)、[§6 Absence of superiority](https://arxiv.org/html/2612.03312v1#S6.SS0.SSS0.Px6)、[Table 7](https://arxiv.org/html/2612.03312v1#S6.T7)、[§7](https://arxiv.org/html/2612.03312v1#S7)、[§8](https://arxiv.org/html/2612.03312v1#S8)、[§8 Data and code availability](https://arxiv.org/html/2612.03312v1#S8.SS0.SSS0.Px1)、[Acknowledgments](https://arxiv.org/html/2612.03312v1#Sx1)、[§A.1](https://arxiv.org/html/2612.03312v1#A1.SS1)、[§A.2](https://arxiv.org/html/2612.03312v1#A1.SS2)、[§A.3](https://arxiv.org/html/2612.03312v1#A1.SS3)
- `abstract` — arXiv abstract page, 2612.03312v1：https://arxiv.org/abs/2612.03312v1 （PDF：https://arxiv.org/pdf/2612.03312v1；DOI：https://doi.org/10.48550/arXiv.2612.03312）
- `code` — altakori/rsna-knee-report-pseudolabels：https://github.com/altakori/rsna-knee-report-pseudolabels

[Home](../) · [AI Papers](./)
