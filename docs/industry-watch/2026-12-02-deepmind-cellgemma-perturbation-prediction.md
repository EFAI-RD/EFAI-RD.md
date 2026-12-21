---
parent: Industry Watch
nav_exclude: true
title: "七個模型贏不過平均值：DeepMind CellGemma 解讀"
category: industry-watch
date: 2026-12-02
tags: [Google-DeepMind, Google-Research, University-of-Pennsylvania, CellGemma, Gemma-4-E4B, C2S-Scale, single-cell, transcriptomics, perturbation-prediction, virtual-screening, CAR-T, GPNMB, open-weight, Apache-2.0, preclinical-research, research-workflow]
catalog_id: "google-deepmind:cellgemma-launch-2026-12-01"
editors:
  - "Clarence"
status: published
evidence_reviewed: true
skill_version: "write-industry-watch@3.2"
source:
  orgs:
    - "Google DeepMind"
    - "Google Research"
    - "University of Pennsylvania"
  event: "Google DeepMind 發布 CellGemma 開放權重模型，以 Gemma 4 E4B 為底座預測細胞對藥物、基因與細胞激素擾動的轉錄反應，同日釋出技術報告、模型卡與 Hugging Face 權重，並公布一項與賓州大學合作、以虛擬篩選結果導向 GPNMB CAR T 實驗的驗證"
  event_date: "2026-12-01"
  official_url: "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/"
  single_source: false
  single_org: true
related_articles:
  - path: "2026-11-12-deepmind-alphagenome-2-cell-type-variants.md"
    relation: "同一家公司相隔十九天的兩個研究用生物模型，都把「條件」當成預測的主軸：該則把組織與細胞類型當成輸入條件、一次預測一個條件，本則把族群平均反應當成先驗、只預測偏離平均的殘差。取用方式則相反 —— 該則商業用途仍為 private preview，本則直接以 Apache 2.0 釋出權重"
  - path: "2026-10-08-medgemma-global-deployment-claims.md"
    relation: "兩則都是 Gemma 家族的開放權重模型，分處生命週期的兩端：該則盤點的是模型釋出一年多之後的落地合作與實際使用量，本則是另一個領域的模型剛釋出權重、尚無任何第三方採用紀錄。兩則的官方自我界定一致，都寫明未達臨床等級、不得用於診斷或臨床決策"
  - path: "2026-11-06-deepmind-antigravity-cheminformatics-drug-design.md"
    relation: "兩則是同一家公司藥物發現路線上的互補兩塊：該則示範代理程式如何串接既有的化學資訊學工具卻未公布任何評估數值，本則則是一個可被串接的專用預測模型，並附上八個對照方法、32 組留出設定與一份濕實驗驗證"
  - path: "2026-12-03-openai-gpt-6-protein-design.md"
    relation: "兩則是同一週內兩家大廠的生物模型發布，路線相反：本則做的是一個專用模型、權重以 Apache 2.0 公開且資料逐一列出 accession，該則主張通用模型不必呼叫專用模型就能做蛋白質設計，卻未釋出權重與程式"
  - path: "2026-12-07-google-medgemma-2-tool-calling.md"
    relation: "同一週、同一家公司的兩個 Gemma 衍生開放權重模型，取用條件卻不同：本則以 Apache 2.0 釋出、Hugging Face 無取用閘門，該則的授權是 Health AI Developer Foundations Terms of Use。兩者的官方自我界定則一致，都寫明屬研究與開發的起點、不得直接用於臨床診斷或病人照護決策。另一個可並讀之處是證據形態 —— 本則的 32 列基準表全部對照同一條經驗基線，該則的對照組是同尺寸的通用模型 Gemma 4"
  - path: "2026-12-11-openai-cryoanalysisbench-cryo-em.md"
    relation: "同期兩家大廠的生物題材發布，在可被外部檢驗的程度上剛好相反：本則釋出 Apache 2.0 權重、訓練與評估資料逐一列出 GEO accession，外部可重跑；該則連被當成答案的沉積結構都沒有給 EMDB 或 PDB 編號，題庫與代理程式自寫的處理程式亦未釋出。並讀可以看出宣稱強度與可複現性在同一段時間裡並不同步"
  - path: "2026-12-18-anthropic-claude-conjectures-biology-catalog.md"
    relation: "兩則都把大規模生物預測交到實驗室手上，交付物的形狀卻不同：本則交付可下載的開放權重模型與一輪自做的前瞻濕實驗驗證，該則交付的是附證據段落與文獻引用的 270 則候選清單，驗證明文留給外部實驗室"
refs:
  launch:
    title: "CellGemma: Predicting cell responses to help accelerate cancer research（Google 官方部落格，2026-12-01）"
    url: "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/"
  report:
    title: "Predicting Transcriptional Responses to Diverse Perturbations with CellGemma（技術報告 PDF，署期 2026-12-01）"
    url: "https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf"
  modelcard:
    title: "CellGemma model card（Gemma 官方文件站）"
    url: "https://gemma.ai/models/cellgemma/model-card/"
  weights:
    title: "google/cellgemma-e4b（Hugging Face 模型頁）"
    url: "https://huggingface.co/google/cellgemma-e4b"
  c2s27b:
    title: "How a Gemma model helped discover a new potential cancer therapy pathway（Google 官方部落格，2025-10-15，C2S-Scale 27B）"
    url: "https://blog.google/innovation-and-ai/products/google-gemma-ai-cancer-therapy-discovery/"
