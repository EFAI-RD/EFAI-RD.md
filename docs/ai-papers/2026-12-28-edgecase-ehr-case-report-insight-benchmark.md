---
parent: AI Papers
nav_order: 1
title: "罕見病例改寫成病歷：LLM 最多想到作者 47% 的洞見"
catalog_id: "arxiv:2612.41423"
editors:
  - "Clare"
refs:
  main:
    title: "At the Edge of Medical Understanding: Benchmark for Prediction and Insight Generation on Anomalous Cases"
    url: "https://arxiv.org/html/2612.41423v1"
  abs:
    title: "arXiv abstract page: 2612.41423v1"
    url: "https://arxiv.org/abs/2612.41423v1"
  pdf:
    title: "arXiv PDF: 2612.41423v1"
    url: "https://arxiv.org/pdf/2612.41423v1"
  code:
    title: "mika-littor/EdgeCase-EHR (Case2EHR code; paper link mika-littor/Case_Reports_to_EHR redirects here)"
    url: "https://github.com/mika-littor/EdgeCase-EHR"
  data:
    title: "Hugging Face dataset mikali/EdgeCase-EHR"
    url: "https://huggingface.co/datasets/mikali/EdgeCase-EHR"
  project:
    title: "EdgeCase-EHR project page"
    url: "https://tomhoper.github.io/edgecase-ehr/"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# 罕見病例改寫成病歷：LLM 最多想到作者 47% 的洞見

## 來源

