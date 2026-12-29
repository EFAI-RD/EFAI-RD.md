---
parent: AI Papers
nav_exclude: true
title: "問不存在的病灶，文字提示分割模型 32–90% 仍畫出遮罩"
catalog_id: "arxiv:2612.27097"
editors:
  - "Clare"
refs:
  main:
    title: "Segmenting What Isn't There: Local Evidence Gating for Absent-Target Hallucination in Medical Segmentation"
    url: "https://arxiv.org/html/2612.27097v1"
  abs:
    title: "arXiv abstract page: 2612.27097v1"
    url: "https://arxiv.org/abs/2612.27097v1"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# 問不存在的病灶，文字提示分割模型 32–90% 仍畫出遮罩

## 來源

- 團隊：Tina Khezresmaeilzadeh、Sajjad Ghiasvand、Ardalan Aryashad、Parsa Razmara、Seyedarmin Azizi，共 5 位作者；論文列出的單位為 University of Southern California 與 UC Santa Barbara（美國），未逐一標示每位作者的歸屬。[(ref: main title block)](https://arxiv.org/html/2612.27097v1) [(ref: abstract)](https://arxiv.org/abs/2612.27097v1)
- 論文：*Segmenting What Isn't There: Local Evidence Gating for Absent-Target Hallucination in Medical Segmentation*，arXiv:2612.27097v1（cs.CV；另列 eess.IV），2026-12-16 提交，目前只有 v1，未寫發表場合；授權為 CC BY 4.0；預印本，未經同儕審查。[(ref: abstract)](https://arxiv.org/abs/2612.27097v1)
- 識別碼：arXiv [2612.27097](https://arxiv.org/abs/2612.27097v1)；DOI [10.48550/arXiv.2612.27097](https://doi.org/10.48550/arXiv.2612.27097)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.27097v1)、[PDF v1](https://arxiv.org/pdf/2612.27097v1)。
- 程式與資料：11 個來源資料集都是公開資料；作者寫明論文發表後才會釋出重建 MedAbsent 的程式（切分、提示、缺席類別與身體部位規則）、LEGate 權重、評估程式與產生全文數字的腳本，影像本身不重新散布。[(ref: main §S11 Release)](https://arxiv.org/html/2612.27097v1#S11)
- 研究性質：完整的 benchmark 與方法研究，核心方法已實作。四個現成分割模型以釋出權重實際執行；LEGate 與對照的 global-feature abstention 各以三個隨機種子訓練，Table 2、3 為三次平均，其他結果多為單次訓練；Medical-SAM3 上的降幅附 bootstrap 95% 區間。缺席標籤沿用原資料集的專家標註，另由一位未具名的領域專家抽審 100 則提示。論文的 LLM 使用聲明寫明以 Claude 與 GPT 協助寫程式與潤飾文字，作者表示已核對所有實驗、數字與主張。[(ref: main §5 Implementation details)](https://arxiv.org/html/2612.27097v1#S5.SS0.SSS0.Px1) [(ref: main §S1 Expert review)](https://arxiv.org/html/2612.27097v1#S1.SS0.SSS0.Px8) [(ref: main LLM Usage Statement)](https://arxiv.org/html/2612.27097v1#Sx1)
- 證據邊界：本文數值以 arXiv v1 HTML 版正文 Table 1–6 與補充資料 S1、S4、S5、S8、S10、S11 節為準；轉載的圖為論文 Figure 2（CC BY 4.0）。

**編輯：** Clare

作者把 11 個公開分割資料集改造成會問到「影像裡沒有的目標」的 MedAbsent，發現四個文字提示分割模型對 32.2–89.6% 的缺席發現仍輸出遮罩、各自內建的存在判斷擋不住，再提出不碰分割模型權重的外掛閘門 LEGate，在校準集平均保留 95% 真實發現的門檻下，把缺席發現的幻覺率降為原本的 1/3.3–1/4.8。[(ref: abstract)](https://arxiv.org/abs/2612.27097v1) [(ref: main Table 2)](https://arxiv.org/html/2612.27097v1#S5.T2)

## 流程

![論文 Figure 2。左側大面板標題「LEGate: is the prompted target in the image?」，依序有三個編號圓圈：1「Steer the ViT」、2「Patch evidence」、3「Score vs. threshold」。一張乳房超音波影像進入標示 frozen DINOv2 ViT patches 的紫色方格堆疊；左下兩個提示框，青綠色框「benign breast tumor」與紅色框「malignant breast tumor」，送入「text encoder (frozen)」，再以標示 cross-attention 的紫色箭頭接到 ViT。中間兩張 patch evidence 圖：青綠色外框的那張在病灶處有亮區，紅色外框的那張沒有；右側分數條上方公式 π = LSE_i ℓ_i(x, t) − ν(t)，青綠色一列標 π = +9.9，紅色一列標 π = −9.3，紅色列的虛線旁標 τ，下方青綠色框寫「threshold ν(t) from the prompt only」。右側面板標題「Gate: keep or empty any segmenter's mask」，第 4 步「Keep or empty」：上列 segmenter S(x, t) 的遮罩經青綠色勾號（π ≥ τ: keep）保留、輸出角落標「kept」；下列經紅色叉號（π < τ: empty）輸出角落標「emptied」；面板底部文字說明 global-feature abstention 對缺席提示給出 −7.6 ≥ −7.7 而保留遮罩，且閘門不讀分割模型的權重、特徵或遮罩。最下方橫條「Trained once on 11 datasets」，寫有「softmax over N patches + a null slot」，並排五個框：青綠色「present」與四個紅色框「absent finding」「look-alike」「wrong side」「wrong modality」，右側註明 side-specific targets 的例子。](assets/medabsent-legate-fig2-method.png)

*圖：LEGate 的運作方式。同一張乳房超音波影像分別配上存在的「benign breast tumor」與不存在的「malignant breast tumor」，前者在病灶處有 patch evidence、分數 +9.9，Medical-SAM3 的遮罩被保留；後者沒有任何 patch 帶證據、分數 −9.3，遮罩被清空。出處：Khezresmaeilzadeh et al., arXiv:2612.27097v1, Figure 2（CC BY 4.0），原圖未修改。[(ref: main Figure 2)](https://arxiv.org/html/2612.27097v1#S4.F2)*

## 背景／問題

文字提示分割模型（text-prompted segmenter）收到一張影像與一個目標名稱（例如 liver tumor），就回傳該目標的遮罩。作者指出現行醫療分割基準只在目標確實存在的影像上評估，因此這類模型在目標不存在時會怎麼做幾乎沒有被量過；論文所引的 MIMIC-ILS（胸片、針對多模態 LLM 分割模型）與 MedVeriSeg-Bench 已有缺席提示，但作者認為前者限於胸片、後者刻意排除同一資料集內的標籤、相近發現與左右對側的情境。[(ref: main §1)](https://arxiv.org/html/2612.27097v1#S1) [(ref: main §3 What MedAbsent adds)](https://arxiv.org/html/2612.27097v1#S3.SS0.SSS0.Px4)

作者的動機情境是「對報告模板或分流清單上的每個發現逐一提問」，此時多數被問到的目標其實不存在，唯一正確的輸出是空遮罩，任何遮罩都等於一個假發現並可能被下游沿用。這是作者設想的臨床用法，論文沒有提供實際部署中有多少比例的提示會落在缺席目標上的資料。[(ref: main §1)](https://arxiv.org/html/2612.27097v1#S1)

論文因此問兩件事：現成模型（含 SAM 3 系的 presence token、BiomedParse 的 existence test 等內建機制）能不能認出目標缺席；若不能，能否在不改動分割模型的前提下外掛一個判斷存在與否的閘門。[(ref: main §2 Presence prediction and abstention)](https://arxiv.org/html/2612.27097v1#S2.SS0.SSS0.Px3)

## 方法摘要

- **MedAbsent** — 從 11 個公開資料集、7 種成像模態建出的 2D benchmark，每一組影像–提示都標成 present（附參考遮罩）或四類缺席提示之一：absent finding（影像中沒有的同資料集目標）、look-alike（與影像中既有發現容易混淆的另一個發現）、wrong side（胸片上出現在對側的單側發現）、wrong modality（另一個身體部位或模態的目標）。測試集共 7,580 則提示。[(ref: main §3 Task and metrics)](https://arxiv.org/html/2612.27097v1#S3.SS0.SSS0.Px1) [(ref: main Table 1)](https://arxiv.org/html/2612.27097v1#S3.T1)
- **評估方式** — 缺席提示上報告 hallucination rate（遮罩覆蓋影像至少 0.5% 的比例，依缺席類別分開算），存在提示上報告 Dice；所有閘門都在同一個 operating point 比較：在校準集上平均保留 95% 的真實發現、全部提示與資料集共用一個門檻。[(ref: main §3 Operating point)](https://arxiv.org/html/2612.27097v1#S3.SS0.SSS0.Px2)
- **LEGate（Local-Evidence Gate）** — 把「目標在不在」與「目標在哪裡」拆開：分割模型照常決定位置，LEGate 只決定保留遮罩或回傳空遮罩。它以文字可導引的 ViT 計算每個 patch 對該提示的證據，與一個只由提示本身預測的門檻比較；閘門從不讀取分割模型的權重、特徵或遮罩，因此訓練一次就能套在任何文字提示分割模型上。[(ref: main §4)](https://arxiv.org/html/2612.27097v1#S4)
- **對照** — 各分割模型自己的存在訊號、兩個免訓練閘門（BiomedCLIP patch 相似度、MedVeriSeg 的計分模組）、兩個用同樣資料訓練的閘門（BiomedCLIP 特徵上的分類器，以及與 LEGate 共用編碼器、只差在門檻由整張影像的 global token 預測的 global-feature abstention）。[(ref: main §5 Gates compared)](https://arxiv.org/html/2612.27097v1#S5.SS0.SSS0.Px3)

## 方法詳解

- **Patch evidence** — 編碼器是凍結的 DINOv2 ViT-B/14（輸入 336×336，24×24 個 patch），每個 block 加上 cross-attention，讓 patch 特徵去注意凍結 RoBERTa-large 編出的提示 token，因此同一張影像對不同提示會得到不同的 patch 特徵；一個線性 head 把每個 patch 特徵映成 patch evidence ℓ_i(x, t)。只訓練 cross-attention、文字到 ViT 的 connector、patch head 與門檻 head。[(ref: main §4 Prompt-conditioned patch evidence)](https://arxiv.org/html/2612.27097v1#S4.SS0.SSS0.Px2)
- **Null slot 與 presence score** — 在 N 個 patch 之外加一個「這裡沒有」的 null slot，分數為 ν，對 N + 1 個結果做 softmax；目標存在的 log-odds 化簡為 π = LSE_i ℓ_i − ν，也就是 patch evidence 的平滑最大值減去門檻 ν。LEGate 的 ν(t) 只由提示 token 特徵的平均經小型 MLP 預測，影像只透過 patch evidence 進入分數；global-feature abstention 則由 global token 預測 ν，作者的論點是後者在影像「看起來是對的掃描類型」時門檻會下降，不需要任何區域有更強的證據就判定存在。作者也說明 ViT 的 patch 特徵本身帶有全域脈絡，所以只由提示預測門檻是偏向局部證據的設計，不是保證。[(ref: main §4 Presence score)](https://arxiv.org/html/2612.27097v1#S4.SS0.SSS0.Px3)
- **訓練目標** — 每張訓練影像配 4 個提示：有標註目標時取 2 個存在提示（含「right pleural effusion」這類帶側別的提示），其餘為缺席提示，四類的抽樣機率為 0.35／0.2／0.2／0.25（absent finding／look-alike／wrong side／wrong modality）。存在提示的目標分佈依各 patch 被遮罩覆蓋的比例分配，缺席提示把全部機率放在 null slot（grounding loss）。另測了兩個可選項：要求存在提示比同影像 hard negative 高出 margin 2 的 counterfactual ranking 項，以及在罕見臨床名稱後附一句外觀描述。[(ref: main §4 Training with clinical negatives)](https://arxiv.org/html/2612.27097v1#S4.SS0.SSS0.Px4) [(ref: main §4 Describing targets)](https://arxiv.org/html/2612.27097v1#S4.SS0.SSS0.Px5)
- **Operating point** — 門檻 τ 取在校準集上「各資料集保留率平均 ≥ 95%」的最大值，每個資料集等權、訓練後才設定，所有提示與資料集共用；平均 95% 代表真實發現分數偏低的資料集會保留得較少。分割模型自己把 response map 轉成遮罩的門檻另在校準集上以最大化 Dice 選定。[(ref: main §3 Operating point)](https://arxiv.org/html/2612.27097v1#S3.SS0.SSS0.Px2)
- **訓練設定** — 一個閘門在 11 個資料集的訓練切分上訓練 12k 步（每批 8 張影像、各 4 個提示），AdamW，預訓練導引權重學習率 3×10⁻⁵、新 head 3×10⁻⁴，300 步 warm-up 後 cosine decay；單張 RTX 5080 約 40 分鐘。閘門共 465M 參數（其中凍結的文字編碼器 355M），一張影像連同所有提示 24 ms，約為 Medical-SAM3 的十分之一。[(ref: main §5 Implementation details)](https://arxiv.org/html/2612.27097v1#S5.SS0.SSS0.Px1) [(ref: main Table S27)](https://arxiv.org/html/2612.27097v1#S10.T27)
- **被套上閘門的分割模型** — Medical-SAM3（存在訊號為最高物件信心，含 SAM 3 的 presence token）、BiomedParse（只在其 existence test 支援的 5 個資料集，訊號為該檢定的 p 值）、CLIPSeg（response map 峰值）、MedCLIP-SAMv2（以 BiomedCLIP saliency 產生框提示 SAM，沒有存在訊號），全部使用釋出權重、未微調。[(ref: main §5 Segmenters)](https://arxiv.org/html/2612.27097v1#S5.SS0.SSS0.Px2)
- **論文未交代** — 抽審 100 則提示的「領域專家」身分與專科未說明，且只有一位審閱者。
- **論文未交代** — 四個分割模型在這個 2D、小目標設定下的 Dice 只有 12–55，低於各自分布內的結果，作者因此只比較 Dice 的變化量；各模型的詳細推論設定放在補充資料。[(ref: main §5 Segmenters)](https://arxiv.org/html/2612.27097v1#S5.SS0.SSS0.Px2)
- **論文未交代** — MedVeriSeg 是作者依其計分模組重新實作，並移除原方法以 VLM 代理複核模稜案例的路徑，因此對照的不是完整的 MedVeriSeg。[(ref: main §5 Gates compared)](https://arxiv.org/html/2612.27097v1#S5.SS0.SSS0.Px3)
- **論文未交代** — 程式、閘門權重與 benchmark 重建腳本要到論文發表後才釋出，目前無法獨立重現。[(ref: main §S11 Release)](https://arxiv.org/html/2612.27097v1#S11)

## 資料與實驗

### 資料

MedAbsent 依病人切分（沒有病人 ID 的 ChestX-Det、BUSI、ISIC 2018、Kvasir-SEG 改依影像切分），比例為訓練 60%、校準 10%、測試 30%；BraTS、LiTS、RESC 原屬 MVFA 基準，其釋出的切分有病人重疊，作者重新依病人切分。缺席提示由每張影像自己的標註推得。[(ref: main Table 1)](https://arxiv.org/html/2612.27097v1#S3.T1) [(ref: main §3 Data)](https://arxiv.org/html/2612.27097v1#S3.SS0.SSS0.Px3)

| 資料集 | 模態 | 目標類型數 | 測試影像 | 測試提示：存在 | absent finding | look-alike | wrong side | wrong modality |
|---|---|---|---|---|---|---|---|---|
| ChestX-Det | X-ray | 13 | 400 | 801 | 400 | 324 | 257 | 284 |
| BraTS (MVFA) | brain MRI | 1 | 400 | 206 | 194 | – | – | 343 |
| Hippocampus (MSD) | brain MRI | 2 | 400 | 273 | 327 | – | – | 333 |
| Prostate (MSD) | prostate MRI | 2 | 82 | 96 | 46 | – | – | 65 |
| Heart (MSD) | cardiac MRI | 1 | 60 | 36 | 24 | – | – | 26 |
| LiTS (MVFA) | liver CT | 1 | 388 | 189 | 199 | – | – | 153 |
| Spleen (MSD) | abdominal CT | 1 | 130 | 78 | 52 | – | – | 50 |
| RESC (MVFA) | retinal OCT | 1 | 400 | 200 | 200 | – | – | 360 |
| BUSI | ultrasound | 2 | 234 | 192 | 42 | 192 | – | 103 |
| ISIC 2018 | dermoscopy | 5 | 330 | 382 | 330 | – | – | 294 |
| Kvasir-SEG | colonoscopy | 1 | 300 | 300 | – | – | – | 229 |
| 合計 | 7 種模態 | 30 | — | 2,753 | 1,814 | 516 | 257 | 2,240 |

*資料來源：論文 Table 1（資料集、模態、目標數、測試影像）與 Table S3（各類提示數，wrong modality 為套用身體部位規則後）。校準集另有 2,794 則。[(ref: main Table 1)](https://arxiv.org/html/2612.27097v1#S3.T1) [(ref: main Table S3)](https://arxiv.org/html/2612.27097v1#S1.T3)*

標註規則有幾點會影響解讀：

- **體積資料逐切片** — 六個體積資料集逐切片當 2D 影像；目標在某切片上沒有任何 voxel 就算缺席，即使它出現在同一體積的其他切片。因此在 Hippocampus、Prostate、Heart、Spleen 四個器官資料集上，absent finding 實際上是「器官不在這張切片裡」，不是病灶缺席。[(ref: main §3 Data)](https://arxiv.org/html/2612.27097v1#S3.SS0.SSS0.Px3)
- **缺席依賴完整標註** — 胸片與皮膚鏡的缺席，假設原專家已標出每一個可見發現。[(ref: main §3 Data)](https://arxiv.org/html/2612.27097v1#S3.SS0.SSS0.Px3)
- **身體部位規則** — wrong modality 只取不可能出現在影像中的部位（胸–腹、胸–乳、腹–骨盆、腹–大腸、骨盆–大腸視為可重疊），並排除會出現在多個器官的 calcification、fibrosis、diffuse nodules；這條規則在測試集移除 3,124 則中的 884 則。[(ref: main §S1 Wrong-modality prompts)](https://arxiv.org/html/2612.27097v1#S1.SS0.SSS0.Px5)
- **左右對** — 胸片另建 695 組左右配對（368 張測試影像上每個單側發現各一組），用來在不設門檻下看真側提示是否得分較高。[(ref: main §S1 Wrong-side prompts)](https://arxiv.org/html/2612.27097v1#S1.SS0.SSS0.Px6)
- **標籤稽核** — 作者以原始標註逐一核對所有缺席提示，在 ChestX-Det 刪除 6 則實際上在指定側有標註的 wrong side 提示；一位領域專家抽審 100 則（含 65 則 absent finding、look-alike、wrong side），全部判為正確。[(ref: main Table S5)](https://arxiv.org/html/2612.27097v1#S1.T5) [(ref: main §S1 Expert review)](https://arxiv.org/html/2612.27097v1#S1.SS0.SSS0.Px8)

### 實驗一：同一個閘門套在四個分割模型上

所有閘門都保留至少 95% 的真實校準發現；測試集、各資料集平均。Abs. 為 absent finding 幻覺率（%），W.m. 為 wrong modality 幻覺率（%），ΔD 為存在目標 Dice 的變化（點）。global 與 LEGate 為三次訓練平均。

| Segmenter |  | none | own | B.CLIP | MVS | clf. | global | LEGate |
|---|---|---|---|---|---|---|---|---|
| Medical-SAM3（11 datasets） | Abs. | 69.3 | 69.3 | 59.5 | 59.7 | 37.3 | 29.7 | 21.0 |
|  | W.m. | 80.6 | 80.6 | 14.1 | 71.6 | 2.7 | 4.1 | 1.1 |
|  | ΔD | – | −0.4 | −1.9 | −0.8 | −1.1 | −1.2 | −1.3 |
| BiomedParse（5 datasets） | Abs. | 32.2 | 32.2 ‡ | 20.9 | 32.2 | 9.1 | 13.2 | 6.7 |
|  | W.m. | 55.3 | 55.3 ‡ | 10.7 | 55.3 | 0.2 | 1.4 | 0.2 |
|  | ΔD | – | 0.0 | −5.1 | 0.0 | −4.7 | −0.5 | −0.8 |
| CLIPSeg（11 datasets） | Abs. | 62.1 | 61.8 | 48.6 | 57.9 | 29.7 | 26.3 | 17.7 |
|  | W.m. | 53.6 | 53.5 | 8.0 | 51.7 | 2.4 | 2.3 | 0.6 |
|  | ΔD | – | 0.0 | −0.3 | −0.1 | −0.5 | −0.1 | −0.2 |
| MedCLIP-SAMv2（11） | Abs. | 89.6 | – | 71.7 | 85.4 | 46.8 | 34.4 | 23.7 |
|  | W.m. | 92.1 | – | 14.9 | 85.6 | 4.3 | 4.8 | 1.3 |
|  | ΔD | – | – | −0.6 | −0.6 | −0.4 | −0.1 | −0.1 |

*own：分割模型自己的存在訊號；B.CLIP：BiomedCLIP patch 相似度；MVS：MedVeriSeg 計分模組；clf.：以本研究資料訓練的 BiomedCLIP 特徵分類器；global：global-feature abstention。‡ 依 BiomedParse 文件規則（p ≥ 0.05）時為 8.2／0.6，但只保留 55% 的真實腦腫瘤與 49% 的視網膜水腫（ΔD −6.1）。出處：論文 Table 2。[(ref: main Table 2)](https://arxiv.org/html/2612.27097v1#S5.T2)*

### 實驗二：不設門檻時，存在分數分得開哪一類缺席

真實發現對各類缺席提示的 AUROC（測試集）。Absent 與 Wr. mod. 為各資料集平均，Look-alike 為胸片；Wr. side 為 695 組胸片左右對中真側得分較高的比例（隨機 50）。

| Presence score | Absent | Look-alike | Wr. side | Wr. mod. |
|---|---|---|---|---|
| Medical-SAM3 presence head | 61.1 | 46.1 | 47.2 | 55.8 |
| MedVeriSeg scoring | 60.3 | 51.0 | – | 64.4 |
| BiomedCLIP patch sim. | 66.5 | 65.0 | 65.5 | 94.9 |
| BiomedCLIP classifier (global) | 84.2 | 65.9 | 66.5 | 98.3 |
| global-feature abstention | 92.2 | 72.1 | 65.9 | 98.7 |
| LEGate | 93.4 | 71.3 | 70.2 | 99.2 |

*出處：論文 Table 3；global-feature abstention 與 LEGate 為三次訓練平均。[(ref: main Table 3)](https://arxiv.org/html/2612.27097v1#S5.T3)*

### 實驗三：外部資料集（從未用於訓練任何閘門）

閘門不重訓，每個門檻只用 20 張含目標的影像重設（保留 95%），在其餘影像上評估、5 次抽樣平均。Kept 為保留的真實發現（%），W.m. 為 Medical-SAM3 的 wrong modality 幻覺率（%）。

| Gate on Medical-SAM3 | BUS-BRA Kept | BUS-BRA W.m. | OCT2017 Kept | OCT2017 W.m. | RSNA Kept | RSNA W.m. | Mean W.m. |
|---|---|---|---|---|---|---|---|
| none | 100 | 73.5 | 100 | 91.4 | 100 | 94.3 | 86.4 |
| own presence head | 92.7 | 65.8 | 91.4 | 40.3 | 93.1 | 89.3 | 65.1 |
| BiomedCLIP patch sim. | 91.3 | 20.2 | 84.4 | 1.2 | 92.9 | 0.0 | 7.1 |
| MedVeriSeg scoring | 89.4 | 57.8 | 92.6 | 32.9 | 94.2 | 89.7 | 60.1 |
| global-feature abstention | 86.9 | 7.2 | 85.0 | 22.3 | 89.0 | 0.0 | 9.8 |
| LEGate | 85.9 | 6.7 | 85.0 | 6.4 | 89.3 | 0.7 | 4.6 |

*出處：論文 Table 6。RSNA Pneumonia 與 ChestX-Det 同出自 NIH 胸片，病人可能重疊。[(ref: main Table 6)](https://arxiv.org/html/2612.27097v1#S5.T6) [(ref: main §5.4)](https://arxiv.org/html/2612.27097v1#S5.SS4)*

## 結果

- **四個模型都會替缺席發現畫遮罩** — 沒有閘門時，Medical-SAM3、BiomedParse、CLIPSeg、MedCLIP-SAMv2 對缺席發現的幻覺率為 69.3%、32.2%、62.1%、89.6%。在保留 95% 真實發現的 operating point，Medical-SAM3 的 presence head 拒掉的是真實發現，幾乎沒有拒掉遮罩超過 0.5% 的缺席提示，幻覺率不變而 Dice 下降；BiomedParse 的 existence test 因許多真實腫瘤的 p 值也偏低，在這個 operating point 完全不起作用，照文件規則使用時又丟掉約一半的真實腫瘤。[(ref: main Table 2)](https://arxiv.org/html/2612.27097v1#S5.T2) [(ref: main §5.1)](https://arxiv.org/html/2612.27097v1#S5.SS1)
- **整張影像的分數認得掃描類型，認不太出發現** — 以全域 BiomedCLIP embedding 訓練的分類器分開真實發現與 wrong modality 的 AUROC 為 98.3，分開 absent finding 只有 84.2；Medical-SAM3 的 presence head 在每一類都接近隨機。[(ref: main Table 3)](https://arxiv.org/html/2612.27097v1#S5.T3) [(ref: main §5.2)](https://arxiv.org/html/2612.27097v1#S5.SS2)
- **LEGate 在四個模型上都是最低** — 缺席發現幻覺率降為 21.0%、6.7%、17.7%、23.7%（3.3×、4.8×、3.5×、3.8× 的降幅），wrong modality 降到至多 1.3%，Dice 平均只少 0.1–1.3 點；同編碼器、同資料、同 loss 的 global-feature abstention 在每個模型上都高出 6–11 點。原本沒有任何拒絕機制的 MedCLIP-SAMv2 由 89.6% 降到 23.7%，Dice −0.1。[(ref: main §5.1)](https://arxiv.org/html/2612.27097v1#S5.SS1)
- **差距主要來自分數能否共用一個門檻** — 不設門檻時兩個訓練閘門排序 absent finding 的能力接近（AUROC 93.4 對 92.2）；改成每個資料集在測試資料上各設 oracle 門檻時，LEGate 仍接受最少的缺席發現（25.7% 對 29.9%），而共用一個門檻讓 LEGate 多付 6.3 點、其他訓練閘門多付 7.8–10.6 點。[(ref: main Table 4)](https://arxiv.org/html/2612.27097v1#S5.T4) [(ref: main §5.2 One threshold)](https://arxiv.org/html/2612.27097v1#S5.SS2.SSS0.Px3)
- **優勢在病灶，不在器官** — 在六個發現／病灶資料集上，LEGate 把 Medical-SAM3 的缺席發現幻覺率由 61.6% 降到 26.6%（global-feature abstention 42.4%）；四個器官資料集上兩者相近（10.7% 對 13.1%，單次訓練）。要求保留約 97% 真實發現時，兩者為 30% 對 43%。[(ref: main §5.2 What the gate looks at)](https://arxiv.org/html/2612.27097v1#S5.SS2.SSS0.Px2)
- **消融** — 拿掉 null slot、只訓練定位時，缺席發現幻覺率仍有 58.0%；只在影像編碼後才加入提示的 late fusion 為 46.1%，且 wrong modality 留下 68.9%；同樣條件下門檻由提示預測（20.2%）優於由 global token 預測（30.7%）；附上外觀描述沒有再改善（22.4%）。[(ref: main Table 5)](https://arxiv.org/html/2612.27097v1#S5.T5) [(ref: main §5.3)](https://arxiv.org/html/2612.27097v1#S5.SS3)
- **穩健性** — 12 組模型 × 訓練次數中，LEGate 每組都低於 global-feature abstention（Medical-SAM3 上 21.0 ± 1.6% 對 29.7 ± 2.6%）；Medical-SAM3 上的降幅為 10.4 點，bootstrap 95% 區間 [8.4, 12.6]（單次訓練）。[(ref: main §5.3 Robustness)](https://arxiv.org/html/2612.27097v1#S5.SS3.SSS0.Px1)
- **被丟掉的真實發現** — Medical-SAM3 上 LEGate 在 11 個資料集中的 10 個保留 92–100% 的真實發現，最小三分之一的發現保留 91.4%；被移除者 61% 在沒有閘門時 Dice 就低於 0.2。例外是 RESC，兩個訓練閘門都只保留約 74%，作者歸因於共用門檻（視網膜水腫的存在分數整體偏低），Dice 由 45.8 降到 37.2。[(ref: main §5.1)](https://arxiv.org/html/2612.27097v1#S5.SS1) [(ref: main Table S14)](https://arxiv.org/html/2612.27097v1#S5.T14)
- **胸片的相近發現與錯側仍未解決** — 在共用門檻下，胸片 look-alike 與 wrong side 提示有或沒有 LEGate 都有 96–100% 被分割（Medical-SAM3：look-alike 100.0→96.2、wrong side 97.7→97.7）；乳房超音波的 look-alike 則由 93.8% 降到 30.0%。不設門檻時，LEGate 在 70.2% 的胸片左右對中讓真側得分較高（global-feature abstention 65.9%）。[(ref: main Table S9)](https://arxiv.org/html/2612.27097v1#S4.T9) [(ref: main Table 3)](https://arxiv.org/html/2612.27097v1#S5.T3)
- **外部資料集** — 三個新資料集上，LEGate 把 Medical-SAM3 的 wrong modality 幻覺率由其 presence head 的 65.1% 降到 4.6%，保留 85–89% 真實發現（門檻只用 20 張影像估計，所以低於 95%）；但 wrong modality 本來就是較容易的一類，BiomedCLIP patch 相似度也有 7.1%。同模態的缺席發現在新院所較難，LEGate 的 AUROC 為 74–93，並不優於 global-feature abstention；以 32 張當地標註影像微調後，OCT2017 的 AUROC 由 77.3 升到 91.2、幻覺率由 74.2% 降到 28.3%。[(ref: main §5.4)](https://arxiv.org/html/2612.27097v1#S5.SS4) [(ref: main Table S23)](https://arxiv.org/html/2612.27097v1#S8.T23)

## 限制

作者自述的限制：[(ref: main §6 Limitations)](https://arxiv.org/html/2612.27097v1#S6.SS0.SSS0.Px1)

- **只認得 30 種目標** — 閘門只涵蓋訓練資料中的 30 種目標類型，新類型需要標註影像（每個資料集 16 張有、16 張無已能改善）。
- **胸片仍是難題** — absent finding、look-alike 與 wrong side 在胸片上對所有閘門都難。
- **資料重疊** — BiomedParse 的訓練資料與部分來源資料集重疊。
- **只有 2D** — benchmark 是逐切片的 2D 設定，3D 分割模型的行為可能不同。
- **標籤來源** — 缺席標籤來自原資料集的專家標註，專家抽審 100 則全數確認。

另外值得注意：

- **單一 operating point 的取捨** — 共用門檻是作者刻意的設計（一份發現清單要跨掃描類型使用），代價是像 RESC 這種分數偏低的資料集被多丟真實發現；論文以資料集等權平均 95% 來定門檻，個別資料集的保留率需另看 Table S14。[(ref: main Table S14)](https://arxiv.org/html/2612.27097v1#S5.T14)
- **器官資料集的「缺席」** — 四個器官資料集的 absent finding 是器官不在切片中，與「病灶不存在」是不同的問題；作者也分開報告了兩類資料集的結果。[(ref: main §3 Data)](https://arxiv.org/html/2612.27097v1#S3.SS0.SSS0.Px3)
- **多數結果為單次訓練** — 只有 Table 2、3 與 global／LEGate 的比較有三次訓練，消融、逐資料集與外部資料的結果多為單次；外部門檻只由 20 張影像估計。[(ref: main §5 Implementation details)](https://arxiv.org/html/2612.27097v1#S5.SS0.SSS0.Px1) [(ref: main Table 6)](https://arxiv.org/html/2612.27097v1#S5.T6)
- **評估止於遮罩** — 結果都是遮罩層級的幻覺率與 Dice，沒有讀者研究，也沒有測試把閘門放進報告模板流程後對下游判讀的影響。
- **尚無程式** — 程式與權重在論文發表後才釋出。[(ref: main §S11 Release)](https://arxiv.org/html/2612.27097v1#S11)

## 與書庫其他文章的關係

LesionCompass 問的是文字提示分割模型有沒有用上提示中的病灶位置，本篇則問模型能不能認出提示中的目標根本不存在；兩篇都發現現成模型對提示中的關鍵資訊反應不足，並都把問題拆成只差一個條件的提示對照: [病灶位置寫進 CT 分割提示，四個可用模型有三個反而變差](2026-12-21-lesioncompass-ct-location-prompt-grounding.md)

文字引導分割那篇以刪改文字提示發現 BUSI、Kvasir-SEG 等 2D 基準的增益主要來自洩漏的病灶範圍詞；本篇使用部分相同的 2D 資料集，改為在目標不存在時給提示，顯示只在目標存在的影像上評估會漏掉另一種失效: [文字引導分割的增益：只留病灶範圍詞就拿回 84–98%](2026-11-12-extent-leakage-text-guided-segmentation.md)

## 實務的啟發

以下為本書庫的解讀，不是論文結論。

- **把缺席目標納入驗收** — 若打算用文字提示分割模型逐項查詢一份發現清單，論文的結果提示只在有目標的影像上量 Dice 並不足夠；MedAbsent 的四類缺席提示（同類掃描上的缺席、相近發現、錯側、錯部位）是可借用的驗收題型，其中胸片的錯側與相近發現是論文中所有閘門都還過不了的題型。
- **不要假設內建的存在機制有效** — 在這篇的設定下，Medical-SAM3 的 presence head 與 BiomedParse 的 existence test 在保留多數真實發現的門檻下都擋不住缺席提示；採用任何內建「無目標」訊號前，值得先在自己的資料上量它的 operating point。
- **外掛閘門是可評估的方向，尚非成品** — LEGate 只覆蓋 30 種目標、胸片相近發現與錯側仍幾乎全數放行、換院所後同模態缺席的辨識不比對照好，且程式尚未釋出；它較適合當作「把存在判斷與分割拆開」的設計參考，以及需在當地資料重新校準門檻的提醒，而不是可直接接上的安全機制。
- **報告門檻與保留率要一起看** — 論文以固定保留 95% 真實發現來比較各閘門；自行評估時同樣應固定保留率再比較幻覺率，並逐資料集檢查保留率，避免像 RESC 那樣被平均掩蓋的大量漏失。

## References

- `main` — Tina Khezresmaeilzadeh, Sajjad Ghiasvand, Ardalan Aryashad, Parsa Razmara, Seyedarmin Azizi. *Segmenting What Isn't There: Local Evidence Gating for Absent-Target Hallucination in Medical Segmentation*. arXiv:2612.27097v1, 2026. HTML：https://arxiv.org/html/2612.27097v1 ；用到的深鏈：[§1](https://arxiv.org/html/2612.27097v1#S1)、[§2 Presence prediction and abstention](https://arxiv.org/html/2612.27097v1#S2.SS0.SSS0.Px3)、[§3 Task and metrics](https://arxiv.org/html/2612.27097v1#S3.SS0.SSS0.Px1)、[§3 Operating point](https://arxiv.org/html/2612.27097v1#S3.SS0.SSS0.Px2)、[§3 Data](https://arxiv.org/html/2612.27097v1#S3.SS0.SSS0.Px3)、[§3 What MedAbsent adds](https://arxiv.org/html/2612.27097v1#S3.SS0.SSS0.Px4)、[§4](https://arxiv.org/html/2612.27097v1#S4)、[§4 Prompt-conditioned patch evidence](https://arxiv.org/html/2612.27097v1#S4.SS0.SSS0.Px2)、[§4 Presence score](https://arxiv.org/html/2612.27097v1#S4.SS0.SSS0.Px3)、[§4 Training with clinical negatives](https://arxiv.org/html/2612.27097v1#S4.SS0.SSS0.Px4)、[§4 Describing targets](https://arxiv.org/html/2612.27097v1#S4.SS0.SSS0.Px5)、[§5 Implementation details](https://arxiv.org/html/2612.27097v1#S5.SS0.SSS0.Px1)、[§5 Segmenters](https://arxiv.org/html/2612.27097v1#S5.SS0.SSS0.Px2)、[§5 Gates compared](https://arxiv.org/html/2612.27097v1#S5.SS0.SSS0.Px3)、[§5.1](https://arxiv.org/html/2612.27097v1#S5.SS1)、[§5.2](https://arxiv.org/html/2612.27097v1#S5.SS2)、[§5.2 What the gate looks at](https://arxiv.org/html/2612.27097v1#S5.SS2.SSS0.Px2)、[§5.2 One threshold](https://arxiv.org/html/2612.27097v1#S5.SS2.SSS0.Px3)、[§5.3](https://arxiv.org/html/2612.27097v1#S5.SS3)、[§5.3 Robustness](https://arxiv.org/html/2612.27097v1#S5.SS3.SSS0.Px1)、[§5.4](https://arxiv.org/html/2612.27097v1#S5.SS4)、[§6 Limitations](https://arxiv.org/html/2612.27097v1#S6.SS0.SSS0.Px1)、[LLM Usage Statement](https://arxiv.org/html/2612.27097v1#Sx1)、[Figure 2](https://arxiv.org/html/2612.27097v1#S4.F2)、[Table 1](https://arxiv.org/html/2612.27097v1#S3.T1)、[Table 2](https://arxiv.org/html/2612.27097v1#S5.T2)、[Table 3](https://arxiv.org/html/2612.27097v1#S5.T3)、[Table 4](https://arxiv.org/html/2612.27097v1#S5.T4)、[Table 5](https://arxiv.org/html/2612.27097v1#S5.T5)、[Table 6](https://arxiv.org/html/2612.27097v1#S5.T6)、[§S1 Wrong-modality prompts](https://arxiv.org/html/2612.27097v1#S1.SS0.SSS0.Px5)、[§S1 Wrong-side prompts](https://arxiv.org/html/2612.27097v1#S1.SS0.SSS0.Px6)、[§S1 Expert review](https://arxiv.org/html/2612.27097v1#S1.SS0.SSS0.Px8)、[Table S3](https://arxiv.org/html/2612.27097v1#S1.T3)、[Table S5](https://arxiv.org/html/2612.27097v1#S1.T5)、[Table S9](https://arxiv.org/html/2612.27097v1#S4.T9)、[Table S14](https://arxiv.org/html/2612.27097v1#S5.T14)、[Table S23](https://arxiv.org/html/2612.27097v1#S8.T23)、[Table S27](https://arxiv.org/html/2612.27097v1#S10.T27)、[§S11 Release](https://arxiv.org/html/2612.27097v1#S11)
- `abstract` — arXiv abstract page, 2612.27097v1：https://arxiv.org/abs/2612.27097v1 （PDF：https://arxiv.org/pdf/2612.27097v1 ；DOI：https://doi.org/10.48550/arXiv.2612.27097）

[Home](../) · [AI Papers](./)
