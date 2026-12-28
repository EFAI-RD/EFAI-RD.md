---
parent: AI Papers
nav_exclude: true
title: "頭部 CT 的 VLM 報告漏掉 34–96% 出血，Yes 機率能救回部分"
catalog_id: "arxiv:2612.26134"
editors:
  - "Clare"
refs:
  main:
    title: "Underreporting Bias in Medical Vision-Language Models When Reporting Intracranial Hemorrhage on Head CT"
    url: "https://arxiv.org/pdf/2612.26134v1"
  abs:
    title: "arXiv abstract page: 2612.26134v1"
    url: "https://arxiv.org/abs/2612.26134v1"
  code:
    title: "yamagishi0824/ich-underreporting-vlm (GitHub)"
    url: "https://github.com/yamagishi0824/ich-underreporting-vlm"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# 頭部 CT 的 VLM 報告漏掉 34–96% 出血，Yes 機率能救回部分

## 來源

- 團隊：Yosuke Yamagishi（通訊作者）、Nanami Okamoto、Tomohiro Kikuchi、Shouhei Hanaoka、Takeharu Yoshikawa、Osamu Abe。單位為東京大學醫學系研究科 Division of Radiology and Biomedical Engineering、東京大學醫學部附屬醫院放射科、同院 Department of Computational Diagnostic Radiology and Preventive Medicine，以及 Jichi Medical University 放射科。[(ref: main p.1)](https://arxiv.org/pdf/2612.26134v1#page=1)
- 論文：*Underreporting Bias in Medical Vision-Language Models When Reporting Intracranial Hemorrhage on Head CT*，arXiv:2612.26134v1（cs.CV），2026-12-16 提交，目前只有 v1；作者註記 40 頁、5 張圖、4 張表，含補充資料；授權為 CC BY 4.0。[(ref: abstract)](https://arxiv.org/abs/2612.26134v1)
- 識別碼：arXiv [2612.26134](https://arxiv.org/abs/2612.26134v1)；DOI [10.48550/arXiv.2612.26134](https://doi.org/10.48550/arXiv.2612.26134)。
- 全文：[PDF v1](https://arxiv.org/pdf/2612.26134v1)（含 Appendix S1–S3 與 Table S1–S4）。
- 程式與資料：作者寫明分析程式（MIT License）、抽樣名單、模型輸出、文字分類結果與放射科醫師標註都放在 [GitHub](https://github.com/yamagishi0824/ich-underreporting-vlm)；CQ500 與 RSNA 影像須向原提供者取得，作者不再散布。[(ref: main p.18 Data Availability)](https://arxiv.org/pdf/2612.26134v1#page=18)
- 利益揭露：作者 Kikuchi 與 Yoshikawa 所屬的東京大學醫院 Computational Diagnostic Radiology and Preventive Medicine 講座由 HIMEDIC Inc. 與 Siemens Healthcare 贊助；作者聲明本研究沒有產業支持與專門經費。[(ref: main p.18)](https://arxiv.org/pdf/2612.26134v1#page=18)
- 研究性質：完整的回溯性稽核研究，不是 pilot，也不提出新模型。三個公開模型都實際推論，兩個公開資料集共 990 例分開分析，比例附 Wilson 95% 區間、AUC 與 F1 附 bootstrap 區間，報告依 CLAIM 2024 撰寫；沒有讀者研究，也沒有前瞻驗證。[(ref: main p.4)](https://arxiv.org/pdf/2612.26134v1#page=4) [(ref: main p.7)](https://arxiv.org/pdf/2612.26134v1#page=7)
- 證據邊界：本文數值以 arXiv v1 PDF 的正文、Table 1–4 與補充資料 Table S1–S4、Figure S1 圖說為準；論文 Figure 2–4 曲線上的點，只引用正文或圖說寫出的數值。

**編輯：** Clare

在兩個公開頭部 CT 資料集上，一個專用 3D 模型與兩個 MedGemma 2 版本寫出的報告特異度高，卻漏報 34–96% 的顱內出血；同一模型在「只准答 Yes 或 No」時的 Yes 機率仍把部分漏報病例排在無出血檢查之上，調整門檻後救回 19–57% 的漏報，代價是每 100 例無出血多 5–10 個偽陽性。[(ref: abstract)](https://arxiv.org/abs/2612.26134v1) [(ref: main p.16 Discussion)](https://arxiv.org/pdf/2612.26134v1#page=16)

## 流程

![左右兩個面板。左側面板標題「(a) 同一份頭部 CT、同一個模型，分三次單輪提問」：最上方灰色圓角框寫「非顯影頭部 CT：CQ500 490 例（205 例出血）、RSNA 抽樣 500 例（200 例出血）；模型：NeuroVFM-LLM（3D 體積）；MedGemma 2 26B、MedGemma 2 E4B（最多 32 張軸向切片）」，三條向下箭頭各指向一個框：淺橘色「① 自由文字報告 標準報告指令（未提到出血）」、淺橘色「② 直接提問「Is there intracranial hemorrhage on this head CT?」並簡述依據」、淺藍色「③ Binary score 同一問題，只准答 Yes 或 No P(Yes) / [P(Yes) + P(No)]」。①② 以箭頭指向淺橘色寬框「自由文字報告分四類：positive／uncertain／explicit denial／not mentioned（規則式分類器＋Qwen4-35B-A3B；兩位放射科醫師核對 250 份）漏報兩型：denial-type（寫明沒有出血）、omission-type（沒提）」；③ 指向淺藍色框「五折交叉驗證設門檻 目標特異度 ≥ 95／90／80%；或在文字未判陽性者中每 100 例無出血至多多 5／10 個偽陽性」；兩框再以箭頭指向底部淺綠色框「比較：文字漏掉的出血，分數能否排在無出血檢查之上（AUC、校準、可救回的漏報比例）」。右側面板標題「(b) 論文 Table 1–2：出血敏感度，自由文字報告 vs. binary score」，縱軸「出血敏感度（%）」刻度 0–100；六組直條由左至右為 NeuroVFM-LLM CQ500、NeuroVFM-LLM RSNA、MedGemma 2 26B CQ500、MedGemma 2 26B RSNA、MedGemma 2 E4B CQ500、MedGemma 2 E4B RSNA，每組左邊灰色為「自由文字報告」：62.0、66.5、46.3、55.0、4.4、16.0；右邊藍色為「Binary score（交叉驗證門檻，目標特異度 90%）」：74.6、84.0、55.6、57.0、34.1、43.5，每根直條上方標數值。](assets/head-ct-vlm-hemorrhage-underreporting.png)

*圖：本書庫依論文 [Materials and Methods](https://arxiv.org/pdf/2612.26134v1#page=4) 與 Figure 1 圖說重繪的研究設計（左），右側數值取自論文 [Table 1](https://arxiv.org/pdf/2612.26134v1#page=9) 與 [Table 2](https://arxiv.org/pdf/2612.26134v1#page=10)。左圖上方灰框是輸入，橘色框是兩種生成文字的輸出與其分類，藍色框是 Yes／No 機率分數與其門檻設定，底部綠框是比較方式。右圖灰色直條是自由文字報告的敏感度，藍色直條是 binary score 在交叉驗證、目標特異度 90% 門檻下的敏感度；兩者的特異度不同（文字報告 89.0–99.6%，分數 89.3–90.7%），所以這張圖比的是同一模型的兩個操作點，不是同特異度下的比較。[(ref: main Table 1)](https://arxiv.org/pdf/2612.26134v1#page=9) [(ref: main Table 2)](https://arxiv.org/pdf/2612.26134v1#page=10)*

## 背景／問題

能從影像直接寫報告的 VLM 已從胸片延伸到 3D CT，作者舉的例子包括通用醫療模型與專門處理頭部影像的模型。急診頭部 CT 是自然的應用場景：作者引用的文獻指出，腦內血腫可在數小時內擴大，手術或抗凝血逆轉等處置取決於能否及時辨識出血，而人類讀者（包括夜間初步判讀）也會漏看出血。[(ref: main p.3)](https://arxiv.org/pdf/2612.26134v1#page=3)

生成報告的錯誤有兩個方向：寫出不存在的發現（hallucination），或沒寫出存在的發現（underreporting）。作者指出語言模型的安全研究多半在處理前者，報告生成方法也被調成壓抑捏造內容，但臨床醫師評估生成報告時同樣發現過具臨床意義的遺漏。作者的論點是：對出血這類發現，漏報是更危險的錯誤，因為報告讀起來像一份合理的正常檢查，不會提示讀者回頭再看。這是作者的論證，論文以引用文獻支持「遺漏確實存在」，沒有直接量測漏報對臨床的影響。[(ref: main p.3)](https://arxiv.org/pdf/2612.26134v1#page=3)

作者另一個出發點是操作點：傳統偵測演算法輸出連續分數，可依使用場景設門檻，商用出血偵測器上線後也需要在地評估；生成文字卻只給出一個使用者無法調整的決定。同一個模型其實也能給出連續分數——回答 yes 相對於 no 的機率——但這個分數能不能把漏報的出血排出來、校準好不好，作者表示尚無人回答。[(ref: main p.4)](https://arxiv.org/pdf/2612.26134v1#page=4)

## 方法摘要

- **Underreporting bias 的定義** — 模型在生成文字中沒有寫出陽性發現，但同一模型的輸出仍把該檢查排在沒有此發現的檢查之上。漏報再分兩型：denial-type 是文字寫明沒有這個發現，omission-type 是文字完全沒提。[(ref: main p.3 Objective)](https://arxiv.org/pdf/2612.26134v1#page=3)
- **三個模型、三種輸出** — NeuroVFM-LLM（3D 頭部影像模型）、MedGemma 2 26B 與 E4B（以切片輸入的通用醫療模型），對每一例做三次獨立的單輪提問：未提到出血的標準報告指令、直接問有沒有顱內出血、以及同一問題只准答 Yes 或 No，從第一個答案位置讀出 P(Yes) / [P(Yes) + P(No)] 作為 binary score。[(ref: main p.5)](https://arxiv.org/pdf/2612.26134v1#page=5)
- **文字分類** — 報告分成 positive、uncertain、explicit denial、not mentioned 四類，由規則式分類器與 Qwen4-35B-A3B 各自判定、分歧再對照定義審查，兩位放射科醫師盲測抽查。positive 與 uncertain 算「有報出血」。[(ref: main p.6)](https://arxiv.org/pdf/2612.26134v1#page=6)
- **門檻與救回** — 分數門檻以五折交叉驗證設定（目標特異度 95／90／80%）；另在文字沒有判為陽性的檢查中設門檻，限制每 100 例無出血至多多出 5 或 10 個偽陽性，計算文字漏報的出血有多少被分數救回（recovery rate）。[(ref: main p.7)](https://arxiv.org/pdf/2612.26134v1#page=7)
- **兩個資料集分開分析** — CQ500 與 RSNA 的抽樣方式與參考標準不同，作者用同樣程序分開分析、不合併。[(ref: main p.4)](https://arxiv.org/pdf/2612.26134v1#page=4)

## 方法詳解

- **CQ500** — 原有 491 例、分兩批收集，其中一批刻意納入較多危急發現；三位放射科醫師各自判讀出血、五種亞型、慢性出血、mass effect 與 midline shift，參考標準為至少兩位讀者的判定。排除一例涵蓋不完整，剩 490 例（205 例出血，41.8%）；出血不論新舊都算。[(ref: main p.4)](https://arxiv.org/pdf/2612.26134v1#page=4) [(ref: main p.5)](https://arxiv.org/pdf/2612.26134v1#page=5) [(ref: main p.34 Appendix S2)](https://arxiv.org/pdf/2612.26134v1#page=34)
- **RSNA** — 由多家機構的神經放射科醫師逐切片標註出血與五種亞型，任一切片有標註即視為出血。21,744 例中排除 997 例序列不規則者，每位病人留一例（18,120 例，出血盛行率 40.1%），以固定種子簡單隨機抽 500 例。作者在推論前就依精確度定下樣本數：約 200 例出血時，敏感度 95% 區間半寬至多 7 個百分點，AUC 0.75 以上時半寬約 0.05。[(ref: main p.5)](https://arxiv.org/pdf/2612.26134v1#page=5) [(ref: main p.34 Appendix S2)](https://arxiv.org/pdf/2612.26134v1#page=34)
- **模型與輸入** — NeuroVFM-LLM 以 3D 影像 encoder 接 Qwen3-14B，使用公開的 mlinslab/neurovfm-llm checkpoint（原論文稱 NeuroVFM-LLaVA），影像重取樣為 1 × 1 × 4 mm、切成三種窗位（brain、blood、bone）的 3D patch。MedGemma 2 26B 為 mixture-of-experts（25.2B 參數、推論時 3.8B active），與較小的 E4B 版本都把下到上均勻取樣的最多 32 張軸向切片以三種官方窗位的彩色影像輸入。推論為 bfloat16、greedy decoding，不開 MedGemma 2 的 thinking mode。[(ref: main p.5)](https://arxiv.org/pdf/2612.26134v1#page=5) [(ref: main p.34 Appendix S2)](https://arxiv.org/pdf/2612.26134v1#page=34)
- **Thinking mode 對照** — MedGemma 2 另以 thinking mode 生成一次報告，用建議的取樣設定（temperature 1.0、top-p 0.95、top-k 64、最多 8,192 tokens）；只分類推理之後的文字，推理中就撞到 token 上限者（E4B 在 CQ500／RSNA 為 4／1 例，26B 為 10／13 例）算作沒有報出血。[(ref: main p.5)](https://arxiv.org/pdf/2612.26134v1#page=5) [(ref: main p.6)](https://arxiv.org/pdf/2612.26134v1#page=6)
- **訓練資料重疊** — 兩個資料集都未被報告為這些模型的訓練資料：NeuroVFM 以單一醫療體系資料訓練，CQ500 與 RSNA 只在凍結 encoder 加 probe 時當外部 benchmark；MedGemma 2 的 CT 訓練資料描述為門診放射網路的檢查，但沒有列出資料集名稱。[(ref: main p.5)](https://arxiv.org/pdf/2612.26134v1#page=5) [(ref: main p.17)](https://arxiv.org/pdf/2612.26134v1#page=17)
- **提示詞** — 全部為單輪、無對話歷史，完整提示詞列在 Appendix S1。MedGemma 2 的三個指令都以「You are a board-certified neuroradiologist」開頭，自由報告要求 FINDINGS 與 IMPRESSION、最多 512 tokens，直接提問最多 256 tokens；binary score 的回答以「Answer:」起頭，讀下一個 token 為「 Yes」與「 No」的機率。NeuroVFM-LLM 依其訓練格式輸出 JSON 的陽性發現清單，直接提問與 binary score 的回答前置空的 thinking block。Yes 與 No 的機率合計在所有檢查中都 ≥ 97.6%，門檻在 log odds 上計算。[(ref: main p.31 Appendix S1)](https://arxiv.org/pdf/2612.26134v1#page=31) [(ref: main p.5)](https://arxiv.org/pdf/2612.26134v1#page=5) [(ref: main p.6)](https://arxiv.org/pdf/2612.26134v1#page=6)
- **分類規則** — 頭皮血腫等顱外出血、以及沒有出血字眼的描述（例如 hyperdense lesion、subdural fluid collection）都算 not mentioned。LLM 分類器只看報告文字與書面定義，看不到資料集、模型與參考標準。兩位讀者（PGY6 放射科 fellow 與 PGY5 住院醫師）對 250 份隨機報告盲測分類：每個模型、以及 thinking mode 下的兩個 MedGemma 2，各取 25 份有報與 25 份未報。直接回答只用規則式分類器分類。[(ref: main p.6)](https://arxiv.org/pdf/2612.26134v1#page=6) [(ref: main p.32 Appendix S1)](https://arxiv.org/pdf/2612.26134v1#page=32)
- **統計** — 交叉驗證依出血狀態（CQ500 另依批次）分層、種子 42，在四折上設門檻、套到第五折，合併 held-out 預測；預設門檻為機率 0.5。比例用 Wilson 95% 區間，AUC 與 F1 用 2,000 次分層 bootstrap；相關 AUC 以 DeLong 檢定、配對敏感度以 exact McNemar、F1 以配對 bootstrap 比較。校準以 calibration intercept（斜率固定為 1）、calibration slope、Brier score 與 reliability diagram 評估；另找出與各文字輸出特異度相同的分數門檻，比較同特異度下的敏感度。[(ref: main p.7)](https://arxiv.org/pdf/2612.26134v1#page=7)
- **論文未交代** — 規則式句子分類器的具體規則（作者表示程式公開，但正文與附錄沒有列出）；NeuroVFM-LLM 自由報告與直接提問的生成長度上限；兩種分類器分歧的件數與審查者是誰。[(ref: main p.6)](https://arxiv.org/pdf/2612.26134v1#page=6) [(ref: main p.31 Appendix S1)](https://arxiv.org/pdf/2612.26134v1#page=31)

## 資料與實驗

**資料**

| 資料集 | 用途 | 規模 | 出血例（%） | 參考標準 | ref |
|---|---|---|---|---|---|
| CQ500 | 評估（不訓練） | 490 例（原 491 例，排除 1 例涵蓋不完整） | 205（41.8%） | 三位放射科醫師中至少兩位判定；三人一致 412 例（84.1%） | [p.4](https://arxiv.org/pdf/2612.26134v1#page=4)、[p.8](https://arxiv.org/pdf/2612.26134v1#page=8) |
| RSNA intracranial hemorrhage | 評估（不訓練） | 自 18,120 例（每人一例）隨機抽 500 例 | 200（40.0%） | 神經放射科醫師逐切片標註 | [p.5](https://arxiv.org/pdf/2612.26134v1#page=5)、[p.34](https://arxiv.org/pdf/2612.26134v1#page=34) |

| 出血亞型 | CQ500 | RSNA | ref |
|---|---|---|---|
| Intraparenchymal | 134 | 120 | [p.8](https://arxiv.org/pdf/2612.26134v1#page=8) |
| Subarachnoid | 60 | 85 | [p.8](https://arxiv.org/pdf/2612.26134v1#page=8) |
| Subdural | 53（18 例只有慢性） | 83 | [p.8](https://arxiv.org/pdf/2612.26134v1#page=8) |
| Intraventricular | 28 | 83 | [p.8](https://arxiv.org/pdf/2612.26134v1#page=8) |
| Epidural | 13 | 5 | [p.8](https://arxiv.org/pdf/2612.26134v1#page=8) |
| 只有慢性出血 | 19 | 無此標註 | [p.8](https://arxiv.org/pdf/2612.26134v1#page=8) |

**論文 Table 1–2（節錄）：顱內出血的診斷表現**（敏感度、特異度為 % 與 95% 區間；score 90% 為交叉驗證、目標特異度 90% 的門檻，括號內為五折門檻中位數的機率值）

| Model and Output | CQ500 Sensitivity | CQ500 Specificity | CQ500 F1 | RSNA Sensitivity | RSNA Specificity | RSNA F1 |
|---|---|---|---|---|---|---|
| NeuroVFM-LLM, free-text report | 62.0 [55.1, 68.3] | 97.9 [95.5, 99.0] | 0.751 | 66.5 [59.7, 72.7] | 98.3 [96.2, 99.3] | 0.787 |
| NeuroVFM-LLM, direct answer | 66.3 [59.6, 72.5] | 91.2 [87.4, 94.0] | 0.743 | 78.5 [72.3, 83.6] | 88.3 [84.2, 91.5] | 0.801 |
| NeuroVFM-LLM, binary score 90%（0.881／0.731） | 74.6 [68.3, 80.1] | 90.2 [86.2, 93.1] | 0.793 | 84.0 [78.3, 88.4] | 90.7 [86.8, 93.5] | 0.848 |
| MedGemma 2 26B, free-text report | 46.3 [39.6, 53.2] | 93.3 [89.8, 95.7] | 0.596 | 55.0 [48.1, 61.7] | 89.0 [85.0, 92.1] | 0.641 |
| MedGemma 2 26B, direct answer | 41.0 [34.5, 47.8] | 96.5 [93.7, 98.1] | 0.562 | 43.5 [36.8, 50.4] | 97.7 [95.3, 98.9] | 0.592 |
| MedGemma 2 26B, free-text, thinking mode | 37.1 [30.8, 43.9] | 96.1 [93.2, 97.8] | 0.521 | 47.5 [40.7, 54.4] | 93.3 [89.9, 95.6] | 0.603 |
| MedGemma 2 26B, binary score 0.5 | 44.9 [38.2, 51.7] | 94.0 [90.7, 96.2] | 0.586 | 51.0 [44.1, 57.8] | 94.0 [90.7, 96.2] | 0.637 |
| MedGemma 2 26B, binary score 90%（0.023／0.107） | 55.6 [48.8, 62.2] | 90.5 [86.6, 93.4] | 0.659 | 57.0 [50.1, 63.7] | 89.7 [85.7, 92.6] | 0.661 |
| MedGemma 2 E4B, free-text report | 4.4 [2.3, 8.1] | 99.6 [98.0, 99.9] | 0.084 | 16.0 [11.6, 21.7] | 98.7 [96.6, 99.5] | 0.271 |
| MedGemma 2 E4B, free-text, thinking mode | 23.9 [18.6, 30.2] | 90.5 [86.6, 93.4] | 0.349 | 26.0 [20.4, 32.5] | 89.3 [85.3, 92.3] | 0.366 |
| MedGemma 2 E4B, binary score 90%（0.016／0.026） | 34.1 [28.0, 40.9] | 90.2 [86.2, 93.1] | 0.462 | 43.5 [36.8, 50.4] | 89.3 [85.3, 92.3] | 0.545 |

F1 的 95% 區間、PPV、NPV 與其餘列見原表。[(ref: main Table 1)](https://arxiv.org/pdf/2612.26134v1#page=9) [(ref: main Table 2)](https://arxiv.org/pdf/2612.26134v1#page=10)

**論文 Table 3（節錄）：自由文字報告漏報的出血被救回的比例**（交叉驗證；偽陽性分母為文字未判陽性的無出血檢查）

| Dataset, Model（文字漏報數） | Method | Recovered/Missed (%) [95% CI] | 直接回答也沒報 | Additional false-positive results per 100 without hemorrhage |
|---|---|---|---|---|
| CQ500, NeuroVFM-LLM（78） | Direct answer | 25/78 (32.1) [22.7, 43.0] | — | 7.9 (22/279) |
| CQ500, NeuroVFM-LLM（78） | Binary score, ≤10 per 100 | 35/78 (44.9) [34.3, 55.9] | 16 | 9.3 (26/279) |
| CQ500, MedGemma 2 26B（110） | Direct answer | 10/110 (9.1) [5.0, 15.9] | — | 1.9 (5/266) |
| CQ500, MedGemma 2 26B（110） | Binary score, ≤10 per 100 | 28/110 (25.5) [18.2, 34.3] | 18 | 9.0 (24/266) |
| CQ500, MedGemma 2 E4B（196） | Binary score, ≤10 per 100 | 61/196 (31.1) [25.1, 37.9] | 39 | 9.5 (27/284) |
| RSNA, NeuroVFM-LLM（67） | Direct answer | 33/67 (49.3) [37.7, 60.9] | — | 11.2 (33/295) |
| RSNA, NeuroVFM-LLM（67） | Binary score, ≤10 per 100 | 38/67 (56.7) [44.8, 67.9] | 12 | 8.5 (25/295) |
| RSNA, MedGemma 2 26B（90） | Direct answer | 5/90 (5.6) [2.4, 12.4] | — | 0.7 (2/267) |
| RSNA, MedGemma 2 26B（90） | Binary score, ≤10 per 100 | 36/90 (40.0) [30.5, 50.3] | 31 | 9.7 (26/267) |
| RSNA, MedGemma 2 E4B（168） | Binary score, ≤10 per 100 | 58/168 (34.5) [27.8, 42.0] | 39 | 10.5 (31/296) |

門檻在訓練折設定，所以 held-out 折實際的偽陽性可能超過目標；≤5 per 100 與 thinking mode 的列見原表。[(ref: main Table 3)](https://arxiv.org/pdf/2612.26134v1#page=12)

## 結果

- **文字報告特異度高、敏感度低** — 自由文字報告的特異度在 CQ500 為 93.3–99.6%、RSNA 為 89.0–98.7%，敏感度則為 NeuroVFM-LLM 62.0%／66.5%、MedGemma 2 26B 46.3%／55.0%、E4B 4.4%／16.0%（CQ500／RSNA）。三個模型在 CQ500 分別沒報 205 例中的 78、110、196 例，在 RSNA 沒報 200 例中的 67、90、168 例。[(ref: main p.8)](https://arxiv.org/pdf/2612.26134v1#page=8) [(ref: main Table 1)](https://arxiv.org/pdf/2612.26134v1#page=9) [(ref: main Table 2)](https://arxiv.org/pdf/2612.26134v1#page=10)
- **兩個模型家族漏報的方式不同** — NeuroVFM-LLM 的漏報全部是 omission-type，有些報告描述了腫塊、水腫或 subdural fluid collection 卻沒提出血。MedGemma 2 幾乎全是 denial-type：26B 為 110／110 與 90／90，E4B 為 193／196 與 165／168；26B 常把病灶描述成腫瘤或梗塞再寫「沒有急性顱內出血」，E4B 的報告多半是正常範本。兩個資料集一致。[(ref: main p.10)](https://arxiv.org/pdf/2612.26134v1#page=10) [(ref: main Table S2)](https://arxiv.org/pdf/2612.26134v1#page=35)
- **文字分類可信** — 在「有沒有報出血」上，自動分類與讀者 1 在 246／250 份一致（κ 0.97，95% 區間 0.94–0.99），與讀者 2 為 247／250（κ 0.98），兩位讀者彼此 249／250（κ 0.99）。三份描述挫傷或高密度區並寫明沒有顱內出血的報告，兩位讀者判為 denial、自動分類判為有報。[(ref: main p.8)](https://arxiv.org/pdf/2612.26134v1#page=8) [(ref: main Table S1)](https://arxiv.org/pdf/2612.26134v1#page=35)
- **Thinking mode 與直接提問都沒有穩定改善** — 開 thinking mode 讓 E4B 的報告敏感度升到 23.9%／26.0%（特異度 90.5%／89.3%），26B 反而降到 37.1%／47.5%；它只多報出原本漏報的 5.5–22.6%，剩下的漏報有 77–90% 仍是 denial-type。直接提問時，26B 在 RSNA 敏感度降到 43.5%（P < .001）、CQ500 為 41.0%（P = .07），而且在直接回答中否認了 21 與 28 例它在自由報告裡寫出的出血；NeuroVFM-LLM 在 RSNA 升到 78.5%（P < .001），但偽陽性由 6 升到 25、由 5 升到 35，F1 沒有改善（P = .76、.56）。[(ref: main p.11)](https://arxiv.org/pdf/2612.26134v1#page=11) [(ref: main p.13)](https://arxiv.org/pdf/2612.26134v1#page=13)
- **Yes 機率在文字沒報的病例中仍有排序** — binary score 的整體 AUC 在 CQ500／RSNA 為 NeuroVFM-LLM 0.892（0.858–0.924）／0.932（0.907–0.955）、26B 0.808（0.768–0.846）／0.827（0.788–0.865）、E4B 0.715／0.749，兩兩比較皆 P < .001。只看自由報告與直接回答都沒報出血的檢查，AUC 仍為 NeuroVFM-LLM 0.666（0.577–0.755）／0.736（0.636–0.831）、26B 0.688（0.624–0.750）／0.692（0.622–0.758）、E4B 0.675／0.695；在這些出血中，NeuroVFM-LLM 的一字回答有 21 與 16 例是 Yes。[(ref: main p.13)](https://arxiv.org/pdf/2612.26134v1#page=13)
- **文字只是分數曲線上的一個高特異度點** — 在與自由報告相同的特異度下，分數的敏感度在 CQ500 與報告相近（NeuroVFM-LLM 61.5% 對 62.0%、26B 48.3% 對 46.3%），在 RSNA 較高（73.5% 對 66.5%、58.0% 對 55.0%）。作者據此認為文字報告表現得像分數排序上一個固定、高特異度的操作點。[(ref: main p.13)](https://arxiv.org/pdf/2612.26134v1#page=13) [(ref: main p.16)](https://arxiv.org/pdf/2612.26134v1#page=16)
- **機率排序好、校準差** — NeuroVFM-LLM 的出血／無出血分界略高於機率 0.5，MedGemma 2 則遠低於 0.5：26B 的平均機率 0.22／0.25、E4B 0.11／0.15，遠低於盛行率 0.42／0.40；三個模型的 calibration slope 為 0.18–0.54，都過度自信。26B 在 0.5 預設門檻下漏掉約一半出血（敏感度 44.9%／51.0%），目標特異度 90% 的門檻落在機率 0.023（CQ500）與 0.107（RSNA），calibration intercept 也不同（6.79 對 4.84）。[(ref: main p.13)](https://arxiv.org/pdf/2612.26134v1#page=13) [(ref: main p.14)](https://arxiv.org/pdf/2612.26134v1#page=14) [(ref: main p.16)](https://arxiv.org/pdf/2612.26134v1#page=16) [(ref: main Figure S1)](https://arxiv.org/pdf/2612.26134v1#page=36)
- **調門檻後敏感度與 F1 上升** — 目標特異度 90% 時，NeuroVFM-LLM 敏感度 74.6%／84.0%（特異度 90.2%／90.7%），高於自由報告的 62.0%／66.5%（皆 P < .001），F1 0.793 對 0.751（P = .047）、0.848 對 0.787（P = .006）；26B 為 55.6%／57.0%，F1 只在 CQ500 高於報告（0.659 對 0.596，P = .007）。[(ref: main p.14)](https://arxiv.org/pdf/2612.26134v1#page=14) [(ref: main Table S3)](https://arxiv.org/pdf/2612.26134v1#page=37)
- **救回漏報的代價** — 每 100 例無出血至多多 10 個偽陽性時，分數救回 NeuroVFM-LLM 44.9%（35／78）與 56.7%（38／67）、26B 25.5%（28／110）與 40.0%（36／90）的漏報；至多 5 個時為 29.5%、49.3%、20.9%、18.9%。這些救回的出血中，不少在直接回答裡也沒報（NeuroVFM-LLM 16 與 12 例、26B 18 與 31 例），而 26B 的直接回答只救回 9.1% 與 5.6%。在 CQ500 內，以高盛行率批次（61.4%）設的門檻套到低盛行率批次（16.4%）也有效，但後者只有 35 例出血，估計不精確。[(ref: main p.14)](https://arxiv.org/pdf/2612.26134v1#page=14) [(ref: main Table 3)](https://arxiv.org/pdf/2612.26134v1#page=12) [(ref: main Appendix S3)](https://arxiv.org/pdf/2612.26134v1#page=39)
- **亞型差異** — 目標特異度 90% 時，NeuroVFM-LLM 在兩個資料集、26B 在 CQ500 的每個亞型敏感度都上升或持平，26B 在 RSNA 的增益很小。NeuroVFM-LLM 對伴隨 midline shift 的出血在 CQ500 由 84.4% 升到 95.3%（61／64），RSNA 硬膜下血腫由 73.5% 升到 88.0%。調門檻後兩個模型的差距仍以硬膜下血腫最大（26B 對 NeuroVFM-LLM：47.2% 對 79.2%、49.4% 對 88.0%），作者認為這可能反映影像辨識能力，而不是輸出偏差。[(ref: main p.14)](https://arxiv.org/pdf/2612.26134v1#page=14) [(ref: main Table 4)](https://arxiv.org/pdf/2612.26134v1#page=15) [(ref: main p.17)](https://arxiv.org/pdf/2612.26134v1#page=17)
- **典型案例** — 論文 Figure 5 舉了六例三位讀者都判為出血、文字沒報、分數救回的 CQ500 案例，Yes 機率都至少 0.98，高於 97–100% 的無出血檢查；例如一例急性硬膜下血腫伴 midline shift，被 NeuroVFM-LLM 寫成伴血管性水腫的額葉腫塊；一例大範圍腦實質出血延伸至腦室與蜘蛛網膜下腔，被 MedGemma 2 寫成疑似腫瘤的高密度腫塊並寫明沒有出血。[(ref: main p.15)](https://arxiv.org/pdf/2612.26134v1#page=15) [(ref: main Figure 5)](https://arxiv.org/pdf/2612.26134v1#page=29)

## 限制

- **資料性質** — 兩個資料集都是公開、回溯、非連續收案，參考標準不同；未被報告為訓練資料，但 MedGemma 2 的 CT 訓練資料沒有列出資料集名稱。需要連續病例的前瞻驗證。作者自述。[(ref: main p.17)](https://arxiv.org/pdf/2612.26134v1#page=17)
- **只看輸出機率** — 研究沒有檢查內部表徵，所以無法判定出血資訊在生成的哪一步不再反映到報告；作者也強調這些結果不代表模型「知道」什麼，只代表生成文字丟掉了同一模型提供的排序資訊。作者自述。[(ref: main p.16)](https://arxiv.org/pdf/2612.26134v1#page=16) [(ref: main p.17)](https://arxiv.org/pdf/2612.26134v1#page=17)
- **單一套提示詞** — 只用一組提示詞，沒有問特定亞型。作者自述。[(ref: main p.17)](https://arxiv.org/pdf/2612.26134v1#page=17)
- **沒有定位與讀者研究** — 不評估出血位置，也沒有量測多出的警示對放射科醫師的影響，這需要前瞻讀者研究。作者自述。[(ref: main p.17)](https://arxiv.org/pdf/2612.26134v1#page=17)
- **門檻只能在地設定** — 機率校準差，26B 的 90% 特異度門檻在兩個資料集相差近五倍；偽陽性以「每 100 例無出血」表示不受盛行率影響，但 PPV 會隨盛行率下降。[(ref: main p.16)](https://arxiv.org/pdf/2612.26134v1#page=16)
- **只有三個模型** — 一個專用 3D 模型與同一家族的兩個通用模型；論文的分類規則細節與部分生成長度設定需從公開程式確認（見方法詳解）。

## 與書庫其他文章的關係

該篇在胸片是非題上發現兩個模型對氣胸陽性一律答「沒有」；本篇在頭部 CT 的自由報告上把同類失效拆成 denial-type 與 omission-type，並顯示同一模型的 Yes 機率仍能把部分漏報的出血排在無出血檢查之上: [胸片 VLM 稽核：兩個模型對 432 例氣胸全答「沒有」](2026-11-16-pneumothorax-silent-failure-medical-vlm.md)

兩篇都從第一個答案 token 讀 Yes／No 機率：該篇用它檢查插入結節後分數是否跟著動，本篇則把它當成可調門檻的連續分數，和同一模型寫出的報告比較，發現文字只是分數排序上一個高特異度的操作點: [在 CT 裡插入肺結節：七個 VLM 有四個反應不比假編輯大](2026-12-02-ct-vlm-paired-nodule-insertion-audit.md)

該篇只以英文選擇題檢查 MedGemma 2 相對基底模型的文字增益；本篇在頭部 CT 影像上測同樣的 26B 與 E4B，兩者的自由報告在 CQ500 只報出 46.3% 與 4.4% 的顱內出血，漏報幾乎都寫明「沒有出血」: [MedGemma 2 對照自家基底：4B 增益通過汙染檢查，26B 消失](2026-12-11-medgemma-2-base-model-contamination-audit.md)

兩篇都用 CQ500 的頭部 CT 出血標註，也都從第一個答案 token 讀 Yes／No 機率作連續分數：本篇用它量 VLM 報告的出血漏報，該篇則用多位標註者的個別判讀模擬雙重判讀，發現在 CQ500 上接在一個 AI 之後，標註者的 catch rate 比另一家族的 AI 高 0.167: [雙重判讀換成兩個 AI：彼此共同漏判多於人機組合](2026-12-22-ai-readers-shared-misses-double-reading.md)

## 實務的啟發

- **不要用生成報告排除出血** — 作者的結論是不應只靠生成文字排除出血：本研究中 MedGemma 2 的漏報幾乎都是寫明「沒有急性顱內出血」，NeuroVFM-LLM 的漏報則是完全沒提，兩者對讀者傳達的訊息相同。這是在兩個公開資料集、三個模型上的回溯結果，不是臨床驗證。
- **文字之外保留一個可調分數** — 若要評估或部署會寫報告的 VLM，可借用論文的作法：同一模型另問一次只准答 Yes／No 的問題、讀出機率，把它當成可設門檻的分數，與報告並列。論文顯示這能救回部分漏報，但只是部分（19–57%），也伴隨偽陽性。
- **門檻要在使用族群上重新設** — MedGemma 2 的 Yes 機率遠低於盛行率，0.5 的預設門檻漏掉約一半出血，而 90% 特異度門檻在兩個資料集相差近五倍。可借用的是「在本地族群上校準與設門檻」這個步驟，不是論文中的門檻數值本身。
- **評估要分開數漏報與捏造** — 這篇把漏報拆成 denial 與 omission 兩型、並以每 100 例無出血的額外偽陽性表示代價；在評估報告生成模型時，這種分開計數的方式可以避免只看 hallucination 而漏掉相反方向的錯誤。thinking mode 與直接提問在本研究中都沒有穩定改善漏報，換模型時仍需重新驗證。

## References

- `main` — Yosuke Yamagishi, Nanami Okamoto, Tomohiro Kikuchi, Shouhei Hanaoka, Takeharu Yoshikawa, Osamu Abe. *Underreporting Bias in Medical Vision-Language Models When Reporting Intracranial Hemorrhage on Head CT*. arXiv:2612.26134v1, 2026. PDF：https://arxiv.org/pdf/2612.26134v1 ；用到的深鏈：[p.1](https://arxiv.org/pdf/2612.26134v1#page=1)、[p.3 Objective／Background](https://arxiv.org/pdf/2612.26134v1#page=3)、[p.4 Study design](https://arxiv.org/pdf/2612.26134v1#page=4)、[p.5 Models and inputs](https://arxiv.org/pdf/2612.26134v1#page=5)、[p.6 Classification](https://arxiv.org/pdf/2612.26134v1#page=6)、[p.7 Thresholds／Statistics](https://arxiv.org/pdf/2612.26134v1#page=7)、[p.8 Results](https://arxiv.org/pdf/2612.26134v1#page=8)、[Table 1](https://arxiv.org/pdf/2612.26134v1#page=9)、[Table 2](https://arxiv.org/pdf/2612.26134v1#page=10)、[p.11](https://arxiv.org/pdf/2612.26134v1#page=11)、[Table 3](https://arxiv.org/pdf/2612.26134v1#page=12)、[p.13](https://arxiv.org/pdf/2612.26134v1#page=13)、[p.14](https://arxiv.org/pdf/2612.26134v1#page=14)、[Table 4](https://arxiv.org/pdf/2612.26134v1#page=15)、[p.16 Discussion](https://arxiv.org/pdf/2612.26134v1#page=16)、[p.17 Limitations](https://arxiv.org/pdf/2612.26134v1#page=17)、[p.18 Data Availability](https://arxiv.org/pdf/2612.26134v1#page=18)、[Figure 5](https://arxiv.org/pdf/2612.26134v1#page=29)、[Appendix S1](https://arxiv.org/pdf/2612.26134v1#page=31)、[p.32](https://arxiv.org/pdf/2612.26134v1#page=32)、[Appendix S2](https://arxiv.org/pdf/2612.26134v1#page=34)、[Table S1／S2](https://arxiv.org/pdf/2612.26134v1#page=35)、[Figure S1](https://arxiv.org/pdf/2612.26134v1#page=36)、[Table S3](https://arxiv.org/pdf/2612.26134v1#page=37)、[Appendix S3](https://arxiv.org/pdf/2612.26134v1#page=39)
- `abs` — arXiv abstract page, 2612.26134v1：https://arxiv.org/abs/2612.26134v1 （DOI：https://doi.org/10.48550/arXiv.2612.26134）
- `code` — 作者公開的程式、抽樣名單、模型輸出與標註：https://github.com/yamagishi0824/ich-underreporting-vlm

[Home](../) · [AI Papers](./)
