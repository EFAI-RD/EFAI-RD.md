---
parent: Industry Watch
nav_exclude: true
title: "從判讀影像轉向呼叫工具：Google MedGemma 2 解析"
category: industry-watch
date: 2026-12-07
tags: [Google, Google-Research, MedGemma, MedGemma-2, Gemma-4, MedSigLIP, open-weight, tool-calling, FHIR, EHR, MedAgentBench, AgentEHR, MedCalc-Bench, grounding, on-device, edge-deployment, clinical-workflow]
catalog_id: "google:medgemma-2-launch-2026-12-03"
editors:
  - "Clarence"
status: published
evidence_reviewed: true
skill_version: "write-industry-watch@3.2"
source:
  orgs:
    - "Google Research"
    - "Google"
  event: "Google 釋出 MedGemma 2 開放權重醫療模型，分 26B MoE 與 E4B 兩個 checkpoint，加入原生工具呼叫（FHIR／SQL 查詢與 Python 臨床計算）與來源標引能力；同日更新 model card，並在其中載明視覺編碼器改用未經醫學預訓練的 Gemma 4 原生編碼器"
  event_date: "2026-12-03"
  official_url: "https://blog.google/innovation-and-ai/technology/health/medgemma-2/"
  single_source: false
  single_org: true
related_articles:
  - path: "2026-12-23-google-embeddinggemma-biomedicine.md"
    relation: "同一個 HAI-DEF 集合相隔十四天的兩次釋出，交付的是同一條管線的兩端：本則是會呼叫工具、會生成文字的模型，該則是沒有文字解碼器、只輸出 768 維向量的檢索層，官方把兩者配成同一套院內 RAG 的生成端與取回端"
  - path: "2026-10-08-medgemma-global-deployment-claims.md"
    relation: "同一個模型家族相隔約十四個月的兩則公告：該則盤點的是 MedGemma 1 釋出後的四國五案落地合作與實際使用量，本則是下一代權重剛釋出、能力重心從影像問答移到工具呼叫。兩則引用的落地案例有重疊（Jacaranda Health 的 PROMPTS、AIIMS New Delhi），可直接對照同一批合作在十四個月間被敘述的方式"
  - path: "2026-11-17-openai-computer-use-agents-healthcare.md"
    relation: "兩則是同一個問題的兩條相反解法：該則的 CVS Health 明言因為 API 無法完全支援，所以讓代理程式用點擊與輸入去操作既有醫療軟體；本則走的是另一端，把 FHIR 與 SQL 查詢做成模型的原生能力，前提是院內資料本來就有可呼叫的介面"
  - path: "2026-12-02-deepmind-cellgemma-perturbation-prediction.md"
    relation: "同一週同一家公司的兩個 Gemma 衍生開放權重模型，取用條件卻不同：該則以 Apache 2.0 釋出、Hugging Face 無取用閘門，本則的授權是 Health AI Developer Foundations Terms of Use。兩者的官方自我界定則一致，都寫明屬研究與開發起點、不得直接用於臨床決策"
  - path: "2026-12-15-deepmind-alphafold-kinome-signaling-predictions.md"
    relation: "同月同一家公司的兩則發布，都把模型往「被工具與代理程式使用」的方向推，但交付物相反：本則交付的是會呼叫工具的模型權重，該則交付的是一批算好的資料外加一個掛在代理平台上的 Skill"
refs:
  news:
    title: "Introducing MedGemma 2: our most advanced open model for healthcare（Google 官方部落格，2026-12-03）"
    url: "https://blog.google/innovation-and-ai/technology/health/medgemma-2/"
  tech:
    title: "Introducing MedGemma 2: Our most capable open model for health AI developers（Google Research Blog 技術版，2026-12-03）"
    url: "https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/"
  card:
    title: "MedGemma 2 model card（Health AI Developer Foundations 官方文件站，Last updated 2026-12-03 UTC）"
    url: "https://developers.google.com/health-ai-developer-foundations/medgemma/model-card"
  hf:
    title: "google/medgemma-2-E4B-it（Hugging Face 模型頁）"
    url: "https://huggingface.co/google/medgemma-2-E4B-it"
  paper:
    title: "An open vision-language model for diverse medical applications（Nature Medicine，2026-10-06）"
    url: "https://www.nature.com/articles/s41591-026-04626-w"
  mg2025:
    title: "MedGemma: Our most capable open models for health AI development（Google Research Blog，2025-07-09）"
    url: "https://research.google/blog/medgemma-our-most-capable-open-models-for-health-ai-development/"
---

[Home](../) · [Industry Watch](./)