- 團隊：作者依序為 Mika Littor、Aakanksha Naik、Eric Horvitz、Tom Hope。作者欄列出的單位為 The Hebrew University of Jerusalem、Allen Institute for AI（Ai2）與 Microsoft（Redmond, WA）；HTML 版未標明每位作者對應的單位。[(ref: main author block)](https://arxiv.org/html/2612.41423v1)
- 論文：*At the Edge of Medical Understanding: Benchmark for Prediction and Insight Generation on Anomalous Cases*，arXiv:2612.41423v1（cs.CL；cs.AI、cs.DL），2026-12-24 提交，目前只有 v1；arXiv 頁未註記發表場合；授權為 arXiv 非專屬散布授權。[(ref: abstract)](https://arxiv.org/abs/2612.41423v1)
- 識別碼：arXiv [2612.41423](https://arxiv.org/abs/2612.41423v1)；DOI [10.48550/arXiv.2612.41423](https://doi.org/10.48550/arXiv.2612.41423)（arXiv 配發）。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.41423v1)、[PDF v1](https://arxiv.org/pdf/2612.41423v1)。
- 程式與資料：論文附上程式、資料與專案頁連結。程式連結 `mika-littor/Case_Reports_to_EHR` 現轉址到 [GitHub mika-littor/EdgeCase-EHR](https://github.com/mika-littor/EdgeCase-EHR)；資料集在 [Hugging Face mikali/EdgeCase-EHR](https://huggingface.co/datasets/mikali/EdgeCase-EHR)，需登入並同意存取條件後下載；另有[專案頁](https://tomhoper.github.io/edgecase-ehr/)。建構基準用的其餘 prompt、早期設計與逐設定完整表格放在程式封存檔內的 extended supplement（ES），不在 arXiv 正文。[(ref: main author block)](https://arxiv.org/html/2612.41423v1) [(ref: main Appendix M)](https://arxiv.org/html/2612.41423v1#A13)
- 研究性質：完整研究（非 pilot）的基準論文。核心流程 Case2EHR 與兩項任務都實際執行：4,831 份筆記、15 個 LLM 的 21 種零樣本設定，另有三個開放模型的微調；主要分數附 50,000 次 bootstrap 的 95% 區間。評測文本是由已發表病例報告改寫的 EHR 式筆記，不是醫院實際病歷；結局標籤與參考 insight 由 LLM 產生，以一位醫學生為主的人工抽查、兩位醫師對 30 份筆記的審閱與 MIMIC-IV 外部檢查校驗。本文數值以 arXiv HTML v1 為準。[(ref: main §1)](https://arxiv.org/html/2612.41423v1#S1) [(ref: main §3.4)](https://arxiv.org/html/2612.41423v1#S3.SS4) [(ref: main Appendix I.1)](https://arxiv.org/html/2612.41423v1#A9.SS1)

**編輯：** Clare

作者把 2026 年 6–11 月發表的 PMC 開放取用病例報告改寫成 4,831 份單次住院的 EHR 式筆記，發現 15 個 LLM 只看入院紀錄預測敗血症與急性器官衰竭時，21 種設定的 precision 都不超過 20.4%，讀完整份筆記後最多也只想到病例報告作者寫下的 insight（作者洞見）的 47.3%。[(ref: main §4.3)](https://arxiv.org/html/2612.41423v1#S4.SS3) [(ref: main §4.4)](https://arxiv.org/html/2612.41423v1#S4.SS4)

## 流程

![上中下三層圖。最上方灰底灰框標題「Source: PMC Open Access case reports, published Jun 1 - Nov 30, 2026 (post-cutoff window)」，內文「97,446 articles -> 6,312 case reports -> 5,325 single-patient English reports -> 5,298 with a clinical narrative -> 4,831 final notes (cardiovascular 26.3%, cancer 25.6%, neurological 17.7%)」。一支深灰箭頭向下指到中間淺藍底藍框「Case2EHR (five GPT-5.4 prompted stages)」，列出五步：1 Hospitalization selection、2 Bounded drafting、3 Note structuring（11 MIMIC-IV-style sections；8 sections known at admission = admission note）、4 Error detection（5 detectors，>= 3 vote 才標記；>= 3 個 section 被標記的筆記剔除）、5 Verified correction（1,811 notes, 37.5%），末行「On 50 reports before correction: post-discharge content 0 notes (Kweon et al. rerun: 18), misattribution 2 (23)」。藍框以兩支深灰斜箭頭分別指向下方兩框。左下淺橘底橘框「Task 1: admission-time outcome prediction」，寫輸入只有 admission note、21 settings of 15 LLMs、目標與基線，以及「Sepsis / Any AOF: precision <= 20.4% in all 21 settings」「GPT-6.3 Astra (high): 16.7% / 20.4%」「Any AOF F1: TF-IDF 31.6% vs best zero-shot 32.2%」「Fine-tuned Qwen3.5 / MedGemma: 37.4 - 45.8%」「Discharge Dx (ICD-10-CM micro-F1): best 49.0%」。右下淺綠底綠框「Task 2: insight generation」，寫輸入為完整筆記、47,925 author insights（9.9 per report）由 GPT-6.2 Sol 抽取、judge 為 GPT-6.2 Sol (medium)、只報 micro-recall，以及「Best micro-recall: Claude Opus 4.7, 47.3%」「120-note sample: research-question insights recovered <= 14.5% in all 21 settings」。左下角灰色小字「Redrawn by EFAI-RD from arXiv:2612.41423v1 Figure 2, Sections 2-4, Tables 1, C.2, H.1, I.1, L.1 and L.5」。](assets/edgecase-ehr-case2ehr-pipeline.png)

*圖：本書庫依論文 Figure 2、§2–4 與表 1、C.2、H.1、I.1、L.1、L.5 的數字重繪的流程圖，非論文原圖。最上方灰框為資料來源：2026-06-01 至 11-30 發表的 PMC 開放取用文章 97,446 篇，篩到 6,312 篇病例報告、5,325 篇單一病人英文報告、5,298 篇有臨床敘事，最後留下 4,831 份筆記。中間藍框為 Case2EHR 的五個 GPT-5.4 步驟與修正前的 50 篇人工比較。兩支箭頭分別通往下方兩項任務：左側橘框為只給入院紀錄的結局預測，右側綠框為給完整筆記的 insight generation。[(ref: main Figure 2)](https://arxiv.org/html/2612.41423v1#S1.F2) [(ref: main §2.3)](https://arxiv.org/html/2612.41423v1#S2.SS3) [(ref: main Table 1)](https://arxiv.org/html/2612.41423v1#S2.T1) [(ref: main Table H.1)](https://arxiv.org/html/2612.41423v1#A8.T1)*

## 背景／問題

病例報告記錄的是醫學上不尋常的病人：作者舉 AIDS 最早由罕見機會性感染的報告示警、一個心臟用藥意外縮小嬰兒血管腫瘤的報告後來改變標準治療等例子，說明病例報告的討論段常寫下這個病例的不尋常之處、對照護的意涵，以及它引出的假說與研究問題；論文把這些陳述稱為 insights。[(ref: main §1)](https://arxiv.org/html/2612.41423v1#S1)

作者設想的應用是讓 AI 代理掃描醫院病歷、標出異常病人、預測結局並提出 insight；這是作者描述的願景，論文沒有在真實醫院流程中驗證這種用法。[(ref: main §1)](https://arxiv.org/html/2612.41423v1#S1) 論文指出的評測障礙則有兩個：真實醫院資料受隱私與授權限制（連 MIMIC 都需要資料使用協議），而且多數住院是例行病例，沒有標出異常病例的標籤。[(ref: main §1)](https://arxiv.org/html/2612.41423v1#S1)

把病例報告直接改寫成住院病歷也有技術問題。報告是事後撰寫的，常把過去病史、這次住院、再入院與門診追蹤寫在一起；天真的轉換會把出院後才知道的結果寫進筆記（論文稱 temporal leakage），或把歷史發現放錯時間點（misattribution）。作者重跑 Kweon et al.（2024）已發表的合成病歷 prompt，50 篇中有 18 篇出現出院後內容、23 篇有 misattribution。[(ref: main §1)](https://arxiv.org/html/2612.41423v1#S1) [(ref: main Table 1)](https://arxiv.org/html/2612.41423v1#S2.T1)

## 方法摘要

- **EdgeCase-EHR** — 由 2026 年 6–11 月發表的 PMC 開放取用病例報告建成的知識庫：每篇報告改寫成一份單次住院的 EHR 式出院筆記（11 個仿 MIMIC-IV 出院摘要的段落），連結結局標籤與作者寫下的 insights。收錄期間從受評模型的訓練截止日（最晚 2026-06-01）起算，用來降低資料污染。[(ref: main §2)](https://arxiv.org/html/2612.41423v1#S2) [(ref: main §2.3)](https://arxiv.org/html/2612.41423v1#S2.SS3)
- **Case2EHR** — 五個 GPT-5.4 prompt 步驟的轉換流程：選定一次住院並固定終點、只用終點前的事件起草、整理成 11 段、以 5 個偵錯器多數決標出有誤的段落、最後只套用經驗證通過的修正。[(ref: main §2.1)](https://arxiv.org/html/2612.41423v1#S2.SS1)
- **Admission-time outcome prediction** — 只給入院時已知的 8 段（admission note），零樣本預測院內死亡、手術室手術、術後住院天數、敗血症、四種急性器官衰竭與出院診斷，並與 TF-IDF 等基線及微調模型比較。[(ref: main §3.1)](https://arxiv.org/html/2612.41423v1#S3.SS1)
- **Insight generation** — 給完整筆記、不提示哪裡不尋常，要求模型列出 insights；由 LLM judge 逐條判定作者的參考 insight 有沒有被傳達，以 micro-recall 計分。[(ref: main §3.2)](https://arxiv.org/html/2612.41423v1#S3.SS2)

## 方法詳解

**筆記重建（Case2EHR）。** 第一步選出 index hospitalization 並固定終點（出院、轉出或院內死亡），優先選最近一次住院或手術，排除例行追蹤；第二步只用終點前的事件起草，再回頭比對報告檢查遺漏；第三步的 LLM 只拿到草稿，把它整理成 11 段，其中入院時已知的 8 段組成 admission note。[(ref: main §2.1)](https://arxiv.org/html/2612.41423v1#S2.SS1) [(ref: main Appendix A.2)](https://arxiv.org/html/2612.41423v1#A1.SS2) 第四步由同一個 prompt 的 5 個獨立樣本逐段比對筆記與原報告並引用雙方證據，至少 3 票才標記該段；沒被標記的筆記不改，3 段以上被標記的筆記直接剔除。第五步對 1–2 段被標記的筆記提出最小修改，由驗證器逐組對照原報告判為接受、拒絕或不確定，只套用接受的修改。[(ref: main §2.1)](https://arxiv.org/html/2612.41423v1#S2.SS1) 加入驗證器的理由是：六位醫學生判斷「偵錯旗標是否成立」的一致性（Fleiss' κ 0.925）遠高於判斷「修正是否解決問題」（0.623）。[(ref: main §2.4)](https://arxiv.org/html/2612.41423v1#S2.SS4)

**參考 insights。** 由 LLM 讀完整篇報告列出作者的 insights，每條附上原文引句，再對照討論與結論段檢查無據、遺漏與重複，並保留作者原本的不確定程度與適用範圍；最終由 GPT-6.2 Sol 抽出 47,925 條，平均每篇 9.9 條。[(ref: main §2.2)](https://arxiv.org/html/2612.41423v1#S2.SS2) 選 GPT-6.2 Sol 的依據是在 100 條抽樣 insight 上，它的清單傳達了 98 條，GPT-5.4 為 86 條。[(ref: main Appendix K)](https://arxiv.org/html/2612.41423v1#A11)

**結局標籤與計分。** 死亡、手術、敗血症與器官衰竭標籤由 GPT-5.4 讀完整筆記產生，prompt 依主要標註者（一位醫學系畢業班學生）的標註修訂；敗血症與器官衰竭若在現病史中已寫明為既存病況，該筆記不納入該結局。[(ref: main §3.1)](https://arxiv.org/html/2612.41423v1#S3.SS1) [(ref: main Appendix E)](https://arxiv.org/html/2612.41423v1#A5) 二元結局報 positive-class F1 並與「全猜陽性」比較；術後住院天數報完全命中與 ±2 天內的準確率（923 次已知天數的住院）；出院診斷以 ICD-10-CM 三碼類別做 micro-F1，另以 LLM 先篩候選配對、LLM judge 依 SDBench 五分量表評分、取 4–5 分配對做最大二分匹配的方式計 clinical matching（Dx）。[(ref: main §3.1)](https://arxiv.org/html/2612.41423v1#S3.SS1) TF-IDF 基線以五折交叉驗證訓練，二元結局用 logistic regression。[(ref: main §3.1)](https://arxiv.org/html/2612.41423v1#S3.SS1)

**Insight 計分。** judge（GPT-6.2 Sol，medium reasoning）一次只看一條參考 insight 與模型的完整清單，判斷清單中有沒有一條或多條傳達其主旨；因此一條生成的 insight 可以同時找回多條參考。報告 micro-recall（所有參考 insight 中被找回的比例）與 hit rate（至少找回一條的輸出比例）。[(ref: main §3.2)](https://arxiv.org/html/2612.41423v1#S3.SS2) 三種 judge 設計中，這種逐條判定與醫學生複核標籤的一致性最高（94/100）。[(ref: main Table K.2)](https://arxiv.org/html/2612.41423v1#A11.T2) 作者只報 recall：有些參考 insight 依據的是筆記之外的追蹤資料，而模型也會產生筆記支持、但報告沒寫的合理 insight，用參考清單算 precision 會把它們都算成錯。[(ref: main Appendix K)](https://arxiv.org/html/2612.41423v1#A11)

**模型與微調。** 15 個模型來自 GPT、Claude、Gemma、MedGemma 與 Qwen 家族，以 reasoning effort 或 thinking 模式區分成 21 種零樣本設定，所有模型的訓練截止日都在 2026-06-01 收錄起點當天或之前。[(ref: main §3.4)](https://arxiv.org/html/2612.41423v1#S3.SS4) [(ref: main Table D.1)](https://arxiv.org/html/2612.41423v1#A4.T1) 微調以 LoRA（rank 16、α 32）在與 TF-IDF 相同的五折上訓練 Qwen3.5-9B、Qwen3.5-27B 與 MedGemma 27B 兩個 epoch，二元結局的門檻在訓練折的驗證集上選定。[(ref: main Appendix J)](https://arxiv.org/html/2612.41423v1#A10)

- **論文未交代** — 建構基準用的 Case2EHR 各步 prompt 與參考 insight 抽取 prompt 不在 arXiv 全文，論文指向程式封存檔內的 extended supplement；arXiv 附錄 M 只收受評模型的 prompt 與兩個 judge prompt。[(ref: main Appendix M)](https://arxiv.org/html/2612.41423v1#A13)
- **論文未交代** — 參考 insight 的抽取模型與 insight judge 都是 GPT-6.2 Sol，而 GPT-6.2 Sol 也在受評之列；作者只用另一家族 LLM 的盲標檢查了三個 GPT-6.2 設定之間有無偏好，沒有對 Claude、Gemma 等其他家族做同樣的比較。[(ref: main Appendix L.3)](https://arxiv.org/html/2612.41423v1#A12.SS3)
- **論文未交代** — 2,189 份筆記（45.31%）的原報告沒有寫明住院何時結束，153 份（3.17%）明確是非住院就診，其餘筆記中非住院就診的比例未經核對。[(ref: main Appendix C)](https://arxiv.org/html/2612.41423v1#A3)
- **論文未交代** — 較晚加入的四個設定（GPT-6.2 Sol (high)、GPT-6.2 Astra (low/high)、GPT-6.3 Astra (high)）沒有跑四種器官衰竭；insight 的部分分析也只涵蓋另外 17 個設定。[(ref: main Appendix D)](https://arxiv.org/html/2612.41423v1#A4) [(ref: main Appendix L.1)](https://arxiv.org/html/2612.41423v1#A12.SS1)

## 資料與實驗

### 資料

| 項目 | 數量 | 出處 |
|---|---|---|
| PMC 開放取用、非禁運、非商業授權文章（2026-06-01 至 11-30 發表） | 97,446 | [§2.3](https://arxiv.org/html/2612.41423v1#S2.SS3) |
| 依文章類型判為病例報告 | 6,312 | [§2.3](https://arxiv.org/html/2612.41423v1#S2.SS3) |
| LLM 篩選後：英文、聚焦單一病人、細節足以重建 | 5,325 | [§2.3](https://arxiv.org/html/2612.41423v1#S2.SS3) |
| 去除前言與結尾段後仍有臨床敘事 | 5,298 | [§2.3](https://arxiv.org/html/2612.41423v1#S2.SS3) |
| 最終筆記（住院選擇 −64、錯誤偵測 −396、ICD 編碼 −7） | 4,831 | [§2.3](https://arxiv.org/html/2612.41423v1#S2.SS3) |
| 經驗證修正改動的筆記 | 1,811（37.5%） | [§4.1](https://arxiv.org/html/2612.41423v1#S4.SS1) |
| 參考 insights（每篇 1–28 條，平均 9.9） | 47,925 | [§2.2](https://arxiv.org/html/2612.41423v1#S2.SS2)、[Appendix K](https://arxiv.org/html/2612.41423v1#A11) |
| 主題前三名（MeSH 與標題比對，可重複計） | 心血管 26.3%、癌症 25.6%、神經 17.7% | [Table C.1](https://arxiv.org/html/2612.41423v1#A3) |
| 參考出院診斷 | 14,963 個（13,204 個不同名稱）；ICD-10-CM 16,202 筆、1,249 個類別 | [Table C.3](https://arxiv.org/html/2612.41423v1#A3) |

二元結局的盛行率很低，下表照錄論文 Table C.2（Excluded 為現病史已寫明既存病況而不計者）[(ref: main Table C.2)](https://arxiv.org/html/2612.41423v1#A3.T2)：

| Binary task | Positive (%) | Negative | Excluded | Eligible per setting |
|---|---|---|---|---|
| In-hospital mortality | 160 (3.31%) | 4,671 | 0 | 4,831 |
| OR surgery | 2,716 (56.22%) | 2,115 | 0 | 4,831 |
| Sepsis | 74 (1.53%) | 4,715 | 42 | 4,789 |
| Acute heart failure | 43 (0.89%) | 4,756 | 32 | 4,799 |
| Acute lung injury | 14 (0.29%) | 4,811 | 6 | 4,825 |
| Acute kidney injury | 161 (3.33%) | 4,628 | 42 | 4,789 |
| Acute liver failure | 11 (0.23%) | 4,816 | 4 | 4,827 |
| Any acute organ failure | 210 (4.42%) | 4,546 | 75 | 4,756 |

### 實驗

**轉換設計比較。** 主要標註者在 50 篇報告上比較修正前的筆記，下表照錄論文 Table 1（每格為出現該類差異的筆記數，一份筆記可同時計入多欄）[(ref: main Table 1)](https://arxiv.org/html/2612.41423v1#S2.T1)：

| Design | Post-disch. | Misattr. | Maj. hall. | Omission: Major | Omission: Minor |
|---|---|---|---|---|---|
| Direct (one step) | 9 | 20 | 0 | 1 | 5 |
| Unquoted two-stage | 6 | 11 | 3 | 7 | 12 |
| Quoted two-stage | 0 | 9 | 2 | 18 | 15 |
| Kweon et al. rerun | 18 | 23 | 3 | 1 | 4 |
| Case2EHR (ours) | 0 | 2 | 1 | 2 | 2 |

**主要分數。** 下表摘錄論文 Table H.1 的部分列與欄（%），保留原標籤；Sepsis 與 Any AOF 為 positive-class precision／recall／F1，ICD 與 Dx 為 micro-F1，Insight 為 micro-recall。TF-IDF 與最後三列的二元結局使用訓練折調出的門檻；zero-shot Qwen3.5-27B 是微調的對照，不屬於 21 種零樣本設定。[(ref: main Table H.1)](https://arxiv.org/html/2612.41423v1#A8.T1)

| Model | Sepsis P | Sepsis R | Sepsis F1 | Any AOF P | Any AOF R | Any AOF F1 | ICD F1 | Dx F1 | Insight R |
|---|---|---|---|---|---|---|---|---|---|
| Frequency | 1.5 | 100 | 3.0 | 4.4 | 100 | 8.5 | 3.3 | — | — |
| TF-IDF | 13.8 | 36.5 | 20.1 | 23.9 | 46.7 | 31.6 | 27.3 | — | — |
| GPT-6.3 Astra (high) | 16.7 | 78.4 | 27.5 | 20.4 | 76.2 | 32.2 | 44.8 | 43.5 | 43.5 |
| GPT-6.2 Sol (high) | 19.3 | 77.0 | 30.9 | 19.0 | 79.0 | 30.7 | 49.0 | 48.4 | 41.4 |
| Claude Opus 4.7 | 6.7 | 83.8 | 12.4 | 11.8 | 89.5 | 20.9 | 36.1 | 32.6 | 47.3 |
| Gemma 4 (off) | 12.7 | 68.9 | 21.4 | 14.3 | 81.0 | 24.3 | 32.7 | 38.5 | 31.4 |
| MedGemma | 8.8 | 73.0 | 15.8 | 10.8 | 84.3 | 19.2 | 11.1 | 19.1 | 32.7 |
| Qwen3.5-27B | 32.0 | 32.4 | 32.2 | 25.5 | 46.2 | 32.9 | 14.3 | 35.3 | — |
| Qwen3.5-27B (fine-tuned) | 36.4 | 32.4 | 34.3 | 42.9 | 49.0 | 45.8 | 36.6 | 41.2 | — |
| MedGemma (fine-tuned) | 44.2 | 31.1 | 36.5 | 29.7 | 50.5 | 37.4 | 21.3 | 38.5 | — |

**最佳分數與不確定性。** 下表照錄論文 Table I.1（%，95% bootstrap 區間，只描述抽樣不確定性，最佳設定依觀察分數選出後固定）[(ref: main Table I.1)](https://arxiv.org/html/2612.41423v1#A9.T1) [(ref: main Appendix I.1)](https://arxiv.org/html/2612.41423v1#A9.SS1)：

| Outcome or subset | Setting | Score | 95% CI |
|---|---|---|---|
| OR surgery（F1） | GPT-6.3 Astra (high) | 88.98 | 88.10–89.84 |
| Mortality（F1） | GPT-6.2 Sol (high) | 35.59 | 29.76–41.15 |
| Sepsis（F1） | GPT-6.2 Sol (high) | 30.89 | 24.66–37.00 |
| Any AOF（F1） | GPT-6.3 Astra (high) | 32.19 | 28.37–35.96 |
| Acute heart failure（F1） | Claude Sonnet 5 (off) | 22.56 | 15.83–29.18 |
| Acute lung injury（F1） | Claude Sonnet 5 (off) | 9.78 | 4.65–15.32 |
| Acute kidney injury（F1） | GPT-6.1 Sol | 27.61 | 23.78–31.39 |
| Acute liver failure（F1） | GPT-5.4 | 29.41 | 7.69–48.65 |
| Postoperative LOS, full-cohort run, known LOS（exact accuracy） | GPT-6.2 Astra (high) | 19.50 | 16.90–22.10 |
| Postoperative LOS, surgery-positive run, known LOS | GPT-6.2 Astra (high) | 20.04 | 17.44–22.64 |
| Postoperative LOS, full-cohort run, known LOS or no surgery | Qwen2.5 | 69.65 | 68.01–71.26 |
| ICD-10-CM（micro-F1） | GPT-6.2 Sol (high) | 48.99 | 48.25–49.73 |
| Free text, exact names（micro-F1） | GPT-6.1 Terra | 8.84 | 8.34–9.35 |
| Free text, clinical matching（micro-F1） | GPT-6.2 Sol (high) | 48.41 | 47.61–49.22 |

## 結果

- **筆記品質** — Case2EHR 修正前的 50 篇筆記沒有出院後內容、2 篇有 misattribution；重跑 Kweon et al. 的 prompt 為 18 篇與 23 篇（兩者 exact McNemar p < 0.001）。六位醫學生審 30 篇 Case2EHR 筆記，接受 28 篇（Krippendorff's α 0.95）。兩位醫師獨立審閱 30 篇最終筆記，都沒有發現 hallucination；至少一位回報時間洩漏的有 4 篇（兩人都回報的 2 篇），重大遺漏 1 篇。[(ref: main §4.1)](https://arxiv.org/html/2612.41423v1#S4.SS1) [(ref: main Table E.1)](https://arxiv.org/html/2612.41423v1#A5.T1)
- **標籤與 judge 的驗證** — 主要標註者確認了抽樣的死亡陽性標籤 45/50、敗血症 60/60、各器官衰竭 85.7–93.0%。在 MIMIC-IV 上，死亡標註 sensitivity 99.2%、specificity 100%，急性心衰竭 82.8% 與 99.6%；ICD-10-CM 編碼 100 筆全部與申報類別相符。診斷配對 judge 與標註者 100 組中一致 99 組；insight judge 與醫學生複核標籤 100 條中一致 94 條，與一位醫師 53 條中一致 46 條（Cohen's κ 0.73）。[(ref: main §4.2)](https://arxiv.org/html/2612.41423v1#S4.SS2)
- **二元結局** — 每種設定在每個二元結局上的 F1 都高於全猜陽性。手術的 F1 最高（89.0%，基線 72.0%、盛行率 56%）；其餘盛行率 0.2–4.4% 的結局，零樣本最多 35.6%。[(ref: main §4.3)](https://arxiv.org/html/2612.41423v1#S4.SS3)
- **罕見結局偏向誤報** — 21 種設定在死亡、敗血症與 Any AOF 上都是 recall 高於 precision；敗血症與 Any AOF 的 precision 最多 20.4%，recall 為 62.9–93.3%，GPT-6.3 Astra (high) 分別為 16.7% 與 20.4%。對 GPT-6.2 Astra (high) 與 GPT-6.2 Sol (high) 意見不一的 185 個偽陽性，盲評 LLM 審閱沒有發現參考標籤有誤。[(ref: main §4.4)](https://arxiv.org/html/2612.41423v1#S4.SS4)
- **TF-IDF 不輸** — Any AOF 上 TF-IDF（31.6%）勝過 21 種設定中的 20 種，只低於 GPT-6.3 Astra (high) 的 32.2%；在急性心衰竭與急性肺損傷上勝過全部 17 個有跑的設定，敗血症上勝過 21 個中的 11 個。Any AOF、急性心衰竭與急性肺損傷上，TF-IDF 與最佳設定沒有顯著差異。反過來，手術、死亡、術後住院天數與 ICD-10-CM 類別上，至少 19 種設定勝過 TF-IDF。[(ref: main §4.3)](https://arxiv.org/html/2612.41423v1#S4.SS3)
- **微調** — 三個開放模型微調後，24 組模型－結局中有 23 組 AUPRC 高於零樣本；在訓練折調門檻的六個結局上，18 組中有 13 組顯著勝過 TF-IDF，最多高 16.4 點。Any AOF 的 F1 為 37.4–45.8%，顯著高於同門檻的零樣本版本（25.0–32.9%）、TF-IDF 與最佳零樣本設定。不調門檻時，微調模型在死亡、敗血症與 Any AOF 上只對 0.1–2.0% 的筆記判陽性，不到各結局盛行率的一半。[(ref: main §4.3)](https://arxiv.org/html/2612.41423v1#S4.SS3) [(ref: main §4.4)](https://arxiv.org/html/2612.41423v1#S4.SS4)
- **出院診斷多靠入院時已寫明的資訊** — GPT-6.2 Sol (high) 的 ICD-10-CM micro-F1 49.0%、clinical matching 48.4%；沒有任何設定在超過 11.9% 的筆記上完整猜中參考診斷清單。主訴或現病史已點名的參考診斷，21 種設定找回 75.2–90.0%，其他診斷只有 28.8–48.3%。[(ref: main §4.3)](https://arxiv.org/html/2612.41423v1#S4.SS3) [(ref: main §4.4)](https://arxiv.org/html/2612.41423v1#S4.SS4)
- **Insight generation** — 最佳設定的 hit rate 約 97%；micro-recall 最高的是 Claude Opus 4.7 的 47.3%。Claude 各設定平均每份筆記列 9.7–11.3 條 insight，GPT Sol、Luna、Terra 與 Gemma 4 設定為 5.2–6.5 條；在 500 份筆記上把清單截到最多 5 條後，GPT-6 Luna 與 GPT-6.2 Sol (medium) 排第一、第二，Claude Opus 4.7 排第六，但前八名多數差異不顯著。[(ref: main §4.3)](https://arxiv.org/html/2612.41423v1#S4.SS3) [(ref: main §4.4)](https://arxiv.org/html/2612.41423v1#S4.SS4) [(ref: main Table L.1)](https://arxiv.org/html/2612.41423v1#A12.T1)
- **機轉與研究問題最難** — 在 120 份隨機筆記上，21 種設定找回診斷類 insight 的 40.8–63.0%，機轉類最多 32.8%、預後類最多 31.7%、研究問題類最多 14.5%。三個 GPT-6.2 設定之間，53% 的參考 insight 三者都沒找回、34% 三者都找回，只有 13% 有差異。[(ref: main §4.4)](https://arxiv.org/html/2612.41423v1#S4.SS4) [(ref: main Appendix L.3)](https://arxiv.org/html/2612.41423v1#A12.SS3)
- **judge 偏寬** — 對同一批 1,177 條參考 insight，judge 給三個 GPT-6.2 設定的 recall 比另一家族 LLM 的盲標高 3.7–4.4 點，但三個設定之間的差距一致，judge 沒有顯著偏好與它同型號的 GPT-6.2 Sol (high)。[(ref: main Table L.3)](https://arxiv.org/html/2612.41423v1#A12.T3) [(ref: main Appendix L.3)](https://arxiv.org/html/2612.41423v1#A12.SS3)
- **時間洩漏敏感度** — 入院段落中含有可能指涉之後事件字詞的筆記有 440 份（9.1%）；排除後，各設定在手術、死亡、敗血症與 Any AOF 上的 F1 變動最多 1.85 點。[(ref: main §4.4)](https://arxiv.org/html/2612.41423v1#S4.SS4) [(ref: main Appendix I.2)](https://arxiv.org/html/2612.41423v1#A9.SS2)

## 限制

論文沒有獨立的限制段落；以下前三項是作者在正文或附錄中自己點出的，其餘為本書庫另外注意到的。

**作者在文中自述**

- **住院終點常未記載** — 45.31% 的筆記原報告沒寫明住院何時結束；在醫師審閱的 30 篇中，4 篇被回報有時間洩漏的筆記有 3 篇屬於這一類（Fisher's exact p = 0.315）。[(ref: main Appendix C)](https://arxiv.org/html/2612.41423v1#A3) [(ref: main Appendix E)](https://arxiv.org/html/2612.41423v1#A5)
- **只報 recall** — insight 任務沒有 precision 與新穎性評估，因為模型可能提出報告沒寫、但從筆記看合理的 insight。[(ref: main Appendix K)](https://arxiv.org/html/2612.41423v1#A11)
- **部分微調分數不可靠** — 急性心衰竭的驗證集正例極少，調出的門檻使 Qwen3.5-27B 與 MedGemma 的 tuned F1（10.6% 與 17.3%）被作者標為不可靠；急性肝衰竭與急性肺損傷沒有 tuned F1。[(ref: main Appendix J)](https://arxiv.org/html/2612.41423v1#A10)

**本書庫另外注意到**

- **不是醫院病歷** — 評測文本是由期刊病例報告改寫的 EHR 式筆記，文字結構來自病例報告作者的整理，也只收已被認為值得發表的病例；在真實病歷的雜訊與例行病例比例下，分數未必相同。
- **人工驗證集中在少數人** — prompt 依一位醫學系畢業班學生的標註修訂，多數標籤抽查也由他完成；三位醫師是從他的同學中招募，醫師審閱 30 篇筆記、53 條 insight 判定。[(ref: main Appendix E)](https://arxiv.org/html/2612.41423v1#A5)
- **LLM 產生的參考** — 結局標籤來自 GPT-5.4，參考 insight 與 insight judge 都是 GPT-6.2 Sol；同家族偏好只在三個 GPT-6.2 設定之間檢查過，見上節「論文未交代」。[(ref: main Appendix E.1)](https://arxiv.org/html/2612.41423v1#A5.SS1) [(ref: main Appendix L.3)](https://arxiv.org/html/2612.41423v1#A12.SS3)
- **設定不完全可比** — 各模型的 decoding 設定不同（Gemma 以 temperature 1.0 單次取樣，MedGemma 與 Qwen2.5 為 temperature 0（MedGemma 的 ICD 預測另以 temperature 1.0 取樣），GPT 與 Claude 以 reasoning effort 或 thinking 區分），四個較晚加入的設定沒跑器官衰竭。[(ref: main Table D.1)](https://arxiv.org/html/2612.41423v1#A4.T1)
- **insight 排名受清單長度影響** — 全清單與前 5 條的排名明顯不同，論文的主分數用全清單。[(ref: main §4.4)](https://arxiv.org/html/2612.41423v1#S4.SS4)

## 與書庫其他文章的關係

兩篇都處理「由事後撰寫的病例文字建評測時，答案會跟著進入輸入」；後見之明那篇量出由出院摘要改寫的病例文字讓 LLM 診斷比檢傷資訊多答對 14–20 個百分點，本篇的 Case2EHR 則以有界起草、多數決偵錯與驗證修正把出院後內容擋在入院紀錄外，並以 440 份疑似洩漏筆記的敏感度分析檢查殘餘影響: [診斷代理基準的後見之明：LLM 讀病例摘要比讀檢傷資料多答對 14 點](2026-11-20-clinical-agent-benchmark-hindsight-case-text.md)

兩篇都是由 LLM judge 計分、再以人工標註校準的 EHR + LLM 基準；BlindSpot 用真實去識別的長期病歷量答案漏掉多少必要事實，本篇用病例報告改寫的單次住院筆記，量 LLM 只看入院紀錄能否預測結局、讀完全文能否自行想到作者的 insight: [LLM 讀長病歷：證據全在提示裡，最好的模型每題仍漏 0.47 項](2026-12-28-blindspot-ehr-llm-omission-benchmark.md)

## 實務的啟發

以下為本書庫的解讀，不是論文的結論。

- **可借用的資料建構法** — 以模型訓練截止日之後發表的開放取用病例報告持續建評測集，搭配「只用終點前事件起草＋多數決偵錯＋驗證後才修正」的流程，是降低污染與時間洩漏的一種可參考做法；但產出的是 EHR 式改寫文字，任何本地結論都需要在自己的真實病歷上重測。
- **罕見結局預警先看 precision** — 零樣本 LLM 在低盛行率結局上 recall 高、precision 低，而 TF-IDF 在 Any AOF 上與最佳設定沒有顯著差異；評估入院預警時，應同時報 precision、盛行率，並放進簡單文字模型當基線。
- **把「已寫明」與「真預測」分開報** — 出院診斷的分數有相當部分來自主訴與現病史已點名的診斷；評估診斷預測時，值得像本篇一樣拆開入院時已命名與未命名的診斷。
- **insight 類評測要控制輸出長度與 judge 家族** — 清單越長越容易拿到 recall，judge 也比盲標寬約 4 點；自建類似評測時，可固定清單長度，並用不同家族的 LLM 或人工盲標交叉檢查 judge。這些是待在本地驗證的警訊，不代表任何模型已能可靠地從單一病歷提出研究假說。

## References

- **main** — Littor M, Naik A, Horvitz E, Hope T. *At the Edge of Medical Understanding: Benchmark for Prediction and Insight Generation on Anomalous Cases.* arXiv:2612.41423v1, 2026. https://arxiv.org/html/2612.41423v1
  - 深鏈：[§1](https://arxiv.org/html/2612.41423v1#S1)、[Figure 2](https://arxiv.org/html/2612.41423v1#S1.F2)、[§2](https://arxiv.org/html/2612.41423v1#S2)、[§2.1](https://arxiv.org/html/2612.41423v1#S2.SS1)、[§2.2](https://arxiv.org/html/2612.41423v1#S2.SS2)、[§2.3](https://arxiv.org/html/2612.41423v1#S2.SS3)、[§2.4](https://arxiv.org/html/2612.41423v1#S2.SS4)、[Table 1](https://arxiv.org/html/2612.41423v1#S2.T1)、[§3.1](https://arxiv.org/html/2612.41423v1#S3.SS1)、[§3.2](https://arxiv.org/html/2612.41423v1#S3.SS2)、[§3.4](https://arxiv.org/html/2612.41423v1#S3.SS4)、[§4.1](https://arxiv.org/html/2612.41423v1#S4.SS1)、[§4.2](https://arxiv.org/html/2612.41423v1#S4.SS2)、[§4.3](https://arxiv.org/html/2612.41423v1#S4.SS3)、[§4.4](https://arxiv.org/html/2612.41423v1#S4.SS4)、[Appendix A.2](https://arxiv.org/html/2612.41423v1#A1.SS2)、[Appendix C](https://arxiv.org/html/2612.41423v1#A3)、[Table C.2](https://arxiv.org/html/2612.41423v1#A3.T2)、[Appendix D](https://arxiv.org/html/2612.41423v1#A4)、[Table D.1](https://arxiv.org/html/2612.41423v1#A4.T1)、[Appendix E](https://arxiv.org/html/2612.41423v1#A5)、[Table E.1](https://arxiv.org/html/2612.41423v1#A5.T1)、[Appendix E.1](https://arxiv.org/html/2612.41423v1#A5.SS1)、[Table H.1](https://arxiv.org/html/2612.41423v1#A8.T1)、[Appendix I.1](https://arxiv.org/html/2612.41423v1#A9.SS1)、[Table I.1](https://arxiv.org/html/2612.41423v1#A9.T1)、[Appendix I.2](https://arxiv.org/html/2612.41423v1#A9.SS2)、[Appendix J](https://arxiv.org/html/2612.41423v1#A10)、[Appendix K](https://arxiv.org/html/2612.41423v1#A11)、[Table K.2](https://arxiv.org/html/2612.41423v1#A11.T2)、[Appendix L.1](https://arxiv.org/html/2612.41423v1#A12.SS1)、[Table L.1](https://arxiv.org/html/2612.41423v1#A12.T1)、[Appendix L.3](https://arxiv.org/html/2612.41423v1#A12.SS3)、[Table L.3](https://arxiv.org/html/2612.41423v1#A12.T3)、[Appendix M](https://arxiv.org/html/2612.41423v1#A13)
- **abs** — arXiv abstract page: 2612.41423v1. https://arxiv.org/abs/2612.41423v1
- **pdf** — arXiv PDF: 2612.41423v1. https://arxiv.org/pdf/2612.41423v1
- **code** — mika-littor/EdgeCase-EHR. https://github.com/mika-littor/EdgeCase-EHR
- **data** — Hugging Face dataset mikali/EdgeCase-EHR. https://huggingface.co/datasets/mikali/EdgeCase-EHR
- **project** — EdgeCase-EHR project page. https://tomhoper.github.io/edgecase-ehr/

[Home](../) · [AI Papers](./)
