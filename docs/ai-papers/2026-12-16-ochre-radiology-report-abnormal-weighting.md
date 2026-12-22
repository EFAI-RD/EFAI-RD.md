---
parent: AI Papers
nav_exclude: true
title: "OCHRE：報告評分給異常發現 3 倍權重，三個醫師基準都高於 GREEN"
catalog_id: "arxiv:2612.18376"
editors:
  - "Clare"
refs:
  main:
    title: "Calibrating the weight of normal and abnormal findings in radiology report evaluation"
    url: "https://arxiv.org/html/2612.18376v1"
  abs:
    title: "arXiv abstract page: 2612.18376v1"
    url: "https://arxiv.org/abs/2612.18376v1"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# OCHRE：報告評分給異常發現 3 倍權重，三個醫師基準都高於 GREEN

## 來源

- 團隊：Lukas Buess、Tri-Thien Nguyen、Hannah Marie Schuster、Paula Andrea Perez-Toro、Tomas Arias-Vergara、Andreas Maier。論文列出的單位為 Friedrich-Alexander-Universität Erlangen-Nürnberg 的 Pattern Recognition Lab（五位作者）、University Hospital Augsburg 放射科（Hannah Marie Schuster），Paula Andrea Perez-Toro 另列 Technical University of Munich 的 Chair for AI in Healthcare and Medicine；Tri-Thien Nguyen 與 Hannah Marie Schuster 是參與標註的放射科醫師。[(ref: main title block)](https://arxiv.org/html/2612.18376v1) [(ref: main Author contributions)](https://arxiv.org/html/2612.18376v1#S4.SS12.SSSx5)
- 論文：*Calibrating the weight of normal and abnormal findings in radiology report evaluation*，arXiv:2612.18376v1（cs.CL；cs.AI），2026-12-11 提交，目前只有 v1，未列發表場合；授權為 CC BY 4.0。[(ref: abstract)](https://arxiv.org/abs/2612.18376v1)
- 識別碼：arXiv [2612.18376](https://arxiv.org/abs/2612.18376v1)；DOI [10.48550/arXiv.2612.18376](https://doi.org/10.48550/arXiv.2612.18376)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.18376v1)、[PDF v1](https://arxiv.org/pdf/2612.18376v1)。
- 程式、權重與資料：論文列出 [OCHRE 程式庫](https://github.com/lbuess/OCHRE)、Hugging Face 上的 [1.7B／4B／8B 評估器權重](https://huggingface.co/collections/lbuess/ochre)，以及 [RadEval-MF 標註、標註工具與指引](https://github.com/lbuess/OCHRE/tree/main/annotation_app)；報告原文須另依 MIMIC-CXR、CheXpert Plus、ReXGradient-160K 的條款取得，OCHRE 訓練語料因含 MIMIC 衍生報告不再散布。本文未檢視這些儲存庫的內容。[(ref: main Data availability)](https://arxiv.org/html/2612.18376v1#S4.SS12.SSSx2) [(ref: main Code availability)](https://arxiv.org/html/2612.18376v1#S4.SS12.SSSx3)
- 研究性質：完整的指標開發與驗證研究，不是 pilot。評估器實際訓練並公開，在六個既有的放射科醫師標註基準與作者新建的 RadEval-MF 上評估，主要數值附 95% bootstrap CI；但 OCHRE 與 GREEN 的差異沒有做正式的配對檢定，部分基準的 CI 重疊。訓練與大部分評估以胸片報告為主。[(ref: main §4.8)](https://arxiv.org/html/2612.18376v1#S4.SS8) [(ref: main Supplementary Table 2)](https://arxiv.org/html/2612.18376v1#Sx1.T2)
- 證據邊界：本文數值以 arXiv v1 HTML 版的正文、Table 1–2 與 Supplementary Table 1–2 為準；正文第 2 節的偏好／評分表、錯誤數表與計算成本表在 HTML 版沒有獨立錨點，引用時連到對應的 §2.2、§2.3、§2.5。Table 1 中部分信賴區間的正負號排版與點估計不一致，本文只引用 Table 1 的點估計與正文明寫的數值。

**編輯：** Clare

OCHRE 在 GREEN 的逐項分析上替每個發現加上 normal／abnormal 標籤，並依放射科醫師的品質評分把異常發現的分數權重調成正常發現的 3 倍、不再扣正常敘述的錯；在三個醫師偏好與評分基準上，它的點估計都高於 GREEN（例如 RaTE-Eval Task 2 的 τ 0.49 對 0.39），但兩者之間沒有做正式檢定。[(ref: abstract)](https://arxiv.org/abs/2612.18376v1) [(ref: main §2.2)](https://arxiv.org/html/2612.18376v1#S2.SS2)

## 流程

![左右兩個面板。左側面板標題「(a) OCHRE：在 GREEN 的輸出上加 normal／abnormal 標籤再重新計分」，六個實線圓角框排成三列兩欄，以實線箭頭依序相連：第一列灰色框「GREEN 訓練語料 80,004 對參考／候選報告＋GPT-4 分析」向右指向淺藍色框「GPT-OSS-120B 為每個 matched／false／missing finding 標 normal 或 abnormal」；淺藍色框以斜向箭頭指向第二列左側淺黃色框「全參數微調 18 個模型（270M–8B）比較用原始語料 發布的 Qwen-3 1.7B／4B／8B 以清理後 69,126 對重訓」，再向右指向淺黃色框「評估器輸出 matched abnormal M_a、normal M_n、FP_a、FN_a 與 (c)–(f) 錯誤數」；此框以斜向箭頭指向第三列左側淺綠色框「計分（equation 1）M_w = 2w·M_a + 2(1−w)·M_n，OCHRE = M_w／(M_w + E_w)，normal 敘述的錯誤不計入 E_w」，再向右指向淺綠色框「只在 RaTE-Eval Task 2 訓練集（1,486 對）上校準 w，選定 w = 0.75（abnormal 1.5、normal 0.5）」。右側面板標題「(b) 論文 Supplementary Table 1：改變 w 時的一致性（Qwen-3 8B 評估器）」，折線圖橫軸「w（abnormal 給 2w、normal 給 2(1−w)）」0.0–1.0、縱軸「與放射科醫師的一致性」0.2–0.75，四條折線：綠色圓點「RaTE-Eval Task 2 train τ（校準用）」由 w=0 的 0.34 升到 w=0.70–0.80 的 0.48、w=1 降到 0.25；藍色方塊「RaTE-Eval Task 2 test τ」由 0.37 升到 0.49、w=1 降到 0.25；橘色三角「RadPref τ_Δ」由 0.51 升到 w=0.95 的 0.67、w=1 為 0.63；紫色菱形「GreenPref accuracy」w=0 為 0.58、w=0.05–0.45 為 0.68、w=0.55–0.95 為 0.70、w=1 為 0.67。灰色虛線垂直線標在 w=0.5，旁註「w=0.5 等權重」；黑色點線垂直線標在 w=0.75，旁註「w=0.75 校準值」。](assets/ochre-abnormal-weight-calibration.png)

*圖：本書庫依論文 [Figure 1b](https://arxiv.org/html/2612.18376v1#S1.F1)、[Figure 5](https://arxiv.org/html/2612.18376v1#S4.F5)、[§4.2–§4.5](https://arxiv.org/html/2612.18376v1#S4.SS2) 重繪的流程（左），右側數值取自 [Supplementary Table 1](https://arxiv.org/html/2612.18376v1#Sx1.T1) 的 Experiment 1，未畫出信賴區間。左圖以實線箭頭表示資料流，框的底色依步驟區分：灰色為既有語料、淺藍為標籤、淺黃為訓練與輸出、淺綠為計分與校準。右圖中只有綠線（RaTE-Eval Task 2 訓練集）用於選 w，其餘三條線是同一組 w 在未參與校準的資料上的表現，作者也是以這種方式呈現（[Figure 2a](https://arxiv.org/html/2612.18376v1#S1.F2)）。*

## 背景／問題

報告生成模型的進展多半以自動指標比對生成報告與放射科醫師寫的參考報告來衡量；作者指出這些指標同時用於排行榜與當作強化學習的訓練獎勵，因此指標量到什麼，會同時影響模型怎麼被排名與怎麼被訓練。[(ref: main §1)](https://arxiv.org/html/2612.18376v1#S1)

GREEN 讓 LLM 列出兩份報告共有的發現（matched findings）並數出六類臨床顯著錯誤，分數為「matched ÷（matched＋錯誤）」，正常與異常發現一樣算。作者舉 RadJudge 的一個例子：參考報告寫「左下葉 2 cm 結節、無浸潤或積液、心臟與縱膈正常」，候選一漏掉結節但照抄兩句正常敘述，候選二只寫結節；放射科醫師偏好候選二，但 GREEN 的計分給候選一 0.67、候選二 0.33。[(ref: main §1)](https://arxiv.org/html/2612.18376v1#S1) [(ref: main Supplementary Fig. 1)](https://arxiv.org/html/2612.18376v1#Sx1.F1)

「漏掉或捏造的異常發現在臨床上比正常敘述的落差更重要」是作者的出發點，引用既有文獻支持；作者也指出，CRIMSON 乾脆排除正常發現、GREEN 則給同等權重，但兩者都沒有檢驗正常發現的權重如何影響與醫師的一致性，這正是本研究以醫師評分校準權重的理由。換言之，「該給異常發現多少權重」在論文中是被量測的對象，不是預設的事實。[(ref: main §1)](https://arxiv.org/html/2612.18376v1#S1)

## 方法摘要

- **OCHRE 評估器** — 沿用 GREEN 的六類錯誤、輸出格式與訓練配對，另外替每個 matched finding、每個臨床顯著的 false 與 missing finding 加上 normal 或 abnormal 標籤；標籤由開放權重的 GPT-OSS-120B 加到 GREEN 原有的 GPT-4 分析上，再以此微調開放權重模型。[(ref: main §4.1–§4.3)](https://arxiv.org/html/2612.18376v1#S4.SS1)
- **計分公式** — 異常 matched finding 給 2w、正常給 2(1−w)，兩者平均為 1，w = 0.5 時等同 GREEN 的等權重；正常敘述的 false／missing 錯誤不扣分。[(ref: main §4.4)](https://arxiv.org/html/2612.18376v1#S4.SS4)
- **權重校準** — 只在 RaTE-Eval Task 2 官方訓練集上，以 Kendall τ 對放射科醫師品質評分選 w，再一次只改一種錯誤權重看是否還有增益；結果是 w = 0.75、錯誤權重全維持 1。[(ref: main §2.1)](https://arxiv.org/html/2612.18376v1#S2.SS1) [(ref: main §4.5)](https://arxiv.org/html/2612.18376v1#S4.SS5)
- **RadEval-MF** — 作者新建的基準：在 RadEval 的 208 對報告上，由放射科醫師標出 324 個共有發現在兩份報告中的文字位置，並標 normal 或 abnormal，用來檢驗評估器是否找對了 matched findings。[(ref: main §4.6)](https://arxiv.org/html/2612.18376v1#S4.SS6)
- **比較** — 與 BLEU、ROUGE、BERTScore、CheXbert、RadGraph、RadCliQ-v1、RaTEScore、SRRBert、RadEval BERTScore、CREPE、GREEN、CRIMSON 比較；另以 18 個 270M–8B 模型比較評估器大小。[(ref: main §4.9)](https://arxiv.org/html/2612.18376v1#S4.SS9) [(ref: main §2.5)](https://arxiv.org/html/2612.18376v1#S2.SS5)

## 方法詳解

- **評估器輸出結構** — 保留 GREEN 的六類錯誤：(a) false finding、(b) missing finding、(c) 位置錯、(d) 嚴重度錯、(e) 不存在的前次比較、(f) 漏寫描述變化的比較。只有 matched findings 與 (a)(b) 兩類加上 normal／abnormal 標籤，(c)–(f) 維持只計數。哪些錯誤算臨床顯著沒有明確準則，是由 GREEN 訓練目標中的 GPT-4 判定、再被評估器學走。[(ref: main §4.1)](https://arxiv.org/html/2612.18376v1#S4.SS1)
- **標籤定義** — normal 為正常解剖、無疾病或明確的正常敘述；abnormal 包含病變、外傷、醫療裝置與術後變化。GPT-OSS-120B 同時看到兩份報告與該發現再給標籤，GPT-4 的原始分析不被改動；prompt 列於 Supplementary Note 1。[(ref: main §4.2)](https://arxiv.org/html/2612.18376v1#S4.SS2)
- **訓練資料** — GREEN 語料原有 80,004／10,001／10,001 對（train／validation／internal test）。清理時剔除任一報告與評估基準、RadJudge 或校準集重複（小寫、合併空白後比對）的配對，以及標籤失敗、格式錯誤、計數與清單不符的配對，得到 69,126 與 8,685 對訓練與驗證資料；內部測試結果仍用原始 10,001 對，以便跨模型比較。[(ref: main §4.2)](https://arxiv.org/html/2612.18376v1#S4.SS2)
- **微調設定** — 以 Axolotl v0.12.2 全參數微調，只對目標分析計算 loss；AdamW、峰值學習率 2×10⁻⁵、5% 線性 warm-up 加 cosine decay、weight decay 0.1、有效 batch 2,048、最多 10 個 epoch、最大長度 2,048 tokens、bfloat16，每 25 步驗證並取驗證 loss 最低的 checkpoint。每個模型每份語料只訓練一次。推論用 greedy decoding、最多 2,048 個新 token，關閉 Qwen-3 的 thinking mode。[(ref: main §4.3)](https://arxiv.org/html/2612.18376v1#S4.SS3)
- **模型選擇** — 18 個模型的比較用原始語料，依與訓練目標的一致性選出 Qwen-3，這一步沒有用到放射科醫師基準；發布的 Qwen-3 1.7B、4B、8B 以相同設定在清理後語料上重訓，正文的 OCHRE 指 8B 版本。[(ref: main §4.3)](https://arxiv.org/html/2612.18376v1#S4.SS3)
- **計分** — OCHRE = M_w ／（M_w＋E_w），M_w = 2w·M_a＋2(1−w)·M_n，E_w = α_FP·FP_a＋α_FN·FN_a＋γ(E_c＋E_d)＋δ(E_e＋E_f)。校準後即 M = 1.5·M_a＋0.5·M_n、錯誤權重全為 1。把 abnormal 計數加總到整個資料集，另可得 OCHRE-P、OCHRE-R、OCHRE-F1（類似 micro-averaged 的精確率、召回率與 F1），只描述異常發現，不含位置、嚴重度與比較錯誤。[(ref: main §4.4)](https://arxiv.org/html/2612.18376v1#S4.SS4)
- **校準步驟** — Experiment 1 以 0.05 為間隔掃 w = 0 到 1（錯誤權重為 1）；Experiment 2 固定 w，把 α_FP、α_FN、γ、δ 各自在 {0, ¼, ½, 1, 2, 4} 中變動、其他維持 1。GreenPref、RadPref 與 RaTE-Eval Task 2 測試集不參與校準；同一組權重直接套用到 4B 與 1.7B 評估器。[(ref: main §4.5)](https://arxiv.org/html/2612.18376v1#S4.SS5)
- **RadEval-MF 標註** — 每對由兩位放射科醫師之一標註（9 年經驗的專科醫師 99 對、5 年經驗者 109 對），只看兩份報告與由前者撰寫的指引，分兩階段：先標共有發現在兩份報告中的字元位置（可為多段、不需同字），再在位置固定後標 normal／abnormal。指引規定單側候選敘述可對上雙側參考、反之不行；裝置位置有臨床意義的改變不算 match；「無某發現」只有在參考報告明寫時才算 match。裝置、管路與植入物一律標 abnormal，邊界性發現、吸氣不足造成的發現與退化性骨變化標 normal。[(ref: main §4.6)](https://arxiv.org/html/2612.18376v1#S4.SS6)
- **評估量測** — GreenPref 用 pairwise accuracy（平手給半分），RadPref 用分數差與評分差之間的 Kendall τ_Δ，RaTE-Eval Task 2 用與品質評分的 Kendall τ；Mean rank 以未四捨五入的分數、三個基準等權平均。錯誤標註基準報 Kendall τ、總錯誤數 MAE 與各類精確計數準確率。RadEval-MF 的逐項比對先由 GPT-OSS-120B 把評估器的 matched findings 與醫師標註一對一對齊。CI 為 1,000 次重抽的 percentile bootstrap，ReXVal 以 study、RadEval 與 RaTE-Eval 以參考報告為單位重抽，以保留同一參考的候選之間的相依性。[(ref: main §4.8)](https://arxiv.org/html/2612.18376v1#S4.SS8)
- **CRIMSON 的執行方式** — CRIMSON 以其釋出的 MedGemma 4B 模型在本地執行，而不是原始設定的 GPT-5.2 API，因此本文所有 CRIMSON 數值都指這個開放權重版本。[(ref: main §4.9)](https://arxiv.org/html/2612.18376v1#S4.SS9)
- **論文未交代** — OCHRE 與 GREEN、CRIMSON 之間的差異沒有配對檢定或多重比較校正，Supplementary Table 2 明寫差異未經正式檢定；每個評估器只訓練一次，沒有 seed 間變異；臨床顯著與否沒有明確準則，完全沿用 GPT-4 的判定；RadEval-MF 每對只有一位放射科醫師標註，無法量測醫師間一致性，兩位標註者也是共同作者。[(ref: main §4.3)](https://arxiv.org/html/2612.18376v1#S4.SS3) [(ref: main §4.11)](https://arxiv.org/html/2612.18376v1#S4.SS11) [(ref: main §3)](https://arxiv.org/html/2612.18376v1#S3)

## 資料與實驗

**資料**

| 資料 | 用途 | 規模與內容 | ref |
|---|---|---|---|
| GREEN 訓練語料 | 訓練目標 | 80,004／10,001／10,001 對參考／候選報告與 GPT-4 分析；清理後訓練 69,126、驗證 8,685 對 | [§4.2](https://arxiv.org/html/2612.18376v1#S4.SS2) |
| RaTE-Eval Task 2 訓練集 | 校準 w 與錯誤權重 | 1,486 對，放射科醫師品質評分 | [§4.5](https://arxiv.org/html/2612.18376v1#S4.SS5) |
| GreenPref | 偏好 | 52 對，兩位放射科醫師 | [§4.7](https://arxiv.org/html/2612.18376v1#S4.SS7) |
| RadPref | 偏好 | 100 對，三位放射科醫師 | [§4.7](https://arxiv.org/html/2612.18376v1#S4.SS7) |
| RaTE-Eval Task 2 測試集 | 品質評分 | 370 對，以 CT、MRI 與超音波報告為主（CT 126、MRI 125、超音波 76、X 光 43） | [§4.7](https://arxiv.org/html/2612.18376v1#S4.SS7) [Supp. Table 2](https://arxiv.org/html/2612.18376v1#Sx1.T2) |
| ReXVal | 錯誤數 | 200 對，六位放射科醫師錯誤數平均 | [§4.7](https://arxiv.org/html/2612.18376v1#S4.SS7) |
| RadEval | 錯誤數 | 624 對，每份參考由兩位放射科醫師之一標註 | [§4.7](https://arxiv.org/html/2612.18376v1#S4.SS7) |
| RaTE-Eval Task 1 測試集 | 正規化錯誤分數 | 441 組句子對，錯誤數除以可能錯誤數 | [§4.7](https://arxiv.org/html/2612.18376v1#S4.SS7) |
| RadEval-MF（本研究新建） | matched findings | 208 對（findings 148、impression 60），324 個共有發現（normal 156、abnormal 168），158 對有 match、50 對沒有 | [§4.6](https://arxiv.org/html/2612.18376v1#S4.SS6) |

**實驗：與醫師偏好及評分的一致性（節錄自論文 §2.2 的表，括號為 95% bootstrap CI）**

| Metric | GreenPref acc ↑ | RadPref τ_Δ ↑ | RaTE2 τ ↑ | Mean rank ↓ |
|---|---|---|---|---|
| BLEU | 0.53 [0.45, 0.61] | 0.44 [0.33, 0.55] | 0.28 [0.20, 0.35] | 11.7 |
| ROUGE | 0.69 [0.58, 0.81] | 0.47 [0.36, 0.56] | 0.40 [0.33, 0.46] | 5.7 |
| BERTScore | 0.60 [0.46, 0.73] | 0.47 [0.36, 0.57] | 0.47 [0.41, 0.53] | 7.5 |
| RadCliQ-v1 | 0.61 [0.46, 0.74] | 0.55 [0.45, 0.63] | 0.49 [0.42, 0.55] | 4.0 |
| RaTEScore | 0.61 [0.48, 0.73] | 0.53 [0.41, 0.62] | 0.46 [0.39, 0.52] | 5.3 |
| CREPE | 0.62 [0.49, 0.75] | 0.51 [0.42, 0.59] | 0.28 [0.20, 0.36] | 7.2 |
| GREEN | 0.62 [0.50, 0.74] | 0.59 [0.51, 0.67] | 0.39 [0.32, 0.47] | 4.2 |
| CRIMSON（MedGemma 4B） | 0.59 [0.45, 0.70] | 0.66 [0.59, 0.74] | 0.25 [0.18, 0.32] | 7.3 |
| **OCHRE（Qwen-3 8B）** | **0.70 [0.59, 0.81]** | 0.65 [0.57, 0.72] | 0.49 [0.43, 0.55] | **1.3** |
| OCHRE，GREEN scoring（消融） | 0.66 [0.55, 0.78] | 0.61 [0.53, 0.68] | 0.49 [0.43, 0.55] | – |
| Qwen-3 4B（消融） | 0.65 [0.53, 0.77] | 0.61 [0.53, 0.69] | 0.46 [0.40, 0.52] | – |
| Qwen-3 1.7B（消融） | 0.61 [0.48, 0.72] | 0.64 [0.56, 0.72] | 0.52 [0.46, 0.57] | – |

資料來源：論文 [§2.2](https://arxiv.org/html/2612.18376v1#S2.SS2) 的偏好與評分表；原表另有 CheXbert、RadGraph、SRRBert、RadEval BERTScore 四列，此處省略。Mean rank 只排名每種指標的一個主要設定，消融列不參與排名。

**實驗：錯誤數一致性（節錄自論文 §2.3 的表；MAE ± s.d.，(a) false、(b) missing 為四捨五入後的精確計數準確率）**

| 基準 | Metric | 臨床顯著錯誤總數 MAE ↓ | (a) acc ↑ | (b) acc ↑ |
|---|---|---|---|---|
| ReXVal（200 對） | GREEN | 0.84 ± 0.99 | 0.70 | 0.61 |
| ReXVal（200 對） | OCHRE | 0.88 ± 1.00 | 0.69 | 0.62 |
| RadEval（624 對） | GREEN | 1.96 ± 1.67 | 0.37 | 0.38 |
| RadEval（624 對） | OCHRE | 1.56 ± 1.43 | 0.60 | 0.44 |

資料來源：論文 [§2.3](https://arxiv.org/html/2612.18376v1#S2.SS3) 的錯誤數表；OCHRE 的錯誤數不含正常敘述的錯誤。

**實驗：RadEval-MF 上的 matched findings（論文 [Table 2](https://arxiv.org/html/2612.18376v1#S2.T2)）**

| Model | 總數 MAE ↓ | 總數 Acc. ↑ | Identification F1 ↑ | Class. macro-F1 ↑ | End-to-end F1 ↑ |
|---|---|---|---|---|---|
| GREEN | 0.68 ± 0.75 | 0.47 | 0.67 [0.63, 0.71] | NA | NA |
| OCHRE | 0.68 ± 0.72 | 0.46 | 0.67 [0.63, 0.71] | 0.97 | 0.65 [0.61, 0.70] |
| Qwen-3 4B | 0.70 ± 0.73 | 0.46 | 0.69 [0.64, 0.72] | 0.97 | 0.66 [0.62, 0.70] |
| Qwen-3 1.7B | 0.64 ± 0.71 | 0.49 | 0.70 [0.66, 0.74] | 0.96 | 0.68 [0.64, 0.71] |

## 結果

- **權重校準** — 在校準用的 RaTE-Eval Task 2 訓練集上，τ 由等權重（w = 0.5）的 0.45 升到 w = 0.75 的 0.48，w 在 0.6–0.8 之間差異不大；完全不給正常發現分數（w = 1）時跌到 0.25。未參與校準的測試集呈現相同形狀：0.47 → 0.49 → 0.25。[(ref: main §2.1)](https://arxiv.org/html/2612.18376v1#S2.SS1) [(ref: main Supplementary Table 1)](https://arxiv.org/html/2612.18376v1#Sx1.T1)
- **兩個偏好基準偏好的權重不同** — RadPref 的 τ_Δ 一路升到 w = 0.95 的 0.67；GreenPref 在 w = 0.05 到 0.95 之間只在 0.68–0.70 變動。作者認為報告來源、標註流程與參與醫師都不同，無法把差異歸因於機構偏好。[(ref: main §2.1)](https://arxiv.org/html/2612.18376v1#S2.SS1) [(ref: main §3)](https://arxiv.org/html/2612.18376v1#S3)
- **錯誤權重** — 調整錯誤權重沒有帶來額外增益，因此維持 1；把 missing 異常發現的懲罰拿掉時下降最多（訓練集 0.48 → 0.40、測試集 0.49 → 0.37、RadPref 0.65 → 0.46），但 GreenPref 反而由 0.70 升到 0.72。[(ref: main §2.1)](https://arxiv.org/html/2612.18376v1#S2.SS1)
- **偏好與評分** — OCHRE 的 Mean rank 為 1.3，次佳為 RadCliQ-v1 的 4.0；GreenPref 第一（0.70，ROUGE 0.69），RaTE-Eval Task 2 與 RadCliQ-v1 同為 0.49，RadPref 第二（0.65，CRIMSON 0.66）。對 GREEN 的點估計三項都較高（0.70 對 0.62、0.65 對 0.59、0.49 對 0.39），但 GreenPref 與 RadPref 的 CI 互相重疊。[(ref: main §2.2)](https://arxiv.org/html/2612.18376v1#S2.SS2)
- **增益來自哪裡** — 同一個 OCHRE 評估器改用 GREEN 的計分公式時為 0.66、0.61、0.49：新計分提升了 GreenPref 與 RadPref，RaTE-Eval Task 2 的提升則全部來自評估器本身。[(ref: main §2.2)](https://arxiv.org/html/2612.18376v1#S2.SS2)
- **依模態** — RaTE-Eval Task 2 上 OCHRE 在 CT（0.51 對 0.32）與 MRI（0.52 對 0.35）高於 GREEN，在超音波（0.41 對 0.43）與 X 光（0.50 對 0.61）較低；作者註明這些差異未經正式檢定。[(ref: main Supplementary Table 2)](https://arxiv.org/html/2612.18376v1#Sx1.T2)
- **錯誤數** — ReXVal 上 MAE 與 GREEN 相近（0.88 對 0.84），RadEval 上較低（1.56 對 1.96）；若把正常敘述的錯誤算進去，MAE 升到 0.98 與 2.10。評估器自己的錯誤數與醫師錯誤數的 τ 在 ReXVal、RadEval、RaTE-Eval Task 1 為 0.73、0.54、0.25，GREEN 為 0.74、0.44、0.25，CRIMSON 為 0.74、0.56、0.18。[(ref: main §2.3)](https://arxiv.org/html/2612.18376v1#S2.SS3) [(ref: main Table 1)](https://arxiv.org/html/2612.18376v1#S2.T1)
- **matched findings** — RadEval-MF 上 OCHRE 與 GREEN 的 identification F1 同為 0.67；OCHRE 的 precision 0.80、recall 0.58（GREEN 0.84、0.56），漏掉 match 是主要問題。對齊後的 normal／abnormal 分類 macro-F1 為 0.97，同時要求對齊與標籤正確的 end-to-end F1 為 0.65。只算異常 match 數時，CRIMSON 與醫師的 τ 高於 OCHRE（0.81 對 0.64）。[(ref: main §2.4)](https://arxiv.org/html/2612.18376v1#S2.SS4) [(ref: main Table 2)](https://arxiv.org/html/2612.18376v1#S2.T2)
- **模型大小** — 18 個模型在內部測試集上對訓練目標的錯誤數 MAE 為 0.64–1.21，400M 以下三個模型最差（SmolLM 360M 1.21、Gemma-3 270M 1.00、LFM2 350M 0.95）；醫療領域適應的 checkpoint 沒有一致優勢（MedGemma 4B 0.71，其基底 Gemma-3 4B 0.68）。這一項量的是重現 GPT-4 目標的程度，不是與醫師的一致性。[(ref: main §2.5)](https://arxiv.org/html/2612.18376v1#S2.SS5) [(ref: main Figure 3)](https://arxiv.org/html/2612.18376v1#S2.F3)
- **成本** — 單張 H100 上 8B 評估器每對 8.33 秒、GREEN 5.96 秒、1.7B 6.29 秒；batch 8 時 8B 為 1.67 秒、GREEN 1.33 秒。訓練 GPU 小時 1.7B 22.7、4B 48.1、8B 72.7。[(ref: main §2.5)](https://arxiv.org/html/2612.18376v1#S2.SS5)

## 限制

- **以胸片為主** — 訓練資料以胸片報告為主，其他模態的證據只來自 RaTE-Eval；作者建議在 CT-RATE、Merlin、MR-RATE 等較長的 CT 與 MRI 報告上再評估。[(ref: main §3)](https://arxiv.org/html/2612.18376v1#S3)
- **正常發現仍可能蓋過漏掉的異常** — 作者自己的算例：參考有 10 個正常與 2 個異常發現時，照抄全部正常、漏掉兩個異常的候選得 0.71，高於只寫出一個異常的候選（0.60）；作者建議以 OCHRE-R 補足這個盲點，並在正常敘述更多的報告風格上重新校準。[(ref: main §3)](https://arxiv.org/html/2612.18376v1#S3)
- **權重只在一個資料集上校準** — w 只在 RaTE-Eval Task 2 訓練集上選出，而兩個偏好基準偏好的 w 不同；作者主張分數應隨附所用的權重。[(ref: main §2.1)](https://arxiv.org/html/2612.18376v1#S2.SS1) [(ref: main §3)](https://arxiv.org/html/2612.18376v1#S3)
- **訓練目標的錯誤會傳下來** — 訓練目標結合 GPT-4 分析與 GPT-OSS-120B 標籤，兩者的錯誤都可能被評估器學走；RadEval-MF 的逐項比對也依賴 GPT-OSS-120B 自動對齊。[(ref: main §3)](https://arxiv.org/html/2612.18376v1#S3)
- **RadEval-MF 單一標註** — 每對只有一位放射科醫師，無法量測醫師間一致性；論文中其他基準也各有不同的標註流程。[(ref: main §3)](https://arxiv.org/html/2612.18376v1#S3)
- **與 CRIMSON 的比較不對等** — CRIMSON 以釋出的 MedGemma 4B 而非原設定的 GPT-5.2 執行；作者指出模型、訓練與計分都不同，無法把 RaTE-Eval 上的差距歸因於嚴重度規則。[(ref: main §3)](https://arxiv.org/html/2612.18376v1#S3) [(ref: main §4.9)](https://arxiv.org/html/2612.18376v1#S4.SS9)
- **作為訓練獎勵未經測試** — 作者提出 OCHRE 可當強化學習獎勵，但明寫仍待驗證。[(ref: main §3)](https://arxiv.org/html/2612.18376v1#S3)

## 與書庫其他文章的關係

指標譜系文指出 RadCliQ、GREEN 與 RaTEScore 對醫師判斷的一致性都量在同一份 ReXVal 上；本篇在 GREEN 的框架上加入 normal／abnormal 權重，並改在六個不同來源的醫師基準與新建的 RadEval-MF 上驗證: [放射報告評估指標：從 BLEU 到 GREEN，三個新分數都拿同 50 例驗證](../ai-basics/radiology-report-generation-metrics.md)

CERA-Bench 在胸部 CT 報告上顯示 GREEN 對 critical 錯誤數幾乎沒有一致性、釋出的 CRIMSON checkpoint 也偏低；本篇則從正常與異常發現的計分權重著手修正 GREEN，RaTE-Eval Task 2 的 CT 子集上 τ 由 0.32 升到 0.51，但仍未在 CERA-Bench 這類逐項裁定的 CT 錯誤上檢驗: [胸部 CT 報告的自動指標：16 種對醫師判錯最高只到 τ 0.58](2026-12-11-cera-bench-chest-ct-report-metrics.md)

## 實務的啟發

- **報告指標要同時交代權重** — OCHRE 的結果顯示，同一組評估器輸出換一種計分方式，與醫師的一致性就會改變，而不同醫師基準偏好的權重不一樣。比較報告生成模型時，若使用 GREEN 類的計數型指標，應連同計分公式與權重一起報告；這是可直接借用的報告方式，與是否採用 OCHRE 無關。
- **異常發現的 recall 值得單獨報** — 作者的算例說明，總分仍可能讓照抄正常敘述的報告勝過寫出異常的報告；在總分之外另報 OCHRE-R 這類只算異常發現的召回率，是低成本的補強。
- **與 GREEN 的差距視為方向一致的訊號，不是定論** — 三個基準的點估計都較高，但 GreenPref 與 RadPref 的 CI 重疊、沒有配對檢定，超音波與 X 光子集上反而較低。要以 OCHRE 取代既有指標前，宜先在自家報告與放射科醫師抽查上重新校準 w。
- **本地可跑的開放權重評估器是可評估的選項** — 1.7B 版本的推論時間接近 GREEN、訓練成本約為 8B 的三分之一，報告不必離開院內；但它的錯誤判斷沿用 GPT-4 的臨床顯著定義，且主要在胸片上驗證，用在 CT、MRI 或中文報告前仍需另外驗證。

## References

- `main` — Lukas Buess, Tri-Thien Nguyen, Hannah Marie Schuster, Paula Andrea Perez-Toro, Tomas Arias-Vergara, Andreas Maier. *Calibrating the weight of normal and abnormal findings in radiology report evaluation*. arXiv:2612.18376v1, 2026. HTML：https://arxiv.org/html/2612.18376v1 ；用到的深鏈：[§1](https://arxiv.org/html/2612.18376v1#S1)、[Figure 1](https://arxiv.org/html/2612.18376v1#S1.F1)、[Figure 2](https://arxiv.org/html/2612.18376v1#S1.F2)、[§2.1](https://arxiv.org/html/2612.18376v1#S2.SS1)、[§2.2](https://arxiv.org/html/2612.18376v1#S2.SS2)、[§2.3](https://arxiv.org/html/2612.18376v1#S2.SS3)、[§2.4](https://arxiv.org/html/2612.18376v1#S2.SS4)、[§2.5](https://arxiv.org/html/2612.18376v1#S2.SS5)、[Table 1](https://arxiv.org/html/2612.18376v1#S2.T1)、[Table 2](https://arxiv.org/html/2612.18376v1#S2.T2)、[Figure 3](https://arxiv.org/html/2612.18376v1#S2.F3)、[§3](https://arxiv.org/html/2612.18376v1#S3)、[§4.1](https://arxiv.org/html/2612.18376v1#S4.SS1)、[§4.2](https://arxiv.org/html/2612.18376v1#S4.SS2)、[§4.3](https://arxiv.org/html/2612.18376v1#S4.SS3)、[§4.4](https://arxiv.org/html/2612.18376v1#S4.SS4)、[§4.5](https://arxiv.org/html/2612.18376v1#S4.SS5)、[Figure 5](https://arxiv.org/html/2612.18376v1#S4.F5)、[§4.6](https://arxiv.org/html/2612.18376v1#S4.SS6)、[§4.7](https://arxiv.org/html/2612.18376v1#S4.SS7)、[§4.8](https://arxiv.org/html/2612.18376v1#S4.SS8)、[§4.9](https://arxiv.org/html/2612.18376v1#S4.SS9)、[§4.11](https://arxiv.org/html/2612.18376v1#S4.SS11)、[Data availability](https://arxiv.org/html/2612.18376v1#S4.SS12.SSSx2)、[Code availability](https://arxiv.org/html/2612.18376v1#S4.SS12.SSSx3)、[Author contributions](https://arxiv.org/html/2612.18376v1#S4.SS12.SSSx5)、[Supplementary Table 1](https://arxiv.org/html/2612.18376v1#Sx1.T1)、[Supplementary Table 2](https://arxiv.org/html/2612.18376v1#Sx1.T2)、[Supplementary Fig. 1](https://arxiv.org/html/2612.18376v1#Sx1.F1)
- `abstract` — arXiv abstract page, 2612.18376v1：https://arxiv.org/abs/2612.18376v1 （PDF：https://arxiv.org/pdf/2612.18376v1 ；DOI：https://doi.org/10.48550/arXiv.2612.18376）
- 程式、權重與資料（論文列出）：程式 https://github.com/lbuess/OCHRE ；評估器權重 https://huggingface.co/collections/lbuess/ochre ；RadEval-MF https://github.com/lbuess/OCHRE/tree/main/annotation_app

[Home](../) · [AI Papers](./)