# 從判讀影像轉向呼叫工具：Google MedGemma 2 解析

## 來源

- 組織／產品：Google Research、Google — MedGemma 2（Hugging Face 權重名稱 `google/medgemma-2-E4B-it` 與 `google/medgemma-2-26B-A4B-it`）。
- 事件：釋出 MedGemma 2 兩個 instruction-tuned checkpoint，加入原生工具呼叫與來源標引能力，並同日更新 model card。
- 日期：2026-12-03（公告頁可見 `Dec 03, 2026`，JSON-LD `datePublished` 為 `2026-12-03T17:00:00+00:00`，`meta article:published_time` 為 `2026-12-03`；技術版公告頁可見 `December 3, 2026`；model card 的 Release notes 對兩個 checkpoint 皆寫 `Dec 3, 2026: Initial release`，頁尾為 `Last updated 2026-12-03 UTC`）
- 官方入口：[Introducing MedGemma 2: our most advanced open model for healthcare](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)
- 其他官方頁面：[Google Research Blog 技術版](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)、[MedGemma 2 model card](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card)、[Hugging Face 模型頁](https://huggingface.co/google/medgemma-2-E4B-it)。本文所有數值以這四個頁面的原始文字為準，彼此不一致處一併列出。
- **四個入口同屬 Google 控制的網域，不構成交叉驗證**：本則無第三方複現、主管機關文件或針對 MedGemma 2 的同儕審查紀錄可回查。可外部回查的只有 model card 所列的 key publication —— 一篇寫的是前一代模型的 Nature Medicine 論文（見下文〈證據邊界〉）。

**編輯：** Clarence

Google 於 2026-12-03 釋出 MedGemma 2，開放權重的醫療模型家族更新到第三代 [(ref: news)](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)。這一版最主要的改變不是把醫學影像判讀做得更準，而是把能力重心移到**原生工具呼叫**：模型被訓練成能判斷何時資訊不足、產生 FHIR 或 SQL 查詢去撈病人的縱向病歷、產生 Python 程式碼讓開發者在自家沙箱裡算臨床評分，以及在回答時標引出處段落讓臨床人員自行核對 [(ref: tech)](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)。官方的說法是模型從 MedGemma 1 與 1.5 的 `simple question-answering` 移向 `the reasoning and orchestration backbone for clinical agents`。

對應的代價寫在 model card 裡，而且是官方自己寫的：MedGemma 1 與 1.5 用的是 MedSigLIP 衍生的視覺編碼器，MedGemma 2 改用 Gemma 4 的原生視覺編碼器，`without additional medical pre-training of the vision encoder` [(ref: card)](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card)。在影像評測表上，4B 這個尺寸有四列低於 MedGemma 1.5 4B。model card 因此直接寫明 `MedGemma 1.5 remains available for developers focused on certain medical image classification`，並建議純影像、不涉及文字生成的應用改用 MedSigLIP 影像編碼器。

對醫療與研究工作流程而言，本則的實質落在三處。其一是**模型可以離開單一視窗**：過去把 LLM 放進臨床流程，撈資料、算分數、找指引都得由外部系統先備好再餵進去；這一版把這三件事做成模型本身的動作，`MedCalc-Bench Verified` 的準確率在 4B 上從 Gemma 4 的 37.9 升到 59.1 [(ref: card)](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card)。其二是**跑得動的硬體門檻具體寫出來了**：26B MoE 在 16 位元精度下需要單張 80 GB 以上的 GPU，E4B 需要單張 24 GB GPU 或 24 GB 以上的 MacBook Pro，4 位元精度下則可在 Pixel 11 Pro 或 Galaxy S26 這類行動裝置上執行 [(ref: tech)](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)。其三是**界線沒有移動**：model card 與技術版公告都寫明輸出不得直接用於臨床診斷、病人照護決策、治療建議或臨床計算，開發者須自行驗證與調適。

## 背景

- **2025-07-09** — Google Research 發布 MedGemma 的多模態模型，定位為 Health AI Developer Foundations（HAI-DEF，Google 的醫療開發者模型集合）底下的開放模型 [(ref: mg2025)](https://research.google/blog/medgemma-our-most-capable-open-models-for-health-ai-development/)。本次兩則公告都以「2025 年推出 MedGemma」指回這條起點。
- **2026-03-09 至 2026-10-06** — MedGemma 的基礎研究以 `An open vision-language model for diverse medical applications` 為題投往 *Nature Medicine*，2026-03-09 收件、2026-08-04 接受、2026-10-06 刊出，DOI `10.1038/s41591-026-04626-w` [(ref: paper)](https://www.nature.com/articles/s41591-026-04626-w)。這是整個家族唯一一份經同儕審查的文件，也是 model card 所列的 key publication。
- **2026-12-03** — MedGemma 2 兩個 checkpoint 同日初次釋出（本則事件），model card 同日更新，News from Google 與 Google Research Blog 兩篇公告互指為對方的配套。

這條線索值得寫清楚的原因是：本則的主要宣稱不是「比上一代更會看影像」，而是「換了一種被使用的方式」。上一代的 MedGemma 1.5 在本次 model card 的多張表上仍以對照組身分出現、而且在影像那張表上還贏過新版的同尺寸模型，因此兩代不是單純的新舊替換，而是官方明說可以並存的兩條路。

本則無配圖。公告頁的模型規格示意圖、四個評測的長條圖與 MedCalc 工作流程示意圖皆為 Google 自有素材，不重製。

## 兩個 checkpoint 的規格

model card 的規格表列出兩個尺寸的完整組態，兩者都建在 Gemma 4 上且未改動底層架構 [(ref: card)](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card)：

| 項目 | MedGemma 2 4B（E4B） | MedGemma 2 26B MoE（A4B） |
|---|---|---|
| 模型型態 | Dense | Mixture-of-Experts |
| Total parameters | 約 8B（含 per-layer embeddings） | 25.2B |
| Effective／Active parameters | 4.5B effective | 3.8B active |
| 層數 | 42 | 30 |
| Sliding window | 512 tokens | 1,024 tokens |
| Vocabulary size | 262K | 262K |
| Expert count | 不適用（dense） | 8 active／128 total，另 1 shared |
| 視覺編碼器參數 | 約 150M | 約 550M |
| 語音編碼器參數 | 約 300M | 無 |
| 輸入模態 | 文字、視覺（影像、volume、影片）、語音 | 文字、視覺（影像、volume、影片） |
| 輸出模態 | 僅文字 | 僅文字 |
| Model version | 2.0.0 | 2.0.0 |

規格表上所有標記 `‡` 的欄位，官方註明為 `Based on Gemma 4`，亦即沿用底座的數字。語音輸入只有 4B 版本支援，且 model card 寫明模型只處理開發者提供的音檔（16 kHz、最長 30 秒），不含即時錄音、串流收音或環境聆聽。

## 原生工具呼叫：FHIR、SQL 與 Python

技術版公告把工具呼叫拆成三類用途，每一類都附了評測 [(ref: tech)](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)：

- **取用病歷** — 產生 SQL 與 FHIR（Fast Healthcare Interoperability Resources，醫療記錄的跨系統交換標準）查詢，撈取並推理病人的縱向病歷。評測用 MedAgentBench（虛擬 FHIR EHR 上的多步檢索、計算與開立醫囑）與 AgentEHR（以 SQL 為主的 EHR 基準）。
- **產生程式碼計算臨床評分** — 產生 Python 程式碼，由開發者在沙箱中執行並於部署前驗證。評測用 MedCalc-Bench 的 `MedCalc-Bench-Verified` 子集。
- **標引臨床來源** — 把答案錨定在提供的參考資料（院內指引、生醫文獻）並標出段落，讓臨床人員回頭核對。評測用一個內部的 grounded clinical question-answering 基準。

model card 給出這些評測的絕對分數，對照組為同尺寸的 Gemma 4 [(ref: card)](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card)。MedGemma 1.5 4B 在這張表上沒有欄位，官方註明原因是 `MedGemma 1.5 4B does not support native tool calling`：

| 評測／資料集 | 指標 | MedGemma 2 4B | Gemma 4 E4B | MedGemma 2 26B MoE | Gemma 4 26B |
|---|---|---|---|---|---|
| MedAgentBench | Success rate | 53.3 | 48.7 | 86.3 | 81.3 |
| AgentEHR（common） | F1 | 27.7 | 10.2 | 30.7 | 23.5 |
| AgentEHR（rare） | F1 | 23.3 | 7.1 | 26.5 | 22.5 |
| ClinSeek-Bench* | F1 | 44.0 | 33.5 | 49.1 | 47.2 |
| MedCalc-Bench Verified | Accuracy | 59.1 | 37.9 | 72.8 | 66.2 |

`*` 的註腳為 `Evaluated with no web search used`，亦即該列評測未使用網路搜尋。

另一張 grounding 表只有一列，但差距是全文最大的一處：Grounded Clinical QA（內部資料集）的準確率，MedGemma 2 4B 為 94.8、MedGemma 1.5 4B 為 13.1、Gemma 4 E4B 為 85.2、MedGemma 2 26B MoE 為 95.6、Gemma 4 26B 為 90.8。把答案錨回提供的文件並標出段落，是這一版相對於前一代差異最明顯的能力。

技術版公告只以相對幅度敘述上述成績（例如 MedCalc 在 E4B 上「相對提升 56%」）。以 model card 的絕對分數逐項回推，七個相對數字全部對得上：MedAgentBench 86.3÷81.3 為 1.0615（公告寫 6%）、53.3÷48.7 為 1.0945（9%）、AgentEHR common 30.7÷23.5 為 1.3064（31%）、27.7÷10.2 為 2.72 倍（公告寫 over 2.5x）、MedCalc 72.8÷66.2 為 1.0997（10%）、59.1÷37.9 為 1.5594（56%）、Grounded QA 95.6÷90.8 為 1.0529（5%）、94.8÷85.2 為 1.1127（11%）—— 八項比值皆由本文代為計算。

## 影像編碼器換成通用版之後

model card 的影像評測表同時列出 MedGemma 2 的兩個尺寸、MedGemma 1.5 4B 與兩個尺寸的 Gemma 4 [(ref: card)](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card)：

| 評測／資料集 | 指標 | MedGemma 2 4B | MedGemma 1.5 4B | Gemma 4 E4B | MedGemma 2 26B MoE | Gemma 4 26B |
|---|---|---|---|---|---|---|
| MIMIC-CXR** | Macro F1（前五個病徵） | 86.3 | 89.5 | 74.2 | 89.8 | 84.9 |
| CheXpert CXR | Macro F1（前五個病徵） | 48.8 | 48.2 | 34.9 | 51.2 | 49.3 |
| PathMCQA*（組織病理） | Accuracy | 63.3 | 70.0 | 42.7 | 68.0 | 49.6 |
| US-DermMCQA* | Accuracy | 68.5 | 73.5 | 62.0 | 77.2 | 70.2 |
| MS-CXR-T（縱向病程分類） | Macro accuracy | 65.1 | 65.7 | 62.1 | 65.7 | 63.0 |
| Chest ImaGenome（解剖框偵測） | Intersection over union | 53.7 | 38.0 | 21.5 | 54.2 | 34.1 |

`*` 為內部資料集，`**` 為放射科醫師仲裁後的標註。逐列比較的結果（由本文代為計算）：

- **4B 對 MedGemma 1.5 4B** — 六列中四列較低（MIMIC-CXR −3.2、PathMCQA −6.7、US-DermMCQA −5.0、MS-CXR-T −0.6），兩列較高（CheXpert +0.6、Chest ImaGenome +15.7）。
- **26B MoE 對 MedGemma 1.5 4B** — 四列較高、一列較低（PathMCQA −2.0）、一列相同（MS-CXR-T 皆為 65.7）。
- **對同尺寸 Gemma 4** — MedGemma 2 的兩個尺寸在全部六列上都較高。

也就是說，醫學後訓練對影像仍有效（兩個尺寸都贏過通用的 Gemma 4），但在 4B 這個邊緣部署尺寸上，換掉醫學預訓練過的視覺編碼器之後，多數影像分類任務沒有回到前一代的水準。唯一大幅提升的 Chest ImaGenome 量的是解剖框的 IoU，屬定位而非分類。

官方對此給出的是並存建議而非升級建議：`MedGemma 1.5 remains available for developers focused on certain medical image classification`；純影像且不涉及文字生成的應用（資料效率分類、零樣本分類、以內容或語意檢索影像）則建議改用 MedSigLIP 影像編碼器 [(ref: card)](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card)。

## 文字、病歷與語音的成績

- **醫學知識與推理** — MedQA（四選一）由 MedGemma 1.5 4B 的 69.1 升到 82.3，MedMCQA 59.8 → 63.8，PubMedQA 67.6 → 78.6，MMLU Med 69.6 → 81.6。另有三個前一代未列欄位的評測：AfriMed-QA 68.3、MedCaseReasoning 23.2、MedCase（MCQA）44.6 [(ref: card)](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card)。
- **病歷問答** — EHRQA（文字）4B 為 97.4、1.5 為 89.6；EHRQA（FHIR）4B 為 95.6、1.5 為 38.0；EHRNoteQA 4B 為 93.7、1.5 為 80.4。FHIR 那一列是前後代差距最大的病歷任務。
- **出院摘要** — DischargeMe 的 course summary 與 discharge summary 以 0–10 複合分計，4B 為 7.08 與 7.35、1.5 為 5.93 與 4.59、26B MoE 為 7.29 與 7.58。官方註明該複合分為 2,000 題、以三項 LLM-judge 評分（factuality、grounding、clarity）加長度相似度等權平均，並寫明**不可直接與 BioNLP 2024 shared task 的複合分比較**。
- **文件結構化擷取** — 把檢驗報告 PDF 轉成 JSON，EHR Dataset 2 的 Macro F1 由 1.5 的 91.0 升到 94.0，EHR Dataset 3 由 71.0 升到 85.0（皆為內部資料集）。
- **醫療口述轉寫** — 僅 4B 支援。放射科口述的 WER 為 10.6%、Gemma 4 E4B 為 27.2%、專用的 MedASR 為 5.4%；另四項（家醫、一般與內科、內科、Eye Gaze 胸部 X 光口述）的排序一致，五列中 MedASR 全部最低。亦即語音這一塊，通用底座加醫療後訓練仍不及專用語音模型。

## 取用條件與硬體

- **取得管道** — Hugging Face、LiteRT-LM、llama.cpp、Ollama、Unsloth、MLX 與多個第三方生態系；Google Cloud 客戶可經 Gemini platform 的 Model Garden 部署，在自家 VPC 內評估、微調與驗證後再上線 [(ref: news)](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)。
- **硬體與記憶體** — 技術版公告給出三種組態的推論記憶體：26B MoE（bfloat16）約 58 GB、E4B（bfloat16）約 18 GB、E4B 的 4／8 位元混合精度 `.litertlm` 版約 4–5 GB。對應硬體依序為醫院機房伺服器或雲端的 A100 80GB／H100 等級 GPU、單張 24 GB GPU 或 PC／Mac 工作站、以及 Android 與 iOS 手機、平板與桌機（CPU、GPU 與 Pixel TPU）[(ref: tech)](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)。
- **授權** — model card 的授權欄為 `HAI-DEF Terms of Use`，Hugging Face 模型頁的 License 標示為 `health-ai-developer-foundations`，不是 Apache 2.0 [(ref: hf)](https://huggingface.co/google/medgemma-2-E4B-it)。
- **使用界線** — model card 的 Intended Usage 寫明模型是下游應用的起點，開發者須自行訓練、調適與做出實質修改；輸出 `not intended to directly inform clinical diagnosis, patient management decisions, treatment recommendations, clinical calculations or any other direct clinical practice applications`，含心理與行為健康應用。工具呼叫與程式碼的驗證、安全性與執行正確性，官方寫明完全由開發者負責 [(ref: card)](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card)。
- **量化版本** — model card 另寫明社群轉換與量化版本（GGUF、LiteRT、MLX）表現可能與原始 BF16 權重不同，須另行驗證。

## 落地案例

公告列出的使用者端敘述如下 [(ref: news)](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)：

- **Jacaranda Health（坦尚尼亞）** — 以 MedGemma 微調，讓其孕產婦健康平台 PROMPTS 支援當地語言；平台以雙向簡訊讓孕產婦回報症狀，並取得經護理人員核可的指引。
- **AIIMS New Delhi（印度）** — 正在調適 MedGemma 與 Google 其他開放模型，建置並評估門診分流與皮膚科篩檢應用。
- 另以概括方式提到烏干達的偏鄉診所、肯亞的孕產婦健康網絡與印度的大型公立醫院。

技術版公告則給出生態系規模：下載逾 1,000 萬次、使用者逾 60,000 位、衍生模型逾 1,000 個、被逾 2,000 篇出版品引用 [(ref: tech)](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)。

## 證據邊界（事實）

- **技術版公告只給相對幅度，絕對分數在 model card** — 該頁七個百分比全部是相對於 Gemma 4 的提升幅度，頁面本身沒有任何一個絕對分數。單看公告無從判斷門檻在哪裡：MedCalc 在 E4B 上「相對提升 56%」聽起來很大，但絕對值是 59.1 分 [(ref: card)](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card)。
- **AgentEHR 的 31% 未說明是哪一個切分** — 該評測在 model card 有 common 與 rare 兩列。公告的 31% 對得上 common（30.7÷23.5＝1.306），rare 則為 1.178（兩項比值由本文代為計算）；公告未標示採用哪一列。
- **多組評測使用內部資料集** — model card 標為 internal dataset 的包括影像表的 PathMCQA 與 US-DermMCQA、grounding 表的 Grounded Clinical QA、病歷表的 EHRQA，以及文件擷取表的 EHR Dataset 2 與 3、Prescription Dataset 1 與語音表的 Audio Dataset 1，外部無法複現。前後代差距最大的 Grounded Clinical QA（94.8 對 13.1）正屬此類。
- **全部評測沒有信賴區間、誤差棒或重複次數** — model card 的各張表只有點估計。
- **同儕審查的論文寫的是前一代** — model card 把 Sellergren 等人的 *Nature Medicine* 論文列為兩個 checkpoint 的 key publication，但該文 2026-03-09 收件、2026-08-04 接受、2026-10-06 刊出，距本次釋出 58 天（由本文代為計算），內容是 MedGemma 既有世代的開放視覺語言模型 [(ref: paper)](https://www.nature.com/articles/s41591-026-04626-w)。MedGemma 2 本身無同儕審查文件。
- **26B 的 context 長度在同一頁有兩種寫法** — model card 的規格表寫 `validated at 128K tokens for both sizes`，但同頁的模型簡介寫 26B 支援 `up to 256K tokens`，Inputs and outputs 一節則寫輸入上限 4B 為 128K、26B 可達 256K，並補一句 MedGemma 2 的 checkpoint 只驗證到 128K。實務上可用的是「架構支援 256K、官方只驗證到 128K」。
- **參數名稱與實際數字有落差** — 名為 26B、`A4B` 的 checkpoint，規格表的 total parameters 為 25.2B、active 為 3.8B；兩篇公告寫的則是 26B 與「每個 token 啟用 4B」。
- **兩篇同日公告對同一段期間的描述不同** — News from Google 寫 `In the 18 months since`，技術版寫 `Just over a year later`，而兩頁所指的 2025 年起點公告署期為 2025-07-09，距本次釋出約 16.8 個月（由本文代為計算）。
- **大量訓練模態未列入評測** — model card 的 Model Data 一節寫明訓練資料含 CT、MRI、全切片組織病理、基因體、心電圖、內視鏡與手術影片、超音波與乳房攝影，但同一節接著寫 `Evaluations of model performance on CT, MRI, whole-slide histopathology, genomics, electrocardiogram, endoscopy and surgical video, ultrasound, and mammography inputs are not included in this card`。
- **安全評測以英文提示為主** — model card 的評測結果一節自列此為限制；臨床安全評估則僅以文字提示進行，官方寫明是釋出前的基線風險評估。
- **落地案例無數值** — 本次公告提到的四個地區案例皆無使用量、涵蓋人數或成效數字，且其中兩個（Jacaranda Health、AIIMS）用的是 MedGemma 既有版本而非 MedGemma 2。

## 本書庫解讀（評論）

以下為本書庫的判斷，非來源結論。

- **這一版的門檻從「模型多準」移到「院內有沒有可呼叫的介面」。** 原生工具呼叫的前提是資料端已經有 FHIR 端點或可查詢的資料庫；對於病歷仍以半結構化文件與各家 HIS 私有欄位為主的場域，MedCalc 與 MedAgentBench 的分數不會直接轉成可用性。評估這一版時，先盤點自家可被呼叫的介面，比先跑評測更能決定投入值不值得。
- **4B 的影像退步是一個可預期的工程取捨，不是瑕疵。** 把視覺編碼器換成通用的 Gemma 4 原生編碼器，換來的是語音輸入、文件理解與統一的多模態介面；代價落在小尺寸的影像分類。官方讓三條線（MedGemma 2、MedGemma 1.5、MedSigLIP）並存，等於承認沒有單一模型同時是最佳影像分類器與最佳代理骨幹。
- **Grounded Clinical QA 那一列的 94.8 對 13.1 要小心解讀。** 前一代沒有被訓練成要標引來源，在一個以標引為題的內部基準上拿 13.1 分是可預期的；這個差距反映的是訓練目標改變，不是一般意義上的能力提升七倍。
- **授權換了，對導入評估是實質差異。** 同一週同一家公司釋出的 CellGemma 用 Apache 2.0，本則用 HAI-DEF Terms of Use。法遵與採購流程要審的是後者的條款，不是「開放權重」四個字。
- **可離線執行這件事在資源受限場域的意義大於分數。** 4–5 GB 的手機版本讓「資料不出院、不出診所」從架構選項變成預設；公告列舉的坦尚尼亞、肯亞、烏干達與印度案例，共同條件正是網路與算力不穩。

## 產業影響

醫療 AI 的開放模型競爭，重心正在從「單點任務準不準」移到「能不能當代理程式的骨幹」。MedGemma 2 把 FHIR 查詢、SQL 查詢與臨床計算的程式碼產生做成模型原生能力，等於主張下一輪的差異化不在影像分類的小數點，而在能否穩定地把分散系統裡的資料組成一個可用的病人視圖。

這對供應端有兩個直接後果。其一，純影像分類的開放模型不會因此消失，反而被明確分流出去 —— 官方自己把 MedSigLIP 與 MedGemma 1.5 留在那條線上。其二，院內要採用這類模型，審查重點會從「模型準確率」擴張到「這個模型被允許呼叫哪些工具、程式碼在哪裡執行、查詢結果怎麼稽核」，而官方把這三件事的責任完整寫給了開發者。

對台灣的醫學中心與資訊部門而言，26B MoE 落在單張 80 GB GPU、E4B 落在單張 24 GB GPU 這兩個數字，意味著院內自管的門檻已經在一般研究型伺服器的採購範圍內；真正的工程量會落在 FHIR 介面與沙箱執行環境，而不是硬體。

## 與書庫其他文章的關係

同一個 Health AI Developer Foundations 集合相隔十四天的兩次釋出，交付的是同一條管線的兩端：本則是會產生 FHIR 與 SQL 查詢、會生成文字並標引出處的模型，該則沒有文字解碼器、只輸出 768 維向量，model card 逐字寫明它不能生成文字。該則全部的端到端 RAG 成績，正是把凍結的檢索器接上本則這個 26B A4B checkpoint 量出來的，生成端不重新訓練；兩則的授權條款與「輸出不得直接用於臨床決策」的自我界定也完全一致: [不生成只做檢索：EmbeddingGemma 生醫版拆解](2026-12-23-google-embeddinggemma-biomedicine.md)

同一個模型家族相隔約十四個月的兩則公告：該則盤點的是 MedGemma 1 釋出後的四國五案落地合作與實際使用量，逐案核對後只有一案報得出已完成的使用量；本則是下一代權重剛釋出、能力重心從影像問答移到工具呼叫。兩則引用的落地案例有重疊（Jacaranda Health 的 PROMPTS、AIIMS New Delhi），可直接對照同一批合作在十四個月之間被敘述的方式: [開放權重醫療模型的四國五案：MedGemma 落地現況重點整理](2026-10-08-medgemma-global-deployment-claims.md)

兩則是同一個問題的兩條相反解法：該則的 CVS Health 明言因為應用程式介面無法完全支援所需步驟，所以讓代理程式以點擊、輸入與切換應用程式的方式操作既有醫療軟體；本則走的是另一端，把 FHIR 與 SQL 查詢做成模型的原生能力。並讀可以看出同一個「讓模型接得上院內系統」的需求，在介面齊備與不齊備的兩種場域會長成完全不同的產品: [API 到不了就改用點擊：OpenAI 醫療 computer use 解析](2026-11-17-openai-computer-use-agents-healthcare.md)

同一週、同一家公司的兩個 Gemma 衍生開放權重模型，取用條件卻不同：該則以 Apache 2.0 釋出、Hugging Face 無取用閘門，本則的授權是 Health AI Developer Foundations Terms of Use。兩者的官方自我界定則一致，都寫明屬研究與開發的起點、不得直接用於臨床診斷或病人照護決策。另一個可並讀之處是證據形態 —— 該則的 32 列基準表全部對照同一條經驗基線，本則的對照組是同尺寸的通用模型: [七個模型贏不過平均值：DeepMind CellGemma 解讀](2026-12-02-deepmind-cellgemma-perturbation-prediction.md)

本則整理的是 Google 公告與 model card 的自報成績，文字問答與前一代 MedGemma 1.5 並列；該篇是第三方在釋出四天後的獨立稽核，改以同架構的 Gemma 4 為對照，4B 的 MedQA 差距 8.3 點如數複現，但 greedy decoding 下 thinking 準確率掉到 14.0%，26B-A4B 在 MedQA、MMLU medical、MedXpertQA 上都沒有贏過 Gemma 4: [MedGemma 2 對照自家基底：4B 增益通過汙染檢查，26B 消失](../ai-papers/2026-12-11-medgemma-2-base-model-contamination-audit.md)

同月同一家公司的兩則發布，都把模型往「被工具與代理程式使用」的方向推，交付物卻相反：本則交付的是會自己產生 FHIR 與 SQL 查詢、呼叫外部工具的模型權重，該則交付的是一批已經算完的激酶預測資料，外加一個掛在代理平台上的 Skill。兩則並讀可以看出「把能力放進模型」與「把結果放進資料庫」是兩種不同的落地形狀，後者不需要使用者有推論資源: [候選激酶從 33 縮到 12：AlphaFold Kinome 解讀](2026-12-15-deepmind-alphafold-kinome-signaling-predictions.md)

## 實務的啟發

- **引用那七個相對幅度時，一併寫出絕對分數。** 完整的寫法是「官方自報，MedCalc-Bench Verified 在 E4B 上相對 Gemma 4 提升 56%，絕對準確率由 37.9 升至 59.1」。單獨引用相對幅度會讓讀者高估模型已達到的水準，而絕對分數就在同一家的 model card 上，取得成本為零。
- **要評估影像任務，直接看 model card 的那張六列表，不要看公告。** 兩篇公告都沒有影像評測數字。若貴單位現有流程建在 MedGemma 1.5 的影像分類上，升級前先確認自己的任務落在那六列的哪一類：分類任務可能退步，解剖定位則大幅提升。
- **把「模型呼叫工具」寫成三個獨立的治理問題。** 分別是：允許呼叫哪些端點、產生的程式碼在哪個沙箱執行、查詢與執行結果如何留痕以供稽核。官方把這三件事完整寫成開發者責任，因此它們不會因為換模型而被解決。
- **授權條款要進法遵審查，不能以「開放權重」一語帶過。** HAI-DEF Terms of Use 與 Apache 2.0 是不同的東西；若機構內部的 AI 使用規範以授權型態分級，這一版需要單獨判定。
- **評估語音功能時把專用模型一起列入對照。** model card 自己把 MedASR 列在表上，五列的 WER 全部低於 MedGemma 2 4B。若需求只是口述轉寫，整合進單一多模態模型的價值在於少一個元件，而不是轉寫更準。
- **訓練有、評測無的那串模態要當成未知而非已知。** CT、MRI、全切片、心電圖、內視鏡、超音波與乳房攝影都在訓練資料裡但不在評測表上；在這些模態上導入前，院內自行評測是唯一可靠的依據。

## 後續追蹤

- 是否會出現針對 MedGemma 2 本身（而非前一代）的同儕審查文件或技術報告，補上目前缺的信賴區間與重複次數。
- 五個內部資料集（ClinSeek-Bench、PathMCQA、US-DermMCQA、Grounded Clinical QA、EHRQA）是否會公開，使 grounding 與代理能力的成績可被外部複現。
- MedGemma 1.5 與 MedSigLIP 的維護年限 —— 官方建議影像分類留用舊版，但未說明舊版支援到何時。
- 26B 的 context 長度是否會從「驗證到 128K」擴到官方宣稱的 256K，以及長病歷場景的實測表現。
- 是否會補上 CT、MRI、全切片組織病理、超音波與乳房攝影等已訓練但未評測模態的官方成績。
- 公告列舉的坦尚尼亞、肯亞、烏干達與印度案例，是否會在升級到 MedGemma 2 之後公布可核對的使用量或成效數字。
- 台灣的醫學中心導入可院內自管的開放權重醫療模型時，FHIR 介面整備度與沙箱執行環境的治理規範如何對應既有的資安與研究資料管理要求。

## References

- `news` — Introducing MedGemma 2: our most advanced open model for healthcare（Google 官方部落格，2026-12-03，含三類應用能力、兩個尺寸的定位、落地案例與取得管道）  
  <https://blog.google/innovation-and-ai/technology/health/medgemma-2/>
- `tech` — Introducing MedGemma 2: Our most capable open model for health AI developers（Google Research Blog 技術版，2026-12-03，含三類工具用途與評測、生態系規模、硬體與記憶體需求、使用免責聲明）  
  <https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/>
- `card` — MedGemma 2 model card（Health AI Developer Foundations 官方文件站，Last updated 2026-12-03 UTC，含規格表、影像／文字／代理／grounding／病歷／文件／語音七組評測表、訓練資料清單、Intended Usage、Limitations 與 Release notes）  
  <https://developers.google.com/health-ai-developer-foundations/medgemma/model-card>
- `hf` — google/medgemma-2-E4B-it（Hugging Face 模型頁，含 `health-ai-developer-foundations` 授權標示）  
  <https://huggingface.co/google/medgemma-2-E4B-it>
- `paper` — An open vision-language model for diverse medical applications（Nature Medicine，2026-10-06，DOI 10.1038/s41591-026-04626-w，model card 所列的 key publication）  
  <https://www.nature.com/articles/s41591-026-04626-w>
- `mg2025` — MedGemma: Our most capable open models for health AI development（Google Research Blog，2025-07-09，MedGemma 多模態模型的首次發布公告）  
  <https://research.google/blog/medgemma-our-most-capable-open-models-for-health-ai-development/>

[Home](../) · [Industry Watch](./)
