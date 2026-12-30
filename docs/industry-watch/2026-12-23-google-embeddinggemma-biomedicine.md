---
parent: Industry Watch
nav_exclude: true
title: "不生成只做檢索：EmbeddingGemma 生醫版拆解"
category: industry-watch
date: 2026-12-23
tags: [Google, Google-DeepMind, EmbeddingGemma, HAI-DEF, embedding-model, open-weight, multimodal, retrieval, RAG, on-premises, medical-imaging, clinical-text, single-cell, FHIR, EHR, MedSigLIP, MedGemma-2, privacy]
catalog_id: "google-deepmind:embeddinggemma-biomedicine-2026-12-17"
editors:
  - "Clarence"
status: published
evidence_reviewed: true
skill_version: "write-industry-watch@3.2"
source:
  orgs:
    - "Google DeepMind"
    - "Google"
  event: "Google DeepMind 釋出 EmbeddingGemma for Biomedicine 開放權重生醫嵌入模型，把 2D 與多視角醫學影像、臨床文字、縱向電子病歷與序列化單細胞 RNA-seq 表現量映射到同一個 768 維向量空間；440M active（純文字 270M）包在 740M 統一 checkpoint 內，設計目標為院內伺服器、本機工作站與離線裝置上的檢索、分類與 RAG"
  event_date: "2026-12-17"
  official_url: "https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/"
  single_source: true
  single_org: true
related_articles:
  - path: "2026-12-07-google-medgemma-2-tool-calling.md"
    relation: "同一個 HAI-DEF 集合相隔十四天的兩次釋出，交付的是一條管線的兩端：該則是會呼叫工具、會生成文字的模型，本則是沒有解碼器、只輸出向量的檢索層，官方把兩者配成同一套院內 RAG 的生成端與取回端"
  - path: "2026-10-08-medgemma-global-deployment-claims.md"
    relation: "同一個烏干達合作方在相隔八十五天的兩則公告裡再次出現，但敘述階段不同：該則的 Crane AI 停在 is using MedGemma to build，本則寫的是以本模型做離線裝置端檢索，供前線衛生人員查國家臨床指引、轉診紀錄與臨床影像"
  - path: "../ai-papers/2026-10-05-derm-generalist-vs-specific-benchmark.md"
    relation: "兩篇量的是同一件事的兩種設定：該篇以第三方身分比較通用 VLM 的零樣本與凍結特徵、微調後的皮膚病灶分類，結論是凍結特徵加線性探針就能到 0.87 以上；本則官方自評的皮膚科三列正是同一條路線，而 MedSigLIP 在該篇與本則都擔任被比較的專用對照"
refs:
  news:
    title: "Introducing EmbeddingGemma for Biomedicine（Google 官方部落格 Health 專區，2026-12-17）"
    url: "https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/"
  card:
    title: "EmbeddingGemma for Biomedicine model card（Health AI Developer Foundations 官方文件站，Last updated 2026-12-17 UTC）"
    url: "https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card"
  hf:
    title: "google/embeddinggemma-biomed（Hugging Face 模型頁）"
    url: "https://huggingface.co/google/embeddinggemma-biomed"
  medgemma2:
    title: "Introducing MedGemma 2: our most advanced open model for healthcare（Google 官方部落格，2026-12-03）"
    url: "https://blog.google/innovation-and-ai/technology/health/medgemma-2/"
---

[Home](../) · [Industry Watch](./)

# 不生成只做檢索：EmbeddingGemma 生醫版拆解

## 來源

