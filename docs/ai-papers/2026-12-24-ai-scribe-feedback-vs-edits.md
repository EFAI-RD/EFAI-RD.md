---
parent: AI Papers
nav_exclude: true
title: "AI scribe 監測：醫師回饋只占 0.9% 就診，也沒集中在嚴重錯誤"
catalog_id: "arxiv:2612.32645"
editors:
  - "Clare"
refs:
  main:
    title: "Fine-Grained Evaluation of AI Scribe Deployment Using Clinician Feedback and Edit Data"
    url: "https://arxiv.org/html/2612.32645v1"
  abs:
    title: "arXiv abstract page: 2612.32645v1"
    url: "https://arxiv.org/abs/2612.32645v1"
  pdf:
    title: "arXiv PDF: 2612.32645v1"
    url: "https://arxiv.org/pdf/2612.32645v1"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# AI scribe 監測：醫師回饋只占 0.9% 就診，也沒集中在嚴重錯誤

## 來源

- 團隊：作者依序為 Anwen Huang、Jessica Dai、Augusto Garcia-Agundez、Catherine Nasrallah、Sarah J. Pollet、Sara G. Murray、Jinoos Yazdany、Irene Y. Chen。作者欄列出的單位為 University of California, San Francisco（Department of Medicine、Computational Precision Health）、University of California, Berkeley（EECS）、University of California, Los Angeles（Computer Science）與 Johns Hopkins Medicine；作者欄另有一則註記說明部分工作在 UCSF Department of Medicine 任職期間完成，HTML 版未標明對應的作者。[(ref: main author block)](https://arxiv.org/html/2612.32645v1)
- 論文：*Fine-Grained Evaluation of AI Scribe Deployment Using Clinician Feedback and Edit Data*，arXiv:2612.32645v1（cs.CY；cs.CL、cs.LG），2026-12-19 提交，目前只有 v1；arXiv 註記為 42 頁、4 張圖、1 個表並含補充附錄；授權為 arXiv 非專屬散布授權。[(ref: abstract)](https://arxiv.org/abs/2612.32645v1)
- 識別碼：arXiv [2612.32645](https://arxiv.org/abs/2612.32645v1)；DOI [10.48550/arXiv.2612.32645](https://doi.org/10.48550/arXiv.2612.32645)（arXiv 配發）。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.32645v1)、[PDF v1](https://arxiv.org/pdf/2612.32645v1)。
- 倫理與經費：編修資料分析經 UCSF IRB 核准（IRB #25-43598，免知情同意），回饋資料與醫師訪談判定為豁免（IRB #25-43915）；經費來自 Impact Monitoring Platform for AI in Clinical Care（IMPACC）與 NIH NIAMS。[(ref: main §2.1)](https://arxiv.org/html/2612.32645v1#S2.SS1) [(ref: main Funding)](https://arxiv.org/html/2612.32645v1#Sx1)
- 研究性質：單一學術醫療中心、單一 AI scribe 部署的回溯性觀察研究，未做樣本數計算；核心方法（sparse autoencoder 文字特徵發現）已實作並套用到全部就診。論文未寫出 AI scribe 的產品名稱或底層模型，也未見程式碼或資料釋出聲明。本文數值以 arXiv HTML v1 為準。[(ref: main §2.5)](https://arxiv.org/html/2612.32645v1#S2.SS5)

**編輯：** Clare

UCSF 約五萬次 AI scribe 就診中，醫師主動留下的回饋只出現在 0.90% 的就診、三分之一來自同一人，而且醫師最在意的診斷、處置與用藥問題在回饋中的比例只有編修紀錄的一半左右，側別更正甚至沒有形成任何回饋特徵。

## 流程

![AI scribe 回饋與編修兩條資料的文字特徵管線](assets/ai-scribe-feedback-edit-pipeline.png)

*圖：本書庫依論文 Figure 1、§2 與附錄 A–C 的數字重繪的流程圖。最上方灰框為 2024-06-26 至 2025-10-08 的 UCSF AI scribe 就診（回饋資料 50,151 次、編修資料 50,425 次，兩者重疊 49,754 次）。左側藍框為醫師回饋：483 則文字經 text-embedding-3-small 嵌入、sparse autoencoder（K = 1）得到 12 個回饋文字特徵，由 GPT-4.1-mini 三次多數決驗證 234 組。右側橘框為編修：37,592 次有修改的就診，每次由 GPT-5 解釋三遍（112,772 則不重複的解釋），嵌入後以 sparse autoencoder（K = 2）得到 64 個特徵，保留 F1 ≥ 0.7 且描述實際修改者後剩 52 個特徵、34,385 次就診。最下方灰框為兩條資料的比較與醫師層級分析。出處：[main Figure 1](https://arxiv.org/html/2612.32645v1#S2.F1)、[§2.2](https://arxiv.org/html/2612.32645v1#S2.SS2)、[Appendix C](https://arxiv.org/html/2612.32645v1#A3)。非論文原圖。*

## 背景／問題

作者引用的文獻指出，AI scribe 以 LLM 把看診對話轉成病歷，已在醫療體系快速導入；已發表的部署評估則記錄到轉錄錯誤、遺漏、歸屬錯誤與幻覺，而逐筆人工審閱每一份 AI 草稿並不可行。[(ref: main §1)](https://arxiv.org/html/2612.32645v1#S1)

部署後會自然留下兩種訊號。一是醫師在 app 內自願輸入的 free-text 回饋，類似輕量的事件通報，資訊直接但稀少；二是醫師對 AI 草稿的編修，每次就診都會記錄，卻看不出哪些修改重要 —— 重排一句話與改正藥物劑量可能改動一樣多的字。作者表示，先前研究分別看過這兩種來源，但尚未有人在規模上刻畫醫師改了什麼，或把兩者直接比較。[(ref: main §1)](https://arxiv.org/html/2612.32645v1#S1)

論文以 discrepancy 指稱「AI 草稿與醫師想要的病歷之間的任何差異」，並明言它可能是錯誤，也可能只是偏好，資料無法區分。[(ref: main §1)](https://arxiv.org/html/2612.32645v1#S1) 因此本文提到的「修改」不等於「AI 寫錯」。

## 方法摘要

- **兩條資料** — 同一時段 UCSF 的 in-app feedback 與 clinical note edits（每個 AI 草擬段落的 before／after 文字），分別抽出、納入條件不同。[(ref: main §2.1)](https://arxiv.org/html/2612.32645v1#S2.SS1)
- **把修改轉成文字** — 編修先由 GPT-5 為每次就診寫三則一到兩句的解釋，描述草稿看起來哪裡有問題。[(ref: main §2.2.1)](https://arxiv.org/html/2612.32645v1#S2.SS2.SSS1)
- **text feature 發現** — 兩條資料各自嵌入、訓練 sparse autoencoder，再由 LLM 依最高激活文字描述每個特徵，以 F1 衡量描述的忠實度。[(ref: main §2.2.2)](https://arxiv.org/html/2612.32645v1#S2.SS2.SSS2)
- **共同詞彙與比較** — 質性研究者把特徵歸入六個 content area，比較兩條資料在各區的就診比例，並以每位醫師自己就診內的置換檢定控制「誰寫回饋」。[(ref: main §2.2.4)](https://arxiv.org/html/2612.32645v1#S2.SS2.SSS4) [(ref: main §2.3)](https://arxiv.org/html/2612.32645v1#S2.SS3)
- **醫師層級** — 在同一專科組合內，看編修特徵能否在專科與季度之外辨識出是哪一位醫師。[(ref: main §2.4)](https://arxiv.org/html/2612.32645v1#S2.SS4)

## 方法詳解

- **編修解釋與驗證** — prompt 要求 LLM 標出修改類型（Addition、Replacement、Deletion、Reorganization、Formatting changes、Undetermined）、是否改到處置／診斷／程序／檢查發現／用藥，並以 "The before text..." 開頭說明草稿缺了或錯了什麼，而不是描述修改動作本身。兩位標註者對 30 次就診的 90 則解釋獨立評定，修正前一致 89/90（Cohen's κ = 0.92）；180 個標籤中 92.8% 正確、2.8% 部分正確、4.4% 錯誤，有 1 次就診三則解釋都被判錯。[(ref: main Appendix B)](https://arxiv.org/html/2612.32645v1#A2)
- **sparse autoencoder 設定** — 以 OpenAI text-embedding-3-small 嵌入，Matryoshka 訓練目標；回饋用 prefix 長度 (4, 8, 12)、K = 1（每則最多激活一個特徵），編修解釋用 (16, 32, 64)、K = 2。後來加入的就診以同一模型嵌入、用已訓練的 SAE 編碼，不重新訓練。[(ref: main Appendix C)](https://arxiv.org/html/2612.32645v1#A3)
- **特徵描述的忠實度** — GPT-5.2 依每個特徵激活最高的三則文字寫描述；另由 GPT-5-mini 判斷 50 則隨機文字是否符合描述，與實際激活算 F1，編修特徵 F1 < 0.7 者整個排除（62 個描述實際修改的特徵中排除 10 個）。[(ref: main Appendix C)](https://arxiv.org/html/2612.32645v1#A3)
- **回饋逐則驗證** — 回饋只有 483 則，因此每則文字都由 LLM judge（GPT-4.1-mini）判斷是否真的在講所激活特徵的問題，三次獨立判定多數同意才算 validated；validated 234/483（48.4%），各特徵 precision 17–83%，未驗證者當作缺漏，不當成「沒有提到任何 content area」。[(ref: main Appendix C)](https://arxiv.org/html/2612.32645v1#A3)
- **編修特徵指派到就診** — 某特徵出現在三則解釋中至少兩則才指派給該次就診（類似 self-consistency 的多數決），否則取激活總和最高者；只帶「沒有實質修改」或低忠實度特徵的就診排除（555＋2,652 次）。[(ref: main §2.2.3)](https://arxiv.org/html/2612.32645v1#S2.SS2.SSS3) [(ref: main Appendix A)](https://arxiv.org/html/2612.32645v1#A1)
- **比較的統計** — 整體檢定把六個 content area 的百分比差平方和、以合併比例的變異數縮放後合成一個統計量；各區用絕對差。全部使用同一組 10,000 次「在每位醫師自己的就診內對調回饋／編修標籤」的置換，跨區以 Benjamini–Hochberg 校正並報 q 值。[(ref: main Appendix I)](https://arxiv.org/html/2612.32645v1#A9)
- **特徵配對規則** — 回饋特徵與編修特徵描述的是同一個病歷問題時算配對：編修所做的正是回饋要求的修正為 direct match，相關、較窄或較廣的修正為 partial match。[(ref: main Appendix G)](https://arxiv.org/html/2612.32645v1#A7)
- **醫師層級分析** — 每個專科組合（至少兩位醫師、各至少五次有修改的就診）內，用 multinomial logistic regression 五折交叉驗證，由編修特徵加季度預測就診屬於哪位醫師，報告相對只用季度的 log-loss 降幅（bits per encounter），與 200 次組內置換比較；另用 random-effects 模型估計醫師間差異中由專科解釋的比例，每位醫師的抽樣變異固定為二項變異。[(ref: main §2.4)](https://arxiv.org/html/2612.32645v1#S2.SS4) [(ref: main Appendix H.1)](https://arxiv.org/html/2612.32645v1#A8)
- **嚴重度的參照** — 嚴重度不是逐筆判定，而是另外訪談 4 位 AI scribe 使用者，請他們對不同錯誤類型評分並說明。[(ref: main Appendix F)](https://arxiv.org/html/2612.32645v1#A6)
- **論文未交代** — AI scribe 的產品名稱、底層模型與醫師使用的介面細節；sparse autoencoder 除 prefix 長度與 K 之外的訓練細節；程式碼與資料是否釋出。
- **論文未交代** — 個別編修的嚴重度。嚴重度只來自 4 位醫師對錯誤類型的訪談，沒有對 34,385 次就診的修改逐筆評定，因此「回饋沒集中在嚴重問題」是以 content area 對照訪談結果推得。

## 資料與實驗

### 資料

| 資料 | 期間 | 規模 | 說明 |
|---|---|---|---|
| In-app feedback | 2024-06-26 至 2025-10-08 | 50,151 次就診；483 則回饋、453 次就診（0.90%）、55 位醫師 | 每次就診後可選擇輸入 note feedback 或 patient visit summary feedback；3 位醫師寫了 52.6% 的回饋、1 位寫了 33.5% |
| Clinical note edits | 同上 | 50,425 次就診；37,592 次（74.6%）至少一段有修改、407 位醫師、86 個專科 | 只記錄 AI 使用前在 EHR 活躍至少 3 個月、使用後至少 4 個月，且達門診量門檻的醫師 |
| 兩者重疊 | — | 49,754 次就診 | 回饋資料的 99.2% |
| 分析用編修 | — | 34,385 次就診、52 個特徵 | 排除只帶「無實質修改」或 F1 < 0.7 特徵的 3,207 次 |
| 醫師層級分析 | — | 48 個專科組合、254 位醫師、26,569 次就診 | Internal Medicine 與 Family Medicine 占 68% |

出處：[main §3.1](https://arxiv.org/html/2612.32645v1#S3.SS1)、[§3.2](https://arxiv.org/html/2612.32645v1#S3.SS2)、[§3.4](https://arxiv.org/html/2612.32645v1#S3.SS4)、[Appendix A](https://arxiv.org/html/2612.32645v1#A1)。多數專科醫師人數很少：有回饋的 33 個專科中 22 個、有修改的 86 個專科中 22 個只有一位醫師。[(ref: main §3.1)](https://arxiv.org/html/2612.32645v1#S3.SS1)

### 主要比較：兩條資料在各 content area 的就診比例（論文 Table S3）

| Content Area | Feedback, % | Edits, % | Difference, points | q |
|---|---|---|---|---|
| Diagnoses and assessment | 52.0 | 88.2 | 36.3 | < 0.001 |
| Plans and follow-up | 31.0 | 69.0 | 38.0 | < 0.001 |
| History and symptoms | 48.0 | 47.1 | -0.9 | 0.93 |
| Exams, tests, and results | 10.0 | 49.3 | 39.3 | < 0.001 |
| Medications | 12.2 | 26.0 | 13.8 | < 0.001 |
| Patient, encounter, and administrative context | 3.5 | 15.0 | 11.5 | < 0.001 |

分母：Feedback 為 229 次有 validated 回饋的就診（37 位醫師），Edits 為 34,385 次有修改的就診；一次就診可落入多個 content area，百分比加總不等於 100；整體差異 P < 0.001（within-clinician permutation test）。出處：[main Table S3](https://arxiv.org/html/2612.32645v1#A9.T3)。

## 結果

- **回饋稀少且集中** — 483 則回饋只出現在 0.90% 的就診，來自 55 位醫師，其中 3 位寫了 52.6%、1 位寫了 33.5%；回饋量隨時間降到接近零。[(ref: main §3.1)](https://arxiv.org/html/2612.32645v1#S3.SS1) [(ref: main §4)](https://arxiv.org/html/2612.32645v1#S4)
- **編修普遍** — 74.6% 的就診至少有一段被修改。[(ref: main §3.1)](https://arxiv.org/html/2612.32645v1#S3.SS1)
- **特徵的樣貌** — 回饋特徵多半籠統（最常見為 HPI 缺漏或細節不足，占 validated 回饋 14.1%），有數個專屬於寫最多回饋那位醫師的 sleep medicine；編修特徵涵蓋更廣、更專科化，其中 3 個屬於文體與行政修改。[(ref: main §3.2)](https://arxiv.org/html/2612.32645v1#S3.SS2) [(ref: main Table 1)](https://arxiv.org/html/2612.32645v1#S3.T1)
- **回饋沒有集中在嚴重問題** — 訪談中被評為最嚴重的診斷與評估、處置與追蹤、用藥，在回饋中的比例約為編修的一半（52.0% 對 88.2%、31.0% 對 69.0%、12.2% 對 26.0%）；差距最大的是含側別錯誤的檢查與檢驗結果（10.0% 對 49.3%）。被評為低嚴重度的病史與症狀，兩邊幾乎相同（48.0% 對 47.1%，q = 0.93）；嚴重度最低的「A/P 或檢查內容被放進 HPI」是第三常見的非稱讚回饋特徵（9.8%）。[(ref: main §3.3)](https://arxiv.org/html/2612.32645v1#S3.SS3) [(ref: main §3.2.1)](https://arxiv.org/html/2612.32645v1#S3.SS2.SSS1)
- **兩條資料的重疊** — 12 個回饋特徵中 8 個在編修有對應（3 direct、5 partial），例如藥名錯誤占 validated 回饋 7.3%、編修解釋 6.6%；沒有對應的 4 個中 2 個是稱讚，另 2 個是手術選項討論缺漏（8.5%）與 after-visit summary 無法編輯（3.4%，屬介面限制）。反過來，52 個編修特徵只有 12 個有回饋對應，合計占編修特徵出現次數的 29.1%；沒有對應的包括物理檢查的側別錯誤（5.9% 的編修解釋）與癌症分期與治療錯誤（2.8%）。[(ref: main §3.3)](https://arxiv.org/html/2612.32645v1#S3.SS3) [(ref: main Figure 3)](https://arxiv.org/html/2612.32645v1#S3.F3)
- **同一次就診內** — 手動審閱 100 次同時有回饋與編修的就診：52 次被至少一位標註者標為稱讚或無法從編修推得；其餘 48 次中，兩位都同意編修解釋涵蓋回饋者 36 次（75.0%）。配對成功時，回饋通常只提一到兩件事，解釋則有四到五件。[(ref: main §3.3)](https://arxiv.org/html/2612.32645v1#S3.SS3) [(ref: main Appendix G)](https://arxiv.org/html/2612.32645v1#A7)
- **編修反映的是醫師** — 在 48 個專科組合內，編修特徵在專科與季度之外仍能辨識醫師（0.30 bits per encounter，P = 0.005；48 組中 26 組顯著）；Internal Medicine 54 位中 48 位、Family Medicine 25 位中 19 位有正增益，拿掉 3 個文體與行政特徵後仍保留 85%。Internal Medicine 的 top-1 準確率由只用季度的 11.0% 升到 16.8%（隨機 1.9%）。[(ref: main §3.4)](https://arxiv.org/html/2612.32645v1#S3.SS4) [(ref: main Appendix H.2)](https://arxiv.org/html/2612.32645v1#A8.SS2)
- **專科與個人的分工** — 專科解釋醫師間特徵比例差異的中位數 66%；肌肉骨骼、皮膚科等臨床主題特徵幾乎完全由專科決定（97–98%），文體與行政特徵則在同專科醫師間分布最不均（44 個中排第 2、4、7）。一位 Family Medicine 醫師在 77% 的就診刪除特定 A/P 項目，同科其他醫師中位數為 2%。[(ref: main §3.4)](https://arxiv.org/html/2612.32645v1#S3.SS4) [(ref: main Appendix H.2)](https://arxiv.org/html/2612.32645v1#A8.SS2)

## 限制

作者自述：

- **資料範圍** — 多數專科只有少數醫師使用 AI scribe，專科差異與個別醫師差異無法分開，因此未做專科間比較；回饋自願、稀少且由少數醫師主導，回饋特徵可能反映這幾位醫師的關注而非普遍問題。[(ref: main §4.1)](https://arxiv.org/html/2612.32645v1#S4.SS1)
- **未建模採用與流失** — 醫師開始或停止使用 AI scribe 可能與回饋、編修的內容相關，論文未納入分析。[(ref: main §4.1)](https://arxiv.org/html/2612.32645v1#S4.SS1)
- **特徵不是質性主題** — 無監督得到的特徵常把主題與操作類型混在一起（例如「肌肉骨骼」＋「新增或更正」）。[(ref: main §4.1)](https://arxiv.org/html/2612.32645v1#S4.SS1)
- **修改不等於錯誤** — 資料無法區分錯誤與偏好；LLM 解釋會描述每一處改動，不像醫師會挑重要的講。[(ref: main §1)](https://arxiv.org/html/2612.32645v1#S1) [(ref: main §4)](https://arxiv.org/html/2612.32645v1#S4)

本書庫另外注意到：

- **單一院所、單一產品** — 結果來自一個學術醫療中心的一套 AI scribe，論文未寫出產品與模型，無從判斷其他產品或其他院所是否相同。
- **管線本身靠 LLM** — 編修解釋（GPT-5）、特徵描述（GPT-5.2）、忠實度評分（GPT-5-mini）與回饋驗證（GPT-4.1-mini）都是 LLM；人工驗證只涵蓋 30 次就診的解釋與 100 次就診的配對，回饋特徵與文字的配對有一半以上未通過 LLM judge。
- **嚴重度的推論路徑** — 「回饋沒集中在嚴重問題」是把 content area 比例對照 4 位醫師的訪談排序，不是對每筆修改評定嚴重度。
- **回饋分母很小** — 比較表的回饋端只有 229 次就診、37 位醫師；作者以醫師內置換檢定處理組成差異，但少數醫師的偏向仍會影響各區比例。

## 與書庫其他文章的關係

兩篇都在追 AI 寫進病歷的內容後來怎麼被處理；note bloat 那篇在病歷中刻意注入 LLM 式冗文與未證實的鑑別診斷，看下游 LLM 摘要會不會沿用，本篇則在真實部署中量醫師實際改掉了 AI scribe 草稿的哪些內容: [病歷埋入未證實鑑別診斷，下游 LLM 摘要沿用最高 31%](2026-11-17-llm-note-bloat-diagnostic-overcall.md)

兩篇都從看診對話的文字出發評估 AI 的病歷工作；NIHSS 那篇用 LLM 生成的床邊檢查逐字稿比較 decision model 與 LLM 打分，本篇則用真實 AI scribe 部署留下的醫師回饋與編修紀錄評估草稿與醫師意圖的落差: [從逐字稿直接打 NIHSS：快 40 倍，但病例全由 LLM 生成](2026-10-29-nihss-transcript-decision-model-vs-llm.md)

## 實務的啟發

以下為本書庫的解讀，強度以單一院所的觀察研究為限。

- **可借用的量測方法** — 把「醫師改了什麼」用 LLM 解釋、再以 sparse autoencoder 歸納成可讀特徵，加上忠實度 F1 門檻與小樣本人工驗證，是在不逐筆審閱下掌握大量編修內容的一種作法；導入前應先在自己的資料上重做人工驗證。
- **待驗證的警訊：只靠回饋會漏看** — 在這個部署中，自願回饋量少、集中在少數人、並隨時間消失，也沒有偏向醫師認為嚴重的問題；若院內 AI scribe 的品質監測只看回饋，值得用編修資料交叉檢查，看是否出現同樣的盲點。
- **編修率要分層看** — 作者建議同時報告個別醫師與合併的編修率，並把文體與行政修改與內容更正分開；這與本篇結果一致，因為同專科醫師的編修方式差異很大，少數高量醫師可能主導某個特徵。[(ref: main §4.2)](https://arxiv.org/html/2612.32645v1#S4.SS2)
- **側別與癌症分期值得單獨追蹤** — 這兩類在編修中有一定比例、在回饋中沒有形成特徵，而受訪醫師認為側別錯誤會影響後續處置；這是值得在自家資料驗證的項目，不是已證實的錯誤率。

## References

- **main** — Huang A, Dai J, Garcia-Agundez A, Nasrallah C, Pollet SJ, Murray SG, Yazdany J, Chen IY. *Fine-Grained Evaluation of AI Scribe Deployment Using Clinician Feedback and Edit Data.* arXiv:2612.32645v1, 2026. https://arxiv.org/html/2612.32645v1
  - 深鏈：[§1](https://arxiv.org/html/2612.32645v1#S1)、[§2.1](https://arxiv.org/html/2612.32645v1#S2.SS1)、[§2.2](https://arxiv.org/html/2612.32645v1#S2.SS2)、[§2.2.1](https://arxiv.org/html/2612.32645v1#S2.SS2.SSS1)、[§2.2.2](https://arxiv.org/html/2612.32645v1#S2.SS2.SSS2)、[§2.2.3](https://arxiv.org/html/2612.32645v1#S2.SS2.SSS3)、[§2.2.4](https://arxiv.org/html/2612.32645v1#S2.SS2.SSS4)、[§2.3](https://arxiv.org/html/2612.32645v1#S2.SS3)、[§2.4](https://arxiv.org/html/2612.32645v1#S2.SS4)、[§2.5](https://arxiv.org/html/2612.32645v1#S2.SS5)、[Figure 1](https://arxiv.org/html/2612.32645v1#S2.F1)、[§3.1](https://arxiv.org/html/2612.32645v1#S3.SS1)、[§3.2](https://arxiv.org/html/2612.32645v1#S3.SS2)、[§3.2.1](https://arxiv.org/html/2612.32645v1#S3.SS2.SSS1)、[Table 1](https://arxiv.org/html/2612.32645v1#S3.T1)、[§3.3](https://arxiv.org/html/2612.32645v1#S3.SS3)、[Figure 3](https://arxiv.org/html/2612.32645v1#S3.F3)、[§3.4](https://arxiv.org/html/2612.32645v1#S3.SS4)、[§4](https://arxiv.org/html/2612.32645v1#S4)、[§4.1](https://arxiv.org/html/2612.32645v1#S4.SS1)、[§4.2](https://arxiv.org/html/2612.32645v1#S4.SS2)、[Funding](https://arxiv.org/html/2612.32645v1#Sx1)、[Appendix A](https://arxiv.org/html/2612.32645v1#A1)、[Appendix B](https://arxiv.org/html/2612.32645v1#A2)、[Appendix C](https://arxiv.org/html/2612.32645v1#A3)、[Appendix F](https://arxiv.org/html/2612.32645v1#A6)、[Appendix G](https://arxiv.org/html/2612.32645v1#A7)、[Appendix H.1](https://arxiv.org/html/2612.32645v1#A8)、[Appendix H.2](https://arxiv.org/html/2612.32645v1#A8.SS2)、[Appendix I](https://arxiv.org/html/2612.32645v1#A9)、[Table S3](https://arxiv.org/html/2612.32645v1#A9.T3)
- **abs** — arXiv abstract page: 2612.32645v1. https://arxiv.org/abs/2612.32645v1
- **pdf** — arXiv PDF: 2612.32645v1. https://arxiv.org/pdf/2612.32645v1

[Home](../) · [AI Papers](./)
