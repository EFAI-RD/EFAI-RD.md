---
parent: AI Papers
nav_order: 1
title: "CT 當訓練老師：胸片模型 15 項外部比較全數勝過胸片報告監督"
catalog_id: "arxiv:2612.44310"
editors:
  - "Clare"
refs:
  main:
    title: "Tomographic supervision expands what models learn from chest radiographs"
    url: "https://arxiv.org/html/2612.44310v1"
  abs:
    title: "arXiv abstract page: 2612.44310v1"
    url: "https://arxiv.org/abs/2612.44310v1"
  pdf:
    title: "arXiv PDF: 2612.44310v1"
    url: "https://arxiv.org/pdf/2612.44310v1"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# CT 當訓練老師：胸片模型 15 項外部比較全數勝過胸片報告監督

## 來源

- 團隊：Hanbin Ko、Sung Hye Kong、Gyeonghyun Cho、Yisak Kim、Changi Kim、Jin Hwan Kim、Dongheon Lee 與 Chang Min Park（通訊作者）。單位為 Seoul National University 研究所（Interdisciplinary Program in Bioengineering；Integrated Major in Innovative Medical Science）、Seoul National University College of Medicine 與 Seoul National University Hospital（內科、放射科）、Seoul National University Bundang Hospital 內科、Seoul National University Medical Research Center 的 Institute of Medical and Biological Engineering，以及 Chungnam National University College of Medicine 放射科。[(ref: abstract)](https://arxiv.org/abs/2612.44310v1) [(ref: pdf p.1)](https://arxiv.org/pdf/2612.44310v1#page=1)
- 論文：*Tomographic supervision expands what models learn from chest radiographs*，arXiv:2612.44310v1（cs.CV；cs.AI），2026-12-28 提交，目前只有 v1；arXiv 註記為 36 頁、4 張圖、5 張 extended data 圖、5 張 extended data 表與 6 張補充表，未註記發表場合；授權為 CC BY 4.0。[(ref: abstract)](https://arxiv.org/abs/2612.44310v1)
- 識別碼：arXiv [2612.44310](https://arxiv.org/abs/2612.44310v1)；DOI [10.48550/arXiv.2612.44310](https://doi.org/10.48550/arXiv.2612.44310)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.44310v1)、[PDF v1](https://arxiv.org/pdf/2612.44310v1)。
- 程式與權重：程式庫 [lukeingawesome/LUCAS](https://github.com/lukeingawesome/LUCAS)（MIT 授權）；LUCAS-Report、LUCAS-CT、LUCAS-Tri 三個胸片編碼器以 CC BY-NC 4.0 釋出於 Hugging Face（[LUCAS-Tri](https://huggingface.co/lukeingawesome/LUCAS-Tri)），限研究用途、未獲准臨床使用。訓練時用的 CT 體積老師模型未釋出，程式改為接受任一 CT 編碼器預先算好的特徵；首爾大學醫院（SNUH）與其他韓國醫院的影像與病歷不公開。[(ref: main Code availability)](https://arxiv.org/html/2612.44310v1#Sx2) [(ref: main Data availability)](https://arxiv.org/html/2612.44310v1#Sx1)
- 研究性質：完整的回溯性多中心研究，核心方法已實作並以三個訓練 seed 重複；七個外部確認性假設事先寫進附時間戳的分析計畫，但計畫只向通訊作者索取，研究未登錄。[(ref: main §2.8)](https://arxiv.org/html/2612.44310v1#S2.SS8) [(ref: main §2.1)](https://arxiv.org/html/2612.44310v1#S2.SS1)
- 證據邊界：本文數值以 arXiv v1 HTML 版正文、Extended Data Table 1–5 與 Supplementary Table 2、3、5、6 為準；Supplementary Table 1 與 4 在論文中是整頁影像，Supplementary Data 1–3 是附檔試算表，本文未引用其中只在這些地方出現的數值。

**編輯：** Clare

同一批 167,427 張胸片、同一個網路與訓練排程，只把監督訊號從胸片報告換成同一位病人 1 天內的 CT（體積加報告），得到的 LUCAS-Tri 在七個外部世代的 15 項肺、心血管與骨骼比較上全數顯著勝過以胸片報告監督的對照，三個肺癌風險世代合併的 C-index 由 0.708 升到 0.759。[(ref: main §3.1)](https://arxiv.org/html/2612.44310v1#S3.SS1) [(ref: main Extended Data Table 2)](https://arxiv.org/html/2612.44310v1#A2.T2)

## 流程

![上半 (a) 標題「訓練時換老師，部署時只讀胸片（論文 Figure 1、§2.3–2.6）」。由左至右：淺藍底藍框「SNUH 訓練病人／167,427 張正面胸片／各與 1 天內同病人 CT 配對（146,624 次 CT）」，箭頭指向淺藍底藍框「同一個胸片編碼器 ViT-B/14／同一批胸片、同一訓練排程／三個 seed（42／43／44）」；再由此分出四個箭頭到縱向排列的四個老師框：灰底灰框「CXR-Report 老師：胸片報告」、淺橘底橘框「LUCAS-Report 老師：CT 報告」與「LUCAS-CT 老師：CT 體積」、較深橘底深橘框「LUCAS-Tri 老師：CT 體積＋CT 報告」，下方灰字註明「只換老師（SigLIP 對比式對齊）；CT 與文字分支訓練後丟棄」。四個老師框以灰色箭頭匯入淺綠底綠框「部署：只輸入一張胸片 → 凍結特徵」，再接淺綠底綠框「SNUH 擬合的線性／Cox 規則原樣套用到 7 個外部世代」。右下為灰色虛線框，寫對照組 CXR-Report-1.3M（1,340,545 張初診胸片、胸片報告監督）與 6 個公開胸片基礎模型，以及不靠判讀胸片的參考標準：病理／試驗判定、CT 鈣化分數、DXA、追蹤期間事件。下半 (b) 為森林圖，標題註明數值取自 Extended Data Table 3、Hospital A 的 CAC 兩列取自 Extended Data Table 2。橫軸為 LUCAS-Tri − CXR-Report 的百分點差（刻度 −2 到 8），垂直黑色虛線在 0。由上而下 15 列：藍色肺部五列（NLST 肺癌風險 +3.0、PLCO set 2 肺癌風險 +4.9、MIMIC 肺癌風險 +6.2、MIMIC 肺癌偵測 +2.8、Kosin 肺癌偵測 +0.9），紅色心血管五列（MIMIC ASCVD 事件風險 +2.4、Hospital A CAC >0 +4.9、Hospital A CAC ≥100 +5.5、Hospital C CAC >0 +4.3、Hospital C CAC ≥100 +4.1），紫色骨骼五列（Hospital A 骨質疏鬆偵測 +3.7、Hospital B 骨質疏鬆偵測 +5.9、Hospital A 骨折風險 +2.2、Hospital B 骨折風險（排除第 1 年）+3.4、MIMIC 骨折風險 +3.5）；隔一小段後最底一列為灰色對照「VinDr-CXR 18 項讀片者標註」−0.7，是唯一落在虛線左側的一列。每列為圓點加橫線，右側標點估計值；圖例在右下角，依序為肺、心血管、骨骼、對照。](assets/lucas-ct-supervised-chest-radiograph.png)

*圖：本書庫依論文 [Figure 1](https://arxiv.org/html/2612.44310v1#S1.F1)、[§2.3–2.6](https://arxiv.org/html/2612.44310v1#S2.SS3) 的設計（上），以及 [Extended Data Table 3](https://arxiv.org/html/2612.44310v1#A2.T3) 與 [Extended Data Table 2](https://arxiv.org/html/2612.44310v1#A2.T2) 的數值（下）重繪，未轉載論文圖。下半 15 列中只有 Hospital A 的兩列 CAC 取自 Extended Data Table 2（常態近似 95% CI），其餘為 1,000 或 2,000 次配對 bootstrap 的 95% CI；Kosin 的區間由該院在院內算出。灰色的 VinDr-CXR 一列以讀片者對胸片的判讀為參考標準，不屬於 15 項外部臨床比較。*

## 背景／問題

胸片模型通常以放射科醫師對胸片的判讀來訓練與測試：報告、從報告抽出的標籤或讀片者標註。作者指出，若讀片者漏掉某個發現，它在訓練與測試資料裡都會被標成「沒有」，同樣漏掉它的模型反而被算成答對；要看見這種盲點，需要不依賴判讀胸片本身的參考，例如病理、CT、追蹤影像或後續臨床事件。[(ref: main §1)](https://arxiv.org/html/2612.44310v1#S1)

作者用引用文獻支撐這個前提：讀片者漏掉 19% 以結節表現的肺癌，且漏判病例有 71% 伴隨結構重疊；年長急診病人胸片上可見的中重度椎體骨折只有約一半被報告；CT 上看得到的冠狀動脈鈣化約三分之一沒有寫進 CT 報告。這些數字來自論文引用的既有研究，不是本研究的量測。[(ref: main §1)](https://arxiv.org/html/2612.44310v1#S1)

在此前提下，作者問的是：在訓練時用同一位病人的 CT（報告、體積或兩者）當老師，胸片模型是否比用胸片自己的報告學到更多，而且即使配對資料少得多也是如此。作者指出既有做法多用由 CT 模擬的胸片、CT scout 影像或特定任務的真實配對，LUCAS（Learning Using Chest CT As Supervision）是他們所知第一個以大規模真實臨床胸片與同病人 CT 體積及報告配對訓練的胸片基礎模型。[(ref: main §1)](https://arxiv.org/html/2612.44310v1#S1)

## 方法摘要

- **只換老師的對照設計** — 167,427 張胸片、ViT-B/14 編碼器、資料增強、20 epoch 排程與三個 seed 全部固定，只改變對齊目標：胸片報告（CXR-Report）、CT 報告（LUCAS-Report）、CT 體積（LUCAS-CT）或 CT 體積加 CT 報告（LUCAS-Tri）。[(ref: main §2.4)](https://arxiv.org/html/2612.44310v1#S2.SS4) [(ref: main Figure 1)](https://arxiv.org/html/2612.44310v1#S1.F1)
- **以資料量取代老師的兩個對照** — CXR-Report-1.3M 以同樣方式在 1,340,545 張初診胸片上用胸片報告訓練；另把 LUCAS-Tri 訓練在配對集的 30%（50,273 張）與 10%（16,777 張）巢狀子集上。[(ref: main §2.3)](https://arxiv.org/html/2612.44310v1#S2.SS3)
- **部署只看胸片** — 訓練後丟棄 CT 與文字分支，在凍結的胸片特徵上擬合線性（二元終點）或 Cox（時間至事件終點）預測規則；規則只在 SNUH 訓練病人上擬合一次，原樣套用到 SNUH 內部測試與七個外部世代，不做在地重新校正。[(ref: main §2.6)](https://arxiv.org/html/2612.44310v1#S2.SS6) [(ref: main §3.1)](https://arxiv.org/html/2612.44310v1#S3.SS1)
- **不靠判讀胸片的參考標準** — 外部比較的參考是病理、試驗判定或病歷確認的肺癌、CT 上的 Agatston 鈣化分數、DXA 骨密度，以及追蹤期間的肺癌、ASCVD 事件與骨折。[(ref: main §4)](https://arxiv.org/html/2612.44310v1#S4) [(ref: main Appendix A Endpoints)](https://arxiv.org/html/2612.44310v1#A1.SSx1)
- **比較對象** — 除上述五個自訓模型外，也以相同的預測規則、bootstrap 重抽樣與在地調整抽樣評估六個公開胸片模型：Ark+、MedSigLIP、CLEAR（標籤或文字監督）與 RAD-DINO、EVA-X、CheXFound（影像自監督）。[(ref: main §2.5)](https://arxiv.org/html/2612.44310v1#S2.SS5)

## 方法詳解

- **配對與切分** — SNUH 兩個院區（三級醫院與健檢中心，2003-04-18 至 2023-12-31）有 303,844 次胸部 CT（299,675 位病人）連得上長期病歷。病人以雜湊值一次切成訓練 243,148 人、驗證 11,030 人、內部測試 45,497 人；所有任務共 65,281 位驗證與測試病人排除於每一個預訓練語料之外，包括 CT 老師、文字編碼器與資料量對照。訓練病人中 1 個日曆天內有 CT 的正面胸片有 175,047 張，品質篩選後留下 167,427 張，配對 146,624 次 CT，其中 94.3% 與胸片同一天。[(ref: main §2.2)](https://arxiv.org/html/2612.44310v1#S2.SS2) [(ref: main §2.3)](https://arxiv.org/html/2612.44310v1#S2.SS3) [(ref: main Supplementary Note 5)](https://arxiv.org/html/2612.44310v1#A3.SSx5.SSS0.Px1)
- **胸片編碼器** — ViT-B/14（86.6M 參數，12 個 block、寬 768），輸入補成正方形後縮放到 560×560，得 1,600 個 patch token；下游特徵為 class token 與平均 patch token 串接的 1,536 維向量。預訓練資料增強只有小幅旋轉、平移與亮度對比變化，不做翻轉以免改變左右側。MIMIC-CXR 影像未進入任何預訓練階段。[(ref: main §2.4)](https://arxiv.org/html/2612.44310v1#S2.SS4) [(ref: main Supplementary Note 5)](https://arxiv.org/html/2612.44310v1#A3.SSx5.SSS0.Px2) [(ref: main Supplementary Note 5)](https://arxiv.org/html/2612.44310v1#A3.SSx5.SSS0.Px3)
- **CT 體積老師** — 以 JECT joint-embedding predictive learning 在 SNUH 訓練切分的 CT 與公開 CT-RATE 上訓練的胸部 CT 編碼器（重取樣為 1.5 mm 等向體素），凍結後以 343 個 1,024 維 patch token 表示每個 CT 體積；一個依已驗證 CT protocol（低劑量、顯影、非顯影）條件化的 attention pooler（4 個 query slot、8 個 head）把它映射到 512 維共享空間。[(ref: main §2.4)](https://arxiv.org/html/2612.44310v1#S2.SS4) [(ref: main Supplementary Note 5)](https://arxiv.org/html/2612.44310v1#A3.SSx5.SSS0.Px3)
- **報告文字老師** — chest2vec（Qwen3-Embedding 0.6B 以 SNUH 訓練切分的胸部放射報告調適）處理報告的 findings 與 impression，權重凍結、只訓練 rank-16 的 LoRA adapter；CT 報告截斷於 384 token（中位數 49 個英文字），胸片報告截斷於 256 token。[(ref: main §2.4)](https://arxiv.org/html/2612.44310v1#S2.SS4) [(ref: main Supplementary Note 5)](https://arxiv.org/html/2612.44310v1#A3.SSx5.SSS0.Px3)
- **對齊目標** — 雙向 pairwise sigmoid 對比損失（SigLIP）；共用同一次 CT 或報告文字完全相同的胸片互為正例，同一位病人的配對從負例中遮除。LUCAS-CT 平均兩個胸片對 CT 體積的損失（經條件化與未條件化的 pooler），LUCAS-Tri 再以權重 1 加入胸片對 CT 報告的損失。[(ref: main §2.4)](https://arxiv.org/html/2612.44310v1#S2.SS4)
- **訓練設定** — 五張 NVIDIA RTX A6000、每張 48 張胸片（全域對比 batch 240）、bfloat16、AdamW（weight decay 0.05、5% 線性 warmup、cosine decay），backbone 學習率 2×10⁻⁵、投影頭／pooler／LoRA 為 1×10⁻⁴，各模型相同。每個 run 以 SNUH 驗證集的跨模態檢索選一個 checkpoint（LUCAS-CT 與 LUCAS-Tri 用 recall@5，報告監督模型用 recall@1），從不使用下游標籤或測試資料。[(ref: main §2.4)](https://arxiv.org/html/2612.44310v1#S2.SS4) [(ref: main Supplementary Note 5)](https://arxiv.org/html/2612.44310v1#A3.SSx5.SSS0.Px3)
- **資料量對照** — CXR-Report-1.3M 使用 1,338,786 位訓練病人的全部 1,340,545 張初診正面胸片，其中 314,617 份異常、1,025,928 份正常報告，正常片每 epoch 抽樣 500,000 張。10% 與 30% 子集以病人為單位從配對集抽出。[(ref: main §2.3)](https://arxiv.org/html/2612.44310v1#S2.SS3) [(ref: main Supplementary Note 5)](https://arxiv.org/html/2612.44310v1#A3.SSx5.SSS0.Px1)
- **預測規則** — 二元終點用 L2 正則化 logistic regression、反盛行率類別權重，擬合時取全部陽性與最多 10 倍抽樣的陰性；時間至事件終點用線性 Cox 模型。規則只輸出連續分數，不設臨床決策閾值；除 CAC 與 ASCVD 事件外超參數固定。[(ref: main §2.6)](https://arxiv.org/html/2612.44310v1#S2.SS6) [(ref: main Supplementary Note 5)](https://arxiv.org/html/2612.44310v1#A3.SSx5.SSS0.Px5)
- **統計** — 三 seed 模型的估計值為各 seed 指標的平均。表格的 95% CI 與雙側 P 來自同一組 1,000 次病人層級共享重抽樣（CAC 為 2,000 次），跨列以 Benjamini-Hochberg q 值控制。七個確認性假設（H1 肺癌風險、H2 骨折風險、H3a–d 三個 Agatston 閾值與其平均的 CAC 偵測、H4 骨質疏鬆偵測）各自以 common-effect inverse-variance 合併其世代，再以 Holm 校正七個檢定；敏感度分析另加入跨 seed 變異，並改用 REML 隨機效應與 Hartung-Knapp 區間。[(ref: main §2.7)](https://arxiv.org/html/2612.44310v1#S2.SS7) [(ref: main §2.8)](https://arxiv.org/html/2612.44310v1#S2.SS8)
- **論文未交代** — 預先指定的分析計畫只寫「可向通訊作者索取」，讀者無法比對確認性假設的原始文字；CT 體積老師的權重未釋出，從公開材料無法重現 LUCAS-CT 與 LUCAS-Tri 的訓練本身；ASCVD 事件的 Cox 規則 weight decay 與訓練輪數「依模型在 SNUH 驗證病人上選擇」，選出的值未列出。[(ref: main §2.8)](https://arxiv.org/html/2612.44310v1#S2.SS8) [(ref: main Code availability)](https://arxiv.org/html/2612.44310v1#Sx2) [(ref: main Supplementary Note 5)](https://arxiv.org/html/2612.44310v1#A3.SSx5.SSS0.Px5)

## 資料與實驗

**外部測試世代**（每位病人一張胸片；預測規則皆在 SNUH 擬合後原樣套用）[(ref: main Extended Data Table 1)](https://arxiv.org/html/2612.44310v1#A2.T1) [(ref: main Supplementary Table 5)](https://arxiv.org/html/2612.44310v1#A3.T5)

| 世代（國家） | 任務 | 病人數 | 事件／陽性 | 參考標準 |
|---|---|---|---|---|
| NLST（美國，RCT，2002–2004） | 肺癌風險 | 5,150 | 207 | 試驗判定的新發肺癌 |
| PLCO set 2（美國，RCT，1993–2001） | 肺癌風險 | 11,155 | 442 | 試驗判定的新發肺癌 |
| MIMIC（美國，2011–2016） | 肺癌風險 | 29,286 | 294 | 病歷記錄的新發肺癌（>90 天） |
| MIMIC | 肺癌偵測 | 32,833 | 764 | 病歷記錄、索引胸片時已有的肺癌 |
| MIMIC | ASCVD 事件風險 | 20,348 | 770 | 新發 ASCVD 事件 |
| MIMIC | 骨折風險 | 24,257 | 894 | 新發主要骨質疏鬆性骨折（年齡 ≥50） |
| Hospital A（韓國） | CAC 偵測（2020–2022） | 4,247 | 2,107／1,032 | CT Agatston >0／≥100 |
| Hospital A | 骨質疏鬆偵測 | 78,018 | 10,531 | DXA T ≤ −2.5 |
| Hospital A | 骨折風險 | 88,810 | 946 | 新發主要骨質疏鬆性骨折（未依治療設限） |
| Hospital B（韓國，2010–2019） | 骨質疏鬆偵測 | 9,398 | 2,897 | DXA T ≤ −2.5 |
| Hospital B | 骨折風險 | 9,842 | 220 | 新發主要骨質疏鬆性骨折（>1 年、未治療） |
| Hospital C（韓國，2018–2020） | CAC 偵測 | 972 | 440／154 | CT Agatston >0／≥100 |
| Kosin（韓國，院內安全區執行） | 肺癌偵測 | 12,200 | 2,750（另 450 例良性結節） | 切片確認的癌 vs 良性／CT 正常 |
| VinDr-CXR（越南） | 18 項讀片者發現 | 3,000 張 | 依發現而定 | 胸片的共識判讀 |

Kosin 是病例對照設計（陽性 22.5%），由一位作者在韓國 AI-Hub 資料安全區內以凍結的推論套件執行，只回傳彙總指標；六個公開模型都以 MIMIC-CXR 預訓練（Ark+ 另含 VinDr-CXR），所以它們在這兩個世代的分數不是獨立外部測試。[(ref: main Appendix A)](https://arxiv.org/html/2612.44310v1#A1.SSx1.SSS0.Px1) [(ref: main Supplementary Table 5)](https://arxiv.org/html/2612.44310v1#A3.T5) [(ref: main §2.5)](https://arxiv.org/html/2612.44310v1#S2.SS5)

**重製 Extended Data Table 2：七個預先指定的外部確認性檢定（LUCAS-Tri 對 CXR-Report，三 seed 平均）**[(ref: main Extended Data Table 2)](https://arxiv.org/html/2612.44310v1#A2.T2)

| ID | 外部終點（世代；k） | N／事件 | LUCAS | CXR-Rep | Common Δ（95% CI） | Holm P | Seed+pt 95% CI | REML HK Δ（95% CI；I²） |
|---|---|---|---|---|---|---|---|---|
| H1 | 肺癌風險，C（NLST、PLCO set 2、MIMIC；3） | 45,591／943 | 0.759 | 0.708 | +0.050（+0.040；+0.060） | <0.001 | +0.034；+0.060 | +0.048（+0.010；+0.086；65%） |
| H2 | 骨折風險（主要骨質疏鬆性骨折），C（Hospital A、Hospital B、MIMIC；3） | 124,916／2,205 | 0.802 | 0.775 | +0.023（+0.018；+0.027） | <0.001 | +0.018；+0.030 | +0.023（−0.006；+0.052；86%） |
| H3a | CAC >0，AUROC（Hospital A；1） | 4,247／2,107 | 0.783 | 0.735 | +0.049（+0.042；+0.055） | <0.001 | +0.023；+0.074 | NA |
| H3b | CAC ≥100，AUROC（Hospital A；1） | 4,247／1,032 | 0.802 | 0.747 | +0.055（+0.047；+0.064） | <0.001 | +0.025；+0.086 | NA |
| H3c | CAC >400，AUROC（Hospital A；1） | 4,247／456 | 0.830 | 0.747 | +0.083（+0.069；+0.097） | <0.001 | +0.028；+0.138 | NA |
| H3d | CAC 三閾值平均，AUROC（Hospital A；1） | 4,247／NA | 0.805 | 0.743 | +0.062（+0.055；+0.070） | <0.001 | +0.027；+0.098 | NA |
| H4 | 骨質疏鬆偵測 T ≤ −2.5，AUROC（Hospital A、Hospital B；2） | 87,416／13,428 | 0.921 | 0.882 | +0.040（+0.038；+0.041） | <0.001 | +0.035；+0.050 | +0.048（−0.091；+0.187；99%） |

原表註明 LUCAS 與 CXR-Rep 兩欄是分別合併的絕對值，與合併的配對差 Common Δ 分開計算，所以兩欄相減不一定等於 Common Δ；H2 依預先指定納入 Hospital B 全部 11,849 位病人。[(ref: main Extended Data Table 2)](https://arxiv.org/html/2612.44310v1#A2.T2)

**各老師的貢獻（外部世代平均，不含 Kosin；論文正文報告的差值，百分點）**[(ref: main §3.3)](https://arxiv.org/html/2612.44310v1#S3.SS3)

| 任務 | LUCAS-Report − CXR-Report | LUCAS-CT − LUCAS-Report |
|---|---|---|
| 肺癌風險 | +3.5（+2.4 至 +4.5） | +0.5（−0.4 至 +1.6） |
| CAC 偵測 | +3.8（+3.0 至 +4.6） | +1.6（+0.9 至 +2.3） |
| 肺癌偵測 | 介於 +0.8 至 +1.7（正文未逐項列出） | +1.6（+1.0 至 +2.2） |
| ASCVD 事件風險 | 介於 +0.8 至 +1.7（正文未逐項列出） | −0.9（−1.9 至 +0.0） |
| 骨質疏鬆偵測 | 介於 +0.8 至 +1.7（正文未逐項列出） | +4.2（+4.0 至 +4.3） |
| 骨折風險 | 介於 +0.8 至 +1.7（正文未逐項列出） | +2.4（+1.8 至 +3.0） |

正文只逐項列出 LUCAS-Report − CXR-Report 在肺癌風險與 CAC 偵測兩項的數值，其餘四項只給共同範圍且六項皆顯著；逐項數值在論文 Figure 3c。這組分解不在預先指定的分析計畫內。[(ref: main §3.3)](https://arxiv.org/html/2612.44310v1#S3.SS3) [(ref: main Supplementary Note 1)](https://arxiv.org/html/2612.44310v1#A3.SSx1.SSS0.Px2)

## 結果

- **確認性檢定** — LUCAS-Tri 在七個預先指定的外部確認性檢定全數勝過 CXR-Report（Holm P 皆 <0.001），在 15 項外部臨床比較的配對 95% CI 也全部不含 0。作者提醒同一世代內的比較共用病人，這個計數描述的是一致性。[(ref: main §3.1)](https://arxiv.org/html/2612.44310v1#S3.SS1) [(ref: main Extended Data Table 2)](https://arxiv.org/html/2612.44310v1#A2.T2)
- **肺** — MIMIC 的肺癌偵測 AUROC 升 +2.8（+2.2 至 +3.5），Kosin 病例對照集 +0.9（+0.7 至 +1.1）；NLST、PLCO set 2 與 MIMIC 共 45,591 人（943 例癌症）合併的肺癌風險 C-index 由 0.708 升到 0.759，合併差 +5.0（+4.0 至 +6.0）。[(ref: main §3.1)](https://arxiv.org/html/2612.44310v1#S3.SS1)
- **心血管與骨骼** — CAC >0 的 AUROC 在 Hospital A 升 +4.9、Hospital C 升 +4.3；MIMIC 的 ASCVD 事件風險 C-index 升 +2.4（+1.4 至 +3.3）；骨質疏鬆偵測在 Hospital A 與 B 合併升 +4.0（+3.8 至 +4.1），骨折風險在 Hospital A、B 與 MIMIC 合併升 +2.3（+1.8 至 +2.7）。[(ref: main §3.1)](https://arxiv.org/html/2612.44310v1#S3.SS1)
- **其他指標與內部測試** — 以 AUPRC 計，LUCAS-Tri 在 15 項全數領先、14 項顯著；在 SNUH 內部測試的 7 項比較全數領先、5 項顯著，CI 含 0 的是肺癌風險（−0.1 至 +2.8）與骨折風險（−0.2 至 +3.3）。[(ref: main §3.1)](https://arxiv.org/html/2612.44310v1#S3.SS1) [(ref: main Supplementary Table 6)](https://arxiv.org/html/2612.44310v1#A3.T6)
- **敏感度分析** — 排除索引胸片後 1 年內有事件或設限的病人，7 項風險預測比較仍全數顯著領先（+2.5 至 +6.2）；兩個模型都加上年齡與性別後仍全數顯著（+1.5 至 +5.0）；改用固定時間點的 Uno's C-index 亦同（+2.0 至 +6.4）。[(ref: main §3.1)](https://arxiv.org/html/2612.44310v1#S3.SS1) [(ref: main Extended Data Table 4)](https://arxiv.org/html/2612.44310v1#A2.T4)
- **資料量無法取代老師** — CXR-Report-1.3M 在 VinDr-CXR 讀片者標註上比 CXR-Report 多 +1.3（+0.6 至 +2.1），但 LUCAS-Tri 在 15 項外部比較全數顯著勝過它；只用 16,777 對配對（配對集的十分之一、約八十分之一的胸片數）訓練的 LUCAS-Tri，仍在 15 項全數領先 CXR-Report-1.3M、13 項顯著。由於 134 萬張初診胸片與需要 1 天內有 CT 的配對集病例組成不同，作者另在配對集內比較：10% 配對訓練的 LUCAS-Tri 對上全部配對訓練的 CXR-Report，15 項全數領先、14 項顯著。[(ref: main §3.2)](https://arxiv.org/html/2612.44310v1#S3.SS2)
- **對公開模型** — 在每一項比較中取 CXR-Report、CXR-Report-1.3M 與六個公開模型裡最強者，LUCAS-Tri 在 15 項全數領先、13 項顯著（未校正的配對 95% CI）；六個公開模型各自至少在一項比較中是最強者。[(ref: main §3.2)](https://arxiv.org/html/2612.44310v1#S3.SS2) [(ref: main Supplementary Table 2)](https://arxiv.org/html/2612.44310v1#A3.T2)
- **老師記錄了什麼，模型就多學什麼** — 配對訓練報告中，肺結節或腫塊在胸片報告的肯定提及率為 8.8%、CT 報告為 50.4%；冠狀動脈鈣化在 CT 報告為 3.6%，在 167,427 份胸片報告中只有 1 份。低骨密度在 CT 報告中只有 41 份提及（0.02%），637 位符合 DXA 骨質疏鬆閾值的 SNUH 訓練病人，兩種報告都沒有任何一份提及。對應地，CT 報告相對胸片報告的增益以肺癌風險與 CAC 偵測最大，CT 體積相對 CT 報告的增益以骨質疏鬆偵測與骨折風險最大。[(ref: main §3.3)](https://arxiv.org/html/2612.44310v1#S3.SS3) [(ref: main Supplementary Note 2)](https://arxiv.org/html/2612.44310v1#A3.SSx2.SSS0.Px1)
- **加上 CT 報告的邊際效益** — LUCAS-Tri 相對 LUCAS-CT 只在 ASCVD 事件風險明顯提升（+1.6，+0.8 至 +2.4），其他五項變化都在 1 個百分點內；15 項外部比較中，LUCAS-CT 顯著高於 LUCAS-Tri 5 項、低於 2 項。[(ref: main §3.3)](https://arxiv.org/html/2612.44310v1#S3.SS3) [(ref: main Supplementary Table 2)](https://arxiv.org/html/2612.44310v1#A3.T2)
- **68 項 CT 報告發現與讀片者標註** — 依胸片報告記錄該發現的方式分層，LUCAS-Tri 相對 CXR-Report 在 SNUH 的平均增益為：明確報告的 6 項 +0.3、低報的 37 項 +1.8、胸片上看不見的 25 項 +2.1；MIMIC 依序為 +1.0、+2.1、+2.8。在唯一以讀片者判讀胸片為參考的 VinDr-CXR 上，LUCAS-Tri 反而比 CXR-Report 低 0.7（−1.3 至 −0.1）。作者說明這可能是 CXR-Report 較貼近讀片者，也可能是 LUCAS-Tri 偵測到讀片者漏掉而被標為「沒有」的發現，單一資料集上的小差距無法區分兩者。[(ref: main §3.3)](https://arxiv.org/html/2612.44310v1#S3.SS3) [(ref: main §4)](https://arxiv.org/html/2612.44310v1#S4) [(ref: main Extended Data Fig. 3)](https://arxiv.org/html/2612.44310v1#A2.F3)
- **次族群** — 76 個預先指定、事件數至少 50 的外部年齡、性別、種族與吸菸次族群中，LUCAS-Tri 領先 75 個、顯著領先 67 個，沒有任何一個顯著落後；美國世代唯一未達顯著的白人與黑人次族群是 MIMIC 黑人病人的 ASCVD 事件風險（+1.8，−0.1 至 +3.7）。[(ref: main §3.4)](https://arxiv.org/html/2612.44310v1#S3.SS4)
- **在地重新擬合** — 用外部世代自己的病人重擬預測規則時，CAC、骨質疏鬆與 PLCO set 2、MIMIC 的肺癌風險，小樣本下的領先幅度大於用全部在地病人時，例如 PLCO set 2 用 250 人時 +5.5、全部時 +2.9，Hospital B 骨質疏鬆用 25 人時 +8.5、全部時 +3.0；NLST 例外，100 人時 +2.2 且沒有 seed 顯著、全部時 +4.5。14 條在中央評分的調整曲線共 86 個樣本數中，三 seed 平均在每一點都偏向 LUCAS-Tri，44 點三個 seed 都顯著領先；對上各點最強的公開模型，79 點領先、其餘 7 點最多落後 1.1。[(ref: main §3.4)](https://arxiv.org/html/2612.44310v1#S3.SS4) [(ref: main Figure 4)](https://arxiv.org/html/2612.44310v1#S3.F4)

## 限制

作者自述：

- 回溯性研究、預訓練資料來自單一機構，且只評估 discrimination；因預測規則未在地重新校正，絕對風險在臨床使用前需要在地校準。[(ref: main §4)](https://arxiv.org/html/2612.44310v1#S4) [(ref: main §2.7)](https://arxiv.org/html/2612.44310v1#S2.SS7)
- 與 CT 配對的病人和其他胸片病人的病例組成不同；作者以配對集內的 10% 子集比較來固定病例組成。[(ref: main §4)](https://arxiv.org/html/2612.44310v1#S4)
- 隨機效應敏感度分析中，骨質疏鬆偵測（+4.8，−9.1 至 +18.7）與骨折風險（+2.3，−0.6 至 +5.2）的合併增益因世代間差異大而不顯著（I² 分別 99% 與 86%）。[(ref: main §4)](https://arxiv.org/html/2612.44310v1#S4) [(ref: main Extended Data Table 2)](https://arxiv.org/html/2612.44310v1#A2.T2)
- Hospital A、B、C 與 Kosin 雖是不同機構，但病人識別碼依醫院而定，無法完全排除部分病人也在 SNUH 訓練病人之中。[(ref: main §4)](https://arxiv.org/html/2612.44310v1#S4)
- CT 老師是凍結的，且讀的是重取樣到 1.5 mm 等向體素的體積，比胸部 CT 原生平面解析度粗；對齊用的是固定權重的標準 sigmoid 對比損失，更高解析度或聯合訓練的老師、其他對齊目標可能轉移更多資訊。依預測採取行動是否改善臨床結果需要前瞻性評估。[(ref: main §4)](https://arxiv.org/html/2612.44310v1#S4)
- 68 項發現的標籤由公開 CT 報告標註器自動抽出，作者明說是次要基準、不是獨立裁定的參考標準；低報與胸片上看不見兩層的界線依賴臨床判斷。[(ref: main §3.3)](https://arxiv.org/html/2612.44310v1#S3.SS3) [(ref: main Appendix A)](https://arxiv.org/html/2612.44310v1#A1.SSx1.SSS0.Px4)

本書庫另外注意到：

- 骨質疏鬆的 WHO 閾值（T ≤ −2.5）依預先指定套用於所有成人，任何世代都沒有記錄停經狀態；Hospital A 的骨折世代保留了索引胸片後早期的骨折，也沒有依抗骨鬆治療設限，與其他骨折世代的定義不同。[(ref: main Appendix A)](https://arxiv.org/html/2612.44310v1#A1.SSx1.SSS0.Px3) [(ref: main Supplementary Note 3)](https://arxiv.org/html/2612.44310v1#A3.SSx3.SSS0.Px2)
- 15 項外部比較中，2 項來自美國的 NLST 與 PLCO 試驗世代、4 項來自 MIMIC、9 項來自四家韓國醫院；NLST 與 PLCO 是數位化的屏片，作者在看到結局前以 SNUH 參考分布做固定的強度對應。[(ref: main Extended Data Table 1)](https://arxiv.org/html/2612.44310v1#A2.T1) [(ref: main Supplementary Note 3)](https://arxiv.org/html/2612.44310v1#A3.SSx3.SSS0.Px1)
- 論文說明程式碼撰寫、審查與測試及文字編修使用了大型語言模型輔助（Claude Opus 5.5、GPT-6.2），並由作者審閱全部程式與驗證所有科學主張。[(ref: main Appendix A)](https://arxiv.org/html/2612.44310v1#A1.SSx3)

## 與書庫其他文章的關係

兩篇都在訓練時拿同一位病人的 CT 當老師、部署時只看胸片：DiCT 用由 CT 模擬出的 DRR 胸片蒸餾 VLM 的問答推理，LUCAS 用 167,427 張真實臨床胸片與 CT 體積及報告做對比式對齊，並以外部世代的病理、鈣化分數、DXA 與追蹤事件評估: [胸片 VLM 向 CT 老師學推理：一個主幹勝過重建 CT，另一個仍落後](2026-11-27-dict-cxr-vlm-ct-teacher-distillation.md)

兩篇都固定胸片與評估條件、只改換胸片編碼器的預訓練監督，再以凍結特徵加任務頭比較：該研究比的是全域到區域九種圖文目標的粒度，LUCAS 比的是監督來源換成胸片報告、CT 報告或 CT 體積: [胸片編碼器該學全域還是局部？九種預訓練目標、五項任務](2026-09-30-cxr-vlp-granularity-controlled-study.md)

兩篇都碰到「報告沒提到」被當成「沒有」的問題：該篇顯示查核模型對未提及發現的解讀約定會改變量到的增益，LUCAS 則以 CT 與臨床結局取代胸片判讀當參考，並在唯一以讀片者標註為參考的 VinDr-CXR 上看到方向相反的 −0.7: [「沒提到」算不算「沒有」？換一個查核模型，增益就跟著變](2026-10-23-unmentioned-findings-rl-cxr-report-checking.md)

## 實務的啟發

- **評估胸片模型時，先看參考標準是誰定的。** 本研究在不靠判讀胸片的參考上看到一致的增益，在讀片者標註的 VinDr-CXR 上卻是小幅相反；作者自己也說這個差距無法區分兩種解釋。對採購或內部驗證而言，可借用的作法是至少準備一組以病理、CT 或追蹤結局為參考的測試集，而不只用報告抽出的標籤。
- **有胸片與 CT 配對檔案的醫院，監督來源可能比資料量更值得投資。** 在配對集內固定病例組成時，10% 配對訓練的 LUCAS-Tri 仍在 15 項中 14 項顯著勝過全部配對訓練的 CXR-Report；不過這是單一機構預訓練、回溯性的結果，換到其他院所的配對規則與 CT protocol 是否成立仍待驗證。
- **哪一種老師有用，取決於報告寫了什麼。** 低骨密度幾乎從不進報告，所以骨骼任務的增益來自 CT 體積而非 CT 報告；規劃以報告監督的模型時，可以先像論文那樣統計目標發現在訓練報告中的提及率，提及率接近零的任務不該期待報告監督學得會。
- **論文只報 discrimination，不能直接拿分數當風險。** 預測規則未在地校準，作者明說絕對風險需在地校準、模型輸出應由臨床人員審閱，只用來決定是否考慮 CT 或其他確認檢查；釋出的權重限研究用途、未獲准臨床使用。

## References

- **main** — Ko H, Kong SH, Cho G, Kim Y, Kim C, Kim JH, Lee D, Park CM. *Tomographic supervision expands what models learn from chest radiographs.* arXiv:2612.44310v1, 2026. https://arxiv.org/html/2612.44310v1
  - 深鏈：[Code availability](https://arxiv.org/html/2612.44310v1#Sx2)、[Data availability](https://arxiv.org/html/2612.44310v1#Sx1)、[§2.8](https://arxiv.org/html/2612.44310v1#S2.SS8)、[§2.1](https://arxiv.org/html/2612.44310v1#S2.SS1)、[§3.1](https://arxiv.org/html/2612.44310v1#S3.SS1)、[Extended Data Table 2](https://arxiv.org/html/2612.44310v1#A2.T2)、[§1](https://arxiv.org/html/2612.44310v1#S1)、[§2.4](https://arxiv.org/html/2612.44310v1#S2.SS4)、[Figure 1](https://arxiv.org/html/2612.44310v1#S1.F1)、[§2.3](https://arxiv.org/html/2612.44310v1#S2.SS3)、[§2.6](https://arxiv.org/html/2612.44310v1#S2.SS6)、[§4](https://arxiv.org/html/2612.44310v1#S4)、[Appendix A Endpoints (A1.SSx1)](https://arxiv.org/html/2612.44310v1#A1.SSx1)、[§2.5](https://arxiv.org/html/2612.44310v1#S2.SS5)、[§2.2](https://arxiv.org/html/2612.44310v1#S2.SS2)、[Supplementary Note 5 (A3.SSx5.SSS0.Px1)](https://arxiv.org/html/2612.44310v1#A3.SSx5.SSS0.Px1)、[Supplementary Note 5 (A3.SSx5.SSS0.Px2)](https://arxiv.org/html/2612.44310v1#A3.SSx5.SSS0.Px2)、[Supplementary Note 5 (A3.SSx5.SSS0.Px3)](https://arxiv.org/html/2612.44310v1#A3.SSx5.SSS0.Px3)、[Supplementary Note 5 (A3.SSx5.SSS0.Px5)](https://arxiv.org/html/2612.44310v1#A3.SSx5.SSS0.Px5)、[§2.7](https://arxiv.org/html/2612.44310v1#S2.SS7)、[Extended Data Table 1](https://arxiv.org/html/2612.44310v1#A2.T1)、[Supplementary Table 5](https://arxiv.org/html/2612.44310v1#A3.T5)、[Appendix A (A1.SSx1.SSS0.Px1)](https://arxiv.org/html/2612.44310v1#A1.SSx1.SSS0.Px1)、[§3.3](https://arxiv.org/html/2612.44310v1#S3.SS3)、[Supplementary Note 1 (A3.SSx1.SSS0.Px2)](https://arxiv.org/html/2612.44310v1#A3.SSx1.SSS0.Px2)、[Supplementary Table 6](https://arxiv.org/html/2612.44310v1#A3.T6)、[Extended Data Table 4](https://arxiv.org/html/2612.44310v1#A2.T4)、[§3.2](https://arxiv.org/html/2612.44310v1#S3.SS2)、[Supplementary Table 2](https://arxiv.org/html/2612.44310v1#A3.T2)、[Supplementary Note 2 (A3.SSx2.SSS0.Px1)](https://arxiv.org/html/2612.44310v1#A3.SSx2.SSS0.Px1)、[Extended Data Fig. 3](https://arxiv.org/html/2612.44310v1#A2.F3)、[§3.4](https://arxiv.org/html/2612.44310v1#S3.SS4)、[Figure 4](https://arxiv.org/html/2612.44310v1#S3.F4)、[Appendix A (A1.SSx1.SSS0.Px4)](https://arxiv.org/html/2612.44310v1#A1.SSx1.SSS0.Px4)、[Appendix A (A1.SSx1.SSS0.Px3)](https://arxiv.org/html/2612.44310v1#A1.SSx1.SSS0.Px3)、[Supplementary Note 3 (A3.SSx3.SSS0.Px2)](https://arxiv.org/html/2612.44310v1#A3.SSx3.SSS0.Px2)、[Supplementary Note 3 (A3.SSx3.SSS0.Px1)](https://arxiv.org/html/2612.44310v1#A3.SSx3.SSS0.Px1)、[Appendix A (A1.SSx3)](https://arxiv.org/html/2612.44310v1#A1.SSx3)、[Extended Data Table 3](https://arxiv.org/html/2612.44310v1#A2.T3)
- **abs** — arXiv abstract page: 2612.44310v1. https://arxiv.org/abs/2612.44310v1
- **pdf** — arXiv PDF: 2612.44310v1. https://arxiv.org/pdf/2612.44310v1

[Home](../) · [AI Papers](./)