---

[Home](../) · [Industry Watch](./)

# 七個模型贏不過平均值：DeepMind CellGemma 解讀

## 來源

- 組織／產品：Google DeepMind、Google Research 與 University of Pennsylvania — CellGemma（Hugging Face 權重名稱 `google/cellgemma-e4b`）。
- 事件：發布開放權重的細胞擾動反應預測模型，同日釋出技術報告、模型卡與模型權重，並公布一項以模型預測導向的 GPNMB CAR T 濕實驗驗證。
- 日期：2026-12-01（公告頁可見 `Dec 01, 2026`，JSON-LD `datePublished` 為 `2026-12-01T17:00:00+00:00`，`meta article:published_time` 為 `2026-12-01`，三處一致；技術報告 PDF 首頁署期亦為 2026-12-01）
- 官方入口：[CellGemma: Predicting cell responses to help accelerate cancer research](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)
- 其他官方頁面：[技術報告 PDF](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf)、[CellGemma model card](https://gemma.ai/models/cellgemma/model-card/)、[Hugging Face 權重頁](https://huggingface.co/google/cellgemma-e4b)。本文所有數值以這四個頁面的原始文字為準，彼此不一致處一併列出。
- **四個入口同屬 Google 控制的網域，不構成交叉驗證**：技術報告雖有 University of Pennsylvania 與 University of Michigan 的共同作者，但他們是本研究的合作執行者，不是獨立驗證方；本則無任何第三方複現、主管機關文件或同儕審查紀錄可回查。

**編輯：** Clarence

Google DeepMind 於 2026-12-01 發布 CellGemma，一個預測人類細胞對候選治療如何反應的開放權重模型 [(ref: launch)](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)。它吃進一個細胞的基線基因表現與一項擾動（小分子藥物、CRISPR 基因擾動、細胞激素，或病人腫瘤資料中的臨床治療），輸出該細胞相對於「族群平均反應」的偏離，讓研究者先在電腦裡跑完上萬種藥物與基因標的的篩選，再決定哪幾個值得進實驗室。技術報告同日釋出，報告摘要寫明這個領域的現況是「many approaches failing to outperform empirical baselines such as cell population-level mean responses」—— 既有方法多半贏不過「把族群平均當答案」這條經驗基線 [(ref: report)](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf)。CellGemma 的設計正是衝著這一點來的：不預測完整反應，只預測平均之外的那一截。

對醫療與研究工作流程而言，本則的實質落在兩個地方。其一是上游的篩選順序：報告以 GPNMB 這個 CAR T 標靶抗原為題，在三株抗原低或測不到的甲狀腺癌細胞株上跑完全基因體與 15,000 個化合物的虛擬篩選，再把排序前段的五個化合物拿進實驗室驗證，其中三個確實拉高了細胞表面的 GPNMB、並讓原本殺不動的腫瘤細胞被 GPNMB CAR T 清除。其二是誰跑得動：模型以 4.5B effective parameters 的 Gemma 4 E4B 為底座，官方寫明一張現代工作站 GPU 即可執行，權重以 Apache 2.0 釋出。兩份官方文件同時寫明這是研究階段模型，model card 的限制一節標題直接寫 `Not for Clinical Use`，不得用於臨床診斷、病人照護或醫療決策 [(ref: modelcard)](https://gemma.ai/models/cellgemma/model-card/)。

## 背景

- **2025-10-15** — 同一團隊（第一作者同為 Shekoofeh Azizi）發布 C2S-Scale，一個 270 億參數、同樣建在 Gemma 家族上的單細胞分析基礎模型，當時的敘事同樣是「協助發現一條潛在的癌症治療路徑」[(ref: c2s27b)](https://blog.google/innovation-and-ai/products/google-gemma-ai-cancer-therapy-discovery/)。本則公告以「one-sixth the size of our 27B model from last year」把自己定位成那個模型的後繼，而 C2S-Scale 27B 在本次技術報告裡同時是八個對照方法之一。
- **2026-12-01** — CellGemma 發布（本則事件）。公告、技術報告、model card 與 Hugging Face 權重頁同日上線。

這條線索值得寫清楚的原因是：本則的主要宣稱不是「比上一代大」，而是「比上一代小、而且贏過一條上一代沒贏過的基線」。上一代的 27B 模型在本次評測中被當成受測對象，因此兩則不是各自獨立的產品公告，而是同一條路線上前後相接的兩步。

本則無配圖。公告頁的示意圖與兩段活細胞顯微影片為 Google 自有素材，不重製。

## 這個模型是什麼

- **底座與規模** — 建在 Gemma 4 E4B（Dense）之上，model card 的規格表列出 total parameters `8B with embeddings`、effective parameters `4.5B`、42 層、sliding window 512 tokens、context length 16K tokens、vocabulary size 282K、模態僅文字 [(ref: modelcard)](https://gemma.ai/models/cellgemma/model-card/)。Hugging Face 模型頁顯示的 `Model size` 為 `8B params`，授權欄為 `apache-2.0`，無取用審核閘門 [(ref: weights)](https://huggingface.co/google/cellgemma-e4b)。
- **訓練規模** — 技術報告寫明約 5.64 億個單細胞轉錄體剖面、相當於 5,000 億個 token，並在 10 個擾動資料集上微調，涵蓋 15,905 種擾動、235 株細胞系與 20 個組織譜系 [(ref: report)](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf)。預訓練語料為 CZ CELLxGENE Discover、Human Cell Atlas、scBaseCount 與文獻衍生的基因功能摘要 WikiCrow。
- **四類擾動** — 小分子藥物、細胞激素（cytokines）、CRISPR 基因擾動，以及取自病人腫瘤資料集的臨床治療；model card 另寫明可同時描述多個基因擾動以預測其交互作用。
- **基因就是詞** — 標準語言模型會把陌生的基因名切成次詞，CellGemma 改為替每個人類蛋白質編碼基因配一個專屬 token。技術報告的 Code availability 節給出確切組成：262,144 個 Gemma 4 基礎詞彙 token 加上 19,881 個 canonical HGNC 人類蛋白質編碼基因 token，兩者相加為 282,025，與 model card 的 282K 相符（加總由本文代為計算）。公告正文把這個數字寫成「nearly 20,000 dedicated tokens」。

## 殘差預測：把算力放在哪裡

CellGemma 不預測擾動後的完整表現量，而是預測「相對於族群平均位移（mean shift）的殘差」。公告的說法是，標準模型會把容量浪費在預測數千個沒有變化的背景基因、以及每種藥物看起來都差不多的一般性細胞壓力反應；CellGemma 只生成一份相對於平均反應上調（`+GENE`）或下調（`-GENE`）的排序基因清單 [(ref: launch)](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)。

實務上這是一個兩段式系統 [(ref: modelcard)](https://gemma.ai/models/cellgemma/model-card/)：

- **第一段（CellGemma）** — 輸入包含固定格式的任務說明、擾動與實驗條件（小分子要給 drug name、SMILES 與濃度）、基線細胞的前 1,000 個表現基因排序清單，以及該資料集全域的 mean-shift 預測；輸出是排序後的殘差差異表現基因清單。單一組 CellGemma 權重涵蓋所有資料集與擾動類型。
- **第二段（ExpressionDecoder）** — 輕量的多層感知器解碼器，把第一段的排序清單與基線表現還原成連續的表現量與 log-fold change 向量。這一段是**資料集專屬**的，官方隨權重附上 10 個：`tahoe`、`l1000`、`emeraldbay`、`sciplex`、`nadig/replogle`、`vcc`、`norman`、`parse`、`dong`、`tisch`。model card 明寫解碼器不能跨到正規化或定序技術不同的試驗（例如 bulk L1000 與單細胞之間），新的試驗型態必須用一小批配對資料重訓解碼器。

這個設計決定了可攜性的邊界：拿到權重不等於可以直接用在自家的試驗資料上，還要有一個對得上自家正規化流程的解碼器。

## 32 個留出設定的成績

model card 公布一張完整的基準表：10 個擾動基準、32 個留出泛化切分（unseen perturbation、unseen mechanism of action、unseen donor、unseen cell line、unseen combination 等），指標為 Pearson Δ，對照組為 mean shift baseline [(ref: modelcard)](https://gemma.ai/models/cellgemma/model-card/)。

| 資料集 | 切分 | CellGemma | Mean shift baseline |
|---|---|---|---|
| Tahoe | Unseen Pert./Cell | 0.76 ± 0.01 | 0.56 ± 0.02 |
| Tahoe | Unseen Perturbation | 0.56 ± 0.02 | 0.26 ± 0.02 |
| Tahoe | Unseen Mechanism | 0.56 ± 0.01 | 0.30 ± 0.02 |
| Tahoe | Unseen Cell Line | 0.73 ± 0.01 | 0.59 ± 0.02 |
| EmeraldBay | Unseen Pert./Cell | 0.48 ± 0.02 | 0.30 ± 0.02 |
| EmeraldBay | Unseen Perturbation | 0.25 ± 0.01 | 0.05 ± 0.01 |
| EmeraldBay | Unseen Mechanism | 0.34 ± 0.02 | 0.08 ± 0.01 |
| EmeraldBay | Unseen Cell Line | 0.43 ± 0.02 | 0.25 ± 0.02 |
| SciPlex | Unseen Pert./Cell | 0.23 ± 0.02 | 0.09 ± 0.02 |
| SciPlex | Unseen Perturbation | 0.28 ± 0.02 | 0.10 ± 0.01 |
| SciPlex | Unseen Mechanism | 0.24 ± 0.04 | 0.11 ± 0.03 |
| L1000 | Unseen Pert./Cell | 0.38 ± 0.01 | 0.28 ± 0.01 |
| L1000 | Unseen Perturbation | 0.34 ± 0.01 | 0.18 ± 0.01 |
| L1000 | Unseen Cell Line | 0.15 ± 0.01 | 0.13 ± 0.01 |
| Parse | Unseen Pert./Cell | 0.30 ± 0.01 | 0.20 ± 0.01 |
| Parse | Unseen Perturbation | 0.16 ± 0.01 | 0.06 ± 0.01 |
| Parse | Unseen Donor | 0.20 ± 0.02 | 0.16 ± 0.01 |
| Parse | Unseen Cell Type | 0.29 ± 0.02 | 0.21 ± 0.02 |
| Dong | Unseen Pert./Cell | 0.56 ± 0.10 | 0.39 ± 0.11 |
| Dong | Unseen Perturbation | 0.47 ± 0.06 | 0.36 ± 0.06 |
| Dong | Unseen Donor | 0.58 ± 0.05 | 0.47 ± 0.06 |
| Dong | Unseen Cell Type | 0.53 ± 0.06 | 0.50 ± 0.06 |
| Nadig/Replogle HepG2 | Unseen Perturbation | 0.57 ± 0.01 | 0.44 ± 0.01 |
| Nadig/Replogle Jurkat | Unseen Perturbation | 0.45 ± 0.02 | 0.35 ± 0.01 |
| Nadig/Replogle K562 | Unseen Perturbation | 0.45 ± 0.02 | 0.34 ± 0.01 |
| Nadig/Replogle RPE1 | Unseen Perturbation | 0.61 ± 0.02 | 0.54 ± 0.02 |
| VCC | Unseen Perturbation | 0.16 ± 0.02 | 0.11 ± 0.01 |
| Norman | Both Genes Seen | 0.74 ± 0.02 | 0.53 ± 0.05 |
| Norman | One Gene Seen | 0.49 ± 0.02 | 0.46 ± 0.02 |
| Norman | Both Genes Unseen | 0.55 ± 0.03 | 0.48 ± 0.05 |
| TISCH | Within-Study | 0.53 ± 0.01 | 0.22 ± 0.01 |
| TISCH | Cross-Study | 0.28 ± 0.02 | 0.05 ± 0.01 |

逐列核對結果：32 列的點估計 CellGemma 全部高於 mean shift baseline，沒有例外；CellGemma 的分數範圍為 0.15（L1000 unseen cell line）到 0.76（Tahoe unseen pert./cell）；全表 CellGemma 的算術平均為 0.4266、baseline 為 0.2859，比值 1.49（三項統計由本文代為計算）。這與公告所寫的「captures nearly 50% more true biological signal than a simple statistical average」方向與量級相符。

技術報告另給出一組以複製實驗一致性正規化後的數字，並點名對照方法 [(ref: report)](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf)：

- CellGemma 在全部 32 個設定上取回 48.9% 的可得生物訊號，mean-shift baseline 為 32.7%（兩者相除為 1.50，由本文代為計算）。
- 八個對照方法涵蓋四個架構類別：單細胞基礎模型 C2S-Scale 27B 與 scGPT；分布式模型 Tx1-3B 與 STATE-SE 600M；先驗網路與條件式模型 TxPert、GEARS 與一個條件於 Morgan fingerprint 與 ESM-2 embedding 的多層感知器；線性分解基線 Rhaister。全部在共用的 19,881 基因詞彙上以相同切分重訓。
- 報告寫明：七個已發表的深度學習或基礎模型中，**沒有一個**在平均上超過 mean-shift baseline，表現最好的 TxPert 在其適用的 30 個設定上取回 30.8%。
- 第八個對照 Rhaister 是摘要統計基線，在它適用的 13 個「擾動已見過」設定上確實超過 mean-shift（43% 對 38%，同設定 CellGemma 為 51%），但無法外推到未見過的擾動、基因篩選或臨床世代。
- 報告據此下的結論是：CellGemma 是唯一同時涵蓋全部 32 個設定、且在每一個設定上都以 Pearson Δ 超過 mean-shift baseline 的方法。

## 從虛擬篩選到實驗台：GPNMB 與 CAR T

CAR T 細胞療法在血液腫瘤已改變治療，但在實體腫瘤遇到的困難之一是腫瘤細胞表面抗原表現太低、CAR T 認不出來。技術報告挑的題目就是這一題：能不能用藥把抗原「逼出來」，讓原本殺不動的腫瘤變得殺得動 [(ref: report)](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf)。

- **標靶與細胞株** — 抗原為 GPNMB。使用三株表面 GPNMB 低或測不到的甲狀腺癌細胞株（B-CPAP、IHH-4、TPC-1）；另一株 FTC-133 可測到明顯的表面 GPNMB，作為對照。
- **虛擬篩選** — 在每一株細胞上同時跑全基因體基因敲低篩選與 15,000 個化合物的藥物篩選。公告把這個規模寫成「over a million virtual simulations」。
- **候選排序** — 先以複製一致性與預測的 GPNMB log-fold change 過濾，再把「藥物預測會上調 GPNMB」與「敲低其標註標靶會上調 GPNMB」兩邊方向一致者取出，接著用 DepMap 的 PRISM/GDSC 存活率資料剔除有細胞毒性的分子、用 CRISPR 依賴度分數剔除必需基因，最後以 target–drug concordance 分數排序。
- **實際進實驗室的五個** — 從前十名中依標靶類別多樣性、化合物可得性與研究者的興趣路徑選出五個：NVP-BHG712（標註標靶 EPHA2，排名第 1）、tesaglitazar（PPARA，第 2）、TGX-221（PIK3CB，第 3）、marimastat（MMP2，第 7）、DMH-1（BMP 第一型受體抑制劑，以 BMPR1B 配對，第 8）。
- **表面抗原結果** — 給藥 48 小時後以非透膜流式細胞術量測表面可及的 GPNMB。NVP-BHG712 在三株細胞上都造成濃度相依的表面 GPNMB 上升；marimastat 與 DMH-1 只在 B-CPAP 上有效，在 IHH-4 與 TPC-1 上效果極微；tesaglitazar 與 TGX-221 在所測條件下，三株細胞皆無可辨識的效果。
- **CAR T 殺傷結果** — NVP-BHG712 前處理後，GPNMB CAR T 在 B-CPAP 與 IHH-4 兩株上殺傷增強；marimastat 與 DMH-1 的殺傷增強只出現在 B-CPAP。報告摘要把這個結果寫成「with effects varying across cell lines」。
- **一個關鍵前提** — 報告寫明受測的擾動不在訓練與評估資料中（`perturbations absent from the training and evaluation data`），因此這是前瞻性驗證，不是回頭挑一個已知答案。

## 取用條件與使用界線

- **權重與授權** — Apache 2.0，權重在 `huggingface.co/google/cellgemma-e4b`，Hugging Face 頁面未設取用審核閘門 [(ref: weights)](https://huggingface.co/google/cellgemma-e4b)。公告另列出 Hugging Face Space、Google Colab 與 Google AI Studio 三種試用入口，以及一份徵求合作研究團隊的表單（官方寫明只收「a select number of research teams」）[(ref: launch)](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)。
- **硬體** — 公告寫明不需要昂貴的雲端運算叢集，可在單一張現代工作站 GPU 上跑大規模虛擬篩選。
- **資料可得性** — 技術報告逐一列出全部訓練與評測資料的公開來源與 GEO accession（例如 SciPlex 3 為 GSE139944、Norman CRISPRa 為 GSE133344、Nadig & Replogle 為 GSE264667，TISCH2 臨床世代列出 19 個 GEO accession）[(ref: report)](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf)。
- **官方自訂的使用界線** — model card 的 Intended Usage 限定在臨床前探索與轉譯研究（in silico 化合物篩選、標靶排序、作用機轉探索）與計算生物學研究；Limitations 第一條為 `Not for Clinical Use`，寫明嚴格限研究用途，不得用於臨床診斷、病人照護或醫療決策，第二條要求所有生物假說與候選標靶都必須在實驗室獨立驗證 [(ref: modelcard)](https://gemma.ai/models/cellgemma/model-card/)。技術報告的 Inclusion and ethics 節用語一致：`a research-stage model intended to generate experimentally testable hypotheses rather than direct clinical recommendations`。

## 證據邊界（事實）

- **沒有獨立第三方驗證** — 本文的四個引用入口全部位於 Google 控制的網域。技術報告的共同作者包含 University of Pennsylvania 與 University of Michigan，濕實驗由賓大的 Baker Lab 執行，但他們是本研究的共同執行者而非獨立驗證方。全部對照方法亦由本研究團隊自行重訓並評測。
- **技術報告不在預印本平台上** — 公告以「Read the full scientific preprint」指向一份自架於 `storage.googleapis.com/deepmind-media` 的 PDF。該報告全文無 DOI，未刊於 arXiv 或 bioRxiv，亦無同儕審查紀錄；公告頁全文 `peer`、`arXiv`、`DOI` 命中皆為 0。
- **基準表的 ± 未定義量** — model card 的表格以 `0.76 ± 0.01` 的形式呈現，但該頁未說明 ± 後的數字是標準差、標準誤或信賴區間。在不知道這一點的前提下，逐列比較的嚴謹度有上限：以 ±1 倍該數字畫區間，32 列中有 7 列與 baseline 區間重疊（L1000 unseen cell line、Dong 的四個切分、Norman 的 One Gene Seen 與 Both Genes Unseen；重疊判定由本文代為計算）。
- **公告句與報告句的涵蓋範圍不同** — 公告寫 CellGemma 是「the only model in our study to beat the population average across all 32 benchmark evaluations」，技術報告的對應句是「the only broad-coverage method to surpass the population-mean baseline」。差別在於 Rhaister：它在適用的 13 個設定上確實贏過 mean-shift（43% 對 38%），只是涵蓋不到全部 32 個設定。公告的句子因為帶了「across all 32」而仍然成立，但讀者若略過那個限定，會得到「所有對照方法都輸給平均值」的印象，而這與報告不符。
- **「一半大小」比的是 effective parameters** — 公告寫「At one-sixth the size of our 27B model from last year」。27B ÷ 4.5B effective parameters 恰為 6，但 model card 與 Hugging Face 頁面同時列出 total parameters 為 8B，27B ÷ 8B 約為 3.4（兩項除法由本文代為計算）。六分之一這個比例只在以 effective parameters 計時成立。
- **公告未寫的濕實驗分母** — 公告寫「Several of the prioritized drugs successfully increased GPNMB protein expression」，未說明受測的是五個化合物、其中兩個（tesaglitazar、TGX-221）在三株細胞上皆無可辨識效果，也未說明 marimastat 與 DMH-1 的效果只限 B-CPAP 一株。這些分母全部來自技術報告，不在公告頁上。
- **報告自述的四項限制** — 族群先驗的品質取決於訓練涵蓋範圍，未見過的擾動與情境可能落在較不具資訊量的先驗上；截斷式殘差表示法限制了生成序列以外基因的連續排序，在無閾值評估指標上形成取捨；訓練資料集中於癌症細胞株與免疫細胞，更廣的組織與疾病泛化尚未充分刻畫；前瞻性實驗在已建立的腫瘤細胞株上進行，在更複雜的腫瘤與免疫環境中的活性仍待確立。
- **沒有任何臨床或法規接點** — 公告頁全文 `FDA`、`clinical`、`accuracy`、`regulatory`、`approved`、`cleared` 命中皆為 0，`patient` 2 次（皆指資料來源的病人腫瘤資料集），頁面無任何註腳（`sup` 元素 0 個）。本則不涉及任何醫材送審、許可或臨床試驗。

## 本書庫解讀（評論）

本書庫認為，這則發布真正值得記下的不是 0.4266 這個平均分數，而是**基線的選擇**。技術報告所陳述的現況 —— 七個已發表的深度學習與基礎模型在平均上都贏不過「把族群平均當答案」 —— 對任何在讀擾動預測文獻的人來說，是一條比任何 SOTA 宣稱都更有用的訊息：它意味著過去幾年這個領域的多數成績，若沒有與一條沒有細胞特異資訊的經驗基線並排，就無法判斷模型究竟學到了什麼。CellGemma 的設計把這條基線從「對照組」改成「輸入條件」，再只預測偏離它的殘差，這是一個結構上的回應，而不是調參的結果。

第二點是**開放權重帶來的評估機會**。本則的所有效能數字仍然是廠商自報，但與多數大廠 AI 公告不同的是，權重、分詞器、十個解碼器、完整的資料 accession 清單與對照方法設定同時公開且無取用閘門。這讓「等第三方複現」第一次不只是一句禮貌話：外部團隊可以用自己的資料重跑同樣的切分。本書庫的立場是，在那之前，48.9% 對 32.7% 這組數字應被理解為一個由作者定義指標、由作者重訓對照、由作者選擇切分的內部比較。

第三點是**濕實驗驗證的強度與邊界**。前瞻性驗證（受測擾動不在訓練與評估資料中）比回溯式案例研究強得多，這一點應該明確肯定。但 5 個化合物中 3 個有效、其中 2 個只在 1 株細胞株上有效，這個命中率本身就是結果的一部分：它說明虛擬篩選目前能做的是把搜尋空間從兩萬個基因與一萬五千個化合物縮到十個量級，不是把實驗室從流程中拿掉。報告自己的用語也停在這裡 —— `proof of concept`、`experimentally testable hypotheses`。

把這一則接回醫療端：GPNMB 抗原表現不足導致 CAR T 失效，是實體腫瘤細胞治療目前最實際的瓶頸之一，而本則處理的正是這個瓶頸的上游 —— 用什麼標準挑出值得進實驗室的「致敏藥物」。對醫學中心的轉譯研究單位來說，這條路線的可操作性取決於兩件事：手上有沒有能對上自家試驗正規化流程的 ExpressionDecoder 訓練資料，以及能不能接受「模型只負責排序、驗證仍然全在濕實驗」這個分工。至於臨床端，官方的界線畫得毫不含糊：研究用途，不得用於診斷或臨床決策。

## 產業影響

- **開放權重把入場門檻從雲端叢集降到一張工作站顯卡** — 這改變的是誰能做虛擬篩選。過去這類大規模 in silico 篩選的實際門檻不是演算法而是運算預算；若官方的單卡宣稱成立，沒有雲端預算的學術實驗室與醫院研究單位第一次能在本地、且不必把資料上傳第三方的條件下跑完整篩選。對有資料治理限制的機構而言，「可離線執行」本身就是一項功能。
- **「贏不過族群平均」會成為一條新的閱讀標準** — 技術報告點名七個已發表模型平均輸給 mean-shift baseline，而這些模型（scGPT、Geneformer、GEARS、TxPert 等）正是過去兩年擾動預測文獻的主幹。此後任何一篇同領域論文若沒有與族群平均基線並列，都應被視為資訊不完整。這條標準的受益者不只是計算生物學家，也包括評估這類工具的採購與研究管理端。
- **資料集設計的優先序被量化了** — 報告的 data-scaling 實驗結論是，效能由「不同擾動與情境組合的數量」決定，而非每個條件下的觀測數。對正在規劃擾動篩選的實驗室來說，這直接影響預算該往廣度還是深度配置。
- **大廠與學術單位的分工形態** — 本則的計算側在 Google、濕實驗側在賓州大學的 CAR T 實驗室（共同作者包含 Carl H. June），且驗證題目是賓大既有的 GPNMB CAR T 研究線。這是一種與「大廠公布合作意向」不同的形態：合作的產出是一份可下載的模型與一組可回查的實驗結果，而非一紙備忘錄。
- **解碼器的資料集綁定會形成實際採用摩擦** — ExpressionDecoder 不能跨正規化與定序技術轉移，新試驗型態必須重訓。這意味著採用成本不在模型本身，而在「要先產出一小批配對資料」；評估導入與否時，這一項通常比 GPU 規格更具決定性。

## 與書庫其他文章的關係

同一家公司相隔十九天的兩個研究用生物模型，都把「條件」當成預測的主軸：該則把組織、細胞類型與細胞狀態當成輸入條件、一次預測一個條件，本則把族群平均反應當成先驗、只預測偏離平均的殘差。取用方式則剛好相反 —— 該則的商業用途仍為 private preview，本則直接以 Apache 2.0 釋出權重且無取用閘門: [不拚通用模型拚細胞條件：AlphaGenome 2 變異預測拆解](2026-11-12-deepmind-alphagenome-2-cell-type-variants.md)

兩則都是 Gemma 家族的開放權重模型，分處生命週期的兩端：該則盤點的是模型釋出一年多之後的五個落地合作與實際使用量，本則是另一個領域的模型剛釋出權重、尚無任何第三方採用或複現紀錄。值得並讀的是兩者的官方自我界定一致 —— 該則的註腳寫明模型尚未達臨床等級、輸出不得直接用於臨床診斷與治療建議，本則 model card 的限制第一條直接寫 `Not for Clinical Use`: [開放權重醫療模型的四國五案：MedGemma 落地現況重點整理](2026-10-08-medgemma-global-deployment-claims.md)

兩則是同一家公司藥物發現路線上互補的兩塊，證據密度剛好相反：該則示範代理程式如何串接既有的化學資訊學工具，卻沒有公布任何一個評估數值；本則是一個可被那類平台串接的專用預測模型，附上八個重訓過的對照方法、32 組留出設定的完整分數與一份前瞻性濕實驗驗證。兩則並讀可以看出「工作流程示範」與「可回查的模型評估」是兩種不同的發布: [代理程式串起既有化學工具：DeepMind 藥物設計 Skills 解剖](2026-11-06-deepmind-antigravity-cheminformatics-drug-design.md)

兩則是同一週內兩家大廠的生物模型發布，路線剛好相反：本則做的是一個專用模型，只預測細胞對擾動的反應，但權重以 Apache 2.0 釋出、無取用閘門、訓練與評測資料逐一列出 GEO accession；該則主張通用模型不必呼叫專用模型就能做蛋白質設計，卻未釋出權重與程式，連唯一一個指向資料的深鏈都無法公開存取。並讀可以看出「宣稱的範圍」與「可被外部檢驗的程度」在這一週內是反向的: [設計得出來、結構還預測不準：OpenAI GPT-6 蛋白質設計解析](2026-12-03-openai-gpt-6-protein-design.md)

同一週、同一家公司的兩個 Gemma 衍生開放權重模型，取用條件卻不同：本則以 Apache 2.0 釋出、Hugging Face 無取用閘門，該則的授權是 Health AI Developer Foundations Terms of Use。兩者的官方自我界定則一致，都寫明屬研究與開發的起點、不得直接用於臨床診斷或病人照護決策。另一個可並讀之處是證據形態 —— 本則的 32 列基準表全部對照同一條經驗基線，該則的對照組是同尺寸的通用模型 Gemma 4: [從判讀影像轉向呼叫工具：Google MedGemma 2 解析](2026-12-07-google-medgemma-2-tool-calling.md)

同期兩家大廠的生物題材發布，在可被外部檢驗的程度上剛好相反：本則釋出 Apache 2.0 權重、訓練與評估資料逐一列出 GEO accession，外部可重跑；該則連被當成答案的沉積結構都沒有給 EMDB 或 PDB 編號，題庫與代理程式自寫的處理程式亦未釋出。並讀可以看出宣稱強度與可複現性在同一段時間裡並不同步: [自己寫軟體反而快：OpenAI CryoAnalysisBench 解析](2026-12-11-openai-cryoanalysisbench-cryo-em.md)

兩則都把大規模生物預測交到實驗室手上，交付物的形狀卻不同：本則交付的是可下載的開放權重模型與一輪由開發方自做的前瞻濕實驗驗證；該則交付的是已經寫成文字、附證據段落與既有文獻引用的 270 則候選清單，驗證工作明文留給外部實驗室，公司只先做了四則。兩者對照可以看出「把預測能力交出去」與「把預測結果交出去」是兩種不同的外部化方式: [發的是題目不是模型：Claude Conjectures 拆解](2026-12-18-anthropic-claude-conjectures-biology-catalog.md)

## 實務的啟發

- **引用那組 48.9% 時，一定把基線一起寫出來** — 完整的寫法是「作者自報，以複製實驗一致性正規化後，CellGemma 在 32 個留出設定上取回 48.9% 的可得生物訊號，同一框架下的 mean-shift baseline 為 32.7%」。單獨寫 48.9% 會讓讀者誤以為那是準確率；這個指標沒有族群平均基線作對照就不具意義，而那正是本則的核心論點。
- **把「只預測殘差」當成可複製的設計原則，而非這個模型的特性** — 若貴單位正在建任何預測模型，而該領域存在一條強的經驗基線（族群平均、科別平均、歷史中位數），本則提供的作法是把基線當成模型的輸入條件、只讓模型預測偏離量。這個作法與領域無關，且能直接回答「模型比簡單規則好在哪裡」這個採購端最常問的問題。
- **評估導入時先問解碼器而不是先問 GPU** — ExpressionDecoder 是資料集專屬且不跨正規化轉移。可行的第一步是確認自家的單細胞或 bulk 試驗流程與官方附的十個解碼器中哪一個最接近；若都不接近，導入成本的第一筆是產出一小批配對資料重訓解碼器，而不是硬體。
- **要重現這份評測，先取 accession 再取權重** — 技術報告的 Data availability 節列出全部資料的公開來源與 GEO accession。若要做獨立複現，從這份清單與公開的切分定義出發，比從模型權重出發更能檢驗「對照方法是否被公平重訓」這個最容易出問題的環節。
- **把「五個測三個中」寫進任何內部簡報** — 虛擬篩選的價值主張是縮小搜尋空間，不是取代實驗。引用本則時建議同時給出命中數（5 個進實驗室、3 個有效、其中 2 個僅限 1 株細胞株），這能讓決策者對「要保留多少濕實驗量能」有正確的預期。
- **研究用途的授權不等於可以放進任何流程** — Apache 2.0 與無取用閘門降低了技術門檻，但 model card 的 `Not for Clinical Use` 是官方立場而非免責套語。機構內的 AI 使用規範若要納入這類模型，建議以「可用於產生待驗證假說、不可用於任何面向病人的輸出」寫死，而不是以模型名稱列管。

## 後續追蹤

- 是否會有不屬於本研究團隊的第三方，用公開的 accession 與切分重跑 32 個設定並公布結果。
- 技術報告是否會投往預印本平台或期刊，取得 DOI 與同儕審查紀錄。
- model card 基準表的 ± 是否會補上定義（標準差、標準誤或信賴區間），以及是否會補上八個對照方法的逐列分數。
- NVP-BHG712 這條線是否會從細胞株推進到更複雜的腫瘤與免疫環境（報告自列為待確立）。
- 官方徵求的「a select number of research teams」合作名單是否會公布，以及合作的產出形態。
- 是否會釋出可供外部試驗型態重訓 ExpressionDecoder 的工具或配方，決定這個模型能否離開官方附的十個資料集。
- 台灣的醫學中心與研究單位在導入可離線執行的開放權重生物模型時，如何對應既有的研究資料治理與資訊安全要求。

## References

- `launch` — CellGemma: Predicting cell responses to help accelerate cancer research（Google 官方部落格，2026-12-01，含模型定位、訓練規模、三項設計選擇、GPNMB CAR T 案例敘述與取用入口）  
  <https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/>
- `report` — Predicting Transcriptional Responses to Diverse Perturbations with CellGemma（技術報告 PDF，署期 2026-12-01，含作者名單、訓練與微調規模、八個對照方法、正規化後成績、GPNMB 篩選與濕實驗結果、限制、資料與程式碼可得性）  
  <https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf>
- `modelcard` — CellGemma model card（Gemma 官方文件站，含架構規格表、兩段式系統說明、32 列基準表、訓練資料清單、Intended Usage 與 Limitations）  
  <https://gemma.ai/models/cellgemma/model-card/>
- `weights` — google/cellgemma-e4b（Hugging Face 模型頁，含 `apache-2.0` 授權標示與 `8B params` 模型大小）  
  <https://huggingface.co/google/cellgemma-e4b>
- `c2s27b` — How a Gemma model helped discover a new potential cancer therapy pathway（Google 官方部落格，2025-10-15，C2S-Scale 27B，本則公告所指的「去年的 27B 模型」）  
  <https://blog.google/innovation-and-ai/products/google-gemma-ai-cancer-therapy-discovery/>

[Home](../) · [Industry Watch](./)
