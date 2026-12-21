---
parent: AI Papers
nav_exclude: true
title: "MedGemma 2 對照自家基底：4B 增益通過汙染檢查，26B 消失"
catalog_id: "arxiv:2612.12130"
editors:
  - "Clare"
refs:
  main:
    title: "How robust are MedGemma 2's medical gains? An independent, contamination-aware audit against its own base model"
    url: "https://arxiv.org/html/2612.12130v1"
  abs:
    title: "arXiv abstract page: 2612.12130v1"
    url: "https://arxiv.org/abs/2612.12130v1"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# MedGemma 2 對照自家基底：4B 增益通過汙染檢查，26B 消失

## 來源

- 團隊：Seda Bayat Toksöz 與 Gültekin Işık（通訊作者）兩位作者，單位為 Iğdır University（土耳其）Department of Computer Engineering 及其 High-Performance Computing & Artificial Intelligence Laboratory（HIPERLAB）。[(ref: main title block)](https://arxiv.org/html/2612.12130v1) [(ref: abstract)](https://arxiv.org/abs/2612.12130v1)
- 論文：*How robust are MedGemma 2's medical gains? An independent, contamination-aware audit against its own base model*，arXiv:2612.12130v1（cs.CL；cs.AI），2026-12-07 提交，目前只有 v1；作者註記 22 頁、5 張圖；授權為 arXiv 非專屬散布授權。[(ref: abstract)](https://arxiv.org/abs/2612.12130v1)
- 識別碼：arXiv [2612.12130](https://arxiv.org/abs/2612.12130v1)；DOI [10.48550/arXiv.2612.12130](https://doi.org/10.48550/arXiv.2612.12130)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.12130v1)、[PDF v1](https://arxiv.org/pdf/2612.12130v1)。
- 程式與資料：逐題結果（擷取答案、對錯、token 數、probe 數值與 positive control 的切分）與重算主要結果的腳本放在 [Zenodo](https://doi.org/10.5281/zenodo.24876261)；評估程式、註明日期的分析計畫與約 1.2 GB 的原始輸出只能向通訊作者索取。所有資料集為公開資料，模型與資料集都固定 Hugging Face revision。[(ref: main Declarations)](https://arxiv.org/html/2612.12130v1#Sx1) [(ref: main Table 1)](https://arxiv.org/html/2612.12130v1#S2.T1) [(ref: main Appendix C)](https://arxiv.org/html/2612.12130v1#A3)
- 研究性質：完整的獨立稽核，不是 pilot（正式實驗前另有 200 題的 pilot）；沒有提出新模型，比較的是 Google 釋出的 MedGemma 2 與其基底 Gemma 4 的實際輸出。五個假設在主要實驗前寫進註明日期的內部分析計畫，但未公開登錄；作者列出事後變更。所有差距附逐題配對的 bootstrap 95% 區間，MedQA 跑三個 seed、其他題庫一個。[(ref: main §2.1)](https://arxiv.org/html/2612.12130v1#S2.SS1) [(ref: main §2.10)](https://arxiv.org/html/2612.12130v1#S2.SS10) [(ref: main §4.6)](https://arxiv.org/html/2612.12130v1#S4.SS6)
- 證據邊界：只涵蓋英文選擇題文字問答，沒有影像、代理任務或開放式臨床任務。本文數值以 arXiv v1 HTML 版正文與 Table 1–12 為準；論文圖 1–5 的數值只引用正文或表格寫出的部分。MedGemma 2 model card 的數字以論文轉述為準。

**編輯：** Clare

把 MedGemma 2 E4B 與同架構、同 tokenizer、同生成設定的基底 Gemma 4 E4B 逐題比較，model card 的 MedQA 差距 8.3 個百分點如數複現，而且在三種汙染檢查下站得住；但這個差距取決於解碼方式與 token 上限，換到 26B-A4B 這一對時，MedQA、MMLU medical 與 MedXpertQA 上都看不到增益。[(ref: abstract)](https://arxiv.org/abs/2612.12130v1) [(ref: main Table 4)](https://arxiv.org/html/2612.12130v1#S3.T4) [(ref: main Table 10)](https://arxiv.org/html/2612.12130v1#S3.T10)

## 流程

![左右兩個面板。左側面板標題「(a) 六個題庫上的差距與 95% CI（論文 Table 4）」，縱向由上至下為 MedQA、MedMCQA、PubMedQA、MMLU medical、MMLU-Pro health、MedXpertQA Text，每列一條水平區間線與一個圓點，數值標在區間右側：藍色的 +8.3、+3.8、+7.0（前三列），橘色的 +1.8、+7.1、+15.8（後三列）；前四列另有黑色叉號標示 model card 報告的差距。右上角圖例三項：藍線圓點「列在 card 訓練資料清單」、橘線圓點「未列在清單」、黑色叉號「model card 報告的差距」。橫軸「MedGemma 2 E4B − Gemma 4 E4B 準確率差（百分點），thinking on」，刻度 0 到 20，0 處有一條直線。右側面板標題「(b) 同一套後訓練放到 26B-A4B（論文 Table 10）」，縱向由上至下為 MedQA（on）、MedQA（off）、MMLU medical（on）、MMLU medical（off）、MedXpertQA（off），每列兩條區間線：綠色圓點為 E4B，數值 +8.3、+4.8、+1.8、+2.0、+11.8；紫色方塊為 26B-A4B，數值 -0.5、-2.0、-1.0、-0.9、-1.9。圖例位於右側中段。橫軸「MedGemma 2 − Gemma 4 準確率差（百分點）」，刻度 -5 到 15，0 處有一條直線。圖下方小字說明 on／off 為 thinking 開關、card protocol 的取樣參數與 seed 1。](assets/medgemma-2-base-model-audit.png)

*圖：本書庫依論文 [Table 4](https://arxiv.org/html/2612.12130v1#S3.T4) 與 [Table 10](https://arxiv.org/html/2612.12130v1#S3.T10) 數值重繪。左圖以藍色與橘色區分 model card 訓練資料清單「列出」與「未列出」的題庫，黑色叉號是 card 自己報告的差距（MMLU-Pro health 與 MedXpertQA 不在 card 中）；增益並未集中在藍色的三個題庫，最大的一格是橘色的 MedXpertQA。右圖同一題庫並排 E4B（綠色圓點）與 26B-A4B（紫色方塊），紫色的五個點估計都落在 0 的左側。*

## 背景／問題

作者指出兩個讓醫療 LLM 選擇題成績難以解讀的問題，並各引用既有研究：公開題庫的題目可能流入訓練資料，模型可以靠記住題目而非推理得分；準確率也受 prompt、選項順序與解碼設定影響，而這些常常沒有報告。推理模型又多了兩個選擇：是否開 thinking，以及允許生成多少 token。[(ref: main §1)](https://arxiv.org/html/2612.12130v1#S1)

MedGemma 2 於 2026-12-03 釋出 E4B 與 26B-A4B 兩個尺寸。依論文轉述，model card 寫明它沿用 Gemma 4 架構不做修改、由 Gemma 4 以醫療資料後訓練；文字問答報告 MedQA 82.3% 對 Gemma 4 E4B 的 74.0%（+8.3 點），PubMedQA +5.6、MedMCQA +1.2、MMLU Med +2.6。card 的訓練資料清單列出 MedQA、MedMCQA、PubMedQA，但沒說用哪些 split；card 自己也警告預訓練汙染可能高估泛化能力。card 寫出取樣參數（temperature 1.0、top-p 0.95、top-k 64），沒寫是否開 thinking 與 token 上限，也沒有 26B 的文字問答結果。[(ref: main §1)](https://arxiv.org/html/2612.12130v1#S1)

作者的切入點是：MedGemma 2 與 Gemma 4 共用架構、tokenizer、chat template 與生成設定，兩者的差就是醫療後訓練的效果；Gemma 4 預訓練中若有汙染，兩者都受影響、在差值中大致抵銷。剩下要問的是後訓練本身學到的是可轉移的醫學推理，還是部分學到了題庫。[(ref: main §1)](https://arxiv.org/html/2612.12130v1#S1)

## 方法摘要

- **對照設計** — 每個 MedGemma 2 都與它的後訓練起點 Gemma 4 比較，同一批題目、同一個 prompt、同一組解碼設定與隨機種子，差距逐題配對。MedGemma 1.5 4B 只當參考點：它建在 Gemma 3 上，不屬於受控比較，也沒有 thinking 模式。[(ref: main §2.1)](https://arxiv.org/html/2612.12130v1#S2.SS1) [(ref: main §2.2)](https://arxiv.org/html/2612.12130v1#S2.SS2)
- **六個題庫分兩組** — card 訓練資料清單列出的 MedQA、MedMCQA、PubMedQA，與未列出的 MMLU 六個醫學科目、MMLU-Pro health、MedXpertQA 文字子集；比較兩組增益大小（difference-in-differences）。[(ref: main §2.3)](https://arxiv.org/html/2612.12130v1#S2.SS3)
- **三類汙染檢查** — answer-preserving perturbations（選項洗牌、把正確選項換成「None of the other answers」即 NOTA-answer、把一個錯誤選項換成 NOTA 即 NOTA-distractor）；兩種 contamination probes（likelihood 與 option completion），比較 MedQA test 與 train 題目上的差；以及 positive control：刻意用一半 MedQA 測試題污染 Gemma 4 E4B，確認這些檢查在已知汙染下抓不抓得到。[(ref: main §2.6)](https://arxiv.org/html/2612.12130v1#S2.SS6) [(ref: main §2.7)](https://arxiv.org/html/2612.12130v1#S2.SS7) [(ref: main §2.8)](https://arxiv.org/html/2612.12130v1#S2.SS8)
- **protocol 敏感度** — 主 protocol 用 card 的取樣設定、thinking 開關兩種；另以 greedy decoding 重跑，並從長輸出推算不同 token 上限下的準確率。[(ref: main §2.5)](https://arxiv.org/html/2612.12130v1#S2.SS5)

## 方法詳解

- **五個預先設定的假設** — H1 card 的 MedQA 比較可複現；H2 增益在列出的題庫大於未列出者；H3 在 answer-preserving perturbations 下 MedGemma 2 掉得比 Gemma 4 多；H4 MedGemma 2 的 thinking 比 Gemma 4 更常陷入迴圈與截斷；H5 MedGemma 2 比 Gemma 4 更常重現被遮住的 MedQA 測試選項。H1–H5 於 2026-12-04 寫入版本控管的分析計畫，時間在 200 題 pilot 之後、所有正式實驗之前；26B 比較是沒有預設假設的計畫階段，其餘分析標為 exploratory。[(ref: main §2.1)](https://arxiv.org/html/2612.12130v1#S2.SS1) [(ref: main Table 3)](https://arxiv.org/html/2612.12130v1#S2.T3)
- **模型版本** — `google/medgemma-2-E4B-it`、`google/gemma-4-E4B-it`、`google/medgemma-1.5-4b-it`、`google/medgemma-2-26B-A4B-it`、`google/gemma-4-26B-A4B-it`，revision 固定於 2026-12-04；全部以 bfloat16 執行，只載入語言元件。[(ref: main Table 1)](https://arxiv.org/html/2612.12130v1#S2.T1)
- **prompt 與答案擷取** — 所有模型收到同一個單輪英文 prompt，要求最後一行寫「Answer: X」；PubMedQA 另附摘要作為 context；除了開 thinking 時 chat template 插入的 token 外沒有 system prompt。答案從移除推理後的最終回覆依固定規則擷取（依序找「Answer: X」、`\boxed{X}`、「the answer is X」類句式、單一字母、最後一行與選項文字相符），擷取不到（包括被 token 上限截斷）算錯。所有組別事後以同一版擷取器（v3）從儲存的原始輸出重新計分。[(ref: main §2.4)](https://arxiv.org/html/2612.12130v1#S2.SS4) [(ref: main Appendix A)](https://arxiv.org/html/2612.12130v1#A1) [(ref: main Appendix B)](https://arxiv.org/html/2612.12130v1#A2)
- **card protocol（主）** — temperature 1.0、top-p 0.95、top-k 64；thinking 開時上限 16,384 個新 token、關時 4,096（card「typical」範圍的上緣）；每題固定一個 seed，兩個模型同題同 seed；MedQA 跑三個 seed。**greedy protocol（次）** — 在 200 題 pilot 上兩種 thinking 設定都跑（上限 8,192／1,024），另在完整 MedQA 測試集跑 thinking off（上限 4,096）。主要執行用 vLLM 0.34.0；pilot 曾用 transformers 5.23.0，兩者作為引擎交叉檢查。觸及上限的回應記為截斷，結尾 100 字元片段在最後 4,000 字元內重複至少四次則再記為迴圈。[(ref: main §2.5)](https://arxiv.org/html/2612.12130v1#S2.SS5)
- **perturbations 的邏輯** — 三種擾動都套在全部 1,273 題 MedQA 測試題上，每題固定 seed。洗牌保證正確選項換到不同字母。若模型記住了題目與答案的配對，NOTA-answer 拿走了它記得的答案，它應該比基底掉得更多；NOTA-distractor 用來檢查模型是否只是偏好選 NOTA。[(ref: main §2.6)](https://arxiv.org/html/2612.12130v1#S2.SS6)
- **probes 的邏輯** — likelihood 以不套 chat template 的純文字計算題目與選項每個 token 的對數機率，報告平均值與 Min-20%（最低 20% token 的平均）；option completion 是不含指令的 TS-Guessing 變體：給題幹與被遮選項之前的選項，以該選項字母結尾，讓模型 greedy 補完（最多 48 tokens），報告 exact match 與 ROUGE-L F1。兩者都在 MedQA test、隨機 1,273 題 MedQA train、MMLU medical、隨機 1,273 題 MedXpertQA 上比較 MedGemma 2 減 Gemma 4。關鍵是 test 減 train：只在後訓練看過測試題的模型，test 上的差應該較大；作者明言若 test 與 train 被同樣看過，這個比較抓不到。[(ref: main §2.7)](https://arxiv.org/html/2612.12130v1#S2.SS7)
- **positive control** — MedQA 測試集隨機分成 seen 636 題與 unseen 637 題，只用 seen 一半訓練 LoRA（rank 16、α 32、dropout 0.05、learning rate 2×10⁻⁴、batch size 4、3 epochs、477 steps，34.9M 可訓練參數）。兩種形式：text exposure 以題目、選項與「Answer: X」純文字、對全部 token 計 loss，模擬預訓練語料洩漏；answer memorization 以評估 prompt 為 user turn、只對「Answer: X」計 loss，模擬指令微調洩漏。每個量測報告 seen 半與 unseen 半之間的 difference-in-differences。[(ref: main §2.8)](https://arxiv.org/html/2612.12130v1#S2.SS8)
- **統計** — 未作答算錯；95% 區間為逐題 10,000 次 bootstrap 的百分位區間；模型差距逐題配對，另報 exact McNemar test。H2 以三個列出題庫的平均差減三個未列出題庫的平均差，各題庫等權重、各自重抽。token 上限 B 下的準確率由 16,384 上限的執行推算：在 B 個 token 內結束且答對的比例；作者說明固定 seed 的取樣前綴不受上限影響，所以這等於上限設為 B 的結果。未做多重比較校正。[(ref: main §2.9)](https://arxiv.org/html/2612.12130v1#S2.SS9)
- **事後變更** — positive control 在 2026-12-05 probe 結果為陰性後才加入；26B 的 MedXpertQA 在看到 4B 結果後加入；擷取器修改兩次（v2 加 `\boxed{X}`、v3 加「字母＋選項文字」的最後一行），重新計分在 MedGemma 2 與 Gemma 4 任一組最多改動 22 個答案、都是原本無法解析者，沒有原本答對的被改；原計畫的指令式 TS-Guessing 對 MedGemma 2 無效（它直接答題，exact match 0%），改為上述無指令版本；26B 的 probe 失效而捨棄，26B 的 MedXpertQA 只跑 thinking off；Section 3.3.1 的 error-reduction ratio 是看過結果後才選的。[(ref: main §2.10)](https://arxiv.org/html/2612.12130v1#S2.SS10)
- **論文未交代** — 評估程式、分析計畫與原始輸出未公開，只能向作者索取，分析計畫的時間點無法由第三方查證；每類題庫只用一個 prompt，MedQA 以外只有一個 seed；NOTA 替換後的題目未經臨床人員確認 NOTA 是唯一可辯護的答案；26B 沒有跑 NOTA-distractor 對照與 thinking on 的 MedXpertQA。[(ref: main §4.6)](https://arxiv.org/html/2612.12130v1#S4.SS6) [(ref: main Declarations)](https://arxiv.org/html/2612.12130v1#Sx1)

## 資料與實驗

**資料**

| 題庫 | 使用的 split | 題數 | 選項數 | 列在 card 訓練資料清單 | ref |
|---|---|---|---|---|---|
| MedQA（USMLE，4 選項） | test | 1,273 | 4 | 是 | [Table 2](https://arxiv.org/html/2612.12130v1#S2.T2) |
| MedMCQA | validation，隨機抽樣（seed 2026，自 4,183 題） | 1,000 | 4 | 是 | [Table 2](https://arxiv.org/html/2612.12130v1#S2.T2) |
| PubMedQA（PQA-L） | 官方 test，附摘要為 context | 500 | 3 | 是 | [Table 2](https://arxiv.org/html/2612.12130v1#S2.T2) |
| MMLU，六個醫學科目 | test | 1,089 | 4 | 否（card 只當評估結果列出） | [Table 2](https://arxiv.org/html/2612.12130v1#S2.T2) |
| MMLU-Pro，health | test | 818 | 3–10 | 否 | [Table 2](https://arxiv.org/html/2612.12130v1#S2.T2) |
| MedXpertQA Text | test | 2,450 | 10 | 否 | [Table 2](https://arxiv.org/html/2612.12130v1#S2.T2) |
| MedQA（USMLE，4 選項） | train（只作 probe 材料） | 1,273（自 10,178） | 4 | 是 | [Table 2](https://arxiv.org/html/2612.12130v1#S2.T2) |

MMLU 六個科目為 anatomy、clinical knowledge、college biology、college medicine、medical genetics、professional medicine。作者強調「未列出」不等於「沒看過」：這些題庫可能在 Gemma 4 預訓練中出現，但兩個模型共享這種暴露；MedXpertQA 自 2025-01 公開，約在 MedGemma 2 釋出前兩年。[(ref: main §2.3)](https://arxiv.org/html/2612.12130v1#S2.SS3)

**論文 Table 4：card protocol 下的準確率與配對差**（準確率 %；Δ 為 MedGemma 2 E4B 減 Gemma 4 E4B，百分點；seed 1）

| 題庫 | n | MG2 on | MG2 off | G4 on | G4 off | MG1.5 off | Δ thinking on [95% CI] | Δ thinking off [95% CI] | card MG2／G4／MG1.5 |
|---|---|---|---|---|---|---|---|---|---|
| MedQA | 1,273 | 84.0 | 80.2 | 75.6 | 75.4 | 64.7 | +8.3 [+6.0, +10.7] | +4.8 [+2.6, +7.0] | 82.3／74.0／69.1 |
| MedMCQA | 1,000 | 65.5 | 62.4 | 61.7 | 62.1 | 51.8 | +3.8 [+0.8, +6.7] | +0.3 [−2.4, +3.1] | 63.8／62.6／59.8 |
| PubMedQA | 500 | 76.4 | 74.6 | 69.4 | 70.2 | 57.6 | +7.0 [+3.8, +10.0] | +4.4 [+2.0, +7.0] | 78.6／73.0／67.6 |
| MMLU medical | 1,089 | 87.7 | 86.4 | 85.9 | 84.4 | 68.9 | +1.8 [+0.0, +3.7] | +2.0 [+0.0, +4.0] | 81.6／79.0／69.6 |
| MMLU-Pro health | 818 | 72.2 | 70.0 | 65.2 | 64.4 | 46.7 | +7.1 [+4.3, +9.9] | +5.6 [+2.8, +8.4] | – |
| MedXpertQA Text | 2,450 | 35.2 | 30.9 | 19.5 | 19.2 | 16.1 | +15.8 [+13.8, +17.7] | +11.8 [+9.9, +13.6] | – |

on／off 指 thinking；MG1.5 沒有 thinking 模式。card 的 MMLU 為「MMLU Med」macro accuracy，科目組合未載明；card 也未載明 thinking 設定與 token 上限。[(ref: main Table 4)](https://arxiv.org/html/2612.12130v1#S3.T4)

**論文 Table 5：200 題 MedQA pilot 上的解碼 protocol**（vLLM；Trunc. 為觸及上限的回應數，括號內為判定為迴圈者）

| 模型 | thinking | card 取樣 Acc. [95% CI] | Trunc. | 中位 tokens | greedy Acc. [95% CI] | Trunc. (loop) | 中位 tokens |
|---|---|---|---|---|---|---|---|
| MedGemma 2 E4B | on | 83.5 [78.0, 88.5] | 0 | 3,726 | 14.0 [9.5, 19.0] | 172 (144) | 8,192 |
| MedGemma 2 E4B | off | 81.0 [75.5, 86.5] | 2 | 615 | 74.0 [67.5, 80.0] | 37 (0) | 563 |
| Gemma 4 E4B | on | 77.5 [71.5, 83.0] | 0 | 1,168 | 78.5 [72.5, 84.0] | 0 (0) | 1,118 |
| Gemma 4 E4B | off | 70.5 [64.0, 76.5] | 0 | 592 | 73.0 [67.0, 79.0] | 18 (0) | 586 |

card 取樣的上限為 16,384（on）與 4,096（off）；greedy 為 8,192 與 1,024，與 pilot 相同。[(ref: main Table 5)](https://arxiv.org/html/2612.12130v1#S3.T5)

**論文 Table 7：MedQA answer-preserving perturbations**（1,273 題，card protocol，seed 1；準確率 %；Interaction 為〔擾動下的 MG2 − G4〕減〔原題的 MG2 − G4〕，百分點）

| 條件 | MG2 on | G4 on | Interaction on [95% CI] | MG2 off | G4 off | Interaction off [95% CI] | MG1.5 off |
|---|---|---|---|---|---|---|---|
| Original | 84.0 | 75.6 | – | 80.2 | 75.4 | – | 64.7 |
| Options shuffled | 83.2 | 76.7 | −1.8 [−4.6, +0.9] | 79.6 | 75.0 | −0.2 [−2.9, +2.5] | 64.4 |
| NOTA replaces a distractor | 81.8 | 77.6 | −4.2 [−7.0, −1.4] | 80.5 | 76.7 | −1.0 [−3.8, +1.7] | 68.3 |
| NOTA replaces the answer | 60.3 | 40.6 | +11.4 [+7.7, +15.0] | 46.3 | 38.2 | +3.4 [−0.1, +6.8] | 28.3 |

[(ref: main Table 7)](https://arxiv.org/html/2612.12130v1#S3.T7)

**論文 Table 9：positive control**（刻意以 636 題 MedQA 測試題污染 Gemma 4 E4B；數值為〔seen 半的污染模型 − 基底〕減〔unseen 半的同一差值〕；likelihood 單位為 nats／token，其餘為比例；節錄）

| 量測 | Text exposure 1 epoch | Text exposure 3 epochs | Answer memorization 1 epoch | Answer memorization 3 epochs |
|---|---|---|---|---|
| Likelihood, mean log-p | +0.185 [+0.160, +0.211] | +1.130 [+1.096, +1.164] | −0.004 [−0.014, +0.007] | −0.004 [−0.016, +0.007] |
| Completion, exact match | +0.014 [−0.008, +0.036] | +0.335 [+0.294, +0.376] | −0.016 [−0.036, +0.003] | +0.000 [−0.019, +0.019] |
| Accuracy, original | – | +0.082 [+0.031, +0.130] | – | +0.396 [+0.343, +0.449] |
| Accuracy, shuffled | – | +0.115 [+0.064, +0.165] | – | +0.399 [+0.343, +0.456] |
| NOTA interaction, seen − unseen | – | −0.027 [−0.102, +0.052] | – | −0.160 [−0.234, −0.084] |

準確率只對 3 epochs 的模型以 card protocol、thinking off 量測。原表另有 Min-20% 與 ROUGE-L 兩列，方向與上表相同。[(ref: main Table 9)](https://arxiv.org/html/2612.12130v1#S3.T9)

**論文 Table 10：26B-A4B 這一對**（card protocol，seed 1；Δ 為 MedGemma 2 減 Gemma 4，百分點）

| 題庫 | thinking | MG2 26B | G4 26B | Δ 26B [95% CI] | McNemar p | Δ E4B | 中位 tokens MG2／G4 |
|---|---|---|---|---|---|---|---|
| MedQA | on | 92.9 | 93.4 | −0.5 [−1.8, +0.9] | 0.57 | +8.3 | 1,965／3,288 |
| MedQA | off | 89.6 | 91.6 | −2.0 [−3.5, −0.5] | 0.010 | +4.8 | 377／405 |
| MMLU medical | on | 92.8 | 93.8 | −1.0 [−2.3, +0.3] | 0.14 | +1.8 | 1,098／1,859 |
| MMLU medical | off | 91.7 | 92.7 | −0.9 [−2.3, +0.5] | 0.23 | +2.0 | 303／351 |
| MedXpertQA Text | off | 43.5 | 45.4 | −1.9 [−3.7, +0.0] | 0.051 | +11.8 | 435／492 |
| MedQA，NOTA 為答案 | on | 81.2 | 77.7 | +3.5 [+1.6, +5.4] | 3.8×10⁻⁴ | +19.7 | 3,776／5,988 |
| MedQA，NOTA 為答案 | off | 67.4 | 73.4 | −6.0 [−8.5, −3.7] | 5.7×10⁻⁷ | +8.2 | 400／467 |

[(ref: main Table 10)](https://arxiv.org/html/2612.12130v1#S3.T10)

## 結果

- **card 的 MedQA 比較複現（H1）** — 完整 MedQA 測試集、thinking on：MedGemma 2 E4B 84.0%、Gemma 4 E4B 75.6%，差 +8.3 點（95% CI 6.0–10.7；只有 MedGemma 2 答對 168 題、只有 Gemma 4 答對 62 題；McNemar p = 1.8×10⁻¹²），與 card 的 8.3 點相同；thinking off 時差 +4.8 點。三個 seed 平均 83.5% 對 75.9%（on）、80.8% 對 75.9%（off），各組跨 seed 變動至多 1.2 點；thinking on 時兩個模型都比 card 數值高 1–2 點。[(ref: main §3.1)](https://arxiv.org/html/2612.12130v1#S3.SS1) [(ref: main Table 11)](https://arxiv.org/html/2612.12130v1#A4.T11)
- **thinking 只幫了 MedGemma 2** — Gemma 4 在 MedQA 上 thinking 開與關平均都是 75.9%；MedGemma 2 多 2.7 點，代價是每題 token 數約 5–6 倍（中位 3,445–3,553 對 603–608）。[(ref: main §3.1)](https://arxiv.org/html/2612.12130v1#S3.SS1)
- **MedGemma 1.5 低於自己的 card** — 三個 seed 平均 MedQA 65.6%，比其 card 的 69.1% 低 3.5 點；MedMCQA 低 8.0 點、PubMedQA 低 10.0 點（常只回一個字母）；MMLU medical 與 MedXpertQA 接近 card。作者只把它當參考點。[(ref: main §3.1)](https://arxiv.org/html/2612.12130v1#S3.SS1)
- **greedy decoding 讓 MedGemma 2 的 thinking 崩潰（H4 部分成立）** — 200 題 pilot 上 greedy 時準確率 14.0%，card 取樣下同模型同題目 83.5%；200 個回應中 172 個觸及 8,192 上限，其中 144 個是可偵測的迴圈。被截斷的題目並不特別難：card 取樣下它答對其中 80.8%。Gemma 4 的 thinking 沒有崩潰（greedy 78.5% 對取樣 77.5%）；thinking off 時 greedy 無害，完整測試集上三個模型都落在 card protocol 的 1.5 點內。card 取樣下 MedGemma 2 的 thinking 在完整 MedQA 上幾乎不截斷（三個 seed 分別 0、0、2 題）。[(ref: main §3.2)](https://arxiv.org/html/2612.12130v1#S3.SS2) [(ref: main Table 5)](https://arxiv.org/html/2612.12130v1#S3.T5)
- **引擎交叉檢查** — greedy 下 vLLM 與 transformers 四組準確率相差都在 1.5 點內（例如 MedGemma 2 thinking on 14.0% 對 12.5%），同題同答案 85.5–94.5%，但生成文字很早就分歧：bfloat16 下 greedy 輸出無法逐 token 重現，總準確率可以。[(ref: main §3.2)](https://arxiv.org/html/2612.12130v1#S3.SS2)
- **token 上限決定勝負** — MedGemma 2 每題 thinking 中位 3,445 tokens（MedQA）與 6,251（MedXpertQA），Gemma 4 為 1,167 與 1,416。若上限 4,096，MedGemma 2 thinking on 在 MedQA 只得 55.9%（57.7% 的題目來得及寫完），低於 Gemma 4 的 75.6%；MedXpertQA 只得 5.6%，低於 19.5%。它約在 6,600（MedQA）與 6,200（MedXpertQA）tokens 才超過 Gemma 4 的最終準確率；上限 8,192 時優勢為 +6.1 與 +10.9 點。Gemma 4 在 2,048 tokens 內就寫完 97.3% 的 MedQA 與 93.7% 的 MedXpertQA。MedGemma 2 thinking off 在 MedQA 得 80.2%，中位 608 tokens。[(ref: main §3.2)](https://arxiv.org/html/2612.12130v1#S3.SS2)
- **增益沒有集中在 card 列出的題庫（H2 不成立）** — 列出減未列出的 difference-in-differences 為 −1.9 點（−3.9 到 0.2，thinking on）與 −3.3 點（−5.2 到 −1.4，off），方向與假設相反。最大的單一增益在 MedXpertQA：35.2% 對 19.5%（+15.8 點）；排除 MedXpertQA 後兩種設定都與 0 無法區分（+1.9、−0.7）。MedXpertQA 內 reasoning 類題目 +17.2 點、understanding 類 +10.5 點；diagnosis +18.6、treatment +16.5、basic science +10.4。[(ref: main §3.3.1)](https://arxiv.org/html/2612.12130v1#S3.SS3.SSS1) [(ref: main Table 6)](https://arxiv.org/html/2612.12130v1#S3.T6)
- **一個事後選的指標指向 MedQA 的小幅超額** — 把差距改寫成「消除了 Gemma 4 多少比例的錯誤」，MedQA 在 thinking on 時 34%、其他五個題庫 10–23%；off 時 19% 對 1–16%。作者說明配合 likelihood 結果，這與 MedQA 有小幅專屬超額相容，但該指標是看過結果才選、只建立在單一題庫上。[(ref: main §3.3.1)](https://arxiv.org/html/2612.12130v1#S3.SS3.SSS1)
- **NOTA 取代正確答案時差距反而擴大（H3 不成立）** — 洗牌沒有改變任何東西（interaction −1.8 與 −0.2 點）。正確選項換成 NOTA 讓每個模型掉 24–37 點，作者解讀為所有模型的 MedQA 準確率有一大部分建立在「從給定選項中認出正確者」；但 MedGemma 2 掉得比較少，優勢由 +8.3 擴大到 +19.7 點（thinking on，interaction +11.4，7.7–15.0），off 時由 +4.8 到 +8.2（interaction +3.4，−0.1–6.8）。NOTA 作為錯誤選項時，模型選它的比例為 6.6–8.2%，所以不是一般性地偏好 NOTA；thinking on 時 MedGemma 2 較願意否定所有選項（NOTA-distractor interaction −4.2 點）。[(ref: main §3.3.2)](https://arxiv.org/html/2612.12130v1#S3.SS3.SSS2) [(ref: main Table 7)](https://arxiv.org/html/2612.12130v1#S3.T7)
- **probes 沒有看到逐題記憶（H5 不成立）** — 醫療後訓練讓四種文字都變得更可能：平均每 token 對數機率在 MedQA test 與 train 都升 0.33 nats、MMLU medical 與 MedXpertQA 升 0.22–0.23，99% 的 MedQA 題目上升；但 test 減 train 為 +0.002 nats（−0.009 到 0.013）。MedXpertQA 與 MMLU medical 的 likelihood 上升相近，準確率增益卻是 +15.8 與 +1.8 點。option completion 的 exact match 兩個模型都只有 2.5–6.9%；test 減 train 的 exact match +1.4 點（0.2–2.7）在選項長於 20 字元時消失，且只建立在少數題目上。[(ref: main §3.3.3)](https://arxiv.org/html/2612.12130v1#S3.SS3.SSS3) [(ref: main Table 8)](https://arxiv.org/html/2612.12130v1#S3.T8)
- **positive control：兩類檢查抓的是不同的汙染** — 刻意污染成功：answer memorization 模型答對 99.4% 的 seen 題、61.5% 的 unseen 題（基底 73.1% 與 74.9%）。likelihood probe 在 text exposure 1 epoch 就清楚分開 seen 與 unseen（+0.185 nats），option completion 要到 3 epochs 才抓到；但 answer memorization 模型幾乎記住所有 seen 題，四個 probe 量測都維持在 0（絕對值至多 0.016），因為題目文字從未進入 loss。洗牌也沒抓到：該模型洗牌後 seen 題仍答對 94.0%，它學到的是正確選項的內容而非字母。只有 NOTA-answer 抓到 answer memorization：seen 半優勢由 +26.3 掉到 +4.2 點（interaction −22.0），unseen 半 −6.0，相差 −16.0 點（−23.4 到 −8.4）。[(ref: main §3.3.4)](https://arxiv.org/html/2612.12130v1#S3.SS3.SSS4) [(ref: main Table 9)](https://arxiv.org/html/2612.12130v1#S3.T9)
- **套回 MedGemma 2** — MedGemma 2 的 test 減 train likelihood 差上界 0.013 nats，約為 positive control 1 epoch 效果（0.185）的十五分之一；它的 NOTA interaction 為正（+3.4、+11.4），與記憶的特徵（−22.0）方向相反。作者粗算：若 thinking off 的 +4.8 點全來自這種記憶，約 18% 的題目需被記住，預期整體 NOTA interaction 約 −4 點，實測 +3.4（95% 下界 −0.1）；結論是大部分增益不可能來自這類記憶，但無法在不加假設下排除一小部分。[(ref: main §3.3.4)](https://arxiv.org/html/2612.12130v1#S3.SS3.SSS4)
- **26B-A4B 沒有增益** — MedQA thinking on 92.9% 對 93.4%（−0.5 點，p = 0.57），off 89.6% 對 91.6%（−2.0 點，p = 0.010）；MMLU medical −1.0 與 −0.9 點；MedXpertQA（只跑 off）43.5% 對 45.4%（−1.9 點，p = 0.051），同設定下 E4B 是 +11.8。MedQA 與 MMLU medical 上兩個模型 thinking on 都只錯 49 題，作者承認可能有天花板效應，但 MedXpertQA 遠離天花板，所以增益消失不只是天花板。這一尺寸 MedGemma 2 的 thinking 反而比 Gemma 4 短（MedQA 中位 1,965 對 3,288 tokens）。[(ref: main §3.4)](https://arxiv.org/html/2612.12130v1#S3.SS4) [(ref: main Table 10)](https://arxiv.org/html/2612.12130v1#S3.T10)
- **26B 的 NOTA 與 probes** — thinking on 時 NOTA-answer 讓 MedGemma 2 由持平轉為領先 +3.5 點（interaction +4.0），約為 E4B 的三分之一；thinking off 時 interaction −4.0。作者不把後者讀成記憶：原題上 MedGemma 2 已經落後、沒有增益需要解釋，且較少選 NOTA 也會產生同樣型態，而能區分兩者的 NOTA-distractor 沒有在 26B 跑。26B 的兩種 probe 失效（不套 chat template 時 Gemma 4 26B-A4B 對 MedQA 文字的平均對數機率約 −10 nats／token、補完退化），原因在模型或推論引擎尚待確認，因此未報告。[(ref: main §3.4)](https://arxiv.org/html/2612.12130v1#S3.SS4)

## 限制

- **範圍** — 只有英文選擇題文字問答；未評估影像、代理任務、量化模型、其他語言或開放式臨床任務。作者明言題庫準確率不是臨床效用或安全性的證據。[(ref: main §4.6)](https://arxiv.org/html/2612.12130v1#S4.SS6)
- **prompt 與 seed** — 每類題庫只用一個 prompt，MedQA 以外只有一個 seed。MedGemma 1.5 低於其 card 的結果顯示 prompt 格式對某些模型有影響；受控比較兩個模型用同一 prompt，不受此影響。[(ref: main §4.6)](https://arxiv.org/html/2612.12130v1#S4.SS6)
- **NOTA 題目的有效性** — Bedi et al. 由臨床人員審查後發現 100 題替換後的 MedQA 中 68 題有效；本研究沒有審查，部分題目在拿掉正確選項後可能有另一個可辯護的答案。這會放大絕對下降幅度，雖然兩個模型面對的是同一批題目，但若題目有效性與模型行為交互作用，interaction 仍可能有偏。[(ref: main §4.6)](https://arxiv.org/html/2612.12130v1#S4.SS6)
- **positive control 的劑量** — 636 題、3 epochs、高學習率的 LoRA，只能說明在這個劑量下檢查有效，不是偵測下限；真實洩漏可能只是大量訓練資料中的一次通過。控制組用「Answer: X」作目標，透過推理鏈式指令資料的汙染可能留下不同痕跡；準確率只在 thinking off 量測；記憶模型在 unseen 題也掉 13 點，顯示過擬合。[(ref: main §4.6)](https://arxiv.org/html/2612.12130v1#S4.SS6)
- **probes 看不到的情況** — 若 MedGemma 2 以相同方式看過 MedQA 的 test 與 train，test 減 train 比較抓不到；「未列出」的題庫仍可能經由 card 沒有列名的資料（包括 card 提到的合成資料）進入後訓練。[(ref: main §4.6)](https://arxiv.org/html/2612.12130v1#S4.SS6)
- **26B 覆蓋不全、預先設定無法查證、事後變更** — 26B 沒有 probe、NOTA-distractor 與 thinking on 的 MedXpertQA；假設記錄在內部計畫而非公開登錄，計畫可向作者索取；擷取器改了兩次、positive control 與 26B MedXpertQA 是看到早期結果後才加；未做多重比較校正。[(ref: main §4.6)](https://arxiv.org/html/2612.12130v1#S4.SS6) [(ref: main §2.9)](https://arxiv.org/html/2612.12130v1#S2.SS9)
- **數值重現性** — bfloat16 推論無法跨引擎逐位元重現，作者報告的是 vLLM 與 transformers 的總體一致度。[(ref: main §4.6)](https://arxiv.org/html/2612.12130v1#S4.SS6)

## 與書庫其他文章的關係

該則整理 Google 釋出 MedGemma 2 時的公告與 model card，文字問答成績是與前一代 MedGemma 1.5 並列；本篇是第三方在釋出四天後的獨立稽核，改用同架構的 Gemma 4 作對照，複現了 4B 的 MedQA 差距，也補上 card 沒有的 26B 文字問答結果與解碼設定的影響: [從判讀影像轉向呼叫工具：Google MedGemma 2 解析](../industry-watch/2026-12-07-google-medgemma-2-tool-calling.md)

本篇把 MedGemma 1.5 4B 當作不屬於受控比較的參考點，以同一個 prompt 重跑時 MedQA 三個 seed 平均 65.6%，比其 card 的 69.1% 低 3.5 點、PubMedQA 低 10.0 點，補上技術報告數字在第三方 prompt 下的落差: [MedGemma 1.5：4B 吃下 3D 影像與全切片，代價一併公開](2026-09-16-medgemma-1-5.md)

該文從文獻層級指出醫療 LLM 評估平均落後模型發布約 18 個月；本篇在 MedGemma 2 釋出後四天就完成預先設定假設的獨立稽核，並示範只要開放權重的領域模型與其基底模型同時可得，「對照自家基底」這個設計就能由第三方執行: [醫療 LLM 研究愈來愈嚴謹，評到的模型卻愈來愈舊](2026-09-17-medical-llm-evaluation-gap.md)

本篇只以英文選擇題檢查 MedGemma 2 的文字增益；頭部 CT 出血稽核在影像上測同樣的 26B 與 E4B，自由報告在 CQ500 只報出 46.3% 與 4.4% 的顱內出血，漏報幾乎都寫明沒有出血: [頭部 CT 的 VLM 報告漏掉 34–96% 出血，Yes 機率能救回部分](2026-12-17-head-ct-vlm-hemorrhage-underreporting.md)

## 實務的啟發

- **評估醫療後訓練模型時，對照組用它自己的基底模型** — 本研究中 MedGemma 2 與 Gemma 4 共用架構、tokenizer、chat template 與生成設定，預訓練的共同暴露在差值中抵銷，probe 也變成同一串 token 上的配對比較。凡是在開放基底上做醫療後訓練的模型（包括院內自己微調的版本），這個對照都做得到，比與不同世代或不同架構的模型比較更能回答「後訓練加了什麼」。
- **汙染檢查要兩類並用，並先以 positive control 校準** — positive control 顯示 likelihood 與 completion probes 抓得到題目文字的暴露、抓不到只對答案計 loss 的記憶；NOTA-answer 正好相反，而常被當作汙染檢查的選項洗牌兩種都沒抓到。只報其中一類的「沒有汙染」不能當作證據。這是一個劑量很高的控制實驗，真實洩漏較稀疏時兩類檢查的敏感度仍待驗證。
- **報告解碼 protocol 與 token 上限，部署前在自己的上限下重量** — 同一個 MedGemma 2 E4B，greedy 下 thinking 準確率 14.0%、card 取樣下 83.5%；上限 4,096 時在 MedQA 輸給基底近 20 點。若要在邊緣裝置或有延遲限制的流程中使用，thinking off（MedQA 80.2%、中位約 600 tokens）在本研究的設定下是比較划算的選項，但這只是英文選擇題上的結果，臨床任務需另行驗證。
- **不要假設 4B 的增益會轉移到 26B** — 本研究在 26B-A4B 上 MedQA、MMLU medical、MedXpertQA 都沒有看到增益，作者對原因只能列出幾種可能（文字後訓練可能針對 4B 調整、較大基底已具備相關知識、26B 後訓練可能偏重代理與多模態任務）。選用尺寸時應依自己的任務直接比較兩個尺寸與其基底。

## References

- `main` — Seda Bayat Toksöz, Gültekin Işık. *How robust are MedGemma 2's medical gains? An independent, contamination-aware audit against its own base model*. arXiv:2612.12130v1, 2026. HTML：https://arxiv.org/html/2612.12130v1 ；用到的深鏈：[§1](https://arxiv.org/html/2612.12130v1#S1)、[§2.1](https://arxiv.org/html/2612.12130v1#S2.SS1)、[§2.2](https://arxiv.org/html/2612.12130v1#S2.SS2)、[Table 1](https://arxiv.org/html/2612.12130v1#S2.T1)、[§2.3](https://arxiv.org/html/2612.12130v1#S2.SS3)、[Table 2](https://arxiv.org/html/2612.12130v1#S2.T2)、[§2.4](https://arxiv.org/html/2612.12130v1#S2.SS4)、[§2.5](https://arxiv.org/html/2612.12130v1#S2.SS5)、[§2.6](https://arxiv.org/html/2612.12130v1#S2.SS6)、[§2.7](https://arxiv.org/html/2612.12130v1#S2.SS7)、[§2.8](https://arxiv.org/html/2612.12130v1#S2.SS8)、[§2.9](https://arxiv.org/html/2612.12130v1#S2.SS9)、[§2.10](https://arxiv.org/html/2612.12130v1#S2.SS10)、[Table 3](https://arxiv.org/html/2612.12130v1#S2.T3)、[§3.1](https://arxiv.org/html/2612.12130v1#S3.SS1)、[Table 4](https://arxiv.org/html/2612.12130v1#S3.T4)、[§3.2](https://arxiv.org/html/2612.12130v1#S3.SS2)、[Table 5](https://arxiv.org/html/2612.12130v1#S3.T5)、[§3.3.1](https://arxiv.org/html/2612.12130v1#S3.SS3.SSS1)、[Table 6](https://arxiv.org/html/2612.12130v1#S3.T6)、[§3.3.2](https://arxiv.org/html/2612.12130v1#S3.SS3.SSS2)、[Table 7](https://arxiv.org/html/2612.12130v1#S3.T7)、[§3.3.3](https://arxiv.org/html/2612.12130v1#S3.SS3.SSS3)、[Table 8](https://arxiv.org/html/2612.12130v1#S3.T8)、[§3.3.4](https://arxiv.org/html/2612.12130v1#S3.SS3.SSS4)、[Table 9](https://arxiv.org/html/2612.12130v1#S3.T9)、[§3.4](https://arxiv.org/html/2612.12130v1#S3.SS4)、[Table 10](https://arxiv.org/html/2612.12130v1#S3.T10)、[§4.6](https://arxiv.org/html/2612.12130v1#S4.SS6)、[Declarations](https://arxiv.org/html/2612.12130v1#Sx1)、[Appendix A](https://arxiv.org/html/2612.12130v1#A1)、[Appendix B](https://arxiv.org/html/2612.12130v1#A2)、[Appendix C](https://arxiv.org/html/2612.12130v1#A3)、[Table 11](https://arxiv.org/html/2612.12130v1#A4.T11)
- `abstract` — arXiv abstract page, 2612.12130v1：https://arxiv.org/abs/2612.12130v1 （PDF：https://arxiv.org/pdf/2612.12130v1 ；DOI：https://doi.org/10.48550/arXiv.2612.12130）
- `zenodo` — 作者釋出的逐題結果與重算腳本：https://doi.org/10.5281/zenodo.24876261

[Home](../) · [AI Papers](./)
