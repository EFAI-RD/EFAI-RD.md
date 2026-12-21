---
parent: AI Papers
nav_exclude: true
title: "只讀文字的 LLM 循引用配對病例影像：8.6 萬組、專家判九成吻合"
catalog_id: "arxiv:2611.31465"
editors:
  - "Clare"
refs:
  main:
    title: "A dataset of clinically similar image pairs from citation-linked case reports for medical image retrieval"
    url: "https://arxiv.org/abs/2611.31465"
  html:
    title: "A dataset of clinically similar image pairs from citation-linked case reports for medical image retrieval (arXiv HTML v1)"
    url: "https://arxiv.org/html/2611.31465v1"
  pdf:
    title: "A dataset of clinically similar image pairs from citation-linked case reports for medical image retrieval (arXiv PDF v1)"
    url: "https://arxiv.org/pdf/2611.31465v1"
  data:
    title: "PMC-PaIR: clinically similar medical image pairs from PubMed Central case reports (Zenodo; DOI listed in paper)"
    url: "https://doi.org/10.5281/zenodo.23439169"
  code:
    title: "pmc-pair-pipeline and pmc-pair-retrieval (GitHub; URLs listed in paper)"
    url: "https://github.com/GuyShmueli/pmc-pair-pipeline"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# 只讀文字的 LLM 循引用配對病例影像：8.6 萬組、專家判九成吻合

## 來源

