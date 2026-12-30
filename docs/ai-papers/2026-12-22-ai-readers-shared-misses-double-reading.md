---
parent: AI Papers
nav_exclude: true
title: "雙重判讀換成兩個 AI：彼此共同漏判多於人機組合"
catalog_id: "arxiv:2612.35396"
editors:
  - "Clare"
refs:
  main:
    title: "AI readers of medical images share more misses with each other than with human readers"
    url: "https://arxiv.org/html/2612.35396v1"
  abs:
    title: "arXiv abstract page: 2612.35396v1"
    url: "https://arxiv.org/abs/2612.35396v1"
  code:
    title: "tayebiarasteh/tandem (GitHub)"
    url: "https://github.com/tayebiarasteh/tandem"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# 雙重判讀換成兩個 AI：彼此共同漏判多於人機組合

## 來源

- 團隊：Soroosh Tayebi Arasteh、Sven Nebelung、Daniel Truhn，三位作者皆屬 Lab for AI in Medicine, RWTH Aachen University 與 Department of Diagnostic and Interventional Radiology, University Hospital RWTH Aachen（德國亞琛）。[(ref: main title block)](https://arxiv.org/html/2612.35396v1) [(ref: abs)](https://arxiv.org/abs/2612.35396v1)
- 論文：*AI readers of medical images share more misses with each other than with human readers*，arXiv:2612.35396v1（cs.CV；另列 cs.AI、cs.LG），2026-12-21 提交，目前只有 v1，未寫發表場合；授權為 CC BY 4.0；預印本，未經同儕審查。[(ref: abs)](https://arxiv.org/abs/2612.35396v1)
- 識別碼：arXiv [2612.35396](https://arxiv.org/abs/2612.35396v1)；DOI [10.48550/arXiv.2612.35396](https://doi.org/10.48550/arXiv.2612.35396)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.35396v1)、[PDF v1](https://arxiv.org/pdf/2612.35396v1)。
- 程式與資料：分析程式公開於 [tayebiarasteh/tandem](https://github.com/tayebiarasteh/tandem)；34 個資料集都是既有公開釋出（部分需註冊或資格審核），論文不重新散布影像，所用模型皆為開放權重。[(ref: main Data availability)](https://arxiv.org/html/2612.35396v1#Sx5) [(ref: main Code availability)](https://arxiv.org/html/2612.35396v1#Sx6)
- 研究性質：完整的回溯性次級分析，核心方法已實作。人類讀者是公開資料集原有的標註者，不是新招募的讀片者；「雙重判讀」是以既有標註模擬，沒有前瞻性篩檢或臨床追蹤。所有比例與差值附 1,000 次 bootstrap 的 95% 信賴區間，檢定以 Benjamini-Hochberg FDR 校正；論文寫明哪些分析在研究計畫中事先指定、哪些是看過第一輪結果後才加入。論文聲明以 Claude Opus 5.5 與 GPT-6 Astra 協助潤飾文字、查核部分文獻，並以 Claude Opus 5.5 協助撰寫實驗與繪圖程式，作者表示已審閱並負責全部內容。[(ref: main §Statistical analysis)](https://arxiv.org/html/2612.35396v1#Sx4.SSx11) [(ref: main AI-assisted tools)](https://arxiv.org/html/2612.35396v1#Sx10)
- 證據邊界：本文數值以 arXiv v1 HTML 版正文 Table 1–3、Figure 1–5 圖說與 Supplementary Note 1–9、Supplementary Table 1–2 為準；轉載的圖為論文 Figure 1（CC BY 4.0）。

**編輯：** Clare

作者用 7 個具多位專家獨立標註的公開資料集模擬「兩位讀者各讀一次、任一方判陽性即為陽性」的雙重判讀，發現達放射科醫師水準的 AI 接在一位標註者之後，補抓到的漏判與第二位標註者相近；但接在一個 AI 之後，另一個不同開發者的 AI 補抓到的通常比人少，兩個 AI 的共同漏判在 7 個資料集都多於「一位標註者＋一個 AI」。[(ref: abs)](https://arxiv.org/abs/2612.35396v1) [(ref: main Table 3)](https://arxiv.org/html/2612.35396v1#Sx2.T3)

## 流程

![論文 Figure 1，分 a 到 h 八個面板。a「Simulated double read」：一張胸片連到 Reader 1 與 Reader 2 兩個灰色圓圈，兩條箭頭再匯到標示「Positive」的方框；下方三組直排的點，分別是兩個深藍點「Two radiologists」、一深藍一紅「Radiologist and AI reader」、兩個紅點「Two AI readers」。b「Separate and shared misses」：上下兩組「Positive cases」方格，各有 Reader 1、Reader 2、Double read 三列，深色方格為 Miss、淺灰為 Call；上組兩位讀者的漏判落在不同格，Double read 列全為淺灰，下組兩位讀者有兩格重疊，Double read 列在這兩格以深青色標出。c「Catch rate and OR」：方框內兩個圓表示 Misses of reader 1 與 Misses of reader 2，交集為深青色；下方以圖形列出 Catch rate 的分子分母，以及 Shared-miss OR 為 1 與 Above 1 兩種重疊程度。d「Annotators per case」：列出 VinDr-CXR、NIH 1,962-image set、NIH 810-image set、REFLACX、CheXpert test set、CQ500、Gleason2019 各自的標註者人數（深藍點，Gleason2019 為淺色點）。e「Readers and pairs of one radiograph」：一張胸片旁列出 Annotators（5 個深藍點）與 TorchXRayVision、CheXzero、Microsoft heads、OpenAI head、Meta heads、Google heads 的紅點，下方四種配對線條：Two annotators、Annotator with AI reader、AI readers of different model families、AI readers of the same model family，右側標「Annotators outside the pair」。f「Operating point」：橫軸「AI reader score」上兩條分布曲線 Negative cases 與 Positive cases，一條直線標「Threshold」，箭頭指向「False positive rate of the annotators」。g「Controlled training factors」：「79 chest radiograph models」，以四組方格示意配對只在 Training data、Objective、Use of reports、Initialization、Model size、Seed、Training recipe 其中一項不同（較深色方格）。h「Generalist model families」：「38 generalist vision-language models」，列出 Qwen、InternVL、Gemma、Mistral、MedGemma、Lingshu、LLaVA-Med、Nemotron 八個家族的紅點，底部寫「30 question sets in 8 modalities」。](assets/ai-readers-shared-misses-study-design.png)

*圖：研究設計。a–c 說明模擬雙重判讀、共同漏判、catch rate 與 shared-miss OR 的定義；d–e 是 7 個資料集的標註者人數與同一張胸片上的讀者與四種配對；f 表示 AI 讀者的門檻設在標註者的偽陽性率；g 是只差一項訓練因素的對照模型；h 是 8 個家族的 38 個通用 VLM。圖中深藍點代表標註者、紅點代表 AI 讀者。出處：Tayebi Arasteh et al., arXiv:2612.35396v1, Figure 1（CC BY 4.0），原圖未修改。[(ref: main Figure 1)](https://arxiv.org/html/2612.35396v1#Sx1.F1)*

## 背景／問題

歐洲指引建議篩檢乳房攝影由兩位放射科醫師各自判讀，論文引用的研究顯示雙重判讀比單人判讀找到更多癌症；近年瑞典、德國與英國的試驗與回溯研究，則開始把 AI 放進其中一個讀者的位置，結果是非劣或偵測更多。[(ref: main §Introduction)](https://arxiv.org/html/2612.35396v1#Sx1)

作者提出的問題是下一步：如果兩個讀者都換成 AI，第二個 AI 能不能補到第一個 AI 的漏判？兩個讀者漏判的病例越重疊，第二位能補的就越少。作者引用 algorithmic monoculture 的文獻——共用訓練資料的模型較常在同一批個體上出錯、部署中的商用系統錯誤比預期更集中、兩個卷積網路在同一批影像上出錯的一致性高於網路與人——並指出多個常用胸片模型共享 MIMIC-CXR 等訓練資料。[(ref: main §Introduction)](https://arxiv.org/html/2612.35396v1#Sx1)

就作者所知，醫學影像領域還沒有研究在同一批病例上直接比較「兩個 AI」與「一人一 AI」、「兩人」的共同漏判；乳房攝影已有比較多個演算法或演算法加放射科醫師的研究，但沒有做這個配對比較。這是作者對文獻現況的判斷。[(ref: main §Introduction)](https://arxiv.org/html/2612.35396v1#Sx1)

## 方法摘要

- **人類讀者與參考標準** — 7 個每個病例有多位專家獨立標註的公開資料集：胸片 VinDr-CXR、NIH ChestX-ray14 的兩組專家標註（1,962 張與 810 張）、REFLACX、CheXpert test set，頭部 CT 的 CQ500，攝護腺病理的 Gleason2019。每一對讀者都用「不在這一對裡」的其他標註者當參考標準。[(ref: main §Human and AI readers)](https://arxiv.org/html/2612.35396v1#Sx2.SSx1) [(ref: main §References and pair types)](https://arxiv.org/html/2612.35396v1#Sx4.SSx4)
- **45 個 AI 讀者** — 公開胸片模型（TorchXRayVision、CheXzero）、在凍結影像編碼器上訓練的 logistic regression head、CheXpert leaderboard 模型、作者自訓的頭部 CT 模型、病理基礎模型上的 head。[(ref: main Table 2)](https://arxiv.org/html/2612.35396v1#Sx2.T2)
- **四種配對** — 兩位標註者、一位標註者＋一個 AI、兩個不同 model family 的 AI、兩個同 model family 的 AI；model family 指同一開發者由同一系列模型做出的讀者。[(ref: main Table 1)](https://arxiv.org/html/2612.35396v1#Sx1.T1)
- **兩個主要指標** — catch rate：第一位讀者的漏判中，被第二位讀者判為陽性的比例；shared-miss odds ratio（OR）：兩位讀者在參考陽性病例上漏判的勝算比，各自獨立漏判時為 1，漏判越重疊越大於 1。[(ref: main Table 1)](https://arxiv.org/html/2612.35396v1#Sx1.T1) [(ref: main §Shared misses and catch rates)](https://arxiv.org/html/2612.35396v1#Sx4.SSx6)
- **操作點** — 每個 AI 讀者逐一發現設門檻，使其偽陽性率等於該資料集標註者的合併偽陽性率（specificity-matched point），門檻只在評估摺以外的校準病例上決定；另以「敏感度對齊標註者」的操作點重做。[(ref: main §Operating points)](https://arxiv.org/html/2612.35396v1#Sx4.SSx5)
- **兩組延伸分析** — 79 個只差特定訓練因素的胸片模型，用來看哪些共享因素與共同漏判相關；38 個開放權重通用 VLM 在 8 種模態 30 個是非題集上的作答，用來看同家族模型是否較常一起答錯。[(ref: main §Training data and model families)](https://arxiv.org/html/2612.35396v1#Sx2.SSx5)

## 方法詳解

- **漏判與 catch rate 的計算** — 對讀者 a、b 與某一發現，以參考陽性的觀察為分母，漏判（參考陽性卻判陰性，即偽陰性）記為 1。shared-miss OR 為 (n₁₁ + δ)(n₀₀ + δ) / [(n₁₀ + δ)(n₀₁ + δ)]，任何一格為 0 時 δ = 0.5；catch rate c_{a→b} 是 a 的漏判中 b 判陽性的比例。兩個 AI 讀者的兩種先後順序合併計算，以各自第一讀者的漏判數加權。[(ref: main §Shared misses and catch rates)](https://arxiv.org/html/2612.35396v1#Sx4.SSx6)
- **參考標準的組成** — VinDr-CXR、NIH 1,962 張組與 CQ500 每例三位標註者，一對裡的兩位以第三位為參考；NIH 810 張組與 REFLACX 以配對以外三位標註者的多數決；CheXpert test set 以配對以外五位放射科醫師的多數決；Gleason2019 以配對以外三位病理醫師的多數決。含 AI 的配對會輪流以每位配對外的標註者當參考，漏判數加總。[(ref: main §References and pair types)](https://arxiv.org/html/2612.35396v1#Sx4.SSx4)
- **「放射科醫師水準」的篩選** — AI 讀者在某發現的校準 AUROC 平均至少 0.750 才納入比較；在標註者敏感度下的偽陽性率不超過標註者兩倍者稱為 radiologist-level reader，這組是所有配對比較的主要分析集。[(ref: main §Operating points)](https://arxiv.org/html/2612.35396v1#Sx4.SSx5)
- **比較的彙總方式** — 每個發現先取各配對類型的中位數 catch rate 相減，再對發現取中位數（Eq. 4）；「一位標註者之後」比較 AI 與第二位標註者，非劣性以 95% 信賴區間下界高於 −0.050 為準；「一個 AI 之後」比較標註者與另一家族的 AI。[(ref: main §Shared misses and catch rates)](https://arxiv.org/html/2612.35396v1#Sx4.SSx6)
- **head 的訓練** — 10 個凍結編碼器（RAD-DINO、BiomedCLIP、MedSigLIP、DINOv3 ViT-B／ViT-L、DINOv2 ViT-L、SigLIP 2 ViT-L、CLIP ViT-L、BioViL-T、MedGemma-1.5-4B 的視覺編碼器）上各接一個 class-balanced logistic regression，在 VinDr-CXR 的 15,000 張訓練影像上擬合；VinDr-CXR 本身以交叉擬合避免讀到自己的摺，其他胸片資料集對這些 head 而言是外部資料。[(ref: main §Heads on frozen image encoders)](https://arxiv.org/html/2612.35396v1#Sx4.SSx3.SSS0.Px2)
- **CheXpert leaderboard 模型的分組** — 釋出的 10 個 leaderboard 模型中，研究層級分數 Spearman 相關中位數至少 0.999 者視為同一讀者、至少 0.98 者視為同一家族，因 4 個模型排序完全相同，最後形成 4 個家族的 7 個讀者。[(ref: main §CheXpert leaderboard models)](https://arxiv.org/html/2612.35396v1#Sx4.SSx3.SSS0.Px3)
- **訓練因素回歸** — 79 個 ViT-S／ViT-B 胸片模型以五種目標函數（masked image modeling、self-distillation、image-image contrastive、image-report contrastive、13 個發現的監督學習）訓練，訓練資料為 MIMIC-CXR 或 TAIX-Ray 的不同清單；每對模型的 shared-miss log OR 對兩者共享的因素做 OLS 回歸，含發現固定效應，標準誤以 delete-one-model jackknife 估計。[(ref: main §Training factors)](https://arxiv.org/html/2612.35396v1#Sx4.SSx9)
- **通用 VLM 的計分** — 每題問「Is there [finding] in this [image type]? Answer with a single word: Yes or No.」，以第一個生成 token 上 Yes 與 No 的機率重新正規化為分數；38 個模型使用既有的儲存機率、不重新推論，各在偽陽性率 0.100 處設門檻。另以 MedGemma-1.5-4B、MedGemma-27B、Qwen3.8-27B、Gemma-4-31B 四個模型在 VinDr-CXR 前 3,000 張訓練影像上作答，與其他 AI 讀者同樣設門檻與配對。[(ref: main §Generalist vision-language models)](https://arxiv.org/html/2612.35396v1#Sx4.SSx10) [(ref: main Supplementary Note 7)](https://arxiv.org/html/2612.35396v1#Sx18)
- **統計** — bootstrap 以影像、病人、study、scan 或 core 為重抽單位（依資料集），同一資料集所有配對共用同一組重抽；ORs 的獨立性檢定為單側，其他為雙側，FDR 在各檢定族內校正，p_FDR < 0.05 稱為顯著。[(ref: main §Statistical analysis)](https://arxiv.org/html/2612.35396v1#Sx4.SSx11)
- **論文未交代** — 參考標準只是其他標註者的判讀，沒有病理或臨床追蹤確認疾病；論文以「所有配對類型在同一資料集、同一發現、同一組配對外標註者上比較」來控制這點，但無法知道標註者共同漏掉、真正存在的病灶。[(ref: main §Discussion)](https://arxiv.org/html/2612.35396v1#Sx3)
- **論文未交代** — 主要比較之一（人與 AI 在第一讀者之後的 catch rate 比較，以及 −0.050 的非劣性界限）、AUROC 0.750 的納入門檻、CheXpert test set、38 個通用 VLM 等，都是在第一輪分析之後才加入；作者有明列先後，但這些比較並非全部事先指定。[(ref: main §Statistical analysis)](https://arxiv.org/html/2612.35396v1#Sx4.SSx11)
- **論文未交代** — REFLACX 只有 109 張影像、Gleason2019 只有一個發現；VinDr-CXR 沒有病人識別碼，以影像為切分與重抽單位。[(ref: main §Discussion)](https://arxiv.org/html/2612.35396v1#Sx3) [(ref: main §Operating points)](https://arxiv.org/html/2612.35396v1#Sx4.SSx5)

## 資料與實驗

### 資料

7 個有多位人類讀者的資料集（論文 Supplementary Table 2）。全研究另用到 27 個公開資料集作通用 VLM 的題集與訓練資料，共 34 個資料集、8 種模態、280,101 張影像；釋出病人識別碼的資料集來自 78,363 位病人。[(ref: main Supplementary Table 2)](https://arxiv.org/html/2612.35396v1#Sx20.T2) [(ref: main §Datasets)](https://arxiv.org/html/2612.35396v1#Sx4.SSx2)

| Dataset | Country | Cases | Readers per case | Reference of a pair | Findings | AI readers |
|---|---|---|---|---|---|---|
| **Chest radiography** | | | | | | |
| VinDr-CXR | Vietnam | 15,000 images | 3 of 17 | Third annotator | 16 | 29 |
| NIH 1,962-image set | United States | 1,962 images | 3 of 11 | Third annotator | 4 | 29 |
| NIH 810-image set | United States | 810 images | 5 | Majority of three | 8 | 29 |
| REFLACX | United States | 109 images | 5 | Majority of three | 3 | 29 |
| CheXpert test set | United States | 500 studies | 8 | Majority of five | 6 | 36 |
| **Head CT** | | | | | | |
| CQ500 | India | 491 scans | 3 | Third annotator | 11 | 5 |
| **Prostate pathology** | | | | | | |
| Gleason2019 | Canada | 247 cores | 1 to 6 of 6 | Majority of three | 1 | 4 |

*Findings 只計參考陽性至少 30 例的發現。出處：論文 Supplementary Table 2。[(ref: main Supplementary Table 2)](https://arxiv.org/html/2612.35396v1#Sx20.T2)*

AI 讀者組成（論文 Table 2 節錄）：

| Readers | Number | Families | Developer | Trained on |
|---|---|---|---|---|
| TorchXRayVision models | 8 | 1 | TorchXRayVision | Public chest datasets |
| CheXzero checkpoints and their ensemble | 11 | 1 | Rajpurkar Lab | MIMIC-CXR |
| Heads on BiomedCLIP, BioViL-T, and RAD-DINO | 3 | 3 | Microsoft | VinDr-CXR |
| Head on CLIP ViT-L | 1 | 1 | OpenAI | VinDr-CXR |
| Heads on DINOv2 ViT-L and on DINOv3 ViT-B and ViT-L | 3 | 2 | Meta | VinDr-CXR |
| Heads on MedSigLIP, the MedGemma vision encoder, and SigLIP 2 ViT-L | 3 | 2 | Google | VinDr-CXR |
| CheXpert leaderboard models | 7 | 4 | Leaderboard teams | CheXpert |
| CT-A, DenseNet-121 with two seeds | 2 | 1 | This study | RSNA 2019 |
| CT-B, head on DINOv3 ViT-B | 1 | 1 | This study | RSNA 2019 |
| CT-C, head on CT-FM | 1 | 1 | This study | RSNA 2019 |
| CT-D, ConvNeXt-Tiny | 1 | 1 | This study | RSNA 2019 |
| Heads on UNI2-h and CONCH | 2 | 2 | Mahmood Lab | SICAPv2 |
| Head on Virchow2 | 1 | 1 | Paige | SICAPv2 |
| Head on Phikon-v2 | 1 | 1 | Owkin | SICAPv2 |

*前 7 列為胸片、CT-A 到 CT-D 為頭部 CT、最後 3 列為攝護腺病理。出處：論文 Table 2。[(ref: main Table 2)](https://arxiv.org/html/2612.35396v1#Sx2.T2)*

### 實驗：兩種情境下人與 AI 當第二讀者的 catch rate 差

論文 Table 3：radiologist-level 讀者、specificity-matched 操作點。「After an AI first reader」欄是「標註者減去另一家族 AI」的 catch rate 差，正值代表人補到較多；「After a human first reader」欄是「AI 減去第二位標註者」，Non-inferior 表示 95% 信賴區間下界高於 −0.050。數值為 bootstrap 平均 ± 標準差 [95% CI]。[(ref: main Table 3)](https://arxiv.org/html/2612.35396v1#Sx2.T3)

| Dataset | After AI: Findings | After AI: Difference | p_FDR | After human: Findings | After human: Difference | Non-inferior |
|---|---|---|---|---|---|---|
| VinDr-CXR | 3 | +0.138 ± 0.015 [+0.110, +0.168] | 0.004 | 9 | −0.046 ± 0.012 [−0.067, −0.021] | No |
| NIH 1,962-image set | 1 | +0.124 ± 0.019 [+0.086, +0.160] | 0.004 | 2 | −0.020 ± 0.019 [−0.058, +0.016] | No |
| NIH 810-image set | 6 | −0.041 ± 0.025 [−0.092, +0.007] | 0.103 | 6 | +0.089 ± 0.024 [+0.044, +0.139] | Yes |
| REFLACX | 3 | +0.121 ± 0.069 [−0.019, +0.252] | 0.082 | 3 | +0.029 ± 0.061 [−0.088, +0.155] | No |
| CheXpert test set | 6 | +0.049 ± 0.031 [−0.014, +0.114] | 0.082 | 6 | +0.043 ± 0.025 [−0.005, +0.091] | Yes |
| CQ500 | 5 | +0.167 ± 0.059 [+0.052, +0.278] | 0.009 | 5 | +0.055 ± 0.049 [−0.038, +0.154] | Yes |
| Gleason2019 | 1 | +0.198 ± 0.097 [−0.021, +0.368] | 0.082 | 1 | +0.001 ± 0.081 [−0.172, +0.160] | No |

## 結果

- **人與人也會一起漏** — 兩位標註者的 shared-miss OR 在 49 個發現中有 47 個大於 1（45 個顯著）；依「其他標註者有幾位判陽性」分層後 OR 下降，但在可分析的 17 個發現仍全部大於 1。作者認為這與放射科最常見的知覺錯誤（影像上看得到卻沒看到）一致。[(ref: main §Human and AI readers)](https://arxiv.org/html/2612.35396v1#Sx2.SSx1) [(ref: main §Discussion)](https://arxiv.org/html/2612.35396v1#Sx3)
- **AI 在偽陽性率對齊時敏感度明顯較低** — VinDr-CXR 標註者的偽陽性率中位數僅 0.013，在此偽陽性率下 AI 讀者的敏感度中位數 0.234、標註者 0.510；其他資料集標註者偽陽性率中位數都至少 0.052。[(ref: main §Human and AI readers)](https://arxiv.org/html/2612.35396v1#Sx2.SSx1)
- **一位標註者之後，AI 補抓的接近第二位標註者** — 各資料集的 catch rate 差介於 −0.046（VinDr-CXR）到 +0.089（NIH 810 張組），只有這兩組顯著；NIH 810 張組、CheXpert test set、CQ500 達非劣。若不限 radiologist-level、納入所有 AI，VinDr-CXR 的差擴大為 −0.158。[(ref: main §The second reader after an annotator)](https://arxiv.org/html/2612.35396v1#Sx2.SSx2) [(ref: main Figure 2)](https://arxiv.org/html/2612.35396v1#Sx2.F2)
- **敏感度對齊時 AI 補得較多，但偽陽性也較多** — 改以敏感度對齊標註者的操作點，AI 在 VinDr-CXR 與 NIH 1,962 張組補抓的漏判顯著多於第二位標註者、5 個胸片資料集都達非劣；但此時 AI 的偽陽性率中位數是標註者的 1.39 倍（VinDr-CXR）與 1.25 倍（NIH 1,962 張組）。[(ref: main §The second reader after an annotator)](https://arxiv.org/html/2612.35396v1#Sx2.SSx2)
- **一個 AI 之後，人通常比另一個 AI 補得多** — 點估計 7 組中有 6 組是標註者較高，顯著的是 VinDr-CXR、NIH 1,962 張組與 CQ500（+0.124 到 +0.167）；逐發現看，25 個中有 11 個顯著偏向標註者，只有 NIH 810 張組的 consolidation 顯著偏向 AI。敏感度對齊時 7 組全為標註者較高、5 組顯著。同家族的 AI 當第二讀者，catch rate 在 6 個有同家族配對的資料集中都是最低。[(ref: main §The second reader after an AI reader)](https://arxiv.org/html/2612.35396v1#Sx2.SSx3) [(ref: main Figure 3)](https://arxiv.org/html/2612.35396v1#Sx2.F3)
- **兩個 AI 的共同漏判最多** — 一位標註者＋一個 AI 的 OR 在 7 組都低於兩個不同家族 AI（6 組顯著）；逐發現看，兩個不同家族 AI 的 OR 在 25 個發現中有 22 個高於兩位標註者。同家族 AI 的 log OR 在 6 組都高於不同家族（4 組顯著）。只留「訓練資料完全不重疊」的 AI 配對，其 OR 在 5 個胸片資料集仍都高於人機配對（4 組顯著）。[(ref: main §Shared misses)](https://arxiv.org/html/2612.35396v1#Sx2.SSx4) [(ref: main Figure 4)](https://arxiv.org/html/2612.35396v1#Sx2.F4)
- **換算成雙重判讀** — 一位標註者＋一個 AI 的配對敏感度（任一方判陽性的比例）與兩位標註者相差中位數 −0.024 到 +0.061，配對偽陽性率相差中位數至多 0.006；兩個不同家族 AI 的配對敏感度在 7 組中有 6 組低於兩位標註者，VinDr-CXR 低 0.116。AI 配對的配對偽陽性率則在每一組都較低，共同偽陽性的 OR 也較高。[(ref: main §Shared misses)](https://arxiv.org/html/2612.35396v1#Sx2.SSx4)
- **訓練資料同源與共同漏判相關** — 79 個對照模型中，以「一個 MIMIC-CXR 模型＋一個 TAIX-Ray 模型」為基準，用同一份影像清單訓練的配對 log OR 在 VinDr-CXR 高 0.148、在 NIH 810 張組高 0.205（p_FDR < 0.001）；共享目標函數高 0.488 與 0.483，但改用三個指標編碼報告使用方式後不再顯著。共享初始化、模型大小、seed、訓練配方或是否使用報告則都不顯著（p_FDR ≥ 0.278）。[(ref: main §Training data and model families)](https://arxiv.org/html/2612.35396v1#Sx2.SSx5) [(ref: main Figure 5)](https://arxiv.org/html/2612.35396v1#Sx2.F5)
- **通用 VLM 同家族也一起錯** — 38 個通用 VLM 在 26 個有兩種配對的題集中，有 25 個是同家族配對的 log OR 較高（17 個顯著）；不同家族的模型在這些題集的每個發現也都超過獨立預期。[(ref: main §Training data and model families)](https://arxiv.org/html/2612.35396v1#Sx2.SSx5)
- **不靠標籤挑互補的 AI，效果有限** — 共享屬性數、無標籤影像上的特徵最近鄰重疊、分數相關三種免標籤指標都與共同漏判相關（Spearman ρ 0.288–0.872）；依最近鄰重疊最低挑選搭檔，配對敏感度只比隨機搭檔多 0.006–0.022，病例與發現一起重抽時在任何資料集都不顯著；在 VinDr-CXR，這樣挑出的 AI 配對敏感度仍比兩位標註者低 0.113。[(ref: main §Training data and model families)](https://arxiv.org/html/2612.35396v1#Sx2.SSx5) [(ref: main Supplementary Note 4)](https://arxiv.org/html/2612.35396v1#Sx15)
- **穩健性** — 10 種改變 AI 讀者、家族劃分、參考標準、標註者、標籤或病例的延伸分析中，「人機配對 OR 低於不同家族 AI 配對」在全部 30 個結果都成立（23 個顯著）；依序剔除任一資料集或兩組 NIH 一起剔除，都不改變剩餘資料集的顯著性判定。[(ref: main Supplementary Note 2)](https://arxiv.org/html/2612.35396v1#Sx13) [(ref: main Supplementary Note 1)](https://arxiv.org/html/2612.35396v1#Sx12)

## 限制

作者自述：

- **沒有臨床追蹤的參考標準** — 參考標籤來自其他標註者，沒有以追蹤確認疾病。[(ref: main §Discussion)](https://arxiv.org/html/2612.35396v1#Sx3)
- **沒有乳房攝影** — 雙重判讀最主要的場景是乳房攝影，但作者檢查的公開乳房攝影資料集只釋出最終標籤（例如 VinDr-Mammo 為雙讀仲裁後的結果），7 組資料都不是乳房攝影；只有通用 VLM 的兩個乳房攝影題集顯示同家族共同漏判較多。[(ref: main §Discussion)](https://arxiv.org/html/2612.35396v1#Sx3)
- **研究模型，不是上市產品** — AI 讀者是研究用開放權重模型，不是取得臨床許可的商用產品；作者建議未來比較多家廠商的已許可產品。[(ref: main §Discussion)](https://arxiv.org/html/2612.35396v1#Sx3)
- **結果依操作點而變** — 門檻設在標註者的偽陽性率；NIH 810 張組在 AI 之後的 catch rate 差，會隨操作點改變正負號。[(ref: main §Discussion)](https://arxiv.org/html/2612.35396v1#Sx3)
- **小資料集** — REFLACX 只有 109 張影像、Gleason2019 只有一個發現，因為具多位獨立判讀的公開資料集很少。[(ref: main §Discussion)](https://arxiv.org/html/2612.35396v1#Sx3)

本書庫另外注意到：

- **分析順序** — 人與 AI 的 catch rate 比較、−0.050 的非劣性界限與 AUROC 0.750 的納入門檻是在第一輪分析後加入的，不在原始研究計畫內；作者已明列，但讀者應把這些結果視為有部分事後設定的分析。[(ref: main §Statistical analysis)](https://arxiv.org/html/2612.35396v1#Sx4.SSx11)
- **「AI 配對」多為同一份資料上的 head** — 胸片的 10 個 head 都在 VinDr-CXR 的標籤上擬合，彼此共享訓練標籤，TorchXRayVision 的 512×512 模型訓練資料也含 VinDr-CXR；作者以「訓練資料完全不重疊」的配對另做比較，但頭部 CT 與病理的 AI 讀者各自只用一個共同資料集訓練，無法做這項檢查。[(ref: main Table 2)](https://arxiv.org/html/2612.35396v1#Sx2.T2) [(ref: main §Comparisons repeated)](https://arxiv.org/html/2612.35396v1#Sx4.SSx7)
- **模擬雙讀不含仲裁** — 「任一方判陽性即為陽性」不含實務雙讀常見的第三方仲裁或共識討論，配對偽陽性率與召回負擔的取捨也只以偽陽性率呈現。[(ref: main Figure 1)](https://arxiv.org/html/2612.35396v1#Sx1.F1)

## 與書庫其他文章的關係

兩篇都在量「多個模型一起錯」：該篇發現六種 LLM 設定從膝部 MRI 報告抽標籤時共錯 92 格、加驗證也修不掉，本篇把同樣的問題放到影像讀者上，以 shared-miss OR 顯示兩個 AI 的共同漏判多於人機組合，且訓練資料同源的配對更明顯: [膝部 MRI 報告轉標籤：六種 LLM 設定都錯的 92 格，加驗證也沒救](2026-12-04-knee-mri-llm-report-labels-shared-errors.md)

兩篇都用 CQ500 的頭部 CT 出血標註，也都從第一個答案 token 讀 Yes／No 機率作連續分數：該篇用它量通用與醫療 VLM 報告的出血漏報，本篇則在 CQ500 上看到，接在一個 AI 之後，標註者的 catch rate 比另一家族的 AI 高 0.167: [頭部 CT 的 VLM 報告漏掉 34–96% 出血，Yes 機率能救回部分](2026-12-17-head-ct-vlm-hemorrhage-underreporting.md)

## 實務的啟發

以下為本書庫的解讀，不是論文的結論。

- **評估第二讀者時，多量一個 catch rate** — 單一 AI 的 AUROC 或非劣性，回答不了「它補不補得到第一位讀者的漏判」。論文的 catch rate 與 shared-miss OR 只需要多位讀者的個別判讀就能算，任何手上有多位醫師獨立標註的驗證集都可以借用這套量法；作者已公開分析程式。
- **兩個 AI 互為備援的設計要先拿證據** — 在本研究的 7 個公開資料集上，兩個不同開發者的 AI 搭配，雙讀敏感度通常低於兩位標註者；同家族或訓練資料同源的配對更差。若考慮以第二套 AI 取代第二位讀者，這是需要在自己的資料上先驗證的警訊，而且論文沒有涵蓋乳房攝影與商用產品。
- **操作點要一起報告** — 同一批 AI 在敏感度對齊時補抓較多，但偽陽性率高出 25–39%。比較「AI 當第二讀者」的結果時，應同時看設定的偽陽性率或召回率，不同操作點的結論可能相反。
- **選搭檔不能只靠模型相似度** — 免標籤的相似度指標雖與共同漏判相關，用它挑搭檔帶來的敏感度增益很小且不穩定；實務上仍需要有標註的資料來確認兩個讀者是否互補。

## References

- `main` — Soroosh Tayebi Arasteh, Sven Nebelung, Daniel Truhn. *AI readers of medical images share more misses with each other than with human readers*. arXiv:2612.35396v1, 2026. HTML：https://arxiv.org/html/2612.35396v1 ；用到的深鏈：[§Introduction](https://arxiv.org/html/2612.35396v1#Sx1)、[§Human and AI readers](https://arxiv.org/html/2612.35396v1#Sx2.SSx1)、[§The second reader after an annotator](https://arxiv.org/html/2612.35396v1#Sx2.SSx2)、[§The second reader after an AI reader](https://arxiv.org/html/2612.35396v1#Sx2.SSx3)、[§Shared misses](https://arxiv.org/html/2612.35396v1#Sx2.SSx4)、[§Training data and model families](https://arxiv.org/html/2612.35396v1#Sx2.SSx5)、[§Discussion](https://arxiv.org/html/2612.35396v1#Sx3)、[§Datasets](https://arxiv.org/html/2612.35396v1#Sx4.SSx2)、[§Heads on frozen image encoders](https://arxiv.org/html/2612.35396v1#Sx4.SSx3.SSS0.Px2)、[§CheXpert leaderboard models](https://arxiv.org/html/2612.35396v1#Sx4.SSx3.SSS0.Px3)、[§References and pair types](https://arxiv.org/html/2612.35396v1#Sx4.SSx4)、[§Operating points](https://arxiv.org/html/2612.35396v1#Sx4.SSx5)、[§Shared misses and catch rates](https://arxiv.org/html/2612.35396v1#Sx4.SSx6)、[§Comparisons repeated](https://arxiv.org/html/2612.35396v1#Sx4.SSx7)、[§Training factors](https://arxiv.org/html/2612.35396v1#Sx4.SSx9)、[§Generalist vision-language models](https://arxiv.org/html/2612.35396v1#Sx4.SSx10)、[§Statistical analysis](https://arxiv.org/html/2612.35396v1#Sx4.SSx11)、[Data availability](https://arxiv.org/html/2612.35396v1#Sx5)、[Code availability](https://arxiv.org/html/2612.35396v1#Sx6)、[AI-assisted tools](https://arxiv.org/html/2612.35396v1#Sx10)、[Supplementary Note 1](https://arxiv.org/html/2612.35396v1#Sx12)、[Supplementary Note 2](https://arxiv.org/html/2612.35396v1#Sx13)、[Supplementary Note 4](https://arxiv.org/html/2612.35396v1#Sx15)、[Supplementary Note 7](https://arxiv.org/html/2612.35396v1#Sx18)、[Figure 1](https://arxiv.org/html/2612.35396v1#Sx1.F1)、[Figure 2](https://arxiv.org/html/2612.35396v1#Sx2.F2)、[Figure 3](https://arxiv.org/html/2612.35396v1#Sx2.F3)、[Figure 4](https://arxiv.org/html/2612.35396v1#Sx2.F4)、[Figure 5](https://arxiv.org/html/2612.35396v1#Sx2.F5)、[Table 1](https://arxiv.org/html/2612.35396v1#Sx1.T1)、[Table 2](https://arxiv.org/html/2612.35396v1#Sx2.T2)、[Table 3](https://arxiv.org/html/2612.35396v1#Sx2.T3)、[Supplementary Table 2](https://arxiv.org/html/2612.35396v1#Sx20.T2)
- `abs` — arXiv abstract page, 2612.35396v1：https://arxiv.org/abs/2612.35396v1 （PDF：https://arxiv.org/pdf/2612.35396v1 ；DOI：https://doi.org/10.48550/arXiv.2612.35396）
- `code` — tayebiarasteh/tandem：https://github.com/tayebiarasteh/tandem

[Home](../) · [AI Papers](./)
