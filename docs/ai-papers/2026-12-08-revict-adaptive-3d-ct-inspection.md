---
parent: AI Papers
nav_exclude: true
title: "CT VLM 推理中回頭細看局部：結節 AUROC 0.949 勝 0.808"
catalog_id: "arxiv:2612.06672"
editors:
  - "Clare"
refs:
  main:
    title: "CT Reasoning with Fewer Visual Tokens through Adaptive 3D Inspection"
    url: "https://arxiv.org/html/2612.06672v1"
  abs:
    title: "arXiv abstract page: 2612.06672v1"
    url: "https://arxiv.org/abs/2612.06672v1"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# CT VLM 推理中回頭細看局部：結節 AUROC 0.949 勝 0.808

## 來源

- 團隊：Zhipeng Tang、Wuao Liu、Benlu Wang、Jiaqing Yu、Juncheng Huang、Chin Siang Ong、Hong Yu、Zonghai Yao、Erik Learned-Miller。論文列出的單位為 University of Massachusetts Amherst（Tang、Liu、Wang、Learned-Miller）、University of Massachusetts Lowell（Yu、Yao）、Qingdao University、National University of Singapore 與 Yale University。[(ref: main title block)](https://arxiv.org/html/2612.06672v1) [(ref: abstract)](https://arxiv.org/abs/2612.06672v1)
- 論文：*CT Reasoning with Fewer Visual Tokens through Adaptive 3D Inspection*，arXiv:2612.06672v1（cs.CV；eess.IV），2026-12-04 提交，目前只有 v1；作者註記 11 頁、3 張圖、4 張表，未列發表場合；授權為 arXiv 非專屬散布授權 1.0。[(ref: abstract)](https://arxiv.org/abs/2612.06672v1)
- 識別碼：arXiv [2612.06672](https://arxiv.org/abs/2612.06672v1)；DOI [10.48550/arXiv.2612.06672](https://doi.org/10.48550/arXiv.2612.06672)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.06672v1)、[PDF v1](https://arxiv.org/pdf/2612.06672v1)。
- 程式與權重：論文沒有提供程式、權重或訓練資料的連結，也沒有寫明是否釋出。
- 研究性質：完整的方法研究，不是 pilot。核心方法 ReViCT 已實作並在三個公開資料集與一個肝臟資料集上評估，與 Table 1 的 14 列 VLM（9 個釋出版、5 個以同批題目微調的版本）及兩個結節偵測工具比較，另有空白體積、隨機位置等對照實驗；但只有單次訓練結果，主表沒有區間，測試集的題數與病例數未列出，所有評估都是問答題，沒有讀者研究或報告生成。[(ref: main §4)](https://arxiv.org/html/2612.06672v1#S4)
- 證據邊界：本文數值以 arXiv v1 HTML 版正文與 Table 1–4 為準；論文圖 2、圖 3 中各點的數值只引用正文寫出的部分。論文的 Table 1 與 Table 2 對 ReViCT 列出兩組略有不同的分數，本文分別標明出處，不合併。

**編輯：** Clare

ReViCT 讓 CT VLM 先以 4 mm 粗讀整個掃描，推理中再回到原始 CT 以 1 mm 取樣選定的局部，在 LIDC-IDRI 的區域結節判斷上達到 AUROC 0.949，比較的 VLM 中最好的是 0.808，視覺 token 則從整卷編碼的 13,824 降到 3,456。[(ref: abstract)](https://arxiv.org/abs/2612.06672v1) [(ref: main Table 1)](https://arxiv.org/html/2612.06672v1#S4.T1)

## 流程

![左右兩個面板。左側面板標題「(a) ReViCT：先粗讀整個 CT，推理中再回原始 CT 看局部」，由實線圓角框與實線箭頭組成：左上灰色框「原始 CT 體積 V（保留供之後取樣）」以箭頭指向右邊淺藍色框「全域體積 V0：384 mm 立方視野，4 mm 等向取樣 → 1,728 個 visual tokens」；藍框向下指向淺黃色框「語言模型推理（NV-Reason-CT：Primus 3D encoder + Qwen3.5-4B）產生〈LOOK〉token」；黃框向下指向淺橘色框「selection head：〈LOOK〉的 hidden state 對每個全域格子打分 → 取 top-k 格，外框中心 c_t」；此框向左指向另一個淺橘色框「局部體積 V_t：96 mm 立方，1 mm 等向，自原始 V 取樣 → 1,728 個 tokens」，灰色原始 CT 框也以向下箭頭指向這個局部體積框；局部體積框向下指向底部淺綠色寬框「把 [〈LOOK〉, Z_t, 觀察 o_t] 接回推理脈絡；可再看下一處，或輸出答案」；右緣一條灰色虛線箭頭由綠框高度向上指回黃框高度，旁註「再看」。右側面板標題「(b) 論文 Table 3：局部體積的位置與內容」，縱軸「Regional Presence AUROC」刻度 0.4–1.0，灰色虛線水平線標示 0.5；六組直條由左至右為「題目給定區域中心」「ReViCT 自選位置」「空白局部體積」「隨機位置」「NV-FT（2 mm 整卷）」「Global-only（4 mm）」，每組左邊藍色為 LIDC-IDRI：0.948、0.935、0.691、0.587、0.872、0.687；右邊橘色為 ReXGroundingCT（結節）：0.872、0.852、0.715、0.656、0.802、0.720，每根直條上方標數值。](assets/revict-adaptive-3d-inspection.png)

*圖：本書庫依論文 [§3.1–§3.2](https://arxiv.org/html/2612.06672v1#S3) 與 [§4.1](https://arxiv.org/html/2612.06672v1#S4.SS1) 重繪的流程（左），右側數值取自論文 [Table 3](https://arxiv.org/html/2612.06672v1#S4.T3)。左圖實線箭頭是一次 inspection 的資料流，右緣虛線箭頭表示模型可重複這個步驟；右圖縱軸由 0.4 起算。把局部體積換成空白，或放到同一側肺的隨機位置，AUROC 就掉回不看局部（Global-only）的水準或更低。[(ref: main §4.3.2)](https://arxiv.org/html/2612.06672v1#S4.SS3.SSS2) [(ref: main §4.3.3)](https://arxiv.org/html/2612.06672v1#S4.SS3.SSS3)*

## 背景／問題

一份 CT 有數百張軸向切片，臨床上重要的異常可能只佔體積的一小部分。作者指出，原生 3D 的 CT VLM 把整個體積一次編碼成 visual tokens：粗取樣省 token 但可能看不到小病灶，細取樣保留細節但 token 數暴增——保留空間 token 的模型，每軸體素間距減半，token 數就變成八倍。[(ref: main §1)](https://arxiv.org/html/2612.06672v1#S1)

第二個問題是，一次編碼的模型在推理開始前就固定了視覺輸入，推理中無法回頭看更細的地方。已有的「推理中再看一眼」方法多半在 2D 上做：裁切切片再重新編碼，或像 UniReason-Med 那樣裁切降採樣後的切片序列。作者認為 2D 裁切看不到發現在相鄰切片間如何延伸，而在 3D 中還沒有方法能聚焦選定區域並同時取得更細的細節。[(ref: main §1)](https://arxiv.org/html/2612.06672v1#S1) [(ref: main §2)](https://arxiv.org/html/2612.06672v1#S2)

設計動機來自放射科判讀的研究：讀片者先整體瀏覽找可疑區域、再仔細檢視（global–focal 策略），而 satisfaction-of-search 研究強調找到一個異常後仍要繼續看。這是作者引用的閱片行為文獻，用來說明設計理由；論文沒有驗證 ReViCT 的檢視位置是否與放射科醫師相符。[(ref: main §1)](https://arxiv.org/html/2612.06672v1#S1)

## 方法摘要

- **全域體積** — 以 384 mm 立方視野、4 mm 等向取樣整個 CT，編碼成保留 3D 位置的 visual tokens，作為推理的初始脈絡；原始 CT 保留下來供之後取樣。[(ref: main §3.1)](https://arxiv.org/html/2612.06672v1#S3.SS1) [(ref: main §4.1)](https://arxiv.org/html/2612.06672v1#S4.SS1)
- **〈LOOK〉與 3D inspection** — 推理中模型可輸出特殊 token〈LOOK〉，系統依它決定中心點，從原始 CT 取一塊邊長為全域視野四分之一的立方體，以 1 mm 取樣，用同一個 encoder 編碼後插回推理序列，模型再寫出對這塊區域的文字觀察；可重複多次。[(ref: main §3.1)](https://arxiv.org/html/2612.06672v1#S3.SS1)
- **Selection head** — 以〈LOOK〉的 hidden state 和每個全域格子（一個 token 對應的小 3D 區域）的 hidden state 算 cosine 相似度，經學習的縮放與 sigmoid 得到選取機率，取未被之前檢視涵蓋的 top-k 格，以其外框中心為取樣中心。[(ref: main §3.2)](https://arxiv.org/html/2612.06672v1#S3.SS2)
- **訓練** — 在含〈LOOK〉、局部 tokens 與觀察的推理序列上做 supervised fine-tuning：文字部分用 cross-entropy，選取部分以標註區域為正例、用 class-balanced BCE 監督，兩者加權相加；encoder、語言模型與 selection head 一起微調。[(ref: main §3.3)](https://arxiv.org/html/2612.06672v1#S3.SS3)

## 方法詳解

- **骨幹** — 以 NV-Reason-CT 為基礎：Primus 3D encoder（以 COLIPRI 預訓練）加 Qwen3.5-4B。原版 NV-Reason-CT 以 2 mm 等向編碼整個 CT，得到 13,824 個 visual tokens；ReViCT 沿用它的 encoder 與 projector 編碼全域與局部體積。[(ref: main §4.1)](https://arxiv.org/html/2612.06672v1#S4.SS1)
- **輸入大小** — 全域體積 384 mm、4 mm 取樣；局部體積邊長為四分之一（體積 1/64）、1 mm 取樣，所以每軸細四倍，而兩者都是 1,728 個 visual tokens。[(ref: main §4.1)](https://arxiv.org/html/2612.06672v1#S4.SS1)
- **選取細節** — 全域格子的 hidden state 在模型第一次處理全域 tokens 時保留下來、之後固定；每次〈LOOK〉都依當下脈絡重新計分。已選過的格子與中心落在已取局部體積內的格子會被排除，避免重複看同一處。[(ref: main §3.2)](https://arxiv.org/html/2612.06672v1#S3.SS2)
- **六種題型** — Regional Presence（指定區域是否含該發現，AUROC）、Finding Type（區域內是哪類發現，balanced accuracy）、Nodule Size（直徑區間，accuracy）、Nodule Attributes（紋理、鈣化、spiculation 三者 balanced accuracy 的平均）、Two-place Reasoning（兩個區域各自是否有結節，兩者都對才算對）、Regional Search（較大區域內是否有該發現）。Regional Presence 的檢視位置由題目給定；其他題型要模型自己選位置。[(ref: main §4.1)](https://arxiv.org/html/2612.06672v1#S4.SS1)
- **比較對象的處理** — 原生 3D 且有公開訓練程式的醫療 VLM（CT-CHAT、Med3DVLM、M3D-LaMed）以同一批訓練題目微調；切片式的 Hulu-Med 與 UniReason-Med 也微調。作者表示 UniReason-Med 釋出的官方迴圈產生不出有效裁切框，直接給定框仍接近隨機，所以 Table 1 不列它的釋出版。兩個 LIDC-IDRI 訓練過的結節偵測工具只作參考。[(ref: main §4.2)](https://arxiv.org/html/2612.06672v1#S4.SS2)
- **Token 計算** — 依 AdaptVision 的作法，每題的 visual token 數包含初始輸入與推理中所有新取的裁切或體積；同一輸入在一題內只算一次，不同輸入即使重疊也分開算。閉源模型的數字是 API 回報的輸入 token，含文字。[(ref: main §4.4)](https://arxiv.org/html/2612.06672v1#S4.SS4) [(ref: main Table 1)](https://arxiv.org/html/2612.06672v1#S4.T1)
- **消融設計** — Global-only 用同樣訓練但只看 4 mm 全域體積；NV-FT 是以相同 CT 資料微調、維持原本 2 mm 整卷輸入的 NV-Reason-CT；另有 3 mm 整卷版本（4,096 tokens）作同等 token 預算的比較。局部細節來源的比較中，位置、實體範圍與 token 數固定，各設定以相同 curriculum 分別訓練。[(ref: main §4.3)](https://arxiv.org/html/2612.06672v1#S4.SS3) [(ref: main §4.3.2)](https://arxiv.org/html/2612.06672v1#S4.SS3.SSS2)
- **論文未交代** — 訓練用推理序列（含文字觀察 o_t）如何產生；選取損失權重 λ、top-k 的 k、學習率、訓練步數等超參數；各題型的提示詞模板；開發集與測試集的病例數與題數；閉源模型與切片式模型輸入幾張切片、如何取樣；Table 1 與 Table 2 的 ReViCT 分數為何不同（例如 ReX Regional Search 0.753 對 0.806）；是否釋出程式與權重。[(ref: main §3.3)](https://arxiv.org/html/2612.06672v1#S3.SS3) [(ref: main §4.1)](https://arxiv.org/html/2612.06672v1#S4.SS1) [(ref: main Table 1)](https://arxiv.org/html/2612.06672v1#S4.T1) [(ref: main Table 2)](https://arxiv.org/html/2612.06672v1#S4.T2)

## 資料與實驗

**資料**

| 資料 | 用途 | 規模與內容 | ref |
|---|---|---|---|
| LIDC-IDRI | 訓練與測試 | 訓練 452 份；放射科醫師標註的肺結節與大小、鈣化、spiculation、紋理 | [§4.1](https://arxiv.org/html/2612.06672v1#S4.SS1) |
| ReXGroundingCT（CT-RATE 上的 3D 發現 mask） | 訓練與測試 | 訓練 2,450 份；另含實變或肺塌陷、毛玻璃、肋膜積液或增厚；主要測試集為 CT-RATE 官方驗證病人 | [§4.1](https://arxiv.org/html/2612.06672v1#S4.SS1) |
| 題目池 | 訓練／開發／測試 | 2,902 份 CT 上共 151,676 題、六種題型；三者以病人層級分開 | [§4.1](https://arxiv.org/html/2612.06672v1#S4.SS1) |
| LNDb | 分布外測試 | 172 份胸部 CT（葡萄牙），不用於微調 | [§4.1](https://arxiv.org/html/2612.06672v1#S4.SS1) |
| Medical Segmentation Decathlon 肝臟 CT | 換器官測試 | 模型改以肝臟 CT 調整後測肝臟病灶 Regional Presence | [§4.3.4](https://arxiv.org/html/2612.06672v1#S4.SS3.SSS4) |

作者說明主要 ReX 測試集落在 NV-Reason-CT 與 COLIPRI 所報告的 CT-RATE 訓練 split 之外。[(ref: main §4.1)](https://arxiv.org/html/2612.06672v1#S4.SS1)

**論文 Table 1（節錄）：與既有 VLM 比較**

| Model | Mean tokens | Presence LIDC (AUROC) | Presence ReX nod. (AUROC) | Search LIDC | Search ReX | Two-place LIDC | Size LIDC | Attributes LIDC | Finding Type ReX |
|---|---|---|---|---|---|---|---|---|---|
| ReViCT 3D | 4.0k | 0.949 | 0.864 | 0.860 | 0.753 | 0.860 | 0.787 | 0.849 | 0.536 |
| Qwen3.5-4B 2D | 19.3k | 0.696 | 0.584 | 0.647 | 0.620 | 0.277 | 0.327 | 0.508 | 0.276 |
| gpt-6-luna 2D | 25.1k§ | 0.687 | 0.592 | 0.693 | 0.647 | 0.360 | 0.580 | 0.644 | 0.279 |
| Claude Opus 5.5 2D | 30.0k§ | 0.808 | 0.662 | 0.727 | 0.687 | 0.447 | 0.480 | 0.660 | 0.378 |
| MedGemma 1.5 4B 2D | 16.4k | 0.503 | 0.499 | 0.627 | 0.540 | 0.340 | 0.340 | 0.517 | 0.200 |
| CT-CHAT 8B 3D | 0.26k | 0.547 | 0.522 | 0.507 | 0.427 | 0.250 | 0.420 | 0.521 | 0.230 |
| Hulu-Med-4B, fine-tuned 2D | 14.7k | 0.665 | 0.751 | 0.647 | 0.713 | 0.360† | 0.353 | 0.500 | 0.383 |
| CT-CHAT 8B, fine-tuned 3D | 0.26k | 0.675 | 0.639 | 0.600 | 0.607 | 0.403† | 0.367 | 0.499 | 0.319 |
| Med3DVLM-7B, fine-tuned 3D | 0.26k | 0.658 | 0.762 | 0.587 | 0.653 | 0.360† | 0.420 | 0.500 | 0.330 |
| MONAI nodule detector 3D | – | 0.996‡ | 0.842 | 0.967‡ | 0.698⋆ | 0.963†‡ | 0.927‡ | – | – |

Search、Two-place、Size 為 accuracy 或 balanced accuracy（依論文表頭：Search 為 bal. acc.，Two-place 與 Size 為 acc.，Attributes 與 Finding Type 為 bal. acc.）。§ 為 API 回報的輸入 token（含文字）；† 為把兩個區域分開的 presence 預測合併；‡ 為以 LIDC-IDRI 訓練的工具，LIDC 分數可能因訓練–測試重疊而偏高；⋆ 只在結節搜尋題上評估。表中省略 Qwen3-VL-8B、Hulu-Med-4B、Med3DVLM-7B、M3D-LaMed 的釋出版，UniReason-Med 與 M3D-LaMed 的微調版，以及 TotalSegmentator 結節模型。[(ref: main Table 1)](https://arxiv.org/html/2612.06672v1#S4.T1)

**論文 Table 4：同一骨幹下的分數與 visual token 數**（括號內為 token 數）

| Question/cohort | ReViCT | NV-FT (3 mm) | NV-FT (2 mm) |
|---|---|---|---|
| Presence/LIDC | 0.948 (3456) | 0.751 (4096) | 0.872 (13824) |
| Presence/ReX nod. | 0.872 (3456) | 0.760 (4096) | 0.802 (13824) |
| Search/LIDC | 0.864 (6078) | 0.697 (4096) | 0.792 (13824) |
| Search/ReX | 0.806 (5960) | 0.776 (4096) | 0.786 (13824) |
| Two-place/LIDC | 0.861 (5184) | 0.475 (4096†) | 0.651 (13824†) |
| Size/LIDC | 0.803 (3456) | 0.542 (4096) | 0.689 (13824) |
| Attributes/LIDC | 0.840 (3456) | 0.572 (4096) | 0.616 (13824) |
| Finding Type/ReX | 0.543 (3456) | 0.526 (4096) | 0.508 (13824) |

Search 的 token 數為平均；† 為 NV-FT 把兩個區域分開作答，同一整卷輸入只算一次。[(ref: main Table 4)](https://arxiv.org/html/2612.06672v1#S4.T4)

## 結果

- **六種題型都是 VLM 中最高** — ReViCT 在 Table 1 每一欄都高於比較的通用、閉源與醫療 VLM；在 LIDC-IDRI 區域結節判斷上 AUROC 0.949，次高的 Claude Opus 5.5（2D 切片輸入）為 0.808。在 ReX 的 Regional Presence 上，ReViCT（0.864）與 MONAI 結節偵測器（0.842）相當、高於 TotalSegmentator 結節模型（0.734）。[(ref: main §4.2)](https://arxiv.org/html/2612.06672v1#S4.SS2) [(ref: main Table 1)](https://arxiv.org/html/2612.06672v1#S4.T1)
- **勝過同骨幹的整卷編碼** — 與以 2 mm 讀整卷的 NV-FT 相比，ReViCT 六種題型都較高，token 數不到一半；Two-place Reasoning 0.861 對 0.651。降到 3 mm、4,096 tokens 的整卷版本，六種題型仍全部低於 ReViCT，Two-place 只有 0.475。[(ref: main §4.4)](https://arxiv.org/html/2612.06672v1#S4.SS4) [(ref: main Table 4)](https://arxiv.org/html/2612.06672v1#S4.T4)
- **小結節受益最多** — LIDC-IDRI 小於 6 mm 的結節，ReViCT AUROC 0.946、NV-FT 0.795；至少 10 mm 的結節兩者都是 0.955。[(ref: main §4.3.1)](https://arxiv.org/html/2612.06672v1#S4.SS3.SSS1) [(ref: main Figure 2)](https://arxiv.org/html/2612.06672v1#S4.F2)
- **聚焦與更細細節各有貢獻** — 從 4 mm 全域體積裁切出局部再編碼（不增加細節）就比 Global-only 高 0.145（LIDC）、0.047（ReX）、0.069（LNDb）；來源從 4 mm 改為 2 mm 再加 0.118、0.089、0.134；從 2 mm 到 1 mm 在 ReX 與 LNDb 再加 0.016 與 0.052，LIDC 持平。作者推測與切片厚度有關：91% 的 LIDC 測試掃描切片厚於 1 mm，LNDb 全為 1 mm。對小於 6 mm 的 LIDC 結節，4 mm 改 1 mm 提升 0.170，至少 10 mm 只有 0.035。[(ref: main §4.3.2)](https://arxiv.org/html/2612.06672v1#S4.SS3.SSS2) [(ref: main Figure 3)](https://arxiv.org/html/2612.06672v1#S4.F3)
- **優勢不只來自更細的原始資料** — 局部體積改從 NV-FT 同樣的 2 mm 輸入裁切時，ReViCT 仍是 0.949 對 0.872（LIDC）、0.856 對 0.802（ReX）。[(ref: main §4.3.2)](https://arxiv.org/html/2612.06672v1#S4.SS3.SSS2)
- **看的內容與位置都重要** — 局部體積換成同形狀、同 token 數的空白體積，AUROC 降到 0.691 與 0.715，與 Global-only 相當；放到同側肺的隨機位置更降到 0.587 與 0.656。由 ReViCT 自選位置則為 0.935 與 0.852，接近題目給定中心時的 0.948 與 0.872。[(ref: main §4.3.3)](https://arxiv.org/html/2612.06672v1#S4.SS3.SSS3) [(ref: main Table 3)](https://arxiv.org/html/2612.06672v1#S4.T3)
- **第二次檢視有實際作用** — Two-place Reasoning 中只把第二塊局部體積換成空白，聯合正確率由 0.861 降到 0.529（LIDC）、0.751 降到 0.513（LNDb）；第二個區域的正確率由 0.933 降到 0.581，第一個區域在 LIDC 不變（0.923）。Regional Search 的陽性題中，自選位置答對 0.915（LIDC）與 0.836（ReX），依標註放置為 0.965 與 0.941，空白體積為 0.259 與 0.563。[(ref: main §4.3.3)](https://arxiv.org/html/2612.06672v1#S4.SS3.SSS3)
- **分布外與換器官** — LNDb 上自選位置的 Regional Presence AUROC 0.925，Global-only 0.691、NV-FT 0.811。調整到 MSD 肝臟 CT 後，肝臟病灶 AUROC 0.899，Global-only 0.755、NV-FT 0.878；小於 10 mm 的肝臟病灶為 0.820 對 0.761。兩個實驗中 ReViCT 用的 token 都是 NV-FT 的四分之一。[(ref: main §4.3.4)](https://arxiv.org/html/2612.06672v1#S4.SS3.SSS4)

## 限制

- **只有問答題** — 六種題型都是封閉式判斷（有無、類別、大小區間、屬性），訓練與測試題目來自同一套標註轉換；論文沒有評估自由文字報告、臨床讀者或與放射科醫師的比較。[(ref: main §4.1)](https://arxiv.org/html/2612.06672v1#S4.SS1)
- **需要位置標註的訓練** — 選取頭以標註區域監督，訓練資料必須指定每次〈LOOK〉該看哪裡；論文只在有結節或發現 mask 的資料集上訓練，沒有討論沒有區域標註時如何取得這種監督。[(ref: main §3.3)](https://arxiv.org/html/2612.06672v1#S3.SS3)
- **主要結果沒有不確定性** — 只有圖 3 的增益附 95% paired CI；Table 1–4 都是單一數值、單次訓練，測試集的病例數與題數未列出。[(ref: main Figure 3)](https://arxiv.org/html/2612.06672v1#S4.F3) [(ref: main Table 2)](https://arxiv.org/html/2612.06672v1#S4.T2)
- **比較條件不完全對等** — 許多比較對象只用釋出版零樣本作答，或以 2D 切片輸入，切片取樣方式未交代；部分 3D 模型的視覺輸入只有 0.26k tokens。結節偵測工具的 LIDC 分數受訓練重疊影響，作者只把它們列作參考。[(ref: main §4.2)](https://arxiv.org/html/2612.06672v1#S4.SS2) [(ref: main Table 1)](https://arxiv.org/html/2612.06672v1#S4.T1)
- **效率只量 token** — 效率指標是 visual token 數，論文沒有報告推論時間、記憶體或多次檢視造成的延遲。[(ref: main §4.4)](https://arxiv.org/html/2612.06672v1#S4.SS4)
- **論文自身的不一致與不可重現** — Table 1 與 Table 2 對 ReViCT 給出不同數字（例如 ReX Regional Search 0.753 與 0.806），論文未說明原因；程式、權重與多項超參數未公開。論文沒有獨立的限制章節，以上為本書庫整理。[(ref: main Table 1)](https://arxiv.org/html/2612.06672v1#S4.T1) [(ref: main Table 2)](https://arxiv.org/html/2612.06672v1#S4.T2)

## 與書庫其他文章的關係

結節插入稽核發現 NV-Reason-CT 是七個公開 CT VLM 中唯一從 5 mm 起就對插入結節有一致反應的模型；ReViCT 以 NV-Reason-CT 為骨幹，再加上推理中回頭以 1 mm 檢視局部，把小於 6 mm 的 LIDC 結節 AUROC 由微調整卷版本的 0.795 提到 0.946: [在 CT 裡插入肺結節：七個 VLM 有四個反應不比假編輯大](2026-12-02-ct-vlm-paired-nodule-insertion-audit.md)

ClassTell 先分割該看的結構、再以原解析度重新編碼結構周圍的窗格；ReViCT 同樣是「先粗看、再在選定區域讀更細的體積」，但位置由推理中的 selection head 決定，不需要先分割器官: [CT 發現先分割結構再看：只用公開資料，AUROC 82.4 勝 77.4](2026-12-03-classtell-text-promptable-ct-finding-window.md)

## 實務的啟發

- **評估 CT VLM 時，把取樣解析度和 token 預算一起報告** — 本研究中同一個骨幹只改輸入方式，Two-place 正確率就從 0.475 到 0.861。比較 CT VLM 時若只看模型名稱、不看它在幾 mm 讀體積、用了多少 token，結論很容易被輸入設定左右。
- **空白體積與隨機位置是可借用的對照** — 論文用「同樣的 token 數但內容空白」和「放錯位置」來證明增益來自局部影像內容，而不是多出來的 token 或推理步驟。這個對照設計適合任何「推理中再看一眼」的模型，可以直接移植到自己的評估。
- **對小病灶的效益仍待驗證** — 小結節的增益最大，但證據只有結節與幾類胸部發現的問答題、單次訓練、沒有區間，也沒有釋出程式。這是值得追蹤的方向，不是已證實可用於篩檢或報告的方法；要用在臨床流程，還需要自由文字報告、讀者研究與獨立資料上的重現。

## References

- `main` — Zhipeng Tang, Wuao Liu, Benlu Wang, Jiaqing Yu, Juncheng Huang, Chin Siang Ong, Hong Yu, Zonghai Yao, Erik Learned-Miller. *CT Reasoning with Fewer Visual Tokens through Adaptive 3D Inspection*. arXiv:2612.06672v1, 2026. HTML：https://arxiv.org/html/2612.06672v1 ；用到的深鏈：[§1](https://arxiv.org/html/2612.06672v1#S1)、[§2](https://arxiv.org/html/2612.06672v1#S2)、[§3](https://arxiv.org/html/2612.06672v1#S3)、[§3.1](https://arxiv.org/html/2612.06672v1#S3.SS1)、[§3.2](https://arxiv.org/html/2612.06672v1#S3.SS2)、[§3.3](https://arxiv.org/html/2612.06672v1#S3.SS3)、[§4](https://arxiv.org/html/2612.06672v1#S4)、[§4.1](https://arxiv.org/html/2612.06672v1#S4.SS1)、[§4.2](https://arxiv.org/html/2612.06672v1#S4.SS2)、[Table 1](https://arxiv.org/html/2612.06672v1#S4.T1)、[§4.3](https://arxiv.org/html/2612.06672v1#S4.SS3)、[§4.3.1](https://arxiv.org/html/2612.06672v1#S4.SS3.SSS1)、[Table 2](https://arxiv.org/html/2612.06672v1#S4.T2)、[Figure 2](https://arxiv.org/html/2612.06672v1#S4.F2)、[§4.3.2](https://arxiv.org/html/2612.06672v1#S4.SS3.SSS2)、[Table 3](https://arxiv.org/html/2612.06672v1#S4.T3)、[Figure 3](https://arxiv.org/html/2612.06672v1#S4.F3)、[§4.3.3](https://arxiv.org/html/2612.06672v1#S4.SS3.SSS3)、[§4.3.4](https://arxiv.org/html/2612.06672v1#S4.SS3.SSS4)、[§4.4](https://arxiv.org/html/2612.06672v1#S4.SS4)、[Table 4](https://arxiv.org/html/2612.06672v1#S4.T4)
- `abstract` — arXiv abstract page, 2612.06672v1：https://arxiv.org/abs/2612.06672v1 （PDF：https://arxiv.org/pdf/2612.06672v1 ；DOI：https://doi.org/10.48550/arXiv.2612.06672）

[Home](../) · [AI Papers](./)