- 團隊：以色列 The Hebrew University of Jerusalem School of Computer Science and Engineering（第一作者 Guy Shmueli；通訊作者 Tom Hope，另屬 Allen Institute for AI），以及德國 Keno K. Bressem（National Center for Tumor Diseases West、University Hospital Essen 的 Institute of Artificial Intelligence in Medicine 與放射科、Technical University of Munich 放射科），共 3 位作者。[(ref: html title block)](https://arxiv.org/html/2611.31465v1)
- 論文：*A dataset of clinically similar image pairs from citation-linked case reports for medical image retrieval*，arXiv 預印本，2026-11-23 提交（v1），分類 cs.CV（cross-list cs.CL、cs.IR），授權 CC BY 4.0。[(ref: main)](https://arxiv.org/abs/2611.31465)
- 識別碼：arXiv [2611.31465](https://arxiv.org/abs/2611.31465)；DOI [10.48550/arXiv.2611.31465](https://doi.org/10.48550/arXiv.2611.31465)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2611.31465v1)、[arXiv PDF v1](https://arxiv.org/pdf/2611.31465v1)。
- 資料與程式：論文寫明資料集 PMC-PaIR 放在 [Zenodo](https://doi.org/10.5281/zenodo.23439169)，建置流程與 prompt 在 [pmc-pair-pipeline](https://github.com/GuyShmueli/pmc-pair-pipeline)，BiomedCLIP 微調、檢索評估與切分檔在 [pmc-pair-retrieval](https://github.com/GuyShmueli/pmc-pair-retrieval)；本文未核對資料與程式內容。[(ref: main Data Availability)](https://arxiv.org/html/2611.31465v1#Sx6) [(ref: main Code Availability)](https://arxiv.org/html/2611.31465v1#Sx7)
- 研究性質：資料集論文（不是 pilot），配對流程已完整執行並公開。品質驗證包括 50 組病例對的流程對照、163 組影像配對的雙人審閱與 17 個查詢的放射科醫師審閱，比例都附 exact 95% 信賴區間；檢索實驗在 8,096 個測試查詢上以 cluster bootstrap 估計差值區間，並跑 3 個訓練 seed。檢索只評估 BiomedCLIP 一個模型的預訓練與微調版本，沒有比較其他檢索模型；人工審閱樣本小，也沒有評估臨床使用效益。[(ref: main Technical Validation)](https://arxiv.org/html/2611.31465v1#Sx4) [(ref: main Table 5)](https://arxiv.org/html/2611.31465v1#Sx4.T5)
- 證據邊界：本文數值以 arXiv HTML v1 正文與表格為準；Figure 4、Figure 5 中只以圖面呈現的各類別數值，本文只引用正文或圖說明寫的數字。

**編輯：** Clare

希伯來大學與德國 Essen 團隊讓只讀文字的 LLM 順著 PubMed Central 病例報告之間的引用關係，把兩篇報告裡 modality、解剖部位與異常類型相同的圖配成對，建出 56,013 篇報告、86,144 組配對的 PMC-PaIR；兩位審閱者判 90.2% 吻合，用它微調 BiomedCLIP 後，只用影像查詢的 Hit@10 從 21.5% 升到 28.3%。[(ref: main Abstract)](https://arxiv.org/abs/2611.31465) [(ref: main Table 5)](https://arxiv.org/html/2611.31465v1#Sx4.T5) [(ref: main Table 7)](https://arxiv.org/html/2611.31465v1#Sx4.T7)

## 流程

![PMC-PaIR 建置與檢索評估的示意圖，最上方標題為 PMC-PaIR: citation-guided image pairs (CHIPA), then BiomedCLIP retrieval。上排三個圓角框由左到右以深灰色實線箭頭相連：灰色「Case pairs」（PMC-Patients: one report cites the other；single-case articles only；159,388 candidate pairs；122,365 submitted (XML, captioned figure, case text, verified citation)）；淺藍色「CHIPA: four LLM calls (text only)」，框內四個白底藍框依序以箭頭相連：Stage 1 Citation-intent analysis（gpt-5.4-mini (medium)）、Stage 2 Question generation（gpt-5.4-nano (high)）、Stage 3 Question answering（gpt-5.4-nano (high)）、Stage 4 Image-pair proposal (captions)（gpt-5.4-mini (low)），下方斜體字 Levels: modality / organ system -> diagnostic category -> specific findings；淺綠色「Dataset」（93,113 proposed pairs -> 86,144 image pairs；86,893 images；56,013 case reports；labels: 12 modality, 20 anatomy, 40 diagnosis）。Dataset 以一支斜向深灰色箭頭連到下排左側淺綠色「Article-group split (seed 42)」（80 / 10 / 10 by 13,338 article groups；no pair or source article spans two splits；train 70,552 / val 8,245 / test 8,096 images；test candidates exclude images linked to the query only indirectly），再以箭頭連到淺橘色「BiomedCLIP fine-tuning」（i2i: image encoder, InfoNCE；(i+t)2i: text encoder + image blocks 9-12, image-image and image-text triplet losses, mined hard negatives；checkpoint by validation Recall@10），最後連到淺橘色「Evaluation」（8,096 test queries；Hit@k, Recall@k, MRR, median rank；cluster bootstrap over article groups；expert review of 163 pairs；radiologist review of top-5 (17 queries)）。](assets/pmc-pair-chipa-retrieval-overview.png)

*圖：本書庫依論文 Methods、Table 1、Table 6 與 Technical Validation 繪製的編輯示意圖，不含檢索成效數值。上排是配對建置：灰框為引用連結的病例對，淺藍框內四個白底藍框是 CHIPA 的四次 LLM 呼叫（各標所用模型與 reasoning effort），淺綠框為產出的資料集；下排是基準用法：淺綠框為以 article group 切分，兩個淺橘框為 BiomedCLIP 微調與評估。所有箭頭皆為深灰色實線。[(ref: main Methods)](https://arxiv.org/html/2611.31465v1#Sx2) [(ref: main Table 1)](https://arxiv.org/html/2611.31465v1#Sx2.T1) [(ref: main Table 6)](https://arxiv.org/html/2611.31465v1#Sx4.T6) [(ref: main Technical Validation)](https://arxiv.org/html/2611.31465v1#Sx4)*

## 背景／問題

Content-based medical image retrieval 是依與查詢影像的相似度排序影像；作者以 2004 年的一篇回顧與通訊作者 Hope 參與的 ACL 2026 Findings 研究為據，說明找到其他病人的相似影像可輔助診斷、教學與研究，從文獻檢索也能改善 VLM 的診斷預測。[(ref: main Background & Summary)](https://arxiv.org/html/2611.31465v1#Sx1) 本篇本身沒有評估檢索結果在臨床上的效益，它處理的是更前面的一步：訓練與評估這類系統，需要知道「哪些不同病人的影像在臨床上相似」。

作者指出既有資源的兩個缺口。第一，ROCOv2、MedICaT、PMC-15M、MultiCaRe 等 PubMed Central（PMC）圖片資料集，都只把每張圖連到它自己那篇文章的文字，沒有跨文章的圖對圖關係。第二，醫學影像檢索基準不是查詢數少（ImageCLEF 與 M3Retrieve 的影像檢索只有數十到數百個查詢），就是只涵蓋單一模態或部位（3D-MIR 為四個器官的 CT、RadIR 為胸片與胸部 CT）。[(ref: main Background & Summary)](https://arxiv.org/html/2611.31465v1#Sx1)

病例報告常是罕見或不典型的表現，同一院所很少有可比的病例，但散落在文獻裡。PMC-Patients 已把「一篇引用另一篇」的兩份病例報告連成相似病人，可是它不看引用的理由，也不連結兩篇的圖；作者舉例，一篇異位垂體腫瘤的報告引用一篇睪丸癌轉移的報告，只因兩篇都談到用 ChatGPT 寫病例報告。[(ref: main Background & Summary)](https://arxiv.org/html/2611.31465v1#Sx1) [(ref: main Image-pair annotation)](https://arxiv.org/html/2611.31465v1#Sx2.SSx3) 單憑引用無法知道哪兩張圖對應，因為一篇報告的圖可能是主病、併發症、合併症或治療後結果。

## 方法摘要

- **相似的定義** — 兩張來自不同報告的放射、核醫或眼科影像，若共享成像 modality、解剖區域與異常類型（例如膿瘍、動脈瘤），即為 clinically similar 的 positive pair；檢視角度、切面、序列、左右側、急慢性、嚴重度不影響配對。[(ref: main Background & Summary)](https://arxiv.org/html/2611.31465v1#Sx1) [(ref: main Image-pair annotation)](https://arxiv.org/html/2611.31465v1#Sx2.SSx3)
- **候選來源** — 以 PMC-Patients 的引用連結為病例對（case pair），只保留每篇只報告一位病人的文章，以免圖片歸屬錯誤。[(ref: main Selection of case pairs)](https://arxiv.org/html/2611.31465v1#Sx2.SSx1)
- **CHIPA** — citation-guided hierarchical image-pair annotation：每個病例對依序呼叫 LLM 四次，先判讀引用意圖，再從 modality／器官系統、診斷類別到具體發現三層產生比較問題並作答，最後只看兩篇的圖說提出配對。LLM 全程只讀文字，配對因此不依賴任何影像模型。[(ref: main Image-pair annotation)](https://arxiv.org/html/2611.31465v1#Sx2.SSx3)
- **產出** — 86,144 組 positive pair（86,893 張圖、56,013 篇報告），每組附共享的 modality、anatomy、diagnosis 描述；再對應出 12 類 modality、20 類 anatomy、40 類 diagnosis 的影像層級標籤。[(ref: main Data Records)](https://arxiv.org/html/2611.31465v1#Sx3)
- **基準用法** — 以「文章群組」切分訓練／驗證／測試，微調 BiomedCLIP，評估只用影像查詢（i2i）與影像加一句描述查詢（(i+t)2i）兩種檢索。[(ref: main Benchmark partitions)](https://arxiv.org/html/2611.31465v1#Sx2.SSx6) [(ref: main Image retrieval)](https://arxiv.org/html/2611.31465v1#Sx4.SSx5)

## 方法詳解

- **病例對篩選** — 病例來自兩版 PMC-Patients：已發表的 167,034 例（至 2022 年 1 月），以及作者用公開建置程式從 2026 年 3 月下載的 PMC Open Access Subset 重建的 319,939 例（至 2026 年 2 月）；重建版只補入至少含一個新病例的病例對。排除沒有候選病例對的病例後，剩 138,103 例、159,388 個候選病例對。[(ref: main Selection of case pairs)](https://arxiv.org/html/2611.31465v1#Sx2.SSx1) [(ref: main Table 1)](https://arxiv.org/html/2611.31465v1#Sx2.T1)
- **圖片與引用證據** — 從全文 XML 取得每張圖與圖說；以白色背景比例與 Tesseract OCR 偵測到的文字量去除示意圖與文字為主的圖，門檻寫在建置程式中。病例描述取自「Case presentation」等章節。引用連結依 DOI、PMID、PMCID 依序比對兩篇的參考文獻清單，以標題子字串為備援；引用上下文取 `<xref>` 指向該文獻的段落與表格列。[(ref: main Figures, case descriptions and citation evidence)](https://arxiv.org/html/2611.31465v1#Sx2.SSx2)
- **送標條件** — 兩篇的全文 XML 與圖檔都在、各至少有一張留下且有圖說的圖、都有病例描述、引用連結已確認，159,388 個候選中有 122,365 個送進 CHIPA。[(ref: main Table 1)](https://arxiv.org/html/2611.31465v1#Sx2.T1)
- **Stage 1：citation-intent analysis** — 輸入兩篇的標題、摘要與引用上下文，輸出引用理由、兩位病人可能的相似處與一到兩句說明；模型為 gpt-5.4-mini（reasoning effort medium）。[(ref: main CHIPA prompts)](https://arxiv.org/html/2611.31465v1#Sx2.SSx8) [(ref: main Table 1)](https://arxiv.org/html/2611.31465v1#Sx2.T1)
- **Stage 2–3：分層問答** — 讀兩份病例描述與 Stage 1 輸出，在 modality／器官系統、診斷類別與病程、具體影像與臨床發現三層各產生約三個比較問題；另一次呼叫只依病例描述，以 Yes、No、Partial、Unclear 加簡短理由作答。兩者都用 gpt-5.4-nano（high）。問答提供圖說可能缺少的臨床脈絡。[(ref: main Image-pair annotation)](https://arxiv.org/html/2611.31465v1#Sx2.SSx3) [(ref: main Table 1)](https://arxiv.org/html/2611.31465v1#Sx2.T1)
- **Stage 4：image-pair proposal** — 讀問答與兩篇以圖片 ID 為鍵的圖說，逐一考慮每個跨文章組合，以 JSON 回傳 modality 與同一解剖區域內異常類型相同的組合，附共享的 modality、anatomy、diagnosis 描述；prompt 只允許放射、核醫與眼科影像，排除臨床照片、病理、內視鏡、心電圖與示意圖。模型為 gpt-5.4-mini（low）。四個 stage 的 prompt 全文附在論文 Methods 末。[(ref: main CHIPA prompts)](https://arxiv.org/html/2611.31465v1#Sx2.SSx8)
- **後處理** — 解析模型輸出得 93,113 組提議；去除無效 ID 或缺圖、獸醫病例報告（關鍵字規則，事後移除 534 個病例對）與重複配對後剩 86,144 組。過濾後的 121,831 個病例對中，48,331 個（39.7%）至少產生一組配對。[(ref: main Post-processing)](https://arxiv.org/html/2611.31465v1#Sx2.SSx4)
- **影像層級標籤** — 以正規表示式規則把配對描述對應到受控詞彙（例如 hepatic abscess 與 liver abscess 都歸 infection_or_abscess；tumor、mass 與 unspecified lesion 都歸 mass_or_lesion，不分良惡性），規則也處理否定與已緩解。一張圖的標籤取所有含它的配對之聯集，因此多面板圖的不同標籤可能分別來自不同面板。唯一直接從圖說指派的是 nuclear_medicine：3,068 張中有 873 張只靠圖說得到此標籤。[(ref: main Image-level labels)](https://arxiv.org/html/2611.31465v1#Sx2.SSx5)
- **切分** — 把圖當節點、配對當邊，連通元件再依共同來源文章合併為 13,338 個 article group；以 seed 42 打亂後按群組數 80:10:10 切分，任何配對與來源文章都不跨兩個切分。[(ref: main Benchmark partitions)](https://arxiv.org/html/2611.31465v1#Sx2.SSx6)
- **檢索設定** — 每張測試圖當一次查詢，候選為其他測試圖，但排除只透過其他配對間接相連的圖（可能也相關）。每張圖縮放到短邊 224 像素，在長邊的頭、中、尾各取一個 224×224 crop，三個 embedding 取平均。i2i 以影像 cosine similarity 排序；(i+t)2i 另附查詢圖所有配對的描述，以模板「{diagnosis} in the {anatomy} on {modality}.」組成句子，排序分數為影像相似度加上候選圖與各描述相似度的平均。[(ref: main Image retrieval)](https://arxiv.org/html/2611.31465v1#Sx4.SSx5)
- **微調** — i2i 微調影像編碼器全部 12 個 block（layer-wise learning-rate decay 0.75），以 InfoNCE（temperature 0.10）訓練，批次內其他非相連圖為負例；(i+t)2i 微調文字編碼器與影像編碼器第 9–12 個 block，用影像－影像（權重 0.3）與雙向影像－文字（權重 0.6）兩個 triplet-ranking loss，批次加入預訓練 BiomedCLIP 判為相似、但屬不同連通元件與不同來源文章的 hard negative。兩者都以驗證 Recall@10 選 checkpoint。[(ref: main Table 6)](https://arxiv.org/html/2611.31465v1#Sx4.T6)
- **指標** — Hit@k 為前 k 名至少含一個 positive 的查詢比例；Recall@k 為每個查詢的 positive 在前 k 名中被找到的平均比例；MRR 為第一個 positive 名次倒數的平均，每個查詢等權。微調與預訓練的差值以重抽整個測試 article group 5,000 次的 cluster bootstrap 估 95% 信賴區間。這些指標衡量的是找回「已標註的 positive」，不是找回所有臨床相似的影像。[(ref: main Image retrieval)](https://arxiv.org/html/2611.31465v1#Sx4.SSx5)
- **論文未交代** — 濾除示意圖與文字圖的白色背景與 OCR 門檻只放在程式中，正文沒有寫出數值。
- **論文未交代** — CHIPA 只執行一次，沒有報告同一病例對重跑時配對結果的一致性，也沒有報告 LLM 呼叫的總成本與耗時。
- **論文未交代** — 整個資料集的召回率無法估計：CHIPA 與 single-step 的比較只算兩者提議過的配對（relative recall），沒有提議過的真實配對不在分母內。
- **論文未交代** — 檢索實驗只用 BiomedCLIP，沒有說明為何不比較其他醫學圖文或影像編碼器。

## 資料與實驗

**建置流程各步數量（Table 1）**

| 步驟 | 數量 |
|---|---|
| 選入病例 | 138,103 |
| 候選病例對 | 159,388 |
| 排除：全文 XML 或圖檔不可得 | 2,669 |
| 排除：有一方沒有留下且有圖說的圖 | 31,969 |
| 排除：有一方沒有病例描述 | 353 |
| 排除：引用連結未確認 | 2,032 |
| 送進 CHIPA 的病例對 | 122,365 |
| 提議的影像配對 | 93,113 |
| 獸醫報告過濾移除的病例對 | 534 |
| 公開的病例對引用紀錄 | 121,831 |
| 公開的影像配對 | 86,144 |

[(ref: main Table 1)](https://arxiv.org/html/2611.31465v1#Sx2.T1)

**資料組成（Table 4，百分比相對 86,893 張圖；出版年相對 56,013 篇文章）**

| 項目 | 類別 | 數量（%） |
|---|---|---|
| Modality 標籤 | CT | 40,327（46.4） |
| | MRI | 20,104（23.1） |
| | Radiography | 13,459（15.5） |
| Anatomy 標籤 | Thorax/respiratory | 12,851（14.8） |
| | Musculoskeletal | 12,127（14.0） |
| | Vasculature | 11,827（13.6） |
| Diagnosis 標籤 | Mass/lesion | 27,277（31.4） |
| | Infection/abscess | 8,361（9.6） |
| | Inflammatory/autoimmune | 6,623（7.6） |
| 每張圖的配對數 | 1 | 47,002（54.1） |
| | 2 | 20,173（23.2） |
| | 3–5 | 16,364（18.8） |
| | ≥ 6 | 3,354（3.9） |
| 來源文章出版年 | 2010–2019 | 20,636（36.8） |
| | 2020–2026 | 33,916（60.6） |

[(ref: main Table 4)](https://arxiv.org/html/2611.31465v1#Sx3.T4)

切分後訓練／驗證／測試為 70,552／8,245／8,096 張圖、70,262／8,034／7,848 組配對，測試圖來自 5,255 篇文章。公開檔案含 86,825 張圖，另 68 張因授權未確認、禁止衍生或待隱私審查而未散布（其中 5 張在測試集）。[(ref: main Benchmark partitions)](https://arxiv.org/html/2611.31465v1#Sx2.SSx6) [(ref: main Data Records)](https://arxiv.org/html/2611.31465v1#Sx3)

**人工驗證（Table 5，括號內為 exact 95% CI）**

| 檢查 | 樣本 | 結果 |
|---|---|---|
| Citation-intent analyses | 隨機 25 個病例對 | Supported 22（88.0%；68.8–97.5）；partly supported 2（8.0%）；not supported 1（4.0%） |
| CHIPA vs. single-step | 隨機 50 個病例對；兩種流程提議的全部 29 組配對 | CHIPA：precision 25/25（100.0%；86.3–100.0），relative recall 25/27（92.6%；75.7–99.1）。Single-step：precision 12/14（85.7%；57.2–98.2），relative recall 12/27（44.4%；25.5–64.7） |
| 影像配對 | 隨機 163 組；兩位獨立審閱者後共識 | Yes 147（90.2%；84.5–94.3）；Borderline 6（3.7%）；No 10（6.1%）；共識前 Cohen's κ = 0.70 |
| 影像層級標籤 | 上述配對中的 320 張圖 | Yes 299（93.4%；90.1–95.9）；Borderline 1（0.3%）；No 20（6.3%） |
| 微調 (i+t)2i 的前 5 名 | 隨機 17 個含心臟或血管標籤的 CT 測試查詢；1 位專科放射科醫師 | Hit@5：modality 17/17、anatomy 17/17、diagnosis 12/17（70.6%；44.0–89.7）、三者皆符 11/17（64.7%；38.3–85.8） |

[(ref: main Table 5)](https://arxiv.org/html/2611.31465v1#Sx4.T5)

**檢索結果（Table 7，8,096 個測試查詢；差值為微調減預訓練，95% CI 來自 article group cluster bootstrap）**

| 設定 | 指標 | Pretrained | Fine-tuned | Difference（95% CI） |
|---|---|---|---|---|
| i2i | Recall@10 (%) | 14.62 | 20.15 | 5.53（4.61 to 6.55） |
| i2i | Hit@10 (%) | 21.47 | 28.31 | 6.84（5.73 to 8.09） |
| i2i | MRR | 0.111 | 0.143 | 0.033（0.027 to 0.039） |
| i2i | Median rank | 65 | 37 | – |
| (i+t)2i | Recall@10 (%) | 20.53 | 31.62 | 11.09（9.89 to 12.38） |
| (i+t)2i | Hit@10 (%) | 29.68 | 42.98 | 13.30（12.07 to 14.66） |
| (i+t)2i | MRR | 0.154 | 0.220 | 0.065（0.057 to 0.075） |
| (i+t)2i | Median rank | 34 | 15 | – |

[(ref: main Table 7)](https://arxiv.org/html/2611.31465v1#Sx4.T7)

## 結果

- **分層問答讓配對多一倍、沒有錯配** — 在 50 個隨機病例對上，兩種流程共提議 29 組不同配對、27 組正確；CHIPA 提出其中 25 組且沒有錯誤配對，直接讀兩篇全文 XML 的 single-step 基線（同模型、同 reasoning effort）只提出 12 組正確與 2 組錯誤。改用 o4-mini 時結果相近。[(ref: main CHIPA versus single-step)](https://arxiv.org/html/2611.31465v1#Sx4.SSx2)
- **錯配集中在 modality 與部位，不在診斷** — 163 組配對經醫學物理師與住院醫師共識後，147 組（90.2%）整體吻合、6 組 borderline、10 組不吻合；10 組不吻合中 4 組是 modality、6 組是解剖部位，診斷吻合 156 組（95.7%）、沒有一組被判診斷不符。共識前兩人整體評分一致 151 組（92.6%）。[(ref: main Expert review)](https://arxiv.org/html/2611.31465v1#Sx4.SSx3)
- **標籤錯誤多半發生在對應規則** — 320 張圖的標籤整體正確 299 張（93.4%）；modality、anatomy、diagnosis 分別正確 98.1%、95.9%、98.1%。20 個錯誤中 12 個出在把描述對應到類別的規則，7 個繼承自配對描述，1 個兩者皆有。[(ref: main Review of labels)](https://arxiv.org/html/2611.31465v1#Sx4.SSx4)
- **微調改善所有指標，附文字的查詢改善更多** — i2i 的 Hit@10 從 21.5% 升到 28.3%、第一個 positive 的名次中位數從 65 降到 37；(i+t)2i 的 Hit@10 從 29.7% 升到 43.0%。三個訓練 seed 的測試 Recall@10 為 i2i 20.11 ± 0.07%、(i+t)2i 31.57 ± 0.04%。[(ref: main Retrieval results)](https://arxiv.org/html/2611.31465v1#Sx4.SSx5) [(ref: main Table 7)](https://arxiv.org/html/2611.31465v1#Sx4.T7)
- **各類別都有增益，但區間未校正多重比較** — 在 44 個至少 140 個查詢、來自至少 20 個 article group 的 modality、anatomy、diagnosis 類別中，兩種任務的 Hit@10 都上升；95% CI 不含 0 的類別 i2i 為 40 個、(i+t)2i 為 44 個。作者註明這些區間沒有針對多重比較調整。[(ref: main Retrieval results)](https://arxiv.org/html/2611.31465v1#Sx4.SSx5) [(ref: main Figure 5)](https://arxiv.org/html/2611.31465v1#Sx4.F5)
- **放射科醫師看前 5 名：診斷相符 12/17** — 一位 9 年經驗的專科放射科醫師（本文作者之一）審閱 17 個心臟或血管 CT 查詢的前 5 名，不論候選是否為標註 positive：modality 與部位全數有相符，診斷相符 12 個（70.6%）、三者都相符 11 個（64.7%）。[(ref: main Radiologist review)](https://arxiv.org/html/2611.31465v1#Sx4.SSx6)
- **示例** — Figure 2 的脾動脈瘤 CT 查詢，唯一的 positive 在 7,844 個候選中由預訓練模型的第 29 名移到微調後第 1 名；作者註明此例是為說明而挑選。[(ref: main Figure 2)](https://arxiv.org/html/2611.31465v1#Sx1.F2)

## 限制

- **只有 positive，沒有 negative** — 資料集只列 positive pair，未列出的配對是「未標註」而非「不相似」；評估指標因此只衡量找回已標註 positive 的能力，前 10 名裡其他臨床相似的影像不會被計分。作者建議訓練時排除間接相連的圖，或明確處理 false negative。[(ref: main Usage Notes)](https://arxiv.org/html/2611.31465v1#Sx5) [(ref: main Image retrieval)](https://arxiv.org/html/2611.31465v1#Sx4.SSx5)
- **同 modality 才算配對** — 依定義，配對兩圖必須同一 modality，同一種病灶的 CT 與 MRI 不會被配在一起。[(ref: main Usage Notes)](https://arxiv.org/html/2611.31465v1#Sx5)
- **標籤粒度與整張圖** — 共享影像層級標籤只代表較粗的相似（同為 CT、胸部、mass/lesion 的兩張圖可能是不相關的異常）；標籤描述整張可能多面板的圖，圖上也常有作者加的箭頭與字母。[(ref: main Usage Notes)](https://arxiv.org/html/2611.31465v1#Sx5)
- **可能的預訓練重疊** — BiomedCLIP 等以 PMC 圖文預訓練的模型，可能在預訓練時看過 PMC-PaIR 的影像。[(ref: main Usage Notes)](https://arxiv.org/html/2611.31465v1#Sx5)
- **(i+t)2i 的文字來自標註本身** — 查詢附帶的描述是由該查詢圖的配對描述以模板產生，作者說明這個任務評估的是「查詢時已有發現描述」的情境；實際使用者自己輸入的描述不一定這麼貼近標註。[(ref: main Image retrieval)](https://arxiv.org/html/2611.31465v1#Sx4.SSx5)
- **人工審閱規模小** — 配對審閱 163 組、流程對照 50 個病例對、放射科醫師審閱 17 個查詢且限於心臟與血管 CT（配合審閱者的次專科），信賴區間偏寬，例如 single-step 的 relative recall 為 25.5–64.7%。[(ref: main Table 5)](https://arxiv.org/html/2611.31465v1#Sx4.T5)
- **依賴商用 LLM** — 四個 stage 都用 OpenAI 模型；擴充資料集需要相同等級模型的 API。公開的流程程式會在標註前就套用獸醫報告過濾，與論文建置時事後過濾的順序不同。[(ref: main Usage Notes)](https://arxiv.org/html/2611.31465v1#Sx5)
- **來源偏向罕見與不典型** — 病例報告多因表現罕見或診斷困難而發表；60.6% 的來源文章在 2020 年以後。資料分布不等於院內日常影像。[(ref: main Background & Summary)](https://arxiv.org/html/2611.31465v1#Sx1) [(ref: main Table 4)](https://arxiv.org/html/2611.31465v1#Sx3.T4)
- **重算數值會略有差異** — 論文報告值含 5 張未散布的測試圖；用公開檔案時程式評估 8,088 個查詢，指標會與論文略有不同。[(ref: main Usage Notes)](https://arxiv.org/html/2611.31465v1#Sx5)

## 與書庫其他文章的關係

該研究把 BioMedCLIP 檢索到的相似病例報告直接放進胸片 VLM 的 prompt，量到模型會抄入別人的發現；本篇提供的是檢索這一步本身的跨模態、跨疾病訓練與評估資料，並顯示微調後只用影像查詢的 Hit@10 仍只有 28.3%: [相似病例報告進了 prompt，胸片 VLM 會抄進別人的發現](2026-10-02-rag-induced-hallucination-cxr-report.md)

兩篇都以對比學習微調 BiomedCLIP，也都要處理「同一批次裡其實相似的樣本被當成負例」：BERD-CLIP 以相同描述合併正例，本篇則在訓練與評估時排除與錨點間接相連的影像: [支氣管鏡報告當監督：5% 標籤就贏過全標籤的 DINOv2](2026-10-29-berd-clip-report-supervised-bronchoscopy.md)

兩則都把引用關係當成可用的結構，方向則相反：本篇順著引用找出可配對的病例影像以產生訓練資料，該則則是逆著引用回查它到底撇不撇得住那句話。同一個引用圖在兩則裡分別被當成資料來源與查證對象: [每個數字都點得回原頁：Antigravity 文獻技能解密](../industry-watch/2026-12-21-deepmind-antigravity-literature-curation-citation-check.md)

## 實務的啟發

- **文獻引用可以當作弱配對訊號，但要先問「為什麼引用」** — CHIPA 先判讀引用意圖、再分層比較兩個病例，比直接讀全文配對多找回一倍正確配對且沒有錯配；這個「先判斷關係、再配對」的分段設計，可借用到從報告或病歷文字建立影像配對的工作，但要像本篇一樣以人工抽樣核對精確度。
- **切分要以來源文章或病人群組為單位** — 本篇把相連的圖與同篇文章的圖合併成 article group 再切分，確保沒有配對跨越訓練與測試；以文獻圖片建立的資料集若只按圖片隨機切分，容易把同一病例的圖同時放進兩邊。
- **把「未標註」當成未知，而不是負例** — 只有 positive 的資料集在對比學習與評估時都要處理 false negative；本篇的作法是排除間接相連的圖，評估數字也只代表找回已標註 positive 的比例。
- **檢索品質要先量，再接到生成模型** — 微調後 i2i 的 Hit@10 為 28.3%、(i+t)2i 為 43.0%，代表多數只用影像的查詢在前 10 名找不到已標註的 positive；要把相似病例檢索接進 VLM 的 prompt 之前，這是需要在自己資料上先驗證的環節，不是可以直接沿用的元件。

## References

- `main` — Shmueli G, Bressem KK, Hope T. *A dataset of clinically similar image pairs from citation-linked case reports for medical image retrieval*. arXiv:2611.31465v1, 2026. [https://arxiv.org/abs/2611.31465](https://arxiv.org/abs/2611.31465)
  - 深鏈：[Background & Summary](https://arxiv.org/html/2611.31465v1#Sx1)、[Figure 2](https://arxiv.org/html/2611.31465v1#Sx1.F2)、[Methods](https://arxiv.org/html/2611.31465v1#Sx2)、[Selection of case pairs](https://arxiv.org/html/2611.31465v1#Sx2.SSx1)、[Figures, case descriptions and citation evidence](https://arxiv.org/html/2611.31465v1#Sx2.SSx2)、[Table 1](https://arxiv.org/html/2611.31465v1#Sx2.T1)、[Image-pair annotation with CHIPA](https://arxiv.org/html/2611.31465v1#Sx2.SSx3)、[Post-processing](https://arxiv.org/html/2611.31465v1#Sx2.SSx4)、[Image-level labels](https://arxiv.org/html/2611.31465v1#Sx2.SSx5)、[Benchmark partitions](https://arxiv.org/html/2611.31465v1#Sx2.SSx6)、[CHIPA prompts](https://arxiv.org/html/2611.31465v1#Sx2.SSx8)、[Data Records](https://arxiv.org/html/2611.31465v1#Sx3)、[Table 4](https://arxiv.org/html/2611.31465v1#Sx3.T4)、[Technical Validation](https://arxiv.org/html/2611.31465v1#Sx4)、[Table 5](https://arxiv.org/html/2611.31465v1#Sx4.T5)、[CHIPA versus single-step annotation](https://arxiv.org/html/2611.31465v1#Sx4.SSx2)、[Expert review of image pairs](https://arxiv.org/html/2611.31465v1#Sx4.SSx3)、[Review of image-level labels](https://arxiv.org/html/2611.31465v1#Sx4.SSx4)、[Image retrieval with the benchmark partitions](https://arxiv.org/html/2611.31465v1#Sx4.SSx5)、[Table 6](https://arxiv.org/html/2611.31465v1#Sx4.T6)、[Table 7](https://arxiv.org/html/2611.31465v1#Sx4.T7)、[Figure 5](https://arxiv.org/html/2611.31465v1#Sx4.F5)、[Radiologist review of retrieved images](https://arxiv.org/html/2611.31465v1#Sx4.SSx6)、[Usage Notes](https://arxiv.org/html/2611.31465v1#Sx5)、[Data Availability](https://arxiv.org/html/2611.31465v1#Sx6)、[Code Availability](https://arxiv.org/html/2611.31465v1#Sx7)
- `html` — arXiv HTML v1 全文（作者與單位以標題區塊為準）. [https://arxiv.org/html/2611.31465v1](https://arxiv.org/html/2611.31465v1)
- `pdf` — arXiv PDF v1 全文. [https://arxiv.org/pdf/2611.31465v1](https://arxiv.org/pdf/2611.31465v1)
- `data` — PMC-PaIR 資料集（論文所列 Zenodo DOI）. [https://doi.org/10.5281/zenodo.23439169](https://doi.org/10.5281/zenodo.23439169)
- `code` — 建置流程 [pmc-pair-pipeline](https://github.com/GuyShmueli/pmc-pair-pipeline)；檢索與評估 [pmc-pair-retrieval](https://github.com/GuyShmueli/pmc-pair-retrieval)（論文所列網址）。

[Home](../) · [AI Papers](./)
