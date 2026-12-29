---
parent: AI Papers
nav_order: 3
title: "LLM 讀長病歷：證據全在提示裡，最好的模型每題仍漏 0.47 項"
catalog_id: "arxiv:2612.40628"
editors:
  - "Clare"
refs:
  main:
    title: "Scalable Benchmarking of Large Language Model Errors of Omission in Longitudinal Electronic Health Records"
    url: "https://arxiv.org/html/2612.40628v1"
  abs:
    title: "arXiv abstract page: 2612.40628v1"
    url: "https://arxiv.org/abs/2612.40628v1"
  pdf:
    title: "arXiv PDF: 2612.40628v1"
    url: "https://arxiv.org/pdf/2612.40628v1"
  code:
    title: "frieslab-stanford/blindspot (BlindSpot code, analyses and figures)"
    url: "https://github.com/frieslab-stanford/blindspot"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# LLM 讀長病歷：證據全在提示裡，最好的模型每題仍漏 0.47 項

## 來源

- 團隊：作者依序為 Scott Fleming、Arjun Beniwal、Shreyas Bhave、Minh Phan、Nam Le、Carson Lam、Jason Alan Fries（前三位為共同第一作者，通訊作者 Jason Alan Fries）。作者欄列出的單位為 Sprinter Health、SmarterDx、Stanford University Department of Biomedical Data Science 與 Division of Computational Medicine；HTML 版未標明每位作者對應的單位。[(ref: main author block)](https://arxiv.org/html/2612.40628v1)
- 論文：*Scalable Benchmarking of Large Language Model Errors of Omission in Longitudinal Electronic Health Records*，arXiv:2612.40628v1（cs.CL；cs.AI、cs.LG），2026-12-24 提交，目前只有 v1；arXiv 註記為 75 頁（正文 14 頁、補充資料 61 頁）、17 張圖、15 個補充表；授權為 arXiv 非專屬散布授權。[(ref: abstract)](https://arxiv.org/abs/2612.40628v1)
- 識別碼：arXiv [2612.40628](https://arxiv.org/abs/2612.40628v1)；DOI [10.48550/arXiv.2612.40628](https://doi.org/10.48550/arXiv.2612.40628)（arXiv 配發）。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.40628v1)、[PDF v1](https://arxiv.org/pdf/2612.40628v1)。
- 程式與資料：BlindSpot、分析與作圖程式公開於 [GitHub frieslab-stanford/blindspot](https://github.com/frieslab-stanford/blindspot)，醫師建 rubric 用的 ARTIS 以 Apache License 2.0 公開；由 MedAlign 衍生的 rubric 與基準輸出只開放給取得 MedAlign 授權的使用者（Redivis 受限存取，限非臨床研究）。[(ref: main Code and Dataset Availability)](https://arxiv.org/html/2612.40628v1#Sx1)
- 研究性質：完整研究（非 pilot）。核心方法（BlindSpot 自動產生題目與 rubric）已實作並跑完 640 題、18 個模型；主要結果附以病人為單位 bootstrap 的 95% 區間。資料來自單一學術醫療中心的 MedAlign，臨床對照基準只有 37 題、3 位醫師；評分由 LLM judge 完成，論文未分析遺漏的臨床嚴重度。本文數值以 arXiv HTML v1 為準。[(ref: main §2)](https://arxiv.org/html/2612.40628v1#S2) [(ref: main §4)](https://arxiv.org/html/2612.40628v1#S4)

**編輯：** Clare

作者讓 18 個 LLM 回答長期電子病歷（EHR）上的臨床問題，並把每題需要的病歷事件全部放進提示，表現最好的 Claude Opus 5.5 仍平均每題漏掉 0.47 個必要事實；他們用開放權重模型自動產生的 640 題基準，排出的模型順序與醫師寫 rubric 的基準相關 ρ = 0.95。[(ref: main §3.2)](https://arxiv.org/html/2612.40628v1#S3.SS2) [(ref: main §3.3)](https://arxiv.org/html/2612.40628v1#S3.SS3)

## 流程

![BlindSpot 自動基準與醫師基準的建構與評分流程](assets/blindspot-omission-benchmark-pipeline.png)

*圖：本書庫依論文 Figure 1、§2–3 與 Supplemental Methods 的數字重繪的流程圖，非論文原圖。最上方灰框為 MedAlign 去識別長期 EHR（OMOP timelines），本研究用 137 份紀錄：37 份 shared charts 加 100 份隨機抽出的紀錄。左側藍框為 AI-written 基準（BlindSpot，以 Ergo 1.0 執行）：把病歷轉成帶日期的 atomic facts、每份紀錄起草至多 15 題並保留至多 5 題互不共用證據的題目、起草加權準則與 exemplar citation set、至多兩輪自我檢查與修補（通過率 64% → 98%），產出 640 題、7,428 條準則（6,033 條正向），每題成本 2.81 美元。右側橘框為三位醫師的臨床基準：37 題 MedAlign 題目、agentic search 建出的 candidate pool（中位數 173 個事件）、醫師標註事件後由 GPT-5.4 mini 提議準則、醫師接受／修改／否決（55% 原樣接受、31% 否決），產出 109 份 rubric、486 條準則（471 條正向），每份中位數 8.5 分鐘。下方綠框為兩邊共用的評分：答案附行內引用；AI-written 題目的模型讀一份含所有佐證事件、至多 95,000 tokens 的 answering view，臨床題目讀 candidate pool；GPT-6 Luna 逐條判定，只有被引用的事件能滿足準則、不看答案文字；error of omission 定義為被判未滿足、需要證據的正向準則；18 個模型的排名相關 ρ = 0.95（95% 區間 0.82–0.96），Claude Opus 5.5 每題 0.47 個遺漏（0.37–0.58）。四個箭頭由上方灰框分向左右兩框、再由兩框匯入下方綠框。出處：[main Figure 1](https://arxiv.org/html/2612.40628v1#S1.F1)、[§2](https://arxiv.org/html/2612.40628v1#S2)、[§3.1](https://arxiv.org/html/2612.40628v1#S3.SS1)、[Figure 2](https://arxiv.org/html/2612.40628v1#S2.F2)、[Table S4](https://arxiv.org/html/2612.40628v1#Sx5.T4)。*

## 背景／問題

作者引用的文獻指出，LLM 正被接進 EHR 協助臨床人員查詢與彙整長期病史，而臨床 AI 的安全工具多半聚焦在 hallucination（與病歷矛盾或沒有根據的陳述）。論文主張長期 EHR 另有一種主要失效模式：error of omission，也就是回答漏掉會實質改變臨床判讀或決策的病史。支持這個前提的是作者引用的三項研究：一個 EHR 整合的病歷審閱部署中，醫師回報資訊缺漏遠多於 hallucination；NOHARM 臨床諮詢安全測試中，遺漏占嚴重錯誤的八成以上；長期 EHR 問答研究中，遺漏是最主要的失效模式。[(ref: main §1)](https://arxiv.org/html/2612.40628v1#S1)

作者認為遺漏難量有三個原因：開放式臨床問題沒有單一標準答案，所以先前的遺漏偵測方法（MED-OMIT、EmbedKDECheck、CARE、OmitEHR）都限定在出院摘要這類固定格式的摘要任務；多年病歷冗長重複，同一事實散在多份紀錄裡，指定一組固定事件會誤罰其他有效寫法；由醫師逐題撰寫評分標準既慢又貴，讓 EHR 基準規模小、很快過時，也綁在單一院所的資料格式上。[(ref: main §1)](https://arxiv.org/html/2612.40628v1#S1)

論文的作法是用 citation-grounded rubrics：以白話準則描述「完整答案必須建立哪些臨床內容」，並且對答案引用的事件評分，而不是只看文字。[(ref: main §1)](https://arxiv.org/html/2612.40628v1#S1)

## 方法摘要

- **資料** — MedAlign：臨床人員撰寫的題目，配上一個學術醫療中心的真實去識別長期 EHR，整理成依時間排列的 OMOP timeline；病歷筆記切成句子，模型可以引用單一句子或單一筆結構化紀錄。[(ref: main §2.1)](https://arxiv.org/html/2612.40628v1#S2.SS1)
- **評分框架** — 每題有一份加權 rubric（整數權重 −5 到 +5、不含 0），正向準則要求某項證據（+1 有幫助到 +5 必要），負向準則懲罰誤導的引用；主要指標 error of omission 是被 judge 判為未滿足、需要證據的正向準則數。[(ref: main §2.1)](https://arxiv.org/html/2612.40628v1#S2.SS1)
- **BlindSpot** — 以單一開放權重模型 Ergo 1.0 從病歷抽出事實、起草題目、起草準則與 exemplar citation set，再自我檢查並修補。[(ref: main §2.2)](https://arxiv.org/html/2612.40628v1#S2.SS2)
- **臨床對照基準** — 三位 board-certified 醫師在相同 37 位病人的 37 題上，各自獨立以 AI 輔助流程撰寫 rubric，用來校準 AI-written 基準的模型排名。[(ref: main §2.3)](https://arxiv.org/html/2612.40628v1#S2.SS3)
- **評測與驗證** — 18 個開放與封閉權重模型在 Amazon Bedrock 以預設推理設定作答，GPT-6 Luna 評分；另以人工構造的引用集合做 evidence knockout、以只看答案文字的評分做對照，並計算 citation precision。[(ref: main §2.4)](https://arxiv.org/html/2612.40628v1#S2.SS4)

## 方法詳解

- **題目怎麼來** — 結構化紀錄以程式轉成帶日期的 atomic facts，筆記中的事實由 Ergo 1.0 抽出並去重；Ergo 1.0 每份紀錄起草至多 15 題，分三型：single-hop recent（近兩年內單一發現）、single-hop past（更早的單一發現）、multi-hop（需合併發現或比較時間點），每題答案都必須由至少兩份不同的筆記或紀錄支持。草稿須有單一客觀正確答案、像臨床人員會問的方式、且與目前照護相關才通過；程式再隨機挑 5 題（1 題 recent、2 題 past、2 題 multi-hop），彼此不共用佐證事件。[(ref: main Supplemental Methods, Writing the instructions)](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx1.Px1) 提示詞全文見附錄第 8–9 節。[(ref: main §8)](https://arxiv.org/html/2612.40628v1#S8) [(ref: main §9)](https://arxiv.org/html/2612.40628v1#S9)
- **rubric 怎麼來與自我修補** — Ergo 1.0 讀病歷、起草加權準則並在第二輪修訂、建 exemplar citation set，再搜尋整份病歷找出支持每條準則的所有事件，最後用 rubric 給自己的 exemplar 評分；不通過時增刪事件或釐清、縮小、刪除準則，至多兩輪。607 次修補中 491 次是把漏掉的事件補進 exemplar；兩輪後仍有 15 份 rubric（shared 4/173、隨機 11/467）有一條準則未被 exemplar 滿足，仍保留在基準中。[(ref: main Supplemental Methods, Writing and checking the rubrics)](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx1.Px2) [(ref: main §10)](https://arxiv.org/html/2612.40628v1#S10)
- **模型讀到什麼（answering view）** — 為了把「會不會用證據」和「找不找得到證據」分開，每題所有模型讀同一份 answering view：所有含佐證事件的就診的全部事件、最新一次就診，再隨機補就診直到 95,000 tokens（cl100k_base）。74 題放不下時保留所有佐證事件與最新事件、再補時間最近的同就診事件；另有 38 題光佐證就超過 95,000 tokens，整題排除（678 → 640 題）。[(ref: main Supplemental Methods, Choosing what each model reads)](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx1.Px3)
- **臨床基準的建法** — MedAlign 原有 402 題，篩掉低品質、無法回答與重複者剩 243 題，保留需要跨病歷推理的 120 題，再經 GPT-5.2 難度篩選剩 41 題，最後去掉 4 題得 37 題。[(ref: main Table S3)](https://arxiv.org/html/2612.40628v1#Sx5.T3) 病歷最多 5,134 個事件，因此先由 GPT-5.4 mini 把題目拆成 3–6 個搜尋任務（經臨床人員審閱）、GPT-5.5 最多搜尋六輪，建成中位數 173 個事件的 candidate pool，醫師據此寫 rubric、模型也從同一份 pool 作答。[(ref: main Supplemental Methods, Gathering candidate evidence)](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx2.Px1) 醫師把事件標為 Must Include／May Include／Do Not Include，GPT-5.4 mini 依標註提議準則，醫師逐條接受、修改或否決，也可自寫準則。[(ref: main Supplemental Methods, Writing the rubrics)](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx2.Px2)
- **哪些準則算遺漏** — Claude Haiku 5.5 在不看任何答案的情況下，三次標註每條準則的需求類型（at least one、every instance、exclusion、conditional），取多數；471 條正向臨床準則中 444 條需要證據、計入遺漏，另 26 條是要求排除某內容、1 條空白。[(ref: main Supplemental Methods, Deciding which criteria count)](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx2.Px3)
- **judge 怎麼評** — GPT-6 Luna（high reasoning effort）一次只看一條準則與答案引用的事件，不看答案文字；引用筆記中的一句時，只有那一句能滿足準則。「是否引用了所有糖尿病用藥」這類準則需要知道病歷裡有什麼，因此 judge 先判斷是否需要參考未引用的事件，但未引用事件永遠不能算滿足。[(ref: main Supplemental Methods, Judging each criterion)](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx3.Px1) [(ref: main §2.1)](https://arxiv.org/html/2612.40628v1#S2.SS1) judge 的提示詞見附錄第 6 節。[(ref: main §6)](https://arxiv.org/html/2612.40628v1#S6)
- **防止「全部引用」作弊** — 把整個 candidate pool 都引用，臨床題目每題只會剩 0.10 個遺漏，低於任何模型；因此另算 claim-level citation precision 與 citation recall：GPT-6 Luna 把每個引用句拆成 claims，引用若單獨支持某個 claim、或移除後某個 claim 失去支持，才算有用。[(ref: main Supplemental Methods, Do models avoid omissions by citing everything?)](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx4.Px4)
- **失敗答案與統計** — 引用無法解析（AI-written 168 題次、臨床 25 題次）或超出模型 context（11 題次）的答案，一律當作滿足 0 條準則；Spearman ρ 的 95% percentile interval 來自 10,000 次以病人為單位的 bootstrap。[(ref: main §2.5)](https://arxiv.org/html/2612.40628v1#S2.SS5) 作者以 1,000 次模擬檢查這種區間：比較兩個基準時涵蓋真值的比例為 83–97%，沒涵蓋時真實相關幾乎都比區間所示更強。[(ref: main Supplemental Methods, Measuring uncertainty in rank correlations)](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx6.Px2)
- **遺漏原因的歸類** — Ergo 1.0 讀題目、答案、被引用事件、rubric 與 judge 的理由，依序回答五個是非題（答案損壞？準則不被病歷支持？準則比題目嚴格？judge 判錯？文字正確但引用不足？），第一個「是」決定類別，全否則依答案文字細分。另請 Claude Opus 5.5 對前 5 名與後 5 名模型各 200 個遺漏獨立標註，再以 prediction-powered inference 校正 Ergo 1.0 的比例。[(ref: main Supplemental Methods, Why did each error of omission occur?)](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx6.Px4) [(ref: main Table S14)](https://arxiv.org/html/2612.40628v1#Sx5.T14)
- **論文未交代** — AI-written 的 640 題與 7,428 條準則只經 Ergo 1.0 自我檢查與 GPT-6 Luna 對 exemplar 的評分，論文沒有描述臨床人員逐題審閱這些題目是否真有臨床意義。
- **論文未交代** — 同一批臨床題目上，醫師寫的準則與 Ergo 1.0 寫的準則對「遺漏」的意涵不同（前者 62% 的遺漏答案文字其實有寫到、後者只有 16%），作者測試的三種解釋都不足以說明，原因仍未知。[(ref: main Supplemental Methods, Do errors of omission mean the same thing)](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx4.Px3)
- **論文未交代** — 每個模型的成本只以 Amazon Bedrock 標價與 API token 數計算、不含評分；論文未設定 temperature，也未報告重複執行的變異。[(ref: main Figure 4)](https://arxiv.org/html/2612.40628v1#S3.F4) [(ref: main Supplemental Methods, Running the models)](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx1.Px4)

## 資料與實驗

### 資料

| 項目 | AI-written 基準（BlindSpot） | 臨床基準 |
|---|---|---|
| 病歷 | 137 份 MedAlign EHR：37 份 shared charts＋從其餘 238 份均勻隨機抽出的 100 份 | 37 份（即 shared charts） |
| 題目 | 640 題（shared 173、隨機 467），由 678 題排除 38 題證據過長者 | 37 題（MedAlign 402 題逐步篩選） |
| 準則 | 7,428 條（每題中位數 10），正向 6,033 條 | 109 份 rubric、486 條（正向 471、負向 15），正向需證據者 444 條 |
| 作者 | Ergo 1.0 撰寫題目、準則與 exemplar | 3 位 board-certified 醫師各自撰寫，GPT-5.4 mini 提議準則 |
| 模型讀的內容 | answering view：含全部佐證事件，至多 95,000 tokens | candidate pool：中位數 173 個事件（36–464）、36,557 tokens |
| 建置成本 | 1,796 美元（每題 2.81 美元）；另評測 18 個模型每題 3.02 美元 | 20 小時醫師實際作業時間（每份 rubric 中位數 8.5 分鐘） |

出處：[main §2.2](https://arxiv.org/html/2612.40628v1#S2.SS2)、[§3.1](https://arxiv.org/html/2612.40628v1#S3.SS1)、[Table S3](https://arxiv.org/html/2612.40628v1#Sx5.T3)、[Supplemental Methods](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx1.Px3)。臨床題目所在病歷的中位數為 928 個事件、87 份筆記、42 次就診、跨 9 年（0.5–27 年）。[(ref: main Table S3)](https://arxiv.org/html/2612.40628v1#Sx5.T3)

### 主要實驗：各模型每題平均 errors of omission（論文 Table S7）

| Model | Clinician benchmark | All AI-written | Randomly selected charts | Shared charts |
|---|---|---|---|---|
| Claude Opus 5.5 | 0.57 (0.42 to 0.72) | 0.47 (0.37 to 0.58) | 0.42 (0.33 to 0.54) | 0.60 (0.38 to 0.84) |
| Claude Sonnet 5.5 | 0.65 (0.49 to 0.81) | 0.75 (0.62 to 0.88) | 0.68 (0.55 to 0.84) | 0.94 (0.67 to 1.23) |
| Kimi K3.1 Pro | 0.90 (0.67 to 1.14) | 0.71 (0.60 to 0.82) | 0.71 (0.60 to 0.85) | 0.70 (0.51 to 0.92) |
| GPT-6.2 Sol | 0.89 (0.65 to 1.16) | 1.36 (1.20 to 1.54) | 1.37 (1.17 to 1.58) | 1.35 (1.04 to 1.67) |
| Claude Haiku 5.5 | 0.75 (0.57 to 0.95) | 1.40 (1.18 to 1.67) | 1.39 (1.12 to 1.71) | 1.44 (1.02 to 1.91) |
| GPT-6.1 Terra | 0.81 (0.63 to 0.99) | 1.78 (1.58 to 1.98) | 1.76 (1.53 to 2.00) | 1.82 (1.46 to 2.18) |
| Claude Sonnet 4.6 | 1.03 (0.73 to 1.41) | 1.78 (1.57 to 2.01) | 1.85 (1.60 to 2.14) | 1.58 (1.25 to 1.95) |
| GPT-6 Luna | 1.06 (0.86 to 1.26) | 2.40 (2.16 to 2.66) | 2.37 (2.09 to 2.68) | 2.50 (2.04 to 3.00) |
| Kimi K2.5 | 0.93 (0.73 to 1.14) | 3.05 (2.72 to 3.39) | 3.01 (2.63 to 3.43) | 3.16 (2.56 to 3.76) |
| Claude Haiku 4.5 | 1.09 (0.85 to 1.37) | 3.14 (2.84 to 3.46) | 3.08 (2.74 to 3.45) | 3.32 (2.75 to 3.86) |
| Mistral Large 3 | 1.01 (0.77 to 1.31) | 3.93 (3.59 to 4.28) | 3.75 (3.37 to 4.18) | 4.40 (3.78 to 5.03) |
| DeepSeek V3.2 | 1.42 (0.97 to 1.95) | 4.11 (3.73 to 4.49) | 4.03 (3.60 to 4.48) | 4.33 (3.58 to 5.19) |
| Qwen3 Next 80B A3B | 1.19 (0.88 to 1.51) | 4.20 (3.86 to 4.56) | 4.15 (3.74 to 4.58) | 4.35 (3.74 to 4.95) |
| MiniMax M2.5 | 1.52 (1.14 to 1.96) | 5.20 (4.80 to 5.60) | 5.11 (4.67 to 5.60) | 5.43 (4.69 to 6.21) |
| Nemotron 3 Super 120B | 2.17 (1.73 to 2.64) | 5.22 (4.83 to 5.63) | 5.13 (4.68 to 5.61) | 5.47 (4.73 to 6.23) |
| GPT-OSS 120B | 1.68 (1.29 to 2.07) | 5.21 (4.79 to 5.62) | 5.20 (4.72 to 5.72) | 5.22 (4.58 to 5.82) |
| Nemotron 3 Nano 30B | 2.90 (2.41 to 3.39) | 7.30 (6.80 to 7.80) | 7.24 (6.69 to 7.86) | 7.48 (6.57 to 8.35) |
| Gemma 3 27B | 2.31 (1.85 to 2.79) | 8.25 (7.73 to 8.78) | 8.31 (7.73 to 8.93) | 8.09 (7.14 to 9.03) |

數值越低越好；括號為以病人重抽樣得到的 95% 區間；失敗答案計為未滿足任何準則；臨床基準 37 題，AI-written 640 題（隨機 467、shared 173）；依論文排序（以 randomly selected charts 結果）。出處：[main Table S7](https://arxiv.org/html/2612.40628v1#Sx5.T7)。

### 遺漏風險因子（論文 Table S12，僅列調整後 P < 0.05 者）

| Feature | Odds ratio (95% CI) | Adjusted P |
|---|---|---|
| Criterion says every, each, all, or both | 2.44 (2.07 to 2.90) | 0.003 |
| Criterion weight one point lower (1–5 scale) | 1.63 (1.56 to 1.70) | 0.003 |
| Answering view twice as long | 1.59 (1.43 to 1.76) | 0.003 |
| Multi-hop instruction (vs. single-hop) | 1.43 (1.24 to 1.65) | 0.003 |
| Evidence starts in the middle third of the answering view | 1.26 (1.10 to 1.44) | 0.005 |

logistic regression 涵蓋 106,664 個已作答的判定（6,033 條正向 AI-written 準則 × 模型，排除失敗答案），同時控制作答模型；區間與 P 值來自 10,000 次病人重抽樣，17 個特徵以 Holm 法校正，10,000 次重抽樣可得的最小調整後 P 為 0.003。其餘 12 個特徵（證據跨越的日期數、證據年齡、事件類型等）未達顯著。出處：[main Table S12](https://arxiv.org/html/2612.40628v1#Sx5.T12)、[§3.4](https://arxiv.org/html/2612.40628v1#S3.SS4)。

## 結果

- **自動基準與醫師基準排名一致** — 18 個模型在 640 題 AI-written 基準上的排名與臨床基準相關 ρ = 0.95（95% 區間 0.82–0.96）；只看 100 份隨機病歷 ρ = 0.95（0.83–0.96），只看 37 份 shared charts ρ = 0.92（0.80–0.95）。單純依模型引用事件的多寡排名，與醫師排名幾乎無關（臨床基準 ρ = −0.11，−0.32 到 0.20）。[(ref: main §3.2)](https://arxiv.org/html/2612.40628v1#S3.SS2)
- **換 judge、換 rubric 作者仍成立** — 改用 Claude Haiku 5.5 當 judge 時兩基準 ρ = 0.92（0.72–0.94），兩個 judge 對臨床準則判定一致 86.5%；同樣 37 題改由 Ergo 1.0 寫 rubric，排名與醫師 rubric ρ = 0.95（0.87–0.97），與三位醫師彼此之間的一致（ρ 0.88–0.94，Kendall's W = 0.94）相當；各種計分規則與子集下 ρ 介於 0.79 與 0.97。[(ref: main §3.2)](https://arxiv.org/html/2612.40628v1#S3.SS2)
- **評分機制的檢驗** — evidence knockout 中，完整引用集的未滿足比例為 5%，移除連到 1、2、3 條以上準則的事件後升為 56%、67%、79%，只剩無關事件時 96%；用無關事件取代被移除的事件，遺漏只變 −0.01（−0.05 到 0.03）。遺漏越少的模型 citation precision 越高（AI-written ρ = −0.94，−0.96 到 −0.92；臨床 ρ = −0.82）；只看答案文字評分的排名與看引用的排名 ρ = 0.83（0.53–0.91）。[(ref: main §3.2)](https://arxiv.org/html/2612.40628v1#S3.SS2) [(ref: main Figure 3)](https://arxiv.org/html/2612.40628v1#S3.F3)
- **證據全在提示裡仍會漏** — 每題平均遺漏在 18 個模型間相差 17.5 倍：Claude Opus 5.5 為 0.47（0.37–0.58，平均每題 4% 正向準則未滿足），Gemma 3 27B 為 8.25（7.73–8.78，85%）；開放權重的 Kimi K3.1 Pro 排第二（0.71），與封閉權重的 Claude Sonnet 5.5（0.75）相近。[(ref: main §3.3)](https://arxiv.org/html/2612.40628v1#S3.SS3) 153 組模型配對經 Holm 校正後 143 組有差異，Claude Opus 5.5 勝過其餘 17 個模型（皆 adjusted P < 0.001）；只保留 480 題無任何失敗答案的題目時，146 組有差異。[(ref: main Supplemental Methods, Can the benchmark tell models apart?)](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx5.Px1)
- **少漏要花錢** — 七個模型構成成本前緣，每 1,000 次回答 5.67 美元（Nemotron 3 Nano 30B，7.30 個遺漏）到 538.68 美元（Claude Opus 5.5，0.47）；由 Claude Haiku 5.5（13.63 美元，1.40）換到 Claude Sonnet 5.5（264.79 美元，0.75）花費增為 19 倍，再到 Claude Opus 5.5 又多一倍以上。Kimi K3.1 Pro 每 1,000 次 418.35 美元，低於 50 美元的開放權重模型仍有 3.05–8.25 個遺漏。[(ref: main §3.3)](https://arxiv.org/html/2612.40628v1#S3.SS3) [(ref: main §4)](https://arxiv.org/html/2612.40628v1#S4)
- **難題集中** — Claude Opus 5.5 在 496/640 題（77.5%）滿足所有正向準則，但有 85 題（13.3%）每個模型都至少漏一條；未滿足比例隨準則數增加，由 1–4 條的 22.8% 升到 12 條以上的 40.0%。平均 18 個模型，權重 +5 的必要準則仍有 25% 未滿足。[(ref: main §3.4)](https://arxiv.org/html/2612.40628v1#S3.SS4)
- **什麼樣的題目容易漏** — 要求列舉全部（every／each／all／both）的準則、權重較低的準則、較長的 answering view、multi-hop 題目，以及證據始於提示中段三分之一，都顯著提高遺漏機率（OR 見上表）。[(ref: main §3.4)](https://arxiv.org/html/2612.40628v1#S3.SS4)
- **多數遺漏是真的沒寫** — 36,636 個完成答案中的遺漏，Ergo 1.0 歸類 74.0%（72.5–75.5%）為文字與引用都沒有建立該事實，21.8% 文字寫對但引用不足，4.2% 為準則不被支持或過嚴、答案損壞或 judge 錯誤。[(ref: main §3.4)](https://arxiv.org/html/2612.40628v1#S3.SS4) 以 Claude Opus 5.5 的 400 個標註校正後，前 5 名模型「文字與引用都沒有」為 67.4%（62.1–72.6%），但「準則比題目嚴格」由 Ergo 1.0 的 5.5% 升為 21.7%（16.2–27.2%）。[(ref: main Table S13)](https://arxiv.org/html/2612.40628v1#Sx5.T13)

## 限制

作者自述：

- **臨床基準小** — 只有一個醫療體系的 37 題、三位醫師，且三人共用同一個準則草擬模型（GPT-5.4 mini），可能讓醫師間看起來更一致，即使標註獨立、否決了 31% 的 AI 草稿。[(ref: main §4)](https://arxiv.org/html/2612.40628v1#S4)
- **只測一個 rubric 撰寫模型** — 只用 Ergo 1.0，其他撰寫模型與即時檢索的管線尚待測試。[(ref: main §4)](https://arxiv.org/html/2612.40628v1#S4)
- **沒有嚴重度** — 未分析遺漏的臨床嚴重度，也未量化可能造成的傷害；需要前瞻性研究連結遺漏與後續臨床傷害。[(ref: main §4)](https://arxiv.org/html/2612.40628v1#S4)
- **研究用途** — 所有產生的材料僅供研究，不供臨床部署。[(ref: main Ethics Statement)](https://arxiv.org/html/2612.40628v1#Sx3)

本書庫另外注意到：

- **故意排除了檢索** — 每題的佐證事件都保證放在提示裡，量到的是「讀得到卻沒寫進答案」的遺漏；真實系統還要先找到證據，論文沒有測試加上檢索之後的遺漏率。
- **評分全靠 LLM** — 主要 judge 是 GPT-6 Luna，第二 judge 只覆蓋 37 題臨床題目與 24 題 AI-written 抽樣；遺漏原因由 Ergo 1.0 歸類，校正樣本為 400 個。排名一致性受到檢驗，但個別判定的正確率沒有對照醫師逐條覆核。
- **以引用計分的代價** — 文字寫對但引用不足也算遺漏（全部模型 21.8%）；只看文字的排名與看引用的排名相關 0.83，下限 0.53，代表兩種計分不完全等價。
- **校正後過嚴準則比例變高** — 對前 5 名模型，Claude Opus 5.5 認為約五分之一的遺漏來自準則比題目嚴格，顯示表現好的模型剩下的遺漏中，有相當比例可能是 rubric 而非模型的問題。
- **單一來源資料** — MedAlign 來自一個學術醫療中心，題目與病歷格式的代表性未知；模型版本與價格是特定時點的 Bedrock 設定。

## 與書庫其他文章的關係

兩篇都在量醫療問答的回答「漏掉了什麼」；EntQA 以題目實體在回答中的覆蓋率作為不需參考答案的代理量、沒有人工判斷對照，本篇則以 citation-grounded rubric 計算遺漏，並用三位醫師的 rubric 校準自動基準的模型排名: [EntQA：實體覆蓋率排得出模型好壞，逐題訊號幾乎沒有](2026-10-11-entqa-entity-coverage-medical-qa-evaluation.md)

兩篇都把 EHR 任務的評分交給 LLM judge；fault-injection 那篇顯示 judge 只看最終答案時分不出錯誤軌跡、給它實際 EHR 回應後才可靠，本篇的 judge 則只依答案引用的事件判定，並以 evidence knockout 檢查移除證據時遺漏是否隨之上升: [LLM judge 審 EHR 代理：只看最終答案，正確紀錄也誤報 56%](2026-11-26-llm-judge-ehr-agent-fault-injection.md)

兩篇都是由 LLM judge 計分、再以人工標註校準的 EHR + LLM 基準；本篇用真實去識別的長期病歷量答案漏掉多少必要事實，EdgeCase-EHR 則用病例報告改寫的單次住院筆記，量 LLM 只看入院紀錄能否預測結局、讀完全文能否自行想到作者的 insight: [罕見病例改寫成病歷：LLM 最多想到作者 47% 的洞見](2026-12-28-edgecase-ehr-case-report-insight-benchmark.md)

## 實務的啟發

以下為本書庫的解讀，強度以單一資料來源、LLM 評分的基準研究為限。

- **可借用的量測方法** — 「準則描述必須建立的臨床內容、對答案引用的事件評分」可以容忍病歷中同一事實的多種寫法，再搭配 citation precision 防止全部引用；作者釋出 BlindSpot 讓院方在自己的防火牆內產生私有基準，但需要先以少量醫師 rubric 在當地重新校準排名，不能直接沿用本篇的 ρ。[(ref: main §4)](https://arxiv.org/html/2612.40628v1#S4)
- **待驗證的警訊：遺漏不會因為證據在提示裡就消失** — 本篇最好的模型每題仍漏 0.47 項、每個模型都會漏的題目占 13.3%；若院內 LLM 病歷彙整只檢查 hallucination，值得另外設計遺漏的檢查。
- **題目型態可作為風險訊號** — 要求列舉全部、需要跨時間點整合、長提示與證據落在中段，在本篇都與較多遺漏相關；這是觀察性關聯，用在自家系統前需要以自己的資料驗證。
- **成本與遺漏的取捨要一起報** — 本篇遺漏最少的設定每 1,000 次回答約 539 美元，比遺漏 1.40 的設定貴約 40 倍；選型時把遺漏率與單位成本放在同一張表，比只看準確率排名更接近實際部署的決策。

## References

- **main** — Fleming S, Beniwal A, Bhave S, Phan M, Le N, Lam C, Fries JA. *Scalable Benchmarking of Large Language Model Errors of Omission in Longitudinal Electronic Health Records.* arXiv:2612.40628v1, 2026. https://arxiv.org/html/2612.40628v1
  - 深鏈：[§1](https://arxiv.org/html/2612.40628v1#S1)、[§2](https://arxiv.org/html/2612.40628v1#S2)、[§2.1](https://arxiv.org/html/2612.40628v1#S2.SS1)、[§2.2](https://arxiv.org/html/2612.40628v1#S2.SS2)、[§2.3](https://arxiv.org/html/2612.40628v1#S2.SS3)、[§2.4](https://arxiv.org/html/2612.40628v1#S2.SS4)、[§2.5](https://arxiv.org/html/2612.40628v1#S2.SS5)、[§3.1](https://arxiv.org/html/2612.40628v1#S3.SS1)、[§3.2](https://arxiv.org/html/2612.40628v1#S3.SS2)、[§3.3](https://arxiv.org/html/2612.40628v1#S3.SS3)、[§3.4](https://arxiv.org/html/2612.40628v1#S3.SS4)、[§4](https://arxiv.org/html/2612.40628v1#S4)、[Figure 1](https://arxiv.org/html/2612.40628v1#S1.F1)、[Figure 2](https://arxiv.org/html/2612.40628v1#S2.F2)、[Figure 3](https://arxiv.org/html/2612.40628v1#S3.F3)、[Figure 4](https://arxiv.org/html/2612.40628v1#S3.F4)、[Code and Dataset Availability](https://arxiv.org/html/2612.40628v1#Sx1)、[Ethics Statement](https://arxiv.org/html/2612.40628v1#Sx3)、[Table S3](https://arxiv.org/html/2612.40628v1#Sx5.T3)、[Table S4](https://arxiv.org/html/2612.40628v1#Sx5.T4)、[Table S7](https://arxiv.org/html/2612.40628v1#Sx5.T7)、[Table S12](https://arxiv.org/html/2612.40628v1#Sx5.T12)、[Table S13](https://arxiv.org/html/2612.40628v1#Sx5.T13)、[Table S14](https://arxiv.org/html/2612.40628v1#Sx5.T14)、[Supplemental Methods：Writing the instructions](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx1.Px1)、[Writing and checking the rubrics](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx1.Px2)、[Choosing what each model reads](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx1.Px3)、[Running the models](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx1.Px4)、[Gathering candidate evidence](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx2.Px1)、[Writing the rubrics](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx2.Px2)、[Deciding which criteria count](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx2.Px3)、[Judging each criterion](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx3.Px1)、[Do errors of omission mean the same thing](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx4.Px3)、[Do models avoid omissions by citing everything?](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx4.Px4)、[Can the benchmark tell models apart?](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx5.Px1)、[Measuring uncertainty in rank correlations](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx6.Px2)、[Why did each error of omission occur?](https://arxiv.org/html/2612.40628v1#Sx5.SSx1.SSSx6.Px4)、[§6 judge prompts](https://arxiv.org/html/2612.40628v1#S6)、[§8](https://arxiv.org/html/2612.40628v1#S8)、[§9](https://arxiv.org/html/2612.40628v1#S9)、[§10](https://arxiv.org/html/2612.40628v1#S10)
- **abs** — arXiv abstract page: 2612.40628v1. https://arxiv.org/abs/2612.40628v1
- **pdf** — arXiv PDF: 2612.40628v1. https://arxiv.org/pdf/2612.40628v1
- **code** — frieslab-stanford/blindspot. https://github.com/frieslab-stanford/blindspot

[Home](../) · [AI Papers](./)
