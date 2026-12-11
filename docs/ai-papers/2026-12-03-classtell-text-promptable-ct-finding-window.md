---
parent: AI Papers
nav_exclude: true
title: "CT 發現先分割結構再看：只用公開資料，AUROC 82.4 勝 77.4"
catalog_id: "arxiv:2612.01524"
editors:
  - "Clare"
refs:
  main:
    title: "ClassTell: Universal Text-Promptable Finding Classification in 3D Medical Images"
    url: "https://arxiv.org/html/2612.01524v1"
  abs:
    title: "arXiv abstract page: 2612.01524v1"
    url: "https://arxiv.org/abs/2612.01524v1"
  code:
    title: "MIC-DKFZ/ClassTell (GitHub)"
    url: "https://github.com/MIC-DKFZ/ClassTell"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# CT 發現先分割結構再看：只用公開資料，AUROC 82.4 勝 77.4

## 來源

- 團隊：Moritz Langenberg（第一作者，論文列出其聯絡信箱）、Raphael Stock、Jonathan Suprijadi、Yannick Kirchhoff、Maximilian Rokuss、Tassilo Wald、Benjamin Hamm、David Zimmerer、Aditya Rastogi、Kai Schlamp、Philipp Vollmuth、Fabian Isensee、Constantin Ulrich Harsy、Klaus H. Maier-Hein，共 14 位。單位以 German Cancer Research Center（DKFZ）Division of Medical Image Computing 為主，另列 Heidelberg University、Helmholtz Imaging、NCT Heidelberg、HIDSS4Health、University Hospital Bonn（Division for Computational Radiology & Clinical AI）、Heidelberg Thoracic Clinic 放射科與 Heidelberg University Hospital 放射腫瘤科。[(ref: main title block)](https://arxiv.org/html/2612.01524v1) [(ref: abstract)](https://arxiv.org/abs/2612.01524v1)
- 論文：*ClassTell: Universal Text-Promptable Finding Classification in 3D Medical Images*，arXiv:2612.01524v1（cs.CV），2026-12-01 提交，目前只有 v1，未註明投稿或接受的會議期刊；授權為 CC BY 4.0。[(ref: abstract)](https://arxiv.org/abs/2612.01524v1)
- 識別碼：arXiv [2612.01524](https://arxiv.org/abs/2612.01524v1)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.01524v1)（含附錄 A–G）、[PDF v1](https://arxiv.org/pdf/2612.01524v1)。
- 程式：論文附上 [github.com/MIC-DKFZ/ClassTell](https://github.com/MIC-DKFZ/ClassTell)；本文未檢視程式庫內容。訓練只用公開資料；測試另含 University Hospital Bonn 的不公開隊列。[(ref: abstract)](https://arxiv.org/abs/2612.01524v1) [(ref: main §4.2)](https://arxiv.org/html/2612.01524v1#S4.SS2)
- 研究性質：完整的方法論文，不是 pilot。模型實際訓練並在六個測試集上與 12 個基線（9 個模型家族，全部由作者以原釋出權重重跑）比較，差異以病人層級配對 bootstrap 的 95% CI 報告；最終模型只訓練一次，沒有讀者研究或前瞻驗證。[(ref: main §4.3)](https://arxiv.org/html/2612.01524v1#S4.SS3) [(ref: main §4.4)](https://arxiv.org/html/2612.01524v1#S4.SS4)
- 證據邊界：本文數值以 arXiv v1 HTML 版正文、Table 1–4 與附錄 A、B、E 為準；附錄中逐發現的結果表（Tab. S6 以後）只在正文提及處引用。

**編輯：** Clare

ClassTell 讓每個以文字問的 CT 發現先由模型自己分割出該看的結構、再以原始解析度讀結構周圍的窗格計分；只用公開資料訓練，它在六個測試集的平均 macro AUROC 是 82.4，最強基線 RADAR+ ft（主要用私有資料訓練）是 77.4。[(ref: abstract)](https://arxiv.org/abs/2612.01524v1) [(ref: main Table 1)](https://arxiv.org/html/2612.01524v1#S4.T1)

## 流程

![左右兩個面板。左側面板標題「(a) ClassTell 的推論流程：每個發現各讀自己的窗格」，由上而下六個實線圓角框，相鄰兩框之間以向下箭頭相連：灰色框「輸入：3D CT ＋ 自由文字發現（例：「steatosis」）」；淺橘色框「① 結構命名：LLM（Qwen3.5-4B）或使用者寫出要看的結構（例：「liver」）」；淺藍色框「② 文字提示分割：同一個模型分割該結構（Primus-M ViT，token 8×8×8 體素）」；淺綠色框「③ 放窗格：遮罩外框＋1 token＋每邊 30 mm，每軸 192–320 體素；以原始解析度重新編碼」；淺黃色框「④ 計分：以 token 與發現的 cosine 經 softmax 加權平均，與發現向量算 scaled cosine → sigmoid 得 0–1 分」；淺紫色框「多個結構時取最高分；分割不到結構 → 視為「無」」。右側面板標題「(b) 論文 Table 1：六個測試集平均」，水平長條圖，橫軸「六個測試集的平均 macro AUROC（%）」由 50 到 85 標刻度；由上而下 12 根長條與數值：ClassTell 82.4（橘色），其餘為藍灰色：RADAR+ ft 77.4、NV-Reason-CT 76.0、RadFinder 75.7、RADAR 74.8、RADAR+ 74.2、GLINT-CT 71.5、COLIPRI 69.1、Merlin 67.1、Jolia, global 65.4、Jolia, per-organ 62.9、CT-CLIP 60.1。](assets/classtell-pipeline-table1.png)

*圖：本書庫依論文 [§3.1–§3.2](https://arxiv.org/html/2612.01524v1#S3) 與 [Figure 2](https://arxiv.org/html/2612.01524v1#S2.F2) 重繪的推論流程（左），右側數值取自論文 [Table 1](https://arxiv.org/html/2612.01524v1#S4.T1) 的 Mean 欄（只有胸部模型 fVLM 未列，因為它只在 CT-RATE 上評估）。左圖六個框由上而下是一個發現的處理順序；右圖橘色長條為 ClassTell，藍灰色為基線，依平均值由高到低排列。[(ref: main §3)](https://arxiv.org/html/2612.01524v1#S3) [(ref: main Table 1)](https://arxiv.org/html/2612.01524v1#S4.T1)*

## 背景／問題

以放射報告訓練的 3D CT 視覺語言模型，目標是讓一個模型辨識很多種發現。作者指出，現有模型多半以同一種方式讀整份 CT：先把整卷縮到固定網格、對齊一個整卷 embedding，引用的研究顯示這會流失小發現需要的細節；整卷分數也不綁定結構，腎臟的囊腫可能抬高肝臟囊腫的分數。另一類模型逐器官讀，但器官與發現清單是預先固定的。[(ref: main §1)](https://arxiv.org/html/2612.01524v1#S1) [(ref: main §2)](https://arxiv.org/html/2612.01524v1#S2)

作者用「放射科醫師會依發現決定看哪裡」作為設計的出發點；這是論文的類比，不是被檢驗的命題。被檢驗的是兩個可量測的主張：窗格繞著結構、以原始解析度讀，是否比只讀遮罩或讀縮小的整卷好（Table 3）；以及分割預訓練是否讓特徵更能分類（Table 2）。兩者都在論文自己的消融中量測。[(ref: main §1)](https://arxiv.org/html/2612.01524v1#S1) [(ref: main §5)](https://arxiv.org/html/2612.01524v1#S5)

## 方法摘要

- **Text-promptable classifier** — 輸入一份 3D 影像與一個自由文字發現，輸出 0–1 的分數表示該發現是否存在；結構與發現都以自由文字指定，不需要逐結構或逐發現的分類頭。[(ref: main §3)](https://arxiv.org/html/2612.01524v1#S3)
- **先分割、再放窗格** — 由使用者或 LLM 寫出結構名稱，模型自己以文字提示分割該結構，再以遮罩外框加邊界定出窗格，用同一個影像編碼器以原始解析度重新讀這個窗格。[(ref: main §3.1)](https://arxiv.org/html/2612.01524v1#S3.SS1)
- **文字決定看哪些 token** — 窗格內每個 token 依它與發現文字的 cosine 經 softmax 加權，分數是發現向量與加權平均的 scaled cosine（Eq. 1）；同一窗格可回答多個發現，只有權重不同。[(ref: main §3.2)](https://arxiv.org/html/2612.01524v1#S3.SS2)
- **從報告學，不用固定標籤表** — 每個（掃描、結構）是一個訓練例，正例是報告對該結構寫出的發現片語，以 pairwise sigmoid loss 訓練；負例從同結構的其他片語抽，並由 LLM 判斷相似片語是否同義或互相蘊含。[(ref: main §3.3)](https://arxiv.org/html/2612.01524v1#S3.SS3)
- **分割兩次派上用場** — 遮罩決定窗格位置，分割預訓練則讓編碼器特徵本身更能分類；訓練時穿插分割步驟，讓模型保有分割能力。[(ref: main §3.3)](https://arxiv.org/html/2612.01524v1#S3.SS3) [(ref: main Table 2)](https://arxiv.org/html/2612.01524v1#S5.T2)

## 方法詳解

- **結構命名（router）** — 未指定結構時，Qwen3.5-4B 讀發現文字，從固定的結構清單中選出放射科醫師會在哪些結構報告它（最多五個），並附上訓練報告中最相似的 8 個發現及其結構作為範例；提示詞全文列在附錄 Figure S2。結構包含器官、肺葉等器官部分、骨骼、血管與體腔。[(ref: main §3.1)](https://arxiv.org/html/2612.01524v1#S3.SS1) [(ref: main §B.3)](https://arxiv.org/html/2612.01524v1#A2.SS3)
- **分割與窗格** — 影像編碼器為 Primus-M vision transformer，token 大小 8×8×8 體素，只用 rotary position embedding，讓它能讀任意大小形狀的窗格。窗格是遮罩外框各方向加一個 token 與 30 mm，再調整到每軸至少 192、至多 320 體素；訓練時超過 32,768 個 token 的窗格隨機裁切，測試時整個窗格都讀。模型自己的遮罩若為空或只剩碎片，就不放窗格，該發現在此結構記為「無」。[(ref: main §3.1)](https://arxiv.org/html/2612.01524v1#S3.SS1) [(ref: main §3.2)](https://arxiv.org/html/2612.01524v1#S3.SS2)
- **計分** — 結構名稱與發現片語都由凍結的 Qwen3-Embedding-4B 編成 2560 維向量，經同一個 prompt decoder 變成查詢。分數 σ(z)，z 為發現向量與窗格 token 加權平均的 scaled cosine，權重是 token 與發現 cosine 的 softmax；同一發現在多個結構時取 z 的最大值；「結構已切除」這類發現改由遮罩大小計分。[(ref: main §3.2)](https://arxiv.org/html/2612.01524v1#S3.SS2) [(ref: main §4.1)](https://arxiv.org/html/2612.01524v1#S4.SS1)
- **訓練標籤** — Qwen3.5-122B-A10B 讀 Merlin 與 CT-RATE 的訓練報告，對每個提到的結構寫出正常／異常與陳述為存在的發現（共 20,738 個不同片語），並附側別、子區域、大小與確定性等屬性。LLM 另判斷每兩個 cosine ≥ 0.5 的同結構片語是否指同一發現；改用不經判斷的隨機負例，Merlin 驗證 AUROC 低 2.1 點（兩邊各三次訓練）。[(ref: main §3.3)](https://arxiv.org/html/2612.01524v1#S3.SS3) [(ref: main §4.1)](https://arxiv.org/html/2612.01524v1#S4.SS1)
- **訓練設定** — 分割模型從隨機權重以 166 個公開資料集的 65,310 組影像–遮罩對訓練；分類階段在 Merlin 與 CT-RATE 上訓練 31,250 步、batch 128、64 張 GH200、bf16，權重矩陣用 Muon、其他參數用 AdamW（分類的 peak learning rate 4.0×10⁻⁴ 與 1.2×10⁻⁴，前 2% 線性 warm-up 後多項式衰減）；最終模型每兩個分類步穿插一個分割步。最終模型略過 MAE 自監督階段，讓每個訓練階段都能只用公開資料重現。[(ref: main §4.1)](https://arxiv.org/html/2612.01524v1#S4.SS1) [(ref: main §3.3)](https://arxiv.org/html/2612.01524v1#S3.SS3)
- **成本** — 模型 290M 參數，只供分類使用的層占 1.1M；最終模型訓練約 2,800 GPU-hours。單張 GH200 上，以 80 個結構提示分割一份 Merlin 驗證掃描的中位數為 77 秒（峰值記憶體 27 GiB），之後讀一個結構 0.53 秒，與要問的發現數量無關。[(ref: main §A.3)](https://arxiv.org/html/2612.01524v1#A1.SS3)
- **消融設定與最終模型不同** — 消融只用 Merlin 訓練報告、batch 8，且所有模型都用 TotalSegmentator 遮罩以排除分割品質的干擾；預設只讓編碼器看遮罩內的 token、分數取平均，稱為 ablation model。[(ref: main §4.1)](https://arxiv.org/html/2612.01524v1#S4.SS1)
- **評估規則** — 每個發現至少 15 個陽性與 15 個陰性才計分；模型無法計分的掃描–發現對保留並給該模型的最低分（ClassTell 在各測試集最多 9.4%），從未回答的發現 AUROC 記為 50。差異以 1,000 次病人層級配對 bootstrap 給 95% CI，只涵蓋病人抽樣、不含訓練間變異。描述詞事先定好：CI 在 0 以上且越過 +2 點稱「ahead of」，落在 ±2 內且含 0 稱「on par」，其餘為「trails」或「inconclusive」。[(ref: main §4.4)](https://arxiv.org/html/2612.01524v1#S4.SS4) [(ref: main §B.4)](https://arxiv.org/html/2612.01524v1#A2.SS4)
- **基線怎麼跑** — 12 個基線都用作者釋出的權重、各自的重取樣、窗位與裁切，在同一個 harness 上評估；提示詞用原作者的寫法，若沒有或驗證集上「There is X.」／「There is no X.」明顯較好才換，規則事先訂定。逐器官計分的基線使用事先手寫的發現–結構對照表，ClassTell 則自己命名結構。作者將此 harness 在各基線原論文協定上的結果與已發表數值比較，差距在 −1.6 到 +2.7 點之間。[(ref: main §4.3)](https://arxiv.org/html/2612.01524v1#S4.SS3) [(ref: main §B.4)](https://arxiv.org/html/2612.01524v1#A2.SS4)
- **論文未交代** — 正文只附程式庫連結，未寫明訓練好的權重是否釋出；訓練報告抽取（Qwen3.5-122B-A10B）與 Bonn、Gastric-X 測試標註（gpt-oss-120b）所用的提示詞沒有逐字列出，附錄只列出結構命名 router 的提示詞。[(ref: abstract)](https://arxiv.org/abs/2612.01524v1) [(ref: main §B.3)](https://arxiv.org/html/2612.01524v1#A2.SS3)

## 資料與實驗

**資料**

| 資料 | 用途 | 規模與標籤 | ref |
|---|---|---|---|
| 166 個公開分割資料集 | 分割預訓練 | 65,310 組影像–遮罩對，幾乎都是 CT 與 MR | [§4.1](https://arxiv.org/html/2612.01524v1#S4.SS1) |
| Merlin ＋ CT-RATE 訓練報告 | 分類訓練 | 約 38k 組報告–CT 對；LLM 抽出 20,738 個發現片語 | [§4.1](https://arxiv.org/html/2612.01524v1#S4.SS1) |
| Merlin test | 測試（訓練分布內） | 5,082 次腹部 CT，原作者的 30 個發現 | [§4.2](https://arxiv.org/html/2612.01524v1#S4.SS2) |
| CT-RATE valid | 測試（訓練分布內） | 3,002 個胸部 CT 體積、1,304 位病人；官方 18 個標籤去掉 medical material 與 lymphadenopathy，剩 16 個 | [§4.2](https://arxiv.org/html/2612.01524v1#S4.SS2) |
| TriALS-Report | 外部測試 | 兩個中心 388 份非顯影腹部 CT、21 個發現；原作者 LLM 從同一病人顯影 CT 的報告標註 | [§4.2](https://arxiv.org/html/2612.01524v1#S4.SS2)、[§B.1](https://arxiv.org/html/2612.01524v1#A2.SS1) |
| CancerVerse | 外部測試 | 13 個器官的「器官癌」，以放射科醫師畫的腫瘤遮罩判定；排除可能在訓練中見過的掃描後 4,375 份、2,638 位病人 | [§4.2](https://arxiv.org/html/2612.01524v1#S4.SS2) |
| Bonn cohort | 外部測試（不公開） | 1,500 位病人、一年內常規胸部、胸腹與腹部 CT 隨機抽取；38 個發現，由 gpt-oss-120b 讀報告標註 | [§4.2](https://arxiv.org/html/2612.01524v1#S4.SS2)、[§B.1](https://arxiv.org/html/2612.01524v1#A2.SS1) |
| Gastric-X | 外部測試 | 中國單一醫院胃癌病人 825 份掃描；同樣以 LLM 標註，13 個發現計分 | [§B.1](https://arxiv.org/html/2612.01524v1#A2.SS1) |

作者以 gpt-oss-120b 對 Merlin 與 CT-RATE 報告標註同樣 40 個發現，和原作者標籤的 macro Cohen's κ 為 0.94；為避免用自己的訓練抽取替自己評分，所有測試標籤都不來自訓練用的抽取流程。[(ref: main §4.2)](https://arxiv.org/html/2612.01524v1#S4.SS2)

**論文 Table 1：六個測試集的 macro AUROC（%）[95% CI]**（‡ 為該列模型訓練過的資料集之測試 split）

| Method | Report pairs | Other pre-training | Merlin | CT-RATE | TriALS-Report | CancerVerse | Gastric-X | Bonn | Mean |
|---|---|---|---|---|---|---|---|---|---|
| CT-CLIP | 24k | – | 60.4 [59.0, 61.8] | 73.6 [72.5, 74.5]‡ | 61.5 [59.2, 64.1] | 54.4 [51.8, 58.3] | 51.1 [48.9, 53.4] | 59.7 [58.6, 60.8] | 60.1 |
| COLIPRI | 23k | NLST img 72k | 75.0 [73.9, 76.2] | 82.5 [81.6, 83.3]‡ | 68.3 [66.0, 70.4] | 61.5 [58.4, 64.5] | 55.2 [52.8, 57.5] | 72.3 [71.3, 73.2] | 69.1 |
| Merlin | 15k | ImageNet (2D) | 81.0 [80.0, 82.0]‡ | 59.9 [58.7, 61.2] | 68.1 [66.1, 70.1] | 62.5 [59.6, 66.3] | 63.4 [61.2, 65.5] | 67.6 [66.6, 68.7] | 67.1 |
| Jolia, global | 68k | – | 74.6 [73.3, 75.8]‡ | 75.1 [74.1, 76.1]‡ | 60.5 [58.2, 62.6] | 56.1 [53.6, 59.4] | 61.1 [59.1, 63.0] | 65.3 [64.3, 66.3] | 65.4 |
| Jolia, per-organ | 68k | – | 75.8 [74.6, 76.9]‡ | 74.4 [73.4, 75.4]‡ | 60.7 [58.5, 62.8] | 50.2 [47.9, 52.7] | 59.0 [56.9, 60.8] | 57.3 [56.1, 58.3] | 62.9 |
| fVLM | 24k | masks + ImageNet | chest only | 77.8 [76.9, 78.7]‡ | chest only | chest only | chest only | chest only | – |
| GLINT-CT | 24k | V-JEPA | 74.6 [73.4, 75.7] | 84.0 [83.2, 84.7]‡ | 70.0 [68.1, 72.0] | 65.8 [63.1, 69.1] | 60.0 [57.5, 62.4] | 74.8 [73.8, 75.8] | 71.5 |
| RADAR+ | 15k | masks | 84.1 [83.2, 85.0]‡ | 75.4 [74.5, 76.3] | 70.2 [68.3, 72.1] | 73.9 [71.7, 76.0] | 67.6 [65.6, 69.5] | 74.0 [73.1, 75.0] | 74.2 |
| RadFinder（含私有資料） | 136k† | img 230k | 82.1 [81.2, 83.1]‡ | 84.2 [83.3, 85.0]‡ | 72.9 [71.1, 74.7] | 76.9 [74.7, 78.9] | 62.4 [59.7, 64.9] | 75.6 [74.8, 76.5] | 75.7 |
| RADAR（含私有資料） | 425k† | masks + unknown img | 84.2 [83.2, 85.1] | 63.7 [62.9, 64.5] | 75.6 [74.1, 77.3] | 77.6 [75.4, 79.3] | 73.6 [71.8, 75.3] | 74.2 [73.2, 75.1] | 74.8 |
| RADAR+ ft（含私有資料） | 440k† | as RADAR | 87.0 [86.2, 87.8]‡ | 73.1 [72.2, 73.9] | 75.0 [73.2, 76.7] | 76.1 [73.7, 78.1] | 77.0 [75.1, 79.0] | 76.4 [75.5, 77.4] | 77.4 |
| NV-Reason-CT（含私有資料） | 38k | COLIPRI encoder | 82.5 [81.6, 83.6] | 88.1 [87.5, 88.8]‡ | 75.1 [73.1, 77.1] | 66.4 [64.0, 69.8]‡ | 69.3 [67.2, 71.2] | 74.4 [73.3, 75.4] | 76.0 |
| **Ours（ClassTell）** | 38k | seg 65k | 89.9 [89.2, 90.6]‡ | 87.7 [86.9, 88.3]‡ | 81.7 [79.9, 83.4] | 79.4 [77.0, 82.3] | 75.6 [73.5, 77.5] | 80.4 [79.5, 81.1] | 82.4 |

† 不公開：RadFinder 的院內配對數為估計值，RADAR 的檢查數取自二手來源，兩者與 Gastric-X 的重疊無法檢查。論文另註明 Jolia 可能訓練過 Merlin 與 CT-RATE 的測試掃描；fVLM 只認得四個胸部器官，所以只列 CT-RATE。[(ref: main Table 1)](https://arxiv.org/html/2612.01524v1#S4.T1)

**論文 Table 3（節錄）：窗格、解析度與計分方式**（Merlin test 29 個發現；ablation model 訓練設定；Δ 為配對差與 95% CI）

| 區塊 | Encoder sees | Score over | Token weights | AUROC | Δ |
|---|---|---|---|---|---|
| (a) | mask | mask | mean | 86.2 | ref. |
| (a) | mask | mask | attention | 86.9 | +0.7 [+0.3, +1.2] |
| (a) | window | mask | attention | 90.2 | +3.2 [+2.7, +3.8] |
| (a) | window⋆ | window | attention | 89.5 | −0.7 [−1.2, −0.2] |
| (b) | box | mask | mean | 86.4 | +0.2 [−0.5, +0.9] |
| (b) | cube 256³ at mask | mask | mean | 89.5 | +3.3 [+2.6, +3.9] |
| (c) | mask at 2 mm | mask | mean | 82.6 | −3.7 [−4.6, −2.8] |
| (c) | scan, resized | mask | mean | 86.7 | +0.5 [−0.3, +1.3] |
| (e) | own window⋆ | own window | attention | 93.1 | — |
| (e) | neighbour window | its mask | attention | 72.3 | — |
| (e) | neighbour window⋆ | its window | attention | 81.7 | +9.5 [+8.7, +10.2] |

(a) 每列的 Δ 對上一列，(b)(c) 對 reference，(e) 為 15 個屬於單一結構的發現，模擬分割失敗時改從鄰近結構的窗格計分；⋆ 為最終設計。reference 為四次訓練平均，(a) 下三列為三次平均。[(ref: main Table 3)](https://arxiv.org/html/2612.01524v1#S5.T3)

## 結果

- **六個測試集平均最高** — ClassTell 平均 82.4，最強基線 RADAR+ ft 77.4；四個訓練資料以外的測試集平均 79.3 對 76.1；四個使用原作者標籤的測試集平均 84.7 對 RadFinder 79.0。[(ref: main §5)](https://arxiv.org/html/2612.01524v1#S5) [(ref: main Table 1)](https://arxiv.org/html/2612.01524v1#S4.T1)
- **大多領先，但有四格不算** — 在 Merlin、TriALS-Report 與 Bonn cohort 上領先所有基線，例如對 RADAR+ ft 在 Merlin +2.9 [+2.0, +3.8]、對 RADAR 在 TriALS-Report +6.0 [+4.2, +7.9]。CT-RATE 上與 NV-Reason-CT 持平（−0.5 [−1.0, +0.0]）；CancerVerse 對 RADAR（+1.9 [−0.7, +5.4]）與 Gastric-X 對 RADAR（+2.0 [−0.2, +4.1]）、RADAR+ ft（−1.4 [−3.5, +0.7]）都是 inconclusive。[(ref: main §5)](https://arxiv.org/html/2612.01524v1#S5)
- **分割預訓練是最大的單一來源** — 從隨機權重開始，先做分割預訓練多 7.7 點（77.9 → 85.6，CI +6.6 到 +8.9）；在 MAE 自監督之上再做也多 7.6 點，而 MAE 本身只多 +0.5 [−0.5, +1.4]。在 MAE 起點之上，增益以病灶與紋理類發現最大（+10.3），大小或整體密度類 +7.2，位於結構之外或結構之間的發現（如腹水、食道裂孔疝氣）只有 +0.7 [−1.6, +3.1]。[(ref: main Table 2)](https://arxiv.org/html/2612.01524v1#S5.T2) [(ref: main §5)](https://arxiv.org/html/2612.01524v1#S5)
- **要的是周圍脈絡加原解析度** — 讓編碼器看到結構周圍的窗格比只看遮罩多 +3.2；只看外框本身幾乎不變（+0.2），256³ 立方體與不加 30 mm 邊界的窗格都多約 +3.2–3.3。把遮罩降到 2 mm 少 −3.7，給整卷 2 mm 或縮成每邊 192 體素的整卷都只回到 reference 水準（+0.3、+0.5）。[(ref: main Table 3)](https://arxiv.org/html/2612.01524v1#S5.T3)
- **整個窗格計分是用一點 AUROC 換穩健度** — 在自己的結構窗格上，改為整窗計分少 −0.7（作者的 LLM 標籤上 −1.2）；但模擬分割失敗、從鄰近結構的窗格計分時，整窗比只看遮罩多 +9.5（93.1 → 72.3 → 81.7）。5–10 mm 的遮罩誤差讓 ablation model 最多少 2.1 點。[(ref: main Table 3)](https://arxiv.org/html/2612.01524v1#S5.T3) [(ref: main §5)](https://arxiv.org/html/2612.01524v1#S5)
- **分數跟著問的結構與發現走** — 把同一發現改問另一個器官，正確器官領先 +18.1 [+14.7, +21.3]（CancerVerse +22.4）；改用同器官其他發現的提示詞，正確提示詞領先 +16.1 [+12.2, +20.9]。當錯誤器官的窗格仍包含正確結構時，領先縮小到 +10.5。[(ref: main Table 4)](https://arxiv.org/html/2612.01524v1#S5.T4)
- **沒見過的發現只看出「器官異常」** — 訓練文字中刻意拿掉部分 Merlin 發現後，ablation model 以名稱詢問仍有 76.1 [70.1, 81.4]（有訓練時 87.6），但同器官其他發現的提示詞分數幾乎一樣（只差 +1.0 [−1.5, +3.5]）。拿掉 10 個結構的分類訓練例，這些結構上的發現少 −2.8 [−5.2, −0.6]：點估計在事先設定的 −5 點界線內，但 CI 下限越過界線。[(ref: main §5)](https://arxiv.org/html/2612.01524v1#S5)
- **保有分割能力** — 訓練穿插分割步驟沒有可量測的分類代價；不穿插時編碼器分割 Dice 從 79.0 掉到 2.7，穿插時在 14 個保留分割測試集上與起點只差 −0.03 Dice 點。[(ref: main §5)](https://arxiv.org/html/2612.01524v1#S5)

## 限制

- **一個結構裝不下的發現仍難** — 模型只在分割到的結構周圍窗格計分，需要跨結構脈絡的發現（如腹水）從分割預訓練得到的增益最小。作者自述。[(ref: main §6)](https://arxiv.org/html/2612.01524v1#S6) [(ref: main §E)](https://arxiv.org/html/2612.01524v1#A5)
- **只回答有無** — 分類只在 CT 上訓練與測試，不判斷嚴重度或亞型（例如實心與部分實心結節）。作者自述。[(ref: main §6)](https://arxiv.org/html/2612.01524v1#S6)
- **部分測試標籤來自 LLM** — Bonn cohort 與 Gastric-X 由 gpt-oss-120b 讀報告標註；Bonn 的報告不是英文，而 LLM 標籤只在英文報告上驗證過一致性。TriALS-Report 的標籤取自同一病人顯影 CT 的報告，CancerVerse 的腫瘤遮罩可能漏掉報告提到的肝轉移。[(ref: main §E)](https://arxiv.org/html/2612.01524v1#A5) [(ref: main §4.2)](https://arxiv.org/html/2612.01524v1#S4.SS2)
- **單次訓練** — 最終模型只訓練一次，CI 只反映病人抽樣；作者因此只對 macro AUROC 下結論，不對單一發現下結論。[(ref: main §E)](https://arxiv.org/html/2612.01524v1#A5) [(ref: main §4.4)](https://arxiv.org/html/2612.01524v1#S4.SS4)
- **消融與最終模型設定不同** — 消融只用 Merlin 報告並讀 TotalSegmentator 遮罩，效果大小是在那個設定下量的。部分測試發現（如腎囊腫、肋膜積液）曾是分割預訓練的目標，因此「保留發現」不是嚴格的 zero-shot。[(ref: main §E)](https://arxiv.org/html/2612.01524v1#A5)
- **沒有臨床使用情境的驗證** — 論文評估的是離線 AUROC，沒有讀者研究或前瞻驗證；每份掃描先分割 80 個結構需要約 77 秒 GPU 時間。[(ref: main §4.4)](https://arxiv.org/html/2612.01524v1#S4.SS4) [(ref: main §A.3)](https://arxiv.org/html/2612.01524v1#A1.SS3)

## 與書庫其他文章的關係

RADAR 以固定的器官分割與 LLM 拆分的報告做器官層級對齊，是本篇 Table 1 最強的基線家族；ClassTell 把器官與發現都改成自由文字、由模型自己分割並以原解析度讀窗格，只用公開資料訓練，六個測試集平均 82.4 對 RADAR+ ft 77.4: [RADAR：腹部 CT 拆成 18 個器官對齊報告，146 種徵象可查](2026-09-21-radar-abdominal-ct-generalist.md)

ClassTell 的分割與文字查詢路徑沿用同團隊 VoxTell 的設計；VoxTell 錯誤分析指出它常把範圍畫大、漏掉小病灶，本篇則以整個窗格計分、並模擬從鄰近結構窗格計分來降低分割失誤對分類的影響: [CT 報告逐句分割：VoxTell 沒有一例分錯邊，錯在範圍與小病灶](2026-11-27-voxtell-ct-report-sentence-grounding-errors.md)

本篇以 LLM 從報告抽出的片語訓練 CT 分類器，並把 LLM 標註的測試集與原作者標籤的測試集分開報告；膝部 MRI 那篇則直接量測 LLM 報告標籤與影像判讀參考的差距，六種設定共錯 92/696 格，且改善報告標籤對下游影像模型的增益落在雜訊內: [膝部 MRI 報告轉標籤：六種 LLM 設定都錯的 92 格，加驗證也沒救](2026-12-04-knee-mri-llm-report-labels-shared-errors.md)

ClassTell 先分割該看的結構、再以原解析度重新編碼結構周圍的窗格；ReViCT 同樣先粗看、再在選定區域讀更細的體積，但位置由推理中的 selection head 決定，不需要先分割器官: [CT VLM 推理中回頭細看局部：結節 AUROC 0.949 勝 0.808](2026-12-08-revict-adaptive-3d-ct-inspection.md)

## 實務的啟發

- **先問「模型看的是哪裡」** — 本篇的消融顯示，把整份 CT 縮到固定網格並沒有比只看遮罩好，而在結構周圍以原解析度讀窗格多約 3 點。評估或自建 CT 多發現分類模型時，可借用這組對照（遮罩、外框、立方體、縮小整卷）檢查輸入方式是否限制了小發現；這是在 Merlin 腹部 CT 上量到的效果，換資料要重新量。
- **分割資料可以當分類的預訓練** — 同樣資料與設定下，分割預訓練多 7.7 點，比自監督 MAE 有效得多。手上有公開或院內分割標註的團隊，可以把它列入預訓練選項比較，但作者也顯示增益集中在病灶與紋理類發現。
- **測試標籤的來源要分開看** — 論文刻意不用自己的訓練抽取流程產生測試標籤，並把 LLM 標註的測試集與原作者標籤的測試集分開報告（84.7 對 79.0 只算後者）。採用 LLM 從報告抽標籤做評估時，這種分開報告、並先在已有人工標籤的資料上量一致性的作法值得照做。
- **領先的幅度要對照預先定義的門檻** — 作者事先以 ±2 點定義「ahead of」與「on par」，所以 CT-RATE 上對 NV-Reason-CT 只能說持平、CancerVerse 與 Gastric-X 上有三格 inconclusive。引用本篇結果時，這些細節比平均值更能說明模型在哪裡還沒有證據優於現有做法；這仍是單次訓練的離線結果，未經臨床驗證。

## References

- `main` — Moritz Langenberg, Raphael Stock, Jonathan Suprijadi, Yannick Kirchhoff, Maximilian Rokuss, Tassilo Wald, Benjamin Hamm, David Zimmerer, Aditya Rastogi, Kai Schlamp, Philipp Vollmuth, Fabian Isensee, Constantin Ulrich Harsy, Klaus H. Maier-Hein. *ClassTell: Universal Text-Promptable Finding Classification in 3D Medical Images*. arXiv:2612.01524v1, 2026. HTML：https://arxiv.org/html/2612.01524v1 ；用到的深鏈：[§1](https://arxiv.org/html/2612.01524v1#S1)、[§2](https://arxiv.org/html/2612.01524v1#S2)、[Figure 2](https://arxiv.org/html/2612.01524v1#S2.F2)、[§3](https://arxiv.org/html/2612.01524v1#S3)、[§3.1](https://arxiv.org/html/2612.01524v1#S3.SS1)、[§3.2](https://arxiv.org/html/2612.01524v1#S3.SS2)、[§3.3](https://arxiv.org/html/2612.01524v1#S3.SS3)、[§4.1](https://arxiv.org/html/2612.01524v1#S4.SS1)、[Table 1](https://arxiv.org/html/2612.01524v1#S4.T1)、[§4.2](https://arxiv.org/html/2612.01524v1#S4.SS2)、[§4.3](https://arxiv.org/html/2612.01524v1#S4.SS3)、[§4.4](https://arxiv.org/html/2612.01524v1#S4.SS4)、[§5](https://arxiv.org/html/2612.01524v1#S5)、[Table 2](https://arxiv.org/html/2612.01524v1#S5.T2)、[Table 3](https://arxiv.org/html/2612.01524v1#S5.T3)、[Table 4](https://arxiv.org/html/2612.01524v1#S5.T4)、[§6](https://arxiv.org/html/2612.01524v1#S6)、[§A.3](https://arxiv.org/html/2612.01524v1#A1.SS3)、[§B.1](https://arxiv.org/html/2612.01524v1#A2.SS1)、[§B.3](https://arxiv.org/html/2612.01524v1#A2.SS3)、[§B.4](https://arxiv.org/html/2612.01524v1#A2.SS4)、[§E](https://arxiv.org/html/2612.01524v1#A5)
- `abstract` — arXiv abstract page, 2612.01524v1：https://arxiv.org/abs/2612.01524v1 （PDF：https://arxiv.org/pdf/2612.01524v1）
- `code` — MIC-DKFZ/ClassTell：https://github.com/MIC-DKFZ/ClassTell

[Home](../) · [AI Papers](./)
