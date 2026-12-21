---
parent: AI Papers
nav_exclude: true
title: "在 CT 裡插入肺結節：七個 VLM 有四個反應不比假編輯大"
catalog_id: "arxiv:2611.40796"
editors:
  - "Clare"
refs:
  main:
    title: "Do 3D CT Vision-language Models See the Nodule? Paired Finding Insertion as a Label-free Audit"
    url: "https://arxiv.org/html/2611.40796v1"
  abs:
    title: "arXiv abstract page: 2611.40796v1"
    url: "https://arxiv.org/abs/2611.40796v1"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# 在 CT 裡插入肺結節：七個 VLM 有四個反應不比假編輯大

## 來源

- 團隊：Niklas C. Koser、Tristan Kirscher（共同第一作者）、Marten J. Finck、Sören Pirk。論文列出的單位為 Kiel University 的 Visual Computing and Artificial Intelligence 組（Koser、Finck、Pirk；Koser 為通訊作者）與 University of Strasbourg（Kirscher），另列 ICube Laboratory（CNRS UMR 7357）與 CLCC Institut-Strauss（Strasbourg）。[(ref: main title block)](https://arxiv.org/html/2611.40796v1) [(ref: abstract)](https://arxiv.org/abs/2611.40796v1)
- 論文：*Do 3D CT Vision-language Models See the Nodule? Paired Finding Insertion as a Label-free Audit*，arXiv:2611.40796v1（cs.CV），2026-11-30 提交，目前只有 v1；作者註記為 BVM 2027（Bildverarbeitung für die Medizin）接受論文的投稿版（同儕審查前），9 頁、3 張圖、1 張表；授權為 arXiv 非專屬散布授權 1.0。[(ref: abstract)](https://arxiv.org/abs/2611.40796v1)
- 識別碼：arXiv [2611.40796](https://arxiv.org/abs/2611.40796v1)；DOI [10.48550/arXiv.2611.40796](https://doi.org/10.48550/arXiv.2611.40796)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2611.40796v1)、[PDF v1](https://arxiv.org/pdf/2611.40796v1)。
- 程式與資料：作者寫明程式、分數與 Δs 分布「將釋出」，論文目前沒有附連結；影像只用公開的 TotalSegmentator、LIDC-IDRI 與 CT-RATE。[(ref: main §4)](https://arxiv.org/html/2611.40796v1#S4) [(ref: main §2.5)](https://arxiv.org/html/2611.40796v1#S2.SS5)
- 研究性質：完整的稽核研究，不是 pilot，也不提出新模型。七個公開 VLM 全部實際推論；合成插入在 55 個背景 CT 上做、以 Wilson 區間與病人層級 bootstrap 報告不確定性，另以 LIDC-IDRI 與 CT-RATE 的真實掃描驗證。所有模型都是 zero-shot 測試，沒有讀者研究。[(ref: main §2.3)](https://arxiv.org/html/2611.40796v1#S2.SS3) [(ref: main §4)](https://arxiv.org/html/2611.40796v1#S4)
- 證據邊界：本文數值以 arXiv v1 HTML 版正文與 Table 1 為準；論文圖 2、圖 3 中各點的數值只引用正文寫出的部分。每個模型實際使用的完整提示詞與另外兩種問法的原文，論文沒有列出，本文不引述。

**編輯：** Clare

在同一份胸部 CT 裡插入一顆結節、再和沒插入與「假編輯」的版本相比，七個公開 CT VLM 中有四個的 yes／no 分數對結節的反應不比對假編輯大，而反應最一致的 MedGemma 1.5 與 Qwen3-VL，對 20 mm 結節也只把病人分開到 AUC 0.72 與 0.76。[(ref: abstract)](https://arxiv.org/abs/2611.40796v1) [(ref: main §3.1)](https://arxiv.org/html/2611.40796v1#S3.SS1)

## 流程

![左右兩個面板。左側面板標題「(a) Paired finding insertion：同一位病人的 CT 比三次」，上排三個並列的實線圓角框：灰色框「原始 CT（clean）TotalSegmentator 55 個背景」、淺橘色框「插入發現（lesion）結節 3–30 mm、積液、氣胸」、淺藍色框「假編輯（sham）同區域、同雜訊 不改衰減值」；三框各以向下箭頭指向一個淺黃色寬框「同一個問題：「Is there a lung nodule in this chest CT? Answer with yes or no.」讀第一個答案 token 的 logits → presence score s = log-odds（yes 對 no）」；黃框再以向下箭頭指向淺綠色寬框「Δs = s(lesion) − s(clean)：paired response P = Δs > 0 的比例（55 個背景）；AUC = 有病灶與無病灶 CT 的分離度；finding-specific：P 的 Wilson 下界 > 0.5，且 lesion 也高於同位置的 sham」。右側面板標題「(b) 論文 Table 1：LIDC-IDRI 的 AUC，移除結節前 → 後」，縱軸「AUC（陽性 vs 陰性掃描）」刻度 0.0–1.0，灰色虛線水平線標示 0.5；七組直條由左至右為 M3D-LaMed、M3D-LaMed L2、Med3DVLM、CT-CHAT、NV-Reason-CT、MedGemma 1.5、Qwen3-VL，每組左邊藍色為「移除前（真實 LIDC-IDRI 結節）」：0.44、0.56、0.57、0.65、0.88、0.71、0.59；右邊橘色為「移除結節後」：0.43、0.57、0.56、0.65、0.60、0.60、0.51，每根直條上方標數值。](assets/ct-vlm-paired-nodule-insertion-audit.png)

*圖：本書庫依論文 [§2.1–§2.3](https://arxiv.org/html/2611.40796v1#S2) 與圖 1 重繪的稽核設計（左），右側數值取自論文 [Table 1](https://arxiv.org/html/2611.40796v1#S2.T1) 的 LIDC-IDRI 欄。左圖上排三個框是同一個背景 CT 的三種版本，下方兩框是計分方式；右圖藍色直條為真實結節仍在時、橘色直條為以同一掃描的無結節肺組織蓋掉結節後，與未修改的陰性掃描相比的 AUC。NV-Reason-CT 與 MedGemma 1.5 移除後明顯下降，CT-CHAT 前後都是 0.65。[(ref: main Figure 1)](https://arxiv.org/html/2611.40796v1#S2.F1) [(ref: main Table 1)](https://arxiv.org/html/2611.40796v1#S2.T1)*

## 背景／問題

能處理整個 CT 體積的 VLM 愈來愈多，評估通常用從放射報告衍生的問題，量的是模型答案和報告是否一致。作者指出，這種一致不能說明答案是否真的來自影像中的那個發現：先前研究已顯示 VLM 的空間推理接近隨機、也能在沒有影像時答對醫療 VQA。[(ref: main §1)](https://arxiv.org/html/2611.40796v1#S1)

要回答「模型有沒有對這個發現起反應」，需要在影像上做受控操作。醫學物理的 model observer 傳統是在已知背景中放入已知物體、量測可偵測性隨大小與對比的變化；作者引用的 iTRIALSPACE 已在選定切片上對 VLM 插入合成結節，乳房攝影也有移除病灶並以無病灶編輯作對照的研究。作者表示，對「針對整個體積作答」的 VLM 做同類分析，就他們所知尚未有人報告。[(ref: main §1)](https://arxiv.org/html/2611.40796v1#S1)

本研究的作法是把每次比較都限制在同一位病人的同一份 CT 內：插入（或移除）一個發現，問同一個問題，看分數變了多少；再用「重做同一操作但不放入發現」的 sham 排除模型只是對編輯本身起反應。整個稽核不需要標註，真實標註資料只用來驗證它。[(ref: main §1)](https://arxiv.org/html/2611.40796v1#S1)

## 方法摘要

- **Paired finding insertion** — 在公開胸部 CT 中插入大小與衰減值受控的肺結節（主要對象）、肋膜積液與氣胸，對每份修改後的 CT、其原始版本與同一區域的 sham edit 問同一個「是否存在」的問題。[(ref: main §2.1)](https://arxiv.org/html/2611.40796v1#S2.SS1)
- **Presence score** — 不解析生成文字，而讀第一個答案 token 的 logits，以「yes」對「no」（含大小寫）的 log-odds 作為分數 s；側別則比較「left」與「right」。[(ref: main §2.2)](https://arxiv.org/html/2611.40796v1#S2.SS2)
- **Paired response P 與 AUC** — P 是同一背景內插入後分數上升（Δs > 0）的比例，反映反應是否一致；AUC 則是有病灶與無病灶 CT 在整個族群上的分離度。作者以 Gaussian 近似說明兩者關係：P 取決於分數變化相對於它自己的變異，AUC 則取決於它相對於病人之間的分數變異，所以小而一致的上升可以同時有高 P 與低 AUC。[(ref: main §2.3)](https://arxiv.org/html/2611.40796v1#S2.SS3) [(ref: main Eq. 1)](https://arxiv.org/html/2611.40796v1#S2.E1)
- **判定規則** — P 的 Wilson 下界超過 0.5 才算一致反應；同時插入版本也要在同樣多數的配對中高於同位置 sham，才算 finding-specific。[(ref: main §2.3)](https://arxiv.org/html/2611.40796v1#S2.SS3)
- **驗證** — 把 30 顆真實 LIDC-IDRI 結節移植進同一批背景，並從 LIDC-IDRI 與 CT-RATE 的真實陽性掃描中把結節移除，比較移除前後的 AUC。[(ref: main §2.5)](https://arxiv.org/html/2611.40796v1#S2.SS5)

## 方法詳解

- **背景 CT** — TotalSegmentator v2.0.1 共 1,228 份掃描，其中 309 份完整涵蓋雙肺、且依資料集 metadata 無胸部或不明病變；隨機取 55 份，重取樣為 1.5 mm 等向體素，裁切到雙肺外框加 15 mm。[(ref: main §2.1)](https://arxiv.org/html/2611.40796v1#S2.SS1)
- **合成結節** — 帶 0.5 mm 柔邊的球體（12 與 20 mm 實心結節另做一組 1.5 mm 柔邊），設定目標衰減值後以 σ = 0.6 mm 的 Gaussian point spread function 模糊，再疊上與周圍肺組織相符的雜訊。直徑 3、5、8、12、20、30 mm，衰減值 −700、−500、−300、+20 HU（由淡的毛玻璃到實心）；中心至少在肺內 D/2 + 2 mm，左右肺各放，所以每個背景有 48 個病灶體積與 1 個乾淨體積。[(ref: main §2.1)](https://arxiv.org/html/2611.40796v1#S2.SS1)
- **積液、氣胸與 sham** — 積液以 10 HU 液體填入一側胸腔最低處（50、150、400、1000 ml），氣胸以空氣取代一側肺最高處並留一條薄肋膜線（肺體積 5、10、20、35%），各自疊上相符的雜訊。12 與 20 mm 結節、所有積液與氣胸都有 sham：以相同亂數種子在同一區域加上同樣的雜訊，但不改變衰減值。[(ref: main §2.1)](https://arxiv.org/html/2611.40796v1#S2.SS1)
- **七個模型** — 都用作者釋出的推論程式；五個以 3D 方式編碼體積，MedGemma 1.5 與 Qwen3-VL-8B 則把 85 張軸向切片當成獨立影像輸入（Qwen3-VL 作為通用模型對照，輸入格式由本研究自訂）。各模型的語言模型與輸入大小見下方資料表。每個發現都問「是否存在」與「在哪一側」，使用各模型的 chat template 或訓練格式。[(ref: main §2.2)](https://arxiv.org/html/2611.40796v1#S2.SS2)
- **讀出位置** — 有些模型會先輸出一段前綴，所以側別分數在固定前綴「The nodule is in the」之後讀；M3D-LaMed（Llama-2 版）每個答案都以「The」開頭，其 presence score 在「The answer is」之後讀。NV-Reason-CT 不開啟推理直接作答，bfloat16 logits 以 float32 讀出。[(ref: main §2.2)](https://arxiv.org/html/2611.40796v1#S2.SS2)
- **統計** — P 先在每個背景的兩側平均、再在背景間平均，平手算一半，報告 55 個背景的 Wilson 區間（作者指出在 175 個結節條件中都比 bootstrap 區間寬）；AUC 區間以背景為單位 bootstrap。單尾 exact sign test 與 Wilson 判定在 70 個比較中有 68 個一致。效果大小以 μ/σ 表示（μ 為 Δs 平均，σ 為乾淨分數在背景間的標準差）。[(ref: main §2.3)](https://arxiv.org/html/2611.40796v1#S2.SS3)
- **對照實驗** — 不給影像再問一次；檢查 yes／no 是否為最可能的 token，並把每個模型 100 個自由回答與 presence score 比對；左右鏡像必須讓正確側別跟著對調；把所有切片、或 16 個、4 個切片區塊打亂順序；換兩種問法。另以 white-noise observer 計算前處理後還剩多少訊號（d′），只用來說明訊號「存在於輸入中」。[(ref: main §2.4)](https://arxiv.org/html/2611.40796v1#S2.SS4)
- **移植與移除** — 30 位 LIDC-IDRI 捐贈者各取最大一顆非鈣化、8–30 mm、周圍多為含氣肺的結節（25 顆實心），以至少三位讀者的 50% consensus mask 切出，貼到每個背景的兩側，sham 則貼上捐贈者的無結節肺組織。移除實驗以讀者 mask（LIDC-IDRI 66 例）或 TotalSegmentator 肺結節 mask（CT-RATE 68 例）把結節加 1.5 mm 邊界換成同一掃描的無結節肺組織，排除大於 30 mm 的腫塊與沒有無結節位置的掃描，並在無結節處做形狀相同的對照編輯。[(ref: main §2.5)](https://arxiv.org/html/2611.40796v1#S2.SS5)
- **論文未交代** — 每個模型完整的提示詞（論文只舉了一個問句）與另外兩種問法的原文；MedGemma 1.5 三種窗位的設定與 85 張切片如何取樣；自由回答的生成設定；bootstrap 的重抽次數；程式、分數與 Δs 分布尚未釋出。[(ref: main §2.2)](https://arxiv.org/html/2611.40796v1#S2.SS2) [(ref: main §4)](https://arxiv.org/html/2611.40796v1#S4)

## 資料與實驗

**資料**

| 資料 | 用途 | 規模與條件 | ref |
|---|---|---|---|
| TotalSegmentator v2.0.1 | 合成插入的背景 | 1,228 份中 309 份符合條件，隨機取 55 份；1.5 mm 等向 | [§2.1](https://arxiv.org/html/2611.40796v1#S2.SS1) |
| 合成結節 | 主要稽核 | 6 種直徑 × 4 種衰減值 × 左右兩側 = 每個背景 48 個病灶體積 | [§2.1](https://arxiv.org/html/2611.40796v1#S2.SS1) |
| 合成積液／氣胸 | 次要發現 | 積液 50、150、400、1000 ml；氣胸 5、10、20、35% 肺體積 | [§2.1](https://arxiv.org/html/2611.40796v1#S2.SS1) |
| LIDC-IDRI 移植結節 | 驗證：真實結節外觀 | 30 顆（25 顆實心），8–30 mm，貼進同一批背景 | [§2.5](https://arxiv.org/html/2611.40796v1#S2.SS5) |
| LIDC-IDRI 驗證集 | 驗證：真實掃描 | 陽性 80 例（最大結節 6–10、10–15、15–20、≥ 20 mm 各 20 例）、陰性 80 例；移除實驗 66 例 | [§2.5](https://arxiv.org/html/2611.40796v1#S2.SS5) |
| CT-RATE 驗證 split | 驗證：真實掃描 | 報告提及且 mask 確認有結節 120 例、兩者皆無 89 例；肋膜積液 79 例、無 80 例；移除實驗 68 例 | [§2.5](https://arxiv.org/html/2611.40796v1#S2.SS5) |

**受測模型**

| 模型 | 語言模型 | 影像輸入 | 訓練資料重疊 | ref |
|---|---|---|---|---|
| M3D-LaMed | Phi-3 | 3D，32 × 256²，肺窗 | M3D-Seg 含 TotalSegmentator 與 LUNA16 | [§2.2](https://arxiv.org/html/2611.40796v1#S2.SS2) |
| M3D-LaMed L2 | Llama-2 | 3D，32 × 256²，肺窗 | 同上 | [§2.2](https://arxiv.org/html/2611.40796v1#S2.SS2) |
| Med3DVLM | Qwen2.5-7B | 3D，128 × 256²，肺窗 | — | [§2.2](https://arxiv.org/html/2611.40796v1#S2.SS2) |
| CT-CHAT | Llama-3.1-8B | 3D，240 × 480²（1.5 × 0.75² mm） | CT-RATE 訓練 split | [§2.2](https://arxiv.org/html/2611.40796v1#S2.SS2) |
| NV-Reason-CT | Qwen3.5-4B | 3D，192³（2 mm） | CT-RATE 訓練 split | [§2.2](https://arxiv.org/html/2611.40796v1#S2.SS2) |
| MedGemma 1.5 | 4B | 85 張軸向切片，三種窗位 | — | [§2.2](https://arxiv.org/html/2611.40796v1#S2.SS2) |
| Qwen3-VL-8B | 8B（通用模型） | 85 張軸向切片，肺窗 | — | [§2.2](https://arxiv.org/html/2611.40796v1#S2.SS2) |

作者註明 LUNA16 是 LIDC-IDRI 的子集，涵蓋本研究 160 份 LIDC-IDRI 驗證掃描中的 141 份與 30 位捐贈者中的 23 位。[(ref: main §2.5)](https://arxiv.org/html/2611.40796v1#S2.SS5)

**論文 Table 1：finding-specific responses**（反應一致且高於 sham；「–」表示到 30 mm 都沒有）

| Model | Smallest nodule | Transplants | Smallest effusion | PTX sizes | AUC before → after removal（CT-RATE） | AUC before → after removal（LIDC-IDRI） |
|---|---|---|---|---|---|---|
| M3D-LaMed | – | 1/30 | 400 ml | 1/4 | 0.57 → 0.56 | 0.44 → 0.43 |
| M3D-LaMed L2 | – | 0/30 | 400 ml | 0/4 | 0.48 → 0.49 | 0.56 → 0.57 |
| Med3DVLM | – | 0/30 | 150 ml | 3/4 | 0.56 → 0.56 | 0.57 → 0.56 |
| CT-CHAT | – | 0/30 | 50 ml | 0/4 | 0.71 → 0.71 | 0.65 → 0.65 |
| NV-Reason-CT | 5 mm | 27/30 | 50 ml | 4/4 | 0.93 → 0.82 | 0.88 → 0.60 |
| MedGemma 1.5 | 12 mm | 17/30 | 50 ml | 0/4 | 0.76 → 0.70 | 0.71 → 0.60 |
| Qwen3-VL | 12 mm（淡毛玻璃自 20 mm） | 14/30 | 400 ml | 4/4 | 0.56 → 0.56 | 0.59 → 0.51 |

「Smallest nodule」為合成實心結節；「Transplants」為 30 顆移植結節中有 finding-specific 反應的數目；「PTX sizes」為四種氣胸大小中有此反應的數目；最後兩欄為可移除結節的陽性掃描對未修改陰性掃描的 AUC。[(ref: main Table 1)](https://arxiv.org/html/2611.40796v1#S2.T1)

## 結果

- **四個模型對結節沒有一致反應** — 兩個 M3D-LaMed、Med3DVLM 與 CT-CHAT 在任何結節條件下都沒有一致反應（P 0.44–0.61、AUC 0.50–0.52、|μ| ≤ 0.04σ），分數變化也沒有超過 sham。輸入裡結節仍在：8 mm 起，M3D 模型與 Med3DVLM 的 d′ 超過 3，CT-CHAT 超過 40；換問法或換 M3D-LaMed 的語言模型都沒有改變結果。單獨的結節 sham 沒有讓任何模型分數一致上升。[(ref: main §3.1)](https://arxiv.org/html/2611.40796v1#S3.SS1)
- **反應一致不等於分得開病人** — NV-Reason-CT 從 5 mm 起就有一致反應，12 mm 實心結節在 55 個背景全部上升（P = 1.00，區間 0.93–1.00，μ = 1.35σ，AUC 0.93）。MedGemma 1.5 與 Qwen3-VL 對 20 mm 結節分別有 94% 與 91% 的背景上升，但平均上升只有 0.81σ 與 0.87σ，AUC 0.72 與 0.76。只有 Qwen3-VL 對淡毛玻璃結節從 20 mm 起有一致反應（P 0.74 與 0.85），儘管 12 mm 起這類結節的訊號在所有模型輸入裡都還在（d′ ≥ 6）。[(ref: main §3.1)](https://arxiv.org/html/2611.40796v1#S3.SS1) [(ref: main Figure 2)](https://arxiv.org/html/2611.40796v1#S3.F2)
- **Gaussian 近似解釋了落差** — 在 71 個有一致反應的合成條件中，Eq. 1 的 shift 形式與實際 AUC 平均差 0.020（最大 0.10），Φ(μ/τ) 重現 P 的誤差在 0.03 以內；偏差最大的是 NV-Reason-CT，它的分數變化隨乾淨分數下降而變大（r = −0.92）。作者強調參數與資料同源，這是解釋而非獨立預測。[(ref: main §3.1)](https://arxiv.org/html/2611.40796v1#S3.SS1) [(ref: main §2.3)](https://arxiv.org/html/2611.40796v1#S2.SS3)
- **積液人人有反應，大小差很多** — 七個模型對積液都高於 sham（50–400 ml 起）。400 ml 時，M3D 模型、Med3DVLM 與 CT-CHAT 只上升 0.14–0.63σ（AUC 0.54–0.67），MedGemma 1.5、NV-Reason-CT 與 Qwen3-VL 上升 1.4–1.8σ（AUC 0.84–0.90）。[(ref: main §3.2)](https://arxiv.org/html/2611.40796v1#S3.SS2) [(ref: main Figure 3)](https://arxiv.org/html/2611.40796v1#S3.F3)
- **氣胸的 sham 本身就會移動分數** — 只加雜訊、不加空氣的 sham 就讓 NV-Reason-CT（P ≤ 0.77）、MedGemma 1.5（P ≤ 0.73）與 35% 時的 Med3DVLM 分數上升，讓 Qwen3-VL 下降（P 低到 0.15）。只有 NV-Reason-CT 與 Qwen3-VL 在每個大小都高於 sham；作者指出若沒有 sham，MedGemma 1.5 會看起來對氣胸有反應。[(ref: main §3.2)](https://arxiv.org/html/2611.40796v1#S3.SS2)
- **讀出方式會改變結論** — 七個模型的分數都依賴影像：乾淨分數在背景間會變，不給影像時有五個模型的分數落在這個範圍外（|z| 2.2–14）。yes 或 no 是最可能 token 的比例 98–100%，自由回答與分數一致 94–100%。但在第一個 token 讀側別時，MedGemma 1.5 對 92% 的體積都像在答「right」，改在固定前綴後讀，它對 ≥ 20 mm 結節定位正確 83%、積液 95%。Qwen3-VL 找得到這些結節但左右顛倒，89% 答錯側，對鏡像體積則有 92% 跟著換邊。只有 NV-Reason-CT 依賴切片順序，單張切片被打亂時反應消失（P 0.53–0.58）。[(ref: main §3.3)](https://arxiv.org/html/2611.40796v1#S3.SS3)
- **真實結節重現了分組** — 合成結節的內部衰減值與紋理和 33 顆非鈣化 CT-RATE 結節相符，但邊緣較窄（2.2 對 3.5 mm）；改用較寬邊緣時 P 與 AUC 最多變動 0.13 與 0.06。移植的 LIDC-IDRI 結節上，四個無反應模型仍沒有一致反應（P 0.52–0.55，AUC ≤ 0.51），NV-Reason-CT、MedGemma 1.5、Qwen3-VL 對 30 顆中的 27、17、14 顆有反應，且平均反應都比同大小的合成結節弱，作者因此認為合成稽核可能高估對真實結節的反應。[(ref: main §3.4)](https://arxiv.org/html/2611.40796v1#S3.SS4)
- **CT-CHAT 的 AUC 不靠結節本身** — 在 LIDC-IDRI 真實掃描上，NV-Reason-CT AUC 0.87（0.81–0.92）、MedGemma 1.5 0.74（0.67–0.82），其他五個 0.48–0.63，包括訓練資料涵蓋大部分這些掃描的 M3D 模型。CT-CHAT 對插入結節毫無反應，卻在自己的訓練領域 CT-RATE 達到 AUC 0.72（LIDC-IDRI 0.63）；把結節移除後，它的分數中位數變化 0.00σ，AUC 也不變。NV-Reason-CT 與 MedGemma 1.5 則在 79–86% 的掃描中因移除結節而下降得比對照編輯多，AUC 也跟著降（見 Table 1）；對照編輯對任何 AUC 的影響都不超過 0.02。CT-CHAT 是否利用了伴隨發現等其他影像內容，作者未檢驗。[(ref: main §3.4)](https://arxiv.org/html/2611.40796v1#S3.SS4) [(ref: main §4)](https://arxiv.org/html/2611.40796v1#S4)
- **合成稽核與真實表現同向** — 在 14 個模型 × 發現組合中，合成 AUC（8–20 mm 實心結節與 150–1000 ml 積液的平均）與真實 AUC 的 pooled Spearman ρ = 0.79，發現內為 0.57。[(ref: main §3.4)](https://arxiv.org/html/2611.40796v1#S3.SS4)

## 限制

- **合成發現過於乾淨** — 合成結節、積液與氣胸沒有伴隨的病變（例如肺塌陷）；移植結節排除了貼近肋膜與鈣化的結節。作者自述。[(ref: main §4)](https://arxiv.org/html/2611.40796v1#S4)
- **移除與陰性都可能不完整** — 移除依賴的 mask 可能不完整，真實陰性掃描可能含未被報告的發現。作者自述。[(ref: main §4)](https://arxiv.org/html/2611.40796v1#S4)
- **輸入格式與測試方式** — Qwen3-VL 的輸入格式由作者自訂，所有模型都只做 zero-shot 探測，沒有任何微調後的比較；推論用的完整提示詞未公開。[(ref: main §4)](https://arxiv.org/html/2611.40796v1#S4) [(ref: main §2.2)](https://arxiv.org/html/2611.40796v1#S2.SS2)
- **只看第一個 token 的分數** — presence score 是 yes／no 的 log-odds，作者驗證過它與自由回答高度一致，但研究不評估模型寫出的報告。[(ref: main §3.3)](https://arxiv.org/html/2611.40796v1#S3.SS3)
- **訓練資料重疊** — M3D 模型的分割訓練資料涵蓋 141／160 份 LIDC-IDRI 驗證掃描與 23／30 位捐贈者；CT-CHAT 與 NV-Reason-CT 以 CT-RATE 訓練，其 CT-RATE 驗證結果屬訓練領域內。[(ref: main §2.5)](https://arxiv.org/html/2611.40796v1#S2.SS5)
- **規模** — 合成稽核只有 55 個背景、單一來源資料集；論文為 9 頁短文，程式與分數尚未釋出，無法重跑。[(ref: main §2.1)](https://arxiv.org/html/2611.40796v1#S2.SS1) [(ref: main §4)](https://arxiv.org/html/2611.40796v1#S4)

## 與書庫其他文章的關係

MedGemma 1.5 技術報告把 3D 影像列為 4B 模型的能力；本篇以插入與移除結節檢查它，發現它對 20 mm 結節在 94% 背景中分數上升，但病人間只分到 AUC 0.72，移除真實結節後 LIDC-IDRI AUC 由 0.71 降到 0.60: [MedGemma 1.5：4B 吃下 3D 影像與全切片，代價一併公開](2026-09-16-medgemma-1-5.md)

胸片氣胸稽核用 yes／no 問答發現兩個模型對氣胸陽性一律答「沒有」；本篇把同樣的逐發現問法搬到 3D CT，並加上假編輯對照，發現單靠雜訊的 sham 就能讓 MedGemma 1.5 在氣胸題上看起來有反應: [胸片 VLM 稽核：兩個模型對 432 例氣胸全答「沒有」](2026-11-16-pneumothorax-silent-failure-medical-vlm.md)

CARE-MVLM 在乳房攝影上抹掉病灶、以隨機區域的同等編輯作對照，訓練模型改為棄答；本篇在 CT 上用同樣「移除病灶＋對照編輯」的邏輯做推論端稽核，不訓練模型，發現 CT-CHAT 的 AUC 在結節移除後不變: [把病灶抹掉，VLM 會改口說無法判斷嗎？四項同時成立只有 4.75%](2026-10-07-care-mvlm-mammography-counterfactual-abstention.md)

本篇顯示 NV-Reason-CT 是七個模型中唯一從 5 mm 起就對插入結節有一致反應的；ReViCT 以 NV-Reason-CT 為骨幹，推理中再以 1 mm 回頭檢視選定局部，小於 6 mm 的 LIDC-IDRI 結節 AUROC 為 0.946，同骨幹以 2 mm 讀整卷的微調版本為 0.795: [CT VLM 推理中回頭細看局部：結節 AUROC 0.949 勝 0.808](2026-12-08-revict-adaptive-3d-ct-inspection.md)

本篇以插入結節檢查 VLM 的分數是否隨影像改變；該篇在報告層級以另一位病人的報告當下限，CT-RATE 上 CT-CHAT 與 MedGemma 1.5 4B 的發現 macro-F1（17.3、17.8）不高於該下限（19.0），NV-Reason-CT 最高（60.0）但不寫數字尺寸: [CT 報告生成：11 個模型有 5 個發現分數不高於別人的報告](2026-12-14-ct-report-wrong-patient-floor-location-size.md)

兩篇都從第一個答案 token 讀 yes／no 分數：本篇用它檢查插入結節後分數是否跟著動，頭部 CT 出血稽核則把它當成可調門檻的連續分數，與同一模型寫出的報告比較，在文字沒報的出血中 AUC 仍有 0.666–0.736: [頭部 CT 的 VLM 報告漏掉 34–96% 出血，Yes 機率能救回部分](2026-12-17-head-ct-vlm-hemorrhage-underreporting.md)
本篇以修改影像檢查 3D VLM 的分數是否跟著變；LesionCompass 以只差在位置的問題測同一批模型中的 M3D-LaMed、Med3DVLM 與 NV-Reason-CT，前兩者連單一大病灶的入門題都在隨機水準，NV-Reason-CT 通過入門題但答不出病灶在區域中的相對位置: [病灶位置寫進 CT 分割提示，四個可用模型有三個反而變差](2026-12-21-lesioncompass-ct-location-prompt-grounding.md)

## 實務的啟發

- **報告一致性的分數不能當成「看得到病灶」的證據** — 本研究中 CT-CHAT 在訓練領域 CT-RATE 的 AUC 約 0.7，結節移除後仍不變。若要以 CT VLM 回答特定發現，可借用論文的作法：在同一份掃描上插入或移除該發現，看分數是否跟著動。這是一個可借用的量測方法，不是臨床驗證；論文只測了七個公開模型與三種發現。
- **一定要有 sham** — 氣胸的例子顯示，只加雜訊就能讓模型分數上升；沒有同位置、同雜訊的對照編輯，容易把「對編輯起反應」誤讀成「對發現起反應」。
- **同時報告一致性與大小** — P 接近 1 的模型仍可能只有 0.7 左右的 AUC，因為上升幅度小於病人間的分數變異。評估 CT VLM 時，論文建議把反應的大小與一致性一起報告，而不是只報其中一個。
- **讀出位置要先驗證** — 第一個 token 的側別、左右慣例與是否直接作答，都在本研究中造成誤判；在自己的評估管線裡用 logits 計分前，應先確認讀出位置對該模型有效。這幾點是作者在七個模型上觀察到的警訊，換模型或換資料時仍需重新檢查。

## References

- `main` — Niklas C. Koser, Tristan Kirscher, Marten J. Finck, Sören Pirk. *Do 3D CT Vision-language Models See the Nodule? Paired Finding Insertion as a Label-free Audit*. arXiv:2611.40796v1, 2026（BVM 2027 接受論文之投稿版）. HTML：https://arxiv.org/html/2611.40796v1 ；用到的深鏈：[§1](https://arxiv.org/html/2611.40796v1#S1)、[§2](https://arxiv.org/html/2611.40796v1#S2)、[§2.1](https://arxiv.org/html/2611.40796v1#S2.SS1)、[Figure 1](https://arxiv.org/html/2611.40796v1#S2.F1)、[§2.2](https://arxiv.org/html/2611.40796v1#S2.SS2)、[§2.3](https://arxiv.org/html/2611.40796v1#S2.SS3)、[Eq. 1](https://arxiv.org/html/2611.40796v1#S2.E1)、[§2.4](https://arxiv.org/html/2611.40796v1#S2.SS4)、[§2.5](https://arxiv.org/html/2611.40796v1#S2.SS5)、[Table 1](https://arxiv.org/html/2611.40796v1#S2.T1)、[§3.1](https://arxiv.org/html/2611.40796v1#S3.SS1)、[Figure 2](https://arxiv.org/html/2611.40796v1#S3.F2)、[§3.2](https://arxiv.org/html/2611.40796v1#S3.SS2)、[Figure 3](https://arxiv.org/html/2611.40796v1#S3.F3)、[§3.3](https://arxiv.org/html/2611.40796v1#S3.SS3)、[§3.4](https://arxiv.org/html/2611.40796v1#S3.SS4)、[§4](https://arxiv.org/html/2611.40796v1#S4)
- `abstract` — arXiv abstract page, 2611.40796v1：https://arxiv.org/abs/2611.40796v1 （PDF：https://arxiv.org/pdf/2611.40796v1 ；DOI：https://doi.org/10.48550/arXiv.2611.40796）

[Home](../) · [AI Papers](./)