- 組織／產品：Google DeepMind、Google — EmbeddingGemma for Biomedicine（Hugging Face 權重名稱 `google/embeddinggemma-biomed`，model version 1.0.0）。
- 事件：釋出一個開放權重的多模態生醫嵌入模型，把醫學影像、臨床與生醫文字、序列化單細胞基因表現映射到同一個 768 維向量空間，並同日發布 model card。
- 日期：2026-12-17（公告頁可見 `Dec 17, 2026`，JSON-LD `datePublished` 為 `2026-12-17T17:00:00+00:00`、`dateModified` 為同日，`meta published_time` 為 `2026-12-17T17:00:00+00:00`；model card 頁尾為 `Last updated 2026-12-17 UTC`；Hugging Face 模型頁的 Release Notes 寫 `1.0 - EmbeddingGemma for Biomedicine｜Dec 17, 2026: Initial release`）
- 官方入口：[Introducing EmbeddingGemma for Biomedicine](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/)
- 其他官方頁面：[EmbeddingGemma for Biomedicine model card](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card)、[Hugging Face 模型頁](https://huggingface.co/google/embeddinggemma-biomed)。本文所有數值以這三頁的原始頁面文字為準，彼此不一致處一併列出。
- **單源，待交叉驗證**：本文引用的三個頁面，內容全部由 Google 撰寫（Hugging Face 僅為託管平台，其上的 model card 文字亦為 Google 自撰）。全部成績皆為同一家公司的自評，本則無同儕審查文件、無預印本、無第三方複現，亦無主管機關文件 —— 官方自己也把這個模型界定為「不具醫療功能」的開發工具（見〈法規定位與使用界線〉）。

**編輯：** Clarence

Google DeepMind 於 2026-12-17 釋出 **EmbeddingGemma for Biomedicine**，一個 740M 參數的開放權重多模態生醫嵌入模型 [(ref: news)](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/)。它與同月稍早的 MedGemma 2 是相反的東西：MedGemma 2 會生成文字，這一個**沒有文字解碼器，只輸出向量**。model card 把這一點寫得很直白 —— 模型 `outputs numerical vectors only and cannot generate text`，因此不會產出臨床建議、病人溝通文字、診斷報告或實驗室流程 [(ref: card)](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card)。

它要解決的問題是檢索。醫院同時握有胸部 X 光、乳房攝影、病理切片、眼底照、皮膚影像、臨床筆記、檢驗資料、影像報告與單細胞定序結果，而通用嵌入模型多半訓練在網頁文字與日常照片上，接不住醫學術語與臨床縮寫；另一方面，病人資料往往被要求留在院內防火牆或本機裝置內 [(ref: news)](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/)。這一版的做法是把 **2D 與多視角醫學影像、臨床文字、縱向 FHIR 病歷、臨床指引、生醫文獻與序列化的單細胞 RNA-seq 表現量**，不論單獨或交錯輸入，全部映射進同一個 768 維空間 [(ref: card)](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card)。

對醫療與研究工作流程而言，本則的實質落在三處。其一是**尺寸小到可以放進院內**：純文字 270M、文字加影像 440M active，bfloat16 下分別約 550 MB 與 880 MB，官方的部署對象明寫是 `hospital servers to local workstations`。其二是**同一個向量空間裝得下整份檢查**：8,192 token 的脈絡窗口足以一次吃下一份完整的放射科報告、一份多資源的 FHIR 病人摘要、一節完整的臨床指引，或一份四視角的篩檢乳房攝影。其三是**它被定位成取回端而非決策端**：官方的代表性用途是臨床人員在迴路中的相似病例檢索、配合 MedGemma 的院內 RAG、標註稀少時的輕量線性探針分類，以及病歷與單細胞剖面的分群。

## 背景

- **2026-12-03** — Google 釋出 MedGemma 2，同屬 Health AI Developer Foundations（HAI-DEF，Google 的醫療開發者模型集合），能力重心為原生工具呼叫與來源標引 [(ref: medgemma2)](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)。本則公告把 MedGemma 2 寫成配對的生成端。
- **2026-12-17** — EmbeddingGemma for Biomedicine 初次釋出（本則事件）。模型以 EmbeddingGemma 2 為起點微調而來，Hugging Face 模型頁的 Base model 欄即指向 `google/embeddinggemma-2` [(ref: hf)](https://huggingface.co/google/embeddinggemma-biomed)，公告與 model card 同日發布。

兩則相隔 14 天（由本文代為計算），而且官方把它們寫成同一條管線：model card 的代表性工作流程之一就是 `Clinical and scientific RAG — Retrieve longitudinal EHR entries, guidelines, abstracts, or prior exams to ground generative models such as MedGemma` [(ref: card)](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card)。這條因果值得寫清楚的原因是：本則的評測表上，所有端到端成績都是把凍結的檢索器接到 MedGemma 2（26B A4B）或 Gemma 4（26B A4B IT）上量出來的，生成端一律不重新訓練。換句話說，這個模型的價值主張**在設計上就依賴另一個模型存在**，不是獨立產品。

本則無配圖。公告頁的模態示意圖、胸部 X 光分類示範影片與四個 Hugging Face Spaces 互動展示皆為 Google 自有素材，不重製。

## 一個向量空間裝下三種模態

model card 的技術規格如下 [(ref: card)](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card)：

| 項目 | 內容 |
|---|---|
| 模型型態 | Unified bidirectional multimodal encoder（Gemma 4／EmbeddingGemma 2 架構） |
| 總參數 | 740M（統一 checkpoint） |
| Active 參數 | 440M（文字＋影像）；270M（純文字） |
| 構成 | 130M transformer backbone ＋ 140M embedder ＋ 170M 生醫適配視覺編碼器 ＋ 300M 音訊編碼器 |
| Transformer | 24 層，model dimension 512，hidden dimension 2,048，sliding window 1,024 tokens，vocabulary 262,144，4 attention heads，bidirectional GQA／MQA |
| 脈絡長度 | 8,192 tokens（文字與視覺 token 共用） |
| 輸出維度 | 768 維 L2-normalized（MRL 訓練至 512d 與 256d） |
| 推論精度 | bfloat16 或 float32（**不得使用 float16**） |
| 記憶體（bfloat16） | 純文字約 550 MB；文字＋影像約 880 MB；統一版約 1.5 GB |
| Model version | 1.0.0 |

三個數字之間互相對得上：270 ＋ 170 ＝ 440、270 ＋ 170 ＋ 300 ＝ 740（兩項加總由本文代為計算）。

值得實務注意的是**模組化載入**：視覺（170M）與音訊（300M）編碼器彼此獨立，可在載入時略去，記憶體隨啟用的模態縮放，而且三種組態**吐出的是同一個 768 維空間裡的向量** —— 亦即純文字節點與多模態節點可以共用同一個索引。那個 300M 音訊編碼器是從 EmbeddingGemma 2 原封不動繼承的，官方註明**未經生醫適配、v1 未評測**，留著只是為了工具相容性 [(ref: card)](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card)。

各模態的 token 成本也寫明了：文字每個 subword 1 token；單細胞剖面每個表現基因約 3 token（最多 2,048 個基因、不超過 6,400 token）；醫學影像預設每張 280 soft tokens（可設 70 至 1,120），在預設值下單一模態最多約 29 張影像，多視角的醫學評測則只驗證到 4 個視角。

單細胞那一條的輸入規格相當具體：過濾到 18,080 個標準人類蛋白質編碼 HGNC 基因符號、norm10k ＋ log1p、前置一個 16 格固定寬度直方圖標頭，再依表現量分層序列化成文字。小鼠輸入屬 out-of-distribution，官方要求把 MGI 符號大寫成一對一對應的人類符號。

## 評測：27 列影像與文字逐列核對

公告的說法是「在 model card 的 33 個主要生醫基準上贏了 32 個」，並稱勝過 MedSigLIP（`nearly twice its active image-and-text size`）於 27 個影像與臨床文字任務中的 26 個 [(ref: news)](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/)。model card 的主表列出全部 27 列，對照組為 EmbeddingGemma 2 與 MedSigLIP（800M dual encoder，448 × 448）[(ref: card)](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card)。以 800M 對 440M active 計，體積比約 1.8 倍（由本文代為計算）。

逐列核對的結果（本文對 model card 的表格逐列比對，由本文代為計算）：**EmbeddingGemma for Biomedicine 在 27 列中有 26 列高於 MedSigLIP、27 列全部高於 EmbeddingGemma 2**；加上單細胞的 6 列全勝，26 ＋ 6 ＝ 32 ／ 33，與公告的說法一致。唯一輸掉的那一列公告沒有點名，是**乳房密度分類的線性探針**：86.00 對 MedSigLIP 的 87.10，差 1.10 個百分點。

主表的代表性數字如下（大型池的跨模態檢索與縱向病歷檢索報 Recall@5，其餘報 Recall@1）：

| 領域 | 評估型態 | 基準 | 指標 | 本模型 | EmbeddingGemma 2 | MedSigLIP |
|---|---|---|---|---|---|---|
| 放射 | Zero-Shot (I2T) | CheXpert | Macro AUROC | 88.80 | 49.26 | 87.17 |
| 放射 | Linear Probe | CheXpert | Macro AUROC | 90.98 | 75.05 | 89.66 |
| 放射 | Zero-Shot (I2T) | NIH ChestX-ray14 | Macro AUROC | 81.56 | 52.63 | 70.20 |
| 放射 | Retrieval (I2T) | MIMIC-CXR (Test) | Recall@5 | 49.96 | 0.55 | 13.66 |
| 放射 | Retrieval (T2I) | MIMIC-CXR (Test) | Recall@5 | 44.27 | 0.44 | 11.29 |
| 乳房攝影 | Zero-Shot (I2T) | VinDr-Mammo (Mass/Calc) | Macro AUROC | 87.04 | 66.35 | 68.83 |
| 乳房攝影 | Linear Probe | VinDr-Mammo (Density) | Accuracy | 86.00 | 85.30 | **87.10** |
| 眼科 | Retrieval (I2T) | EyePACS Diabetic Retinopathy | Recall@1 | 51.40 | 10.20 | 28.20 |
| 病理 | Linear Probe | NCT-CRC-HE-100K (CRC-VAL-7K) | Balanced Acc | 96.11 | 86.79 | 93.70 |
| 病理 | Linear Probe | PatchCamelyon (PCam) | Balanced Acc | 90.89 | 83.96 | 89.63 |
| 皮膚 | Zero-Shot (I2T) | US-DermMCQA（79 種病症） | Macro AUROC | 90.42 | 78.94 | 85.23 |
| 皮膚 | Retrieval (I2T) | US-DermMCQA（144 種病症） | Recall@5 | 77.96 | 48.25 | 39.08 |
| 科學圖表 | Retrieval (I2T) | BiomedFlickr | Recall@5 | 11.32 | 5.30 | 7.10 |
| 臨床與生醫文字 | Retrieval (T2T) | Longitudinal FHIR EHRQA（同病人內） | Recall@5 | 98.49 | 87.55 | 62.19 |
| 臨床與生醫文字 | Retrieval (T2T) | PubMed Synthetic QA | Recall@1 | 88.03 | 79.28 | 16.21 |
| 臨床與生醫文字 | Retrieval (T2T) | BMJ Clinical Guidelines QA | Recall@1 | 47.44 | 31.00 | 11.14 |

兩件事值得從這張表上讀出來。其一，**絕對水準與相對勝負是兩回事**：科學圖表檢索的 Recall@5 只有 11.32 與 12.03，臨床指引問答的 Recall@1 是 47.44，MedNLI 的 Recall@1 是 18.36 —— 贏過對照組，但離可直接交付還很遠。其二，**EmbeddingGemma 2 在影像檢索上的分數接近零**（MIMIC-CXR 的 0.55 與 0.44），這幾列真正證明的是通用嵌入模型在醫學影像檢索上基本不能用，而不是這一版多突出。

另有一項不在 27 列內的多視角結果：把四個雙側乳房攝影視角編碼進同一個序列，VinDr-Mammo 的 BI-RADS 零樣本 macro AUROC 由 63.91 升至 75.29（官方標 +11.4 點，並稱比把各視角嵌入取平均高 3.40 點）；Mass 與 Calcification 的檢查層級成績為 87.65 對 82.43（N=1,000，官方標 +5.2 點）[(ref: card)](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card)。

## 單細胞與端到端 RAG

單細胞的線性探針跨三個人類圖譜與三個 out-of-distribution 小鼠任務，對照組為 scFoundation（人類）與 GenePT-style（小鼠），全部指標為 Macro AUPR [(ref: card)](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card)：

| 圖譜 | 任務（類別數） | 本模型 | EmbeddingGemma 2 | scFoundation／GenePT-style |
|---|---|---|---|---|
| CZ CELLxGENE（人類） | Cell Type（608） | 86.07 | 50.27 | 77.71 |
| CZ CELLxGENE（人類） | Disease Status（91） | 91.42 | 38.56 | 84.68 |
| CZ CELLxGENE（人類） | Tissue of Origin（230） | 91.88 | 50.80 | 85.73 |
| Tahoe-100M | Cancer Cell Line（5） | 99.94 | 99.61 | 99.91 |
| Tahoe-100M | Pharmacological Perturbagen（380 種藥） | 30.27 | 1.56 | 17.42 |
| Virtual Cell Challenge 2025 | CRISPRi Target Gene（31） | 46.45 | 21.97 | 41.60 |
| CZ CELLxGENE（小鼠 OOD） | Mouse Cell Type（359） | 88.29 | 67.49 | 82.24 |
| CZ CELLxGENE（小鼠 OOD） | Mouse Developmental Stage（49） | 78.93 | 55.48 | 78.01 |
| CZ CELLxGENE（小鼠 OOD） | Mouse Tissue（87） | 84.89 | 64.86 | 81.76 |

藥物擾動那一列（30.27）與 CRISPRi 標的基因那一列（46.45）是全表最低的兩項，即使贏過對照組也仍在低位；細胞株分類則三個模型都已接近滿分，區別力有限。

端到端的 RAG 評測把凍結的檢索器接上 MedGemma 2（26B A4B）與 Gemma 4（26B A4B IT），生成端不重新訓練，10 個基準全部優於閉卷生成 [(ref: card)](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card)：

| 型態 | 基準（測試切分） | 指標 | MedGemma 2 閉卷 | ＋EmbeddingGemma 2 | ＋本模型 |
|---|---|---|---|---|---|
| 文字→文字 | PubMedQA（top-1 摘要） | Accuracy | 54.80 | 72.00 | 71.60 |
| 文字→文字 | Longitudinal FHIR EHRQA（top-5 紀錄） | Accuracy | 10.76 | 88.14 | 95.00 |
| 影像→文字 | CheXpert 五病徵（top-3 剖面） | Macro F1 | 52.06 | 46.44 | 54.26 |
| 影像→文字 | MIMIC-CXR 報告生成（top-3 檢查） | RadGraph F1 | 22.93 | 22.44 | 25.79 |
| 影像→文字 | 多視角篩檢乳房攝影（top-3 檢查） | Balanced Acc | 51.14 | 51.99 | 56.36 |
| 影像→影像 | EyePACS 糖尿病視網膜病變（top-3 病例） | Accuracy | 65.64 | 58.72 | 74.06 |
| 影像→影像 | PathPatch 組織病理 MCQA（top-3 tiles） | Accuracy | 68.89 | 62.67 | 69.78 |

這張表上最大的一跳是縱向病歷問答，由閉卷的 10.76 升到 95.00，差 84.24 個百分點（由本文代為計算）。但該基準的病歷是 Synthea 產生的合成 FHIR R4 紀錄，不是真實病歷。另一個可讀出的訊號是：PubMedQA 那一列，接 EmbeddingGemma 2（72.00）反而略高於接本模型（71.60）—— 在純文獻問答上，生醫特化沒有帶來增益。

向量截短的代價也量過：768 維截到 256 維（索引體積 1:3），生醫平均掉約 0.7 點（影像 −0.3、臨床文字 −1.3、單細胞 −1.8）；截到 128 維則掉得明顯，官方寫明該維度未納入 MRL 訓練損失。

## 法規定位與使用界線

- **授權** — model card 的 License 欄為 Health AI Developer Foundations terms of use 與 HAI-DEF Prohibited Use Policy；Hugging Face 模型頁的 License 標示為 `health-ai-developer-foundations`，**不是 Apache 2.0** [(ref: hf)](https://huggingface.co/google/embeddinggemma-biomed)。
- **取用有閘門** — Hugging Face 模型頁寫明 `This repository is publicly accessible, but you have to accept the conditions to access its files and content`，需登入並同意分享 Hugging Face 帳號資訊後才能取得檔案 [(ref: hf)](https://huggingface.co/google/embeddinggemma-biomed)。
- **取得管道** — Hugging Face、Gemini platform（Model Garden）與 Kaggle；裝置端版本經 Hugging Face 的 LiteRT Community 發布。支援 Hugging Face Transformers、Sentence Transformers、LiteRT-LM、vLLM、SGLang、MLX、llama.cpp 與 Ollama [(ref: news)](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/)。
- **官方自我界定** — model card 寫明本模型 `itself does not provide any medical functionality, nor is it intended to process or interpret medical data for a medical purpose`，屬**軟體開發工具而非成品**；任何以它開發、用於醫療目的的軟體**必須獨立驗證並受其自身的法規要求規範** [(ref: card)](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card)。
- **開箱輸出不得直接用於臨床** — 官方逐字寫明輸出 `not intended to directly inform clinical diagnosis, patient management decisions, treatment recommendations, or any other direct clinical practice applications`。
- **責任分配** — 因為風險發生在下游，官方把應用層的保護措施列為部署方責任：檢索過濾、臨床人員監督、存取控制與次族群公平性測試；處理病人資料者須自行符合 HIPAA、GDPR 等規範與加密、存取控制、租戶隔離、保存政策等安控要求。
- **v1 不涵蓋的模態** — 原生 3D 體積 CT／MRI（未切成 2D 切片者）、gigapixel 全切片聚合（未切 patch 者）、連續波形（如原始心電圖或加護病房 telemetry），以及生醫音訊與影片。

## 證據邊界（事實）

- **全部成績為單一公司自評，且無任何同儕審查或預印本文件。** 公告正文（自 `Today, we're releasing` 起至 `Posted in:` 止）共 7,069 字元，其中 `peer`、`arXiv`、`bioRxiv`、`DOI`、`confidence interval`、`error bar`、`p-value`、`trial`、`prospective`、`FDA`、`regulat`、`cleared`、`clearance`、`CE mark` 命中皆為 0，百分比符號僅 2 個。model card 上 `arXiv` 與 `confidence interval` 命中亦皆為 0（`peer` 的 2 次出現位於訓練資料清單的 `peer-reviewed medical literature`，指的是語料而非本模型受審）。
- **沒有信賴區間、誤差棒或重複次數。** 兩頁的每一張表都只有點估計。
- **公告的 97.4% 在 model card 上找不到對應。** 公告寫縱向病歷問答以檢索到的前五筆達到 95.0%，`approaching the 97.4% upper bound achieved when providing all relevant records directly`；95.00 在 model card 的 RAG 表上可核對，但 `97.4` 在該頁命中為 0，該上界的量測條件因此無法回查。
- **公告點名的 Geneformer 不在 model card 的對照欄位裡。** 公告寫勝過 `specialized single-cell models like scFoundation and Geneformer`，但 model card 的單細胞表對照欄是 scFoundation（人類）與 GenePT-style（小鼠），`Geneformer` 在該頁命中為 0。
- **「32 of 33」沒有說輸的是哪一項。** 逐列核對後是乳房密度線性探針，86.00 對 MedSigLIP 的 87.10（由本文代為計算）。這一項在臨床上並非邊緣指標 —— 乳房密度直接牽涉篩檢敏感度與補充影像的判斷。
- **通用多語檢索是退步的，而且只寫在 model card。** MTEB（multilingual, v2；131 項任務）Mean (Task) 為 59.31、EmbeddingGemma 2 為 61.36；Mean (TaskType) 為 51.88 對 53.82，兩項分別低 2.05 與 1.94 點（由本文代為計算）。model card 的小標寫的是 `preserves strong multilingual text quality`，而公告正文 `MTEB` 與 `multilingual` 命中皆為 0 —— 生醫特化的這筆代價，只讀公告看不到。
- **差距最大的那一列用的是合成病歷。** RAG 表上 10.76 → 95.00 的縱向 FHIR EHRQA，其紀錄來自 Synthea 合成的 FHIR R4 資料；主表的 PubMed Synthetic QA 同屬合成，US-DermMCQA 與 PathPatch 亦非公開可複現的標準集。
- **訓練資料含未具名的授權來源。** 除公開語料外，另有「向商業健康資料供應商授權的去識別胸部 X 光與乳房攝影」「某美國門診放射診斷網路的 2D CT／MRI 切片」「歐洲學術與美國商業生物資料庫的去識別全切片與組織微陣列 patch」「去識別的門診 SOAP 病歷」等，供應方均未具名，外部無法評估族群組成。
- **官方自承公開基準可能高估臨床泛化。** model card 的限制一節寫明訓練涵蓋廣泛公開語料，因此公開基準可能高估臨床泛化能力，要求在部署前以院內私有資料驗證；CheXpert、BreakHis 與 CRC-VAL-HE-7K 三個外部基準則聲明已排除於微調之外。
- **公告的 200 MB 裝置端數字在 model card 上無對應。** 公告寫 `compressed on-device versions starting under 200 MB via LiteRT-LM`，model card 只給 bfloat16 的約 550 MB／880 MB／1.5 GB 三個數字，`200 MB` 在該頁命中為 0，壓縮方式與對應品質損失未載。
- **唯一的生態系使用者敘述沒有數值。** 公告具名的 Crane AI Labs（烏干達）只寫「正在建置離線裝置端檢索」，無使用量、涵蓋人數或成效數字，亦無該機構自身的對應聲明可回查。

## 本書庫解讀（評論）

以下為本書庫的判斷，非來源結論。

- **這一則真正改變的是「索引放在哪裡」，不是「模型多準」。** 440M active、880 MB 的體積，意味著相似病例檢索與院內指引搜尋可以完全跑在醫院自己的機器上，病人資料不必離開防火牆。對台灣多數醫學中心而言，擋住 RAG 導入的從來不是模型分數，而是資料出院的法遵與資安審查；把檢索器縮到單張消費級顯示卡甚至工作站 CPU 跑得動，是直接拆掉那道牆的做法。
- **「沒有解碼器」是這則最被低估的設計決定。** 一個只吐向量、不會生成文字的模型，在院內治理上是完全不同的物件：它不會幻覺出一句臨床建議，風險集中在「取回了錯的東西」而非「說了錯的話」，而取回錯誤是可以用人工抽查命中率來稽核的。導入審查的題目因此從「輸出可不可信」變成「索引涵蓋什麼、排序是否公平」。
- **多語退步那 2 點，對非英語院所是要先算進去的成本。** 這個模型的通用多語檢索低於它的通用版母模型。若院內索引同時含中文病歷摘要與英文文獻，混合索引的實際表現必須自行量測；官方的 MTEB 數字量的是通用語料，不是中文臨床文字。
- **公開基準贏很多、絕對值卻偏低的幾列，才是真正的現況指標。** 臨床指引問答 Recall@1 的 47.44、科學圖表檢索 Recall@5 的 11.32，說明「檢索生醫內容」這件事整體上仍遠未解決。把它當成可以直接上線的指引搜尋引擎，會高估現況；當成一個比通用模型好得多的起點，才對得上數字。
- **它與 MedGemma 2 的綁定，是取用評估時的一個現實變項。** 全部端到端成績都建立在 26B 等級的生成端上。只部署檢索器而把生成端換成更小的模型，官方沒有量過；反過來說，若院內已經在評估 MedGemma 2，這一則補上的正是先前缺的取回端。
- **授權仍然要單獨審。** HAI-DEF Terms of Use 加上 Prohibited Use Policy，再加上 Hugging Face 的取用同意閘門，三者都不是 Apache 2.0 的「下載就能用」。機構若以授權型態分級管理 AI 元件，這一版需要單獨判定，不能以「開放權重」一語帶過。

## 產業影響

醫療 AI 的開放模型競爭，正在從「生成端」往「取回端」擴張。過去兩年釋出的醫療開放權重幾乎都是生成模型，檢索層則被默認為可以用通用嵌入模型湊合。本則用 27 列影像與文字基準把那個默認否定掉了 —— EmbeddingGemma 2 在 MIMIC-CXR 影像檢索上的 Recall@5 是 0.55 與 0.44，接近隨機。這等於替「醫療 RAG 需要醫療專用檢索器」這個命題提供了供應端的答案。

對供應端有兩個直接後果。其一，專用的醫學影像雙塔模型（MedSigLIP 是其中之一）會被重新定位：在多數任務上輸給一個體積約一半的多模態嵌入模型之後，它的剩餘優勢需要重新論證。其二，「院內自管的完整 RAG 堆疊」首次有了同一家供應商提供的、尺寸相稱的兩端 —— 440M 的檢索器配 26B 的生成器，而兩者的授權與使用界線條款完全相同。

對需求端而言，審查的題目會跟著換。過去審的是「模型會不會說錯話」，現在要加上「索引裡有什麼、誰能查、查到的東西怎麼留痕」。官方把檢索過濾、臨床監督、存取控制與次族群公平性測試完整寫成部署方責任，意味著這四件事不會因為換一個更好的模型而被解決。

## 與書庫其他文章的關係

同一個 HAI-DEF 集合相隔十四天的兩次釋出，交付的是同一條管線的兩端：該則是會產生 FHIR 與 SQL 查詢、會生成文字並標引出處的模型，本則是沒有文字解碼器、只輸出 768 維向量的檢索層。官方把兩者配成同一套院內 RAG 的生成端與取回端 —— 本則全部的端到端成績，都是把凍結的檢索器接上該則那個 26B A4B checkpoint 量出來的。兩則的授權條款與「不得直接用於臨床決策」的自我界定也完全一致: [從判讀影像轉向呼叫工具：Google MedGemma 2 解析](2026-12-07-google-medgemma-2-tool-calling.md)

同一個烏干達合作方在相隔 85 天的兩則官方公告裡再次出現，但被敘述的階段不同（天數由本文代為計算）：該則逐案核對五個落地案例的措辭，烏干達的 Crane AI 停在 `is using MedGemma to build`、未報出任何使用量；本則寫的是同一個機構以本模型建置離線裝置端檢索，供前線衛生人員查國家臨床指引、轉診紀錄與臨床影像，同樣沒有數值。兩則並讀可以看出同一個合作在兩次公告之間，敘述從「建置生成端」移到了「建置取回端」: [開放權重醫療模型的四國五案：MedGemma 落地現況重點整理](2026-10-08-medgemma-global-deployment-claims.md)

兩篇量的是同一件事的兩種設定，可直接對照官方自評與第三方評估的落差形態：該篇由外部團隊系統性比較通用 VLM 與皮膚科專用模型在臨床皮膚病灶分類上的零樣本、凍結特徵與微調三種用法，結論是零樣本只有 0.66、凍結特徵加線性探針即可達 0.87 以上；本則官方自評的皮膚科三列（US-DermMCQA 零樣本 90.42、檢索 77.96、SCIN 線性探針 83.60）走的正是同一條「凍結特徵加輕量探針」的路線，而 MedSigLIP 在兩篇裡都擔任被比較的專用對照: [皮膚病灶良惡性：零樣本 VLM 0.66，微調與凍結特徵 0.87 以上](../ai-papers/2026-10-05-derm-generalist-vs-specific-benchmark.md)

## 實務的啟發

- **先決定索引放哪裡，再決定用哪個模型。** 這一版的賣點是 550 MB 到 880 MB 的體積讓檢索能留在院內。若貴單位的評估前提是把資料送到雲端嵌入，那麼它相對於雲端 API 的優勢大半消失，評估重點應改回純粹的檢索品質。
- **引用「贏 32 項基準」時，一併寫出絕對值與輸掉的那一項。** 完整的寫法是「官方自評，33 項主要生醫基準中贏 32 項，唯一落後的是乳房密度線性探針（86.00 對 MedSigLIP 87.10）；臨床指引問答的 Recall@1 為 47.44」。只引用勝負比會讓讀者高估可用程度。
- **中文或混語索引要自行量測，不要沿用 MTEB 數字。** 官方的多語成績低於其通用版母模型，且量的是通用語料。院內若同時索引中文病歷摘要與英文文獻，混合索引的召回率必須以自家資料實測。
- **把 v1 的模態缺口當成硬邊界列進規劃。** 原生 3D CT／MRI、gigapixel 全切片聚合、心電圖與加護病房波形、生醫音訊與影片都不在涵蓋範圍內。要索引 3D 影像就得自行決定切片策略，要索引全切片就得自行決定 patch 與聚合方式，這兩件事的設計會直接決定檢索品質，而官方沒有給建議組態。
- **把「取回錯誤」做成可稽核的指標。** 這個模型不會生成文字，風險集中在檢索命中率與排序公平性。導入時應先定義一組院內的查詢樣本，定期人工抽查 top-k 命中，並依年齡、性別、膚色與設備分層檢視，官方也把次族群公平性測試明文列為部署方責任。
- **授權與取用閘門要進法遵與採購流程。** HAI-DEF Terms of Use、Prohibited Use Policy 與 Hugging Face 的同意閘門三者都需個別確認；若院內有「下載即可用的開源元件」白名單，這一版不符合該類別。

## 後續追蹤

- 是否會出現針對本模型的同儕審查文件或預印本，補上目前缺的信賴區間、重複次數與 97.4% 上界的量測條件。
- 公告點名的 Geneformer 是否會被補進 model card 的單細胞對照欄，或由官方說明該比較的出處。
- 通用多語檢索相對母模型退步的 2 點，是否會在後續版本回補，以及非英語臨床文字的官方成績是否會發布。
- v1 未涵蓋的模態（原生 3D CT／MRI、gigapixel 全切片、心電圖與連續波形、生醫音訊影片）是否會進入 v2，以及官方是否會給出切片與 patch 聚合的建議組態。
- 裝置端壓縮版本的實際體積、量化方式與對應的檢索品質損失是否會公布。
- Crane AI Labs 等生態系合作方是否會公布可核對的使用量、涵蓋人數或檢索品質數字。
- 把檢索器接到小於 26B 的生成端時，RAG 的增益是否仍成立 —— 這決定資源受限場域能否完整複製官方的那張表。

## References

- `news` — Introducing EmbeddingGemma for Biomedicine（Google 官方部落格 Health 專區，2026-12-17，含模型定位、模組化設計、脈絡窗口、記憶體足跡、勝負比摘要、RAG 數字、生態系案例與取得管道）  
  <https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/>
- `card` — EmbeddingGemma for Biomedicine model card（Health AI Developer Foundations 官方文件站，Last updated 2026-12-17 UTC，含技術規格、模組化載入表、各模態 token 預算、27 列影像與文字主表、單細胞與 RAG 兩張表、MRL 截短表、MTEB 表、訓練資料清單、Intended use、Limitations 與風險緩解）  
  <https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card>
- `hf` — google/embeddinggemma-biomed（Hugging Face 模型頁，含 `health-ai-developer-foundations` 授權標示、取用同意閘門、Base model 欄與 `Dec 17, 2026: Initial release` 的 Release Notes）  
  <https://huggingface.co/google/embeddinggemma-biomed>
- `medgemma2` — Introducing MedGemma 2: our most advanced open model for healthcare（Google 官方部落格，2026-12-03，本則配對的生成端模型公告）  
  <https://blog.google/innovation-and-ai/technology/health/medgemma-2/>

[Home](../) · [Industry Watch](./)
