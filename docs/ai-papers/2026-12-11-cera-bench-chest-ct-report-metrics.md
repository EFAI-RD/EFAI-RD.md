---
parent: AI Papers
nav_exclude: true
title: "胸部 CT 報告的自動指標：16 種對醫師判錯最高只到 τ 0.58"
catalog_id: "arxiv:2612.10377"
editors:
  - "Clare"
refs:
  main:
    title: "Agreement of chest CT report metrics with radiologist-adjudicated errors"
    url: "https://arxiv.org/html/2612.10377v1"
  abs:
    title: "arXiv abstract page: 2612.10377v1"
    url: "https://arxiv.org/abs/2612.10377v1"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# 胸部 CT 報告的自動指標：16 種對醫師判錯最高只到 τ 0.58

## 來源

- 團隊：Hanbin Ko、Rong Yang、Ji Young Lee、Dongheon Lee、Chang Min Park。論文列出的單位為 Seoul National University Graduate School（Interdisciplinary Program in Bioengineering；Integrated Major in Innovative Medical Science）、Seoul National University College of Medicine／Seoul National University Hospital 放射科、Seoul National University Interdisciplinary Program in Artificial Intelligence、Seoul National University Medical Research Center 的 Institute of Medical and Biological Engineering，以及浙江大學醫學院附屬第一醫院放射科（Rong Yang）；通訊作者為 Dongheon Lee 與 Chang Min Park。[(ref: main title block)](https://arxiv.org/html/2612.10377v1) [(ref: abstract)](https://arxiv.org/abs/2612.10377v1)
- 論文：*Agreement of chest CT report metrics with radiologist-adjudicated errors*，arXiv:2612.10377v1（cs.AI；cs.CL），2026-12-07 提交，目前只有 v1；作者註記 22 頁、4 張圖、4 張表，另有 16 頁補充資料，未列發表場合；授權為 arXiv 非專屬永久散布授權。[(ref: abstract)](https://arxiv.org/abs/2612.10377v1)
- 識別碼：arXiv [2612.10377](https://arxiv.org/abs/2612.10377v1)；DOI [10.48550/arXiv.2612.10377](https://doi.org/10.48550/arXiv.2612.10377)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.10377v1)、[PDF v1](https://arxiv.org/pdf/2612.10377v1)。
- 資料、權重與程式：論文列出 [CERA-Bench 資料集](https://huggingface.co/datasets/lukeingawesome/CERA-Bench)（沿用 CT-RATE 的 CC BY-NC-SA 4.0，接受 CT-RATE 條款後取得）、[CERA-4B adapter 權重](https://huggingface.co/lukeingawesome/CERA-4B)（CC BY-NC-SA，限研究用途）與 [GitHub 程式庫](https://github.com/lukeingawesome/CERA)（訓練、統計分析程式與候選報告生成、LLM 標註、CERA-4B 的 prompt）；本文未檢視這些儲存庫的內容。[(ref: main Data availability)](https://arxiv.org/html/2612.10377v1#S4.SS9)
- 研究性質：完整的指標驗證研究，不是 pilot。benchmark 與 baseline 都實際建置並公開，16 種既有指標以同一套程式評分，主要數值附以 source report 為單位的 bootstrap 95% CI，並在 ReXVal 上做跨資料集比較；但候選報告的錯誤是由 LLM 注入的，不是報告生成模型實際寫出的錯誤，資料只有 50 份 source report、來自單一公開資料集。[(ref: main §2.1)](https://arxiv.org/html/2612.10377v1#S2.SS1) [(ref: main §3)](https://arxiv.org/html/2612.10377v1#S3)
- 證據邊界：本文數值以 arXiv v1 HTML 版正文與 Table 1–4 為準；論文補充資料中的表（Supplementary Table 1–12）只在正文有引述其結論時轉述，未逐表引用數值。

**編輯：** Clare

在 200 對經放射科醫師裁定、共 489 個錯誤的胸部 CT 報告上，16 種既有報告指標與錯誤數的一致性最高只有 Kendall τ 0.58，多數指標對重大錯誤比對輕微錯誤更不敏感、換個參考報告格式分數就變，作者微調的 4B 模型則達到 0.78。[(ref: abstract)](https://arxiv.org/abs/2612.10377v1) [(ref: main Table 1)](https://arxiv.org/html/2612.10377v1#S2.T1)

## 流程

![左右兩個面板。左側面板標題「(a) CERA-Bench 的建構與參考標準」，由七個實線圓角框與實線箭頭組成：左上灰色框「50 份 CT-RATE 驗證集報告（source reports）」以箭頭指向右邊淺藍色框「每份做成 structured 與 prose 兩種形式，內容相同（R1 確認）」；灰框向下指向淺黃色框「LLM 每份寫 4 個候選報告（2 structured、2 prose）注入 0–7 個錯誤 → 200 對」，此框向右指向另一個淺黃色框「每對各以兩種參考形式評分 → 400 個 scored rows，另有 100 對等價配對（正解 0 錯）」；左側黃框向下指向淺綠色框「R1（放射科醫師）與 LLM annotator 各自獨立標錯誤：類別、解剖區域、critical／minor」，此框向右指向另一個淺綠色框「相同 181 項保留（未再讀），分歧 389 項由 R2 盲審，保留 308、剔除 81」；右側綠框以斜向箭頭指向底部淺粉紅色框「參考標準：489 個錯誤，分布在 156/200 對，critical 243、minor 246」。右側面板標題「(b) 論文 Table 1 節錄：總錯誤數與 critical 錯誤數的一致性」，橫向長條圖，橫軸「Kendall τ-b（與 adjudicated 錯誤數的一致性）」刻度 0.0–1.0，十二列由上至下為 Radiologist R1（參考點）、CERA-4B, error count、MedVAL-4B, risk level、CRIMSON-GPT typed、CT-FineBench、BLEU、BERTScore、RadCliQ-v1、RadGraph、RaTEScore、CRIMSON（released checkpoint）、GREEN；每列上方藍色長條為 τ, total，下方橘色長條為 τ, critical，長條末端標數值：0.857／0.515、0.778／0.491、0.584／0.492、0.583／0.308、0.411／0.262、0.334／0.227、0.294／0.192、0.284／0.171、0.236／0.196、0.224／0.154、0.135／0.068、0.126／0.003。](assets/cera-bench-chest-ct-report-metrics.png)

*圖：本書庫依論文 [§2.1](https://arxiv.org/html/2612.10377v1#S2.SS1)、[Figure 4](https://arxiv.org/html/2612.10377v1#S4.F4) 與 [§4.2–§4.4](https://arxiv.org/html/2612.10377v1#S4.SS2) 重繪的建構流程（左），右側數值取自論文 [Table 1](https://arxiv.org/html/2612.10377v1#S2.T1)，只節錄 16 種指標中的 10 種及兩個參考列。左圖以實線箭頭表示資料流，各框依步驟以不同底色區分；右圖每列上方藍色長條是與總錯誤數的一致性，下方橘色長條是與 critical 錯誤數的一致性。Radiologist R1 是第一輪標註者，也參與了參考標準的建立，論文只把它當作「可達到的一致性」參考點，不算指標。*

## 背景／問題

作者指出，報告生成研究宣稱的進步多半建立在自動指標而非放射科醫師審閱上：醫師逐份審閱跟不上模型開發的速度，因此開發者以指標把生成報告與醫師寫的參考報告相比。這些指標大多是在胸片報告上、最常是在 ReXVal 上與放射科醫師比對驗證的；RaTEScore 與 MedVAL 另外在其他影像模態或臨床文字上驗證過。[(ref: main §1)](https://arxiv.org/html/2612.10377v1#S1)

胸部 CT 報告描述的發現更多、用詞更廣，以胸片標籤集設計的指標（例如 F1CheXbert）只涵蓋其中一部分；專為 CT 設計的指標很少。作者引用的 CTest-Metric 已用臨床人員評分與合成錯誤比較過 CT 報告指標，但作者認為還沒有研究在「由放射科醫師逐一裁定每個錯誤並標記臨床嚴重度」的 CT 標準上檢驗這些指標。[(ref: main §1)](https://arxiv.org/html/2612.10377v1#S1)

論文提出替代放射科醫師的指標應具備三個性質：錯誤愈多分數愈差；至少要像追蹤輕微錯誤一樣追蹤可能改變處置的重大錯誤；不受報告寫法影響，因為胸部 CT 報告同時有結構化模板與自由敘述兩種寫法，而學會建議、LLM 轉換與新資料集都在推動結構化報告。這三點是作者提出的評估框架與引用文獻支持的論點，不是本研究驗證出的結論。[(ref: main §1)](https://arxiv.org/html/2612.10377v1#S1)

## 方法摘要

- **CERA-Bench** — 從 CT-RATE 驗證集取 50 份報告，各做成 structured 與 prose 兩種內容相同的參考形式；由 LLM 為每份寫 4 個注入錯誤的候選報告，共 200 對、每對以兩種參考形式各評一次，得到 400 個 scored rows。另有 100 對「候選只是參考的另一種寫法」的等價配對，正確錯誤數為 0。[(ref: main §2.1)](https://arxiv.org/html/2612.10377v1#S2.SS1) [(ref: main §4.3)](https://arxiv.org/html/2612.10377v1#S4.SS3)
- **參考標準** — 一位放射科醫師（R1）與一個 LLM annotator 各自獨立標出每個錯誤的類別、解剖區域與 critical／minor；兩邊不同的項目交由第二位放射科醫師（R2）在不知來源的情況下裁定，最後得到 489 個錯誤。[(ref: main §4.4)](https://arxiv.org/html/2612.10377v1#S4.SS4)
- **三項檢驗** — 以 Kendall τ-b 衡量指標分數與裁定錯誤數的排序一致性；再分別對 critical 與 minor 錯誤數計算；最後比較兩種參考形式下的分數變化，並看指標在等價配對上報出多少假錯誤。[(ref: main §4.7)](https://arxiv.org/html/2612.10377v1#S4.SS7)
- **CERA-4B** — 以 CT-RATE 訓練集報告建的配對資料，對 Qwen3.5-4B 做 LoRA 微調，讓它輸出逐條錯誤清單；作者把它定位為「證明這些性質做得到」的參考 baseline。[(ref: main §2.6)](https://arxiv.org/html/2612.10377v1#S2.SS6) [(ref: main §4.6)](https://arxiv.org/html/2612.10377v1#S4.SS6)

## 方法詳解

- **兩種參考形式** — 以 RadExtract（LangExtract 的放射報告版本，這裡用 Gemini 3 Flash）把每句分到解剖段落；structured 形式在固定順序的方括號段落標題下每句一個項目，prose 形式把同樣的句子接成連續文字。兩種形式都由確定性的模板程式產生，R1 先確認 structured 形式與原報告沒有臨床矛盾、段落分配正確，才開始標錯誤。[(ref: main §4.2)](https://arxiv.org/html/2612.10377v1#S4.SS2)
- **候選報告** — 每份 source report 以一次 Gemini 3.1 Pro（high thinking budget）呼叫產生 4 個候選：V1、V2 有解剖段落標題，V3、V4 為無結構敘述；prompt 要求保留原內容、從封閉清單的六種錯誤類型中注入 0–7 個錯誤，且不要求生成模型標註錯誤，所有錯誤數都來自之後的參考標準。一位放射科醫師審過全部 200 個候選，確認錯誤讀來像自然的報告錯誤、彼此不矛盾。[(ref: main §4.3)](https://arxiv.org/html/2612.10377v1#S4.SS3)
- **標註與裁定** — R1 為有 15 年經驗的胸腔放射專科醫師，標出 510 個錯誤；LLM annotator（Claude Opus 5）只看參考與候選報告，依固定規則標註並以原文引句佐證，共 375 個。兩組標籤比對後有 181 項完全一致、389 項有爭議（只有 R1 提出 195、雙方都提但屬性不同 134、只有 LLM 提出 60）。R2（4 年經驗、不同醫院的胸腔放射專科醫師）在盲審工具中保留 308 項、剔除 81 項；在 134 項屬性爭議中，採用 LLM 標籤 115 次、R1 標籤 19 次。一致的 181 項沒有再讀。[(ref: main §4.4)](https://arxiv.org/html/2612.10377v1#S4.SS4)
- **錯誤分類** — 五類：false finding、omission（漏寫參考中的陽性發現）、location（側別、肺葉、位置錯）、severity（大小、範圍、程度、數量錯）、comparison（時序變化敘述錯）；漏寫陰性或正常敘述不算錯。九個解剖區域。critical 定義為「可能合理地改變診斷、處置、治療、緊急程度、追蹤或病人安全」，不確定時選 minor。[(ref: main §4.4)](https://arxiv.org/html/2612.10377v1#S4.SS4.SSS0.Px1)
- **一致性** — R1 與 LLM annotator 在兩者都標到的 315 項上，錯誤類別的 Cohen κ 為 0.873，criticality 只有 0.377。[(ref: main §2.1)](https://arxiv.org/html/2612.10377v1#S2.SS1) [(ref: main §4.4)](https://arxiv.org/html/2612.10377v1#S4.SS4.SSS0.Px2)
- **既有指標的執行** — 13 種指標以公開程式或權重在本地計算（BLEU 用獨立實作，其餘用 RadEval）。CRIMSON 用作者釋出的 MedGemma 微調 judge，因其彙總分數隨錯誤數上升而非下降，改以預測錯誤數代表；它的錯誤擷取 prompt 另在商用模型上執行（CRIMSON-GPT typed）。MedVAL-4B 原指令預期候選是簡短的 impression、會放過漏寫，作者改寫成報告對報告的指令。CT-FineBench 以釋出的問答檔重新實作，原本的封閉模型換成 Qwen3.5-4B，因問答檔缺 10 份 source report，只評 320 列。[(ref: main §4.5)](https://arxiv.org/html/2612.10377v1#S4.SS5)
- **CERA-4B** — 訓練資料為 CT-RATE 訓練集報告配上 ChatGPT-Lunar 產生的候選，共 25,051 筆、188,232 個錯誤（含 5,008 筆無錯誤，讓模型學會回空清單）；criticality 標籤由 gpt-5.6-luna 依 ReXVal 的「臨床顯著錯誤」定義標出，沒有放射科醫師參與。去除跨訓練／驗證集重複的 45 份報告文字（其中 3 份與 benchmark 相同），50 份 benchmark 報告排除於訓練與選模之外。LoRA rank 32、scaling 64、dropout 0.05，最大長度 2,048 tokens（27% 訓練樣本被截斷），學習率 1×10⁻⁴，有效 batch 96，兩個 epoch（522 步，seed 0）；推論用 greedy decoding。分數為輸出的錯誤數，critical 分數為其中標 critical 的數目。[(ref: main §4.6)](https://arxiv.org/html/2612.10377v1#S4.SS6)
- **統計** — 400 列並不獨立（同一 source report 有 4 個候選 × 2 種形式），所有 CI 以 source report 為單位重抽 bootstrap；CERA-4B 與各指標的差異用配對 bootstrap，13 個比較以 Holm–Bonferroni 校正。這個比較家族是分析過程中依規則組成的，未預先登錄。[(ref: main §4.8)](https://arxiv.org/html/2612.10377v1#S4.SS8)
- **論文未交代** — 正文沒有列出候選報告生成所用的六種錯誤類型清單，也沒有報告每個候選實際注入了幾個錯誤，因此無法比較「注入的錯誤」與「裁定後的 489 個錯誤」；CERA-4B 訓練候選所用的 ChatGPT-Lunar 生成方式與 prompt 只寫在程式庫；開發集 212 份 source report 如何用於選模、訓練中是否比較過其他設定，正文未說明。[(ref: main §4.3)](https://arxiv.org/html/2612.10377v1#S4.SS3) [(ref: main §4.6)](https://arxiv.org/html/2612.10377v1#S4.SS6)

## 資料與實驗

**資料**

| 資料 | 用途 | 規模與內容 | ref |
|---|---|---|---|
| CT-RATE 驗證集 → CERA-Bench | 主 benchmark | 50 份 source report（findings 段）、200 對候選、400 個 scored rows；489 個裁定錯誤（critical 243、minor 246），分布在 156/200 對 | [§2.1](https://arxiv.org/html/2612.10377v1#S2.SS1)、[§4.3](https://arxiv.org/html/2612.10377v1#S4.SS3) |
| CERA-Bench 等價配對 | 假錯誤檢驗 | 100 對，候選是參考的另一種形式（兩個方向各 50 對），放射科醫師確認無錯誤 | [§4.4](https://arxiv.org/html/2612.10377v1#S4.SS4.SSS0.Px3) |
| ReXVal（源自 MIMIC-CXR） | 跨模態、跨資料集比較 | 200 對胸片報告，六位放射科醫師計數臨床顯著錯誤 | [§2.5](https://arxiv.org/html/2612.10377v1#S2.SS5)、[§4.7](https://arxiv.org/html/2612.10377v1#S4.SS7) |
| CT-RATE 訓練集 | CERA-4B 訓練 | 25,051 筆配對、188,232 個錯誤；另有 212 份 source report 的開發集 | [§4.6](https://arxiv.org/html/2612.10377v1#S4.SS6) |

CT-RATE 是單一中心資料集，檢查時間為 2015 年 5 月至 2023 年 1 月；本研究只使用報告文字，不看影像。[(ref: main §4.1)](https://arxiv.org/html/2612.10377v1#S4.SS1)

**論文 Table 1（節錄）：與裁定錯誤數的一致性**

| Method | τ, total | 95% CI | τ, critical | τ, minor | Margin |
|---|---|---|---|---|---|
| Radiologist R1（first-pass） | 0.857 | 0.81–0.90 | 0.515 | 0.664 | −0.149 |
| LLM annotator（first-pass） | 0.828 | 0.77–0.89 | 0.613 | 0.549 | +0.065 |
| BLEU | 0.334 | 0.27–0.40 | 0.227 | 0.309 | −0.082 |
| ROUGE-L | 0.219 | 0.16–0.27 | 0.117 | 0.240 | −0.123 |
| BERTScore | 0.294 | 0.25–0.34 | 0.192 | 0.286 | −0.094 |
| RadGraph | 0.236 | 0.16–0.31 | 0.196 | 0.204 | −0.008 |
| RaTEScore | 0.224 | 0.16–0.29 | 0.154 | 0.223 | −0.070 |
| F1CheXbert | 0.153 | 0.05–0.26 | 0.059 | 0.171 | −0.112 |
| F1RadBERT-CT | 0.147 | 0.06–0.23 | 0.177 | 0.108 | +0.070 |
| RadCliQ-v1 | 0.284 | 0.23–0.35 | 0.171 | 0.283 | −0.113 |
| MedVAL-4B, risk level | 0.584 | 0.53–0.65 | 0.492 | 0.398 | +0.094 |
| MedVAL-4B, error count | 0.498 | 0.44–0.56 | 0.268 | 0.489 | −0.221 |
| CRIMSON-GPT typed, predicted count | 0.583 | 0.54–0.64 | 0.308 | 0.540 | −0.232 |
| CT-FineBench（320 列） | 0.411 | 0.33–0.50 | 0.262 | 0.383 | −0.121 |
| CRIMSON, predicted count | 0.135 | 0.04–0.23 | 0.068 | 0.144 | −0.075 |
| GREEN | 0.126 | 0.04–0.21 | 0.003 | 0.236 | −0.233 |
| CERA-4B, error count | 0.778 | 0.72–0.83 | 0.491 | 0.577 | −0.086 |
| CERA-4B, critical count | 0.701 | 0.65–0.75 | 0.640 | 0.385 | +0.255 |

Kendall τ-b 對裁定錯誤數，符號已調整為數值愈高愈一致；Margin = τ(critical) − τ(minor)。表中省略 RadEvalBERTScore、RadGraph F1、SRR-BERT、Temporal F1 四列。[(ref: main Table 1)](https://arxiv.org/html/2612.10377v1#S2.T1)

**論文 Table 2（節錄）：參考報告格式的影響**

| Method | τ, structured | τ, prose | \|Δτ\| | Cross-format consistency | Identical |
|---|---|---|---|---|---|
| BLEU | 0.407 | 0.269 | 0.138 | 0.782 | 0% |
| ROUGE-L | 0.400 | 0.085 | 0.314 | 0.389 | 0% |
| BERTScore | 0.417 | 0.138 | 0.279 | 0.490 | 0% |
| RaTEScore | 0.372 | 0.121 | 0.251 | 0.651 | 0% |
| F1RadBERT-CT | 0.166 | 0.127 | 0.040 | 0.936 | 97% |
| CT-FineBench | 0.410 | 0.413 | 0.002 | 0.998 | 92% |
| CRIMSON-GPT typed, predicted count | 0.587 | 0.579 | 0.008 | 0.922 | 36% |
| MedVAL-4B, risk level | 0.605 | 0.566 | 0.039 | 0.688 | 66% |
| GREEN | 0.162 | 0.096 | 0.066 | 0.626 | 18% |
| CRIMSON, predicted count | 0.237 | 0.027 | 0.211 | 0.519 | 41% |
| CERA-4B | 0.787 | 0.774 | 0.013 | 0.926 | 62% |

Cross-format consistency 為同一配對在兩種參考形式下分數的 Spearman ρ；Identical 為兩種形式下分數完全相同的配對比例。表中省略其餘 7 列。[(ref: main Table 2)](https://arxiv.org/html/2612.10377v1#S2.T2)

**論文 Table 3：在放射科醫師確認等價的配對上報出的錯誤**

| Method | Mean errors reported | Pairs flagged | Pairs with no error |
|---|---|---|---|
| CRIMSON, predicted count | 1.840 | 37% | 63/100 |
| GREEN, error count | 1.670 | 56% | 44/100 |
| MedVAL-4B | 1.170 | 70% | 30/100 |
| CERA-4B | 0.040 | 1% | 99/100 |

正確錯誤數為 0，任何報出的錯誤都是假陽性；GREEN 的錯誤中平均每對 1.28 個是 omission。只輸出相似度、不輸出錯誤數的指標未列入。[(ref: main Table 3)](https://arxiv.org/html/2612.10377v1#S2.T3)

**論文 Table 4（節錄）：ReXVal 與 CERA-Bench 的臨床顯著錯誤一致性**

| Method | ReXVal | CERA-Bench（critical） | Difference | CERA-Bench（all errors） |
|---|---|---|---|---|
| CRIMSON, predicted count | 0.746 | 0.068 | −0.678 | 0.135 |
| MedVAL-4B（risk level） | 0.715 | 0.492 | −0.223 | 0.584 |
| GREEN（scalar score） | 0.647 | 0.003 | −0.644 | 0.126 |
| RadCliQ-v1 | 0.632 | 0.171 | −0.462 | 0.284 |
| ROUGE-L | 0.549 | 0.117 | −0.432 | 0.219 |
| BLEU（RadEval） | 0.324 | 0.188 | −0.136 | 0.287 |
| CERA-4B, critical count | 0.716 | 0.640 | −0.076 | 0.701 |

ReXVal 為六位放射科醫師臨床顯著錯誤的平均計數（200 對），CERA-Bench 為裁定的 critical 錯誤數（400 列）；兩個 benchmark 的模態、候選建構與錯誤負擔都不同。GREEN 若改以錯誤計數加總，在 ReXVal 為 0.746。表中省略其餘 4 列。[(ref: main Table 4)](https://arxiv.org/html/2612.10377v1#S2.T4)

## 結果

- **整體一致性有限** — 16 種既有指標中，與裁定錯誤數最一致的是兩個 LLM 方法：MedVAL-4B 的 risk level（τ 0.584）與在商用模型上執行的 CRIMSON-GPT typed（0.583）。兩個專為 CT 設計的指標 CT-FineBench 與 F1RadBERT-CT 分別為 0.411 與 0.147；釋出的 CRIMSON checkpoint（0.135）與 GREEN（0.126）在最弱之列；不使用 LLM 的指標沒有一個超過 BLEU（0.334）。[(ref: main §2.2)](https://arxiv.org/html/2612.10377v1#S2.SS2) [(ref: main Table 1)](https://arxiv.org/html/2612.10377v1#S2.T1)
- **重大錯誤追得更差** — 16 種指標中有 12 種對 critical 錯誤數的一致性低於對 minor 錯誤數；GREEN 落差最大，對 critical 錯誤數只有 0.003、對 minor 為 0.236。MedVAL 的 risk level 是較強方法中的例外（0.492 對 0.398），但它的錯誤數輸出沒有這個性質（0.268 對 0.489）。作者提醒兩種計數的分布不同、criticality 又是最不可靠的標註欄位，這些差異只代表方向。[(ref: main §2.3)](https://arxiv.org/html/2612.10377v1#S2.SS3) [(ref: main Table 1)](https://arxiv.org/html/2612.10377v1#S2.T1)
- **換寫法分數就變** — 16 種中有 12 種的 cross-format consistency 低於 0.80；ROUGE-L 對錯誤數的一致性在 structured 參考下為 0.400、prose 參考下只剩 0.085。consistency 接近或高於 0.90 的四種（CT-FineBench、Temporal F1、F1RadBERT-CT、SRR-BERT）與裁定標準的一致性都低。MedVAL 的排序一致性在兩種形式下相近，但同一配對的分數會變。在額外設定中，商用模型上的 CRIMSON 是唯一同時做到 consistency 高於 0.90 與一致性高於 0.50 的既有方法。[(ref: main §2.4)](https://arxiv.org/html/2612.10377v1#S2.SS4) [(ref: main Table 2)](https://arxiv.org/html/2612.10377v1#S2.T2)
- **內容相同也報錯** — 在 100 對內容相同、只換寫法的配對上，CRIMSON、GREEN、MedVAL 平均每對報出超過一個錯誤（1.840、1.670、1.170），GREEN 報出的多數是 omission，好像換了格式的參考少了內容。[(ref: main §2.4)](https://arxiv.org/html/2612.10377v1#S2.SS4) [(ref: main Table 3)](https://arxiv.org/html/2612.10377v1#S2.T3)
- **胸片上驗證過不代表 CT 也行** — 每個方法在 CERA-Bench 的一致性都低於 ReXVal；落差最大的是 CRIMSON checkpoint（0.746 → 0.068）與 GREEN 的公開 scalar score（0.647 → 0.003），MedVAL 的落差在 LLM 方法中最小（0.715 → 0.492）。兩個 benchmark 的錯誤負擔也不同：四個以上錯誤的配對在 CERA-Bench 佔 25.0%、在 ReXVal 佔 9.5%。在 CERA-Bench 內，BLEU、BERTScore、ROUGE-L、RadCliQ-v1 在最多一個錯誤的配對上有中等一致性，錯誤更多時接近 0，MedVAL 的 risk level 也呈現同樣模式。作者認為錯誤負擔是兩個 benchmark 差異的「合理但未證實」的原因之一。[(ref: main §2.5)](https://arxiv.org/html/2612.10377v1#S2.SS5) [(ref: main Table 4)](https://arxiv.org/html/2612.10377v1#S2.T4)
- **CERA-4B 顯示這些性質做得到** — 錯誤數 τ 0.778（95% CI 0.72–0.83），是所有方法中最高；與 13 個比較對象的配對差異在 Holm 校正後都顯著，與商用模型上的 CRIMSON 另做的比較也顯著。它的 critical 計數比 MedVAL 的 risk level 更貼近裁定的 critical 錯誤數（Δτ +0.147，p = 0.003，作者標為校正家族外的探索性比較），區分有無 critical 錯誤的 AUROC 為 0.839。兩種參考形式下 τ 為 0.787 與 0.774，等價配對上 99/100 沒有報錯。在沒有任何胸片訓練的情況下，ReXVal 上錯誤總數 τ 0.784、critical 計數 0.716。[(ref: main §2.6)](https://arxiv.org/html/2612.10377v1#S2.SS6) [(ref: main Table 4)](https://arxiv.org/html/2612.10377v1#S2.T4)
- **排序比計數準** — CERA-4B 平均每對多算 0.78 個錯誤，且錯誤愈多偏差愈大；逐條錯誤按類別配對時，precision 中等、recall 較高，但這種配對不要求兩個錯誤指的是同一個發現，只是上限。它的佐證引句幾乎都能在原報告中逐字找到，這只證明引句忠實，不證明它指出的錯誤正確。[(ref: main §2.6)](https://arxiv.org/html/2612.10377v1#S2.SS6)

## 限制

- **錯誤是注入的** — 候選報告的錯誤由 LLM 注入，分布與寫法可能不同於實際部署的報告生成模型；作者以 ReXVal（現有報告）的分析部分彌補。指標與參考標準都只比較文字、不看影像。[(ref: main §3)](https://arxiv.org/html/2612.10377v1#S3)
- **規模小、來源單一** — 只有 50 份 source report、200 對，來自單一中心的公開資料集，對其他機構的適用性未經檢驗。[(ref: main §3)](https://arxiv.org/html/2612.10377v1#S3) [(ref: main §4.1)](https://arxiv.org/html/2612.10377v1#S4.SS1)
- **LLM 參與了參考標準** — 第一輪兩個標註者之一是 LLM，雙方一致的 181 項沒有再讀，兩者共同漏掉的錯誤不會被發現；在 134 項屬性爭議中，R2 採用 LLM 標籤 115 次，參考標準的屬性有相當部分來自 LLM 的提議。[(ref: main §3)](https://arxiv.org/html/2612.10377v1#S3) [(ref: main §4.4)](https://arxiv.org/html/2612.10377v1#S4.SS4)
- **criticality 不可靠** — R1 與 LLM annotator 在 criticality 上的 κ 只有 0.377，不同放射科醫師的門檻可能不同，所以依嚴重度分層的結果只顯示方向、不顯示大小。CERA-4B 訓練資料的 criticality 標籤完全由 LLM 標出，該標註器在 benchmark 上判 false finding 為 critical 的比例為 41%，裁定標準為 80%。[(ref: main §3)](https://arxiv.org/html/2612.10377v1#S3) [(ref: main §4.6)](https://arxiv.org/html/2612.10377v1#S4.SS6)
- **部分指標不是以原設定執行** — MedVAL 的指令由作者改寫、CT-FineBench 換了判讀模型且只評 320 列、CRIMSON 改用預測錯誤數而非彙總分數；這些選擇在論文中都有說明理由，但表中的數值不等於原作者設定下的表現。[(ref: main §4.5)](https://arxiv.org/html/2612.10377v1#S4.SS5)
- **只評指標，不評生成器** — 作者明言本研究不提供任何證據可用來認證報告生成器的臨床使用；Holm 校正的比較家族也未預先登錄。[(ref: main §3)](https://arxiv.org/html/2612.10377v1#S3) [(ref: main §4.8)](https://arxiv.org/html/2612.10377v1#S4.SS8)

## 與書庫其他文章的關係

指標譜系文整理 BLEU、RadGraph 與 GREEN 等指標各自比對什麼，以及它們與放射科醫師一致性的數字來自哪一份資料；本篇在胸部 CT 上逐一裁定錯誤後重新檢驗其中多數指標，GREEN 對重大錯誤的一致性幾乎為 0: [放射報告評估指標：從 BLEU 到 GREEN，三個新分數都拿同 50 例驗證](../ai-basics/radiology-report-generation-metrics.md)

該篇只給 CT 報告模型參考報告的 template 代號，發現涵蓋幾乎不變、文字指標卻大幅上升；本篇以受控的參考格式交換與等價配對量出同一類格式敏感度，12/16 種指標的跨格式一致性低於 0.80: [CT 報告先逐項答有無再寫：報告 F1 追上影像讀出器](2026-12-01-decision-first-ct-report-perception-gap.md)

CT 報告修訂規則庫以 CE-F1 與 GREEN 評估胸部 CT 報告的修訂效果；本篇顯示 GREEN 在胸部 CT 上與裁定錯誤數的一致性只有 0.126、對重大錯誤為 0.003，讀這類 GREEN 增減時需要一併考慮: [CT 報告修訂規則庫：有影像證據 CE-F1 多 11.5，只看草稿學不到](2026-11-25-ct-report-rulebank-independent-evidence.md)

DLoss 以 GREEN 作為 3D CT 報告生成的主要比較指標之一；本篇在胸部 CT 報告上量到 GREEN 對 critical 錯誤數幾乎沒有一致性，且在內容相同的配對上平均報出 1.67 個錯誤: [DLoss：訓練時分開施壓該寫與不該寫的診斷詞，GREEN 多 4 分](2026-11-02-dloss-diagnostic-loss-ct-report-generation.md)

本篇在醫師裁定的錯誤上檢驗包括 CT-FineBench 在內的報告指標；該篇補上量測這一面，關掉 FORA 的量測模組時 CT-FineBench 與 RadMatch 都幾乎不變，只有 linked-size F1 由 22.7 降到 17.8: [CT 報告生成：11 個模型有 5 個發現分數不高於別人的報告](2026-12-14-ct-report-wrong-patient-floor-location-size.md)

本篇顯示 GREEN 在胸部 CT 上幾乎追不到 critical 錯誤；OCHRE 則保留 GREEN 的錯誤類別、改以放射科醫師評分校準正常與異常發現的計分權重，在 RaTE-Eval Task 2 的 CT 子集上 τ 由 0.32 升到 0.51，但沒有在本篇這類逐項裁定的 CT 錯誤上檢驗: [OCHRE：報告評分給異常發現 3 倍權重，三個醫師基準都高於 GREEN](2026-12-16-ochre-radiology-report-abnormal-weighting.md)

## 實務的啟發

- **報告指標要分開報 critical 錯誤** — 本研究中多數指標的總體一致性掩蓋了它們對重大錯誤更不敏感；作者建議評估胸部 CT 報告生成器時，同時報告與 critical 錯誤的一致性。這是可直接借用的報告方式，不需要採用 CERA-4B 也能做。
- **格式交換與等價配對是可借用的檢查** — 把參考報告換成內容相同的另一種寫法、看分數會不會變，以及在只換寫法的配對上看指標報出幾個錯誤，都是低成本的對照設計。若自家資料以結構化模板書寫、而生成模型輸出敘述文字，這種檢查尤其必要。
- **以 GREEN 或 CRIMSON checkpoint 評 CT 報告的結果，視為待驗證的警訊** — 這兩個指標在 ReXVal 上與醫師相當一致，在本研究的胸部 CT 設定下卻幾乎追不到 critical 錯誤。由於錯誤是注入的、資料只有 50 份 source report，這個落差能否在真實生成報告與其他機構上重現還需要驗證；在那之前，CT 報告模型的指標增益不宜直接解讀為重大錯誤減少。
- **CERA-4B 是候選工具，不是現成標準** — 它在本 benchmark 上排序表現最好，但會系統性多算錯誤，criticality 訓練標籤全由 LLM 產生，授權限非商業研究用途；要用在自己的流程中，仍需在本地資料上做校準與放射科醫師抽查。

## References

- `main` — Hanbin Ko, Rong Yang, Ji Young Lee, Dongheon Lee, Chang Min Park. *Agreement of chest CT report metrics with radiologist-adjudicated errors*. arXiv:2612.10377v1, 2026. HTML：https://arxiv.org/html/2612.10377v1 ；用到的深鏈：[§1](https://arxiv.org/html/2612.10377v1#S1)、[§2.1](https://arxiv.org/html/2612.10377v1#S2.SS1)、[§2.2](https://arxiv.org/html/2612.10377v1#S2.SS2)、[Table 1](https://arxiv.org/html/2612.10377v1#S2.T1)、[§2.3](https://arxiv.org/html/2612.10377v1#S2.SS3)、[§2.4](https://arxiv.org/html/2612.10377v1#S2.SS4)、[Table 2](https://arxiv.org/html/2612.10377v1#S2.T2)、[Table 3](https://arxiv.org/html/2612.10377v1#S2.T3)、[§2.5](https://arxiv.org/html/2612.10377v1#S2.SS5)、[Table 4](https://arxiv.org/html/2612.10377v1#S2.T4)、[§2.6](https://arxiv.org/html/2612.10377v1#S2.SS6)、[§3](https://arxiv.org/html/2612.10377v1#S3)、[§4.1](https://arxiv.org/html/2612.10377v1#S4.SS1)、[§4.2](https://arxiv.org/html/2612.10377v1#S4.SS2)、[Figure 4](https://arxiv.org/html/2612.10377v1#S4.F4)、[§4.3](https://arxiv.org/html/2612.10377v1#S4.SS3)、[§4.4](https://arxiv.org/html/2612.10377v1#S4.SS4)、[錯誤分類](https://arxiv.org/html/2612.10377v1#S4.SS4.SSS0.Px1)、[Reliability](https://arxiv.org/html/2612.10377v1#S4.SS4.SSS0.Px2)、[Equivalence set](https://arxiv.org/html/2612.10377v1#S4.SS4.SSS0.Px3)、[§4.5](https://arxiv.org/html/2612.10377v1#S4.SS5)、[§4.6](https://arxiv.org/html/2612.10377v1#S4.SS6)、[§4.7](https://arxiv.org/html/2612.10377v1#S4.SS7)、[§4.8](https://arxiv.org/html/2612.10377v1#S4.SS8)、[§4.9 與資料／程式可得性](https://arxiv.org/html/2612.10377v1#S4.SS9)
- `abstract` — arXiv abstract page, 2612.10377v1：https://arxiv.org/abs/2612.10377v1 （PDF：https://arxiv.org/pdf/2612.10377v1 ；DOI：https://doi.org/10.48550/arXiv.2612.10377）
- 資料與程式（論文列出）：CERA-Bench https://huggingface.co/datasets/lukeingawesome/CERA-Bench ；CERA-4B https://huggingface.co/lukeingawesome/CERA-4B ；程式 https://github.com/lukeingawesome/CERA

[Home](../) · [AI Papers](./)
