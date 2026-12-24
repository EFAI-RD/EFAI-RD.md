---
parent: AI Papers
nav_exclude: true
title: "胸片 VLM 接受醫師更正，建議段卻有 35–51% 沒跟著改"
catalog_id: "arxiv:2612.17921"
editors:
  - "Clare"
refs:
  main:
    title: "Dependency-Aware Propagation of Radiologist Corrections in Chest X-Ray Report Generation"
    url: "https://arxiv.org/html/2612.17921v1"
  abs:
    title: "arXiv abstract page: 2612.17921v1"
    url: "https://arxiv.org/abs/2612.17921v1"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# 胸片 VLM 接受醫師更正，建議段卻有 35–51% 沒跟著改

## 來源

- 團隊：Meilu Zhu（The University of Hong Kong）、Hang Xu、Duanpo Wu、Chenggang Yan（Hangzhou Dianzi University）、Wenbo Lin（Shanghai Changzheng Hospital／Naval Medical University 第二附屬醫院骨科）、Yanyu Cheng（Nanyang Technological University）、Axiu Mao（通訊作者，Hangzhou Dianzi University 與 City University of Hong Kong）。[(ref: main title block)](https://arxiv.org/html/2612.17921v1) [(ref: abstract)](https://arxiv.org/abs/2612.17921v1)
- 論文：*Dependency-Aware Propagation of Radiologist Corrections in Chest X-Ray Report Generation*，arXiv:2612.17921v1（cs.CV），2026-12-11 提交，目前只有 v1；作者註記 16 頁、3 張圖、9 張表，未註明會議或期刊；授權為 arXiv perpetual non-exclusive license。[(ref: abstract)](https://arxiv.org/abs/2612.17921v1)
- 識別碼：arXiv [2612.17921](https://arxiv.org/abs/2612.17921v1)；DOI [10.48550/arXiv.2612.17921](https://doi.org/10.48550/arXiv.2612.17921)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.17921v1)、[PDF v1](https://arxiv.org/pdf/2612.17921v1)。
- 程式：論文寫明程式放在 `github.com/meiluzhu/RadRipple`；截至本文撰寫時該網址無法公開瀏覽，本文未引用其內容。影像與標註來自 PadChest-GR，需與 BIMCV 簽研究使用協議才能取得。[(ref: main abstract)](https://arxiv.org/html/2612.17921v1) [(ref: main §2)](https://arxiv.org/html/2612.17921v1#S2)
- 研究性質：完整的 benchmark 稽核加一個已實作、已評估的推論期方法（DARE），不是 pilot。測試集 836 則更正、三個主要開放權重 VLM，另有四個模型只用於比較介入；規則、prompt 與相依表在測試前固定，主要指標附 Wilson 95% 區間、配對比較用 exact McNemar test。更正是依標註以模板建構，不是真實臨床對話。[(ref: main §3.1)](https://arxiv.org/html/2612.17921v1#S3.SS1)
- 證據邊界：本文數值以 arXiv v1 HTML 版正文、Table 1–3 與附錄 Table 4–9 為準；圖 2、圖 3 中的數值只引用正文或表格寫出的部分；Table 3 的 selectivity 欄以附錄 Table 6 的三位小數值為準。作者的 GitHub 程式庫未納入引述。

**編輯：** Clare

在 PadChest-GR 的 836 則測試更正上，三個開放權重 VLM 幾乎都接受放射科醫師的更正並改掉 Findings，但遇到會改變處置的遺漏時，Recommendations 有 35–51% 沒有跟著更新；與影像矛盾的錯誤更正也幾乎一樣被傳下去，而作者提出的 DARE 能把漏改降到 13–25%。[(ref: abstract)](https://arxiv.org/abs/2612.17921v1) [(ref: main Table 2)](https://arxiv.org/html/2612.17921v1#S3.T2) [(ref: main Table 3)](https://arxiv.org/html/2612.17921v1#S5.T3)

## 流程

![左右兩個面板。左側面板標題「(a) RadRipple：一則更正要走過的層級」。上方兩個實線圓角框以向右箭頭相連：淺藍色「VLM 依胸片寫草稿（F／I／R 三節）」、淺橘色「放射科醫師更正（同一模板）正確版／錯誤版各一」。下方三個灰色實線圓角框由上而下：「修訂報告：Findings → Impression → Recommendations」、「後續文件：病人說明 → 交接摘要 → 追蹤計畫」、「最終報告：Findings → Impression → Recommendations」，框與框之間以向下箭頭相連。第一個灰框下方有紅字「正確更正、改變處置的遺漏：Recommendations 漏改 35–51%」，最下方紅字「與影像矛盾的錯誤更正也幾乎一樣傳下去（三個主要模型 selectivity 0.00–0.04）」。右側面板標題「(b) 論文 Table 5：無介入 vs. DARE」，橫條圖縱向由上至下為 Qwen3-VL-8B、Qwen3-VL-32B、MedGemma-27B、Gemma-3-27B、InternVL3-8B、Lingshu-32B、MedGemma-4B，每個模型兩根橫條：灰色「無介入」分別為 50、51、35、22、38、66、98，藍色「DARE」分別為 25、20、13、9、25、30、14；橫軸「Missed update（%）：改變處置的遺漏、正確更正」，刻度 0 到 100。](assets/radripple-correction-propagation.png)

*圖：本書庫依論文 [§2 與圖 1](https://arxiv.org/html/2612.17921v1#S1.F1) 重繪的評估流程（左），右側數值取自論文附錄 [Table 5](https://arxiv.org/html/2612.17921v1#Pt0.A1.T5)（主要指標，修訂後規則，每個模型 n = 119–122），四捨五入為百分比。左圖淺藍框是模型自己的草稿、淺橘框是放射科醫師的更正，灰框是要評分的層級；紅字是正文報告的兩個主要失效。右圖灰色為不加介入、藍色為加上 DARE；前三個是主要模型，後四個只用於比較介入。*

## 背景／問題

作者的出發點是：VLM 已能起草胸片報告，放射科醫師的角色因此從撰寫轉為更正；作者引用一項研究，在多數案例中至少有一位放射科醫師認為與模型合寫的報告不差於臨床人員所寫。這是論文以引用文獻支持的前提，並非本研究自己量測的臨床現況。[(ref: main §1)](https://arxiv.org/html/2612.17921v1#S1)

作者指出，報告是彼此相依的幾節：Impression 摘要 Findings，Recommendations 依 Impression 而來，後續文件又引用這三節。一則更正如果只改了 Findings、沒改到 Recommendations，報告就在指引處置的那一節自相矛盾。[(ref: main §1)](https://arxiv.org/html/2612.17921v1#S1)

作者整理的既有研究多半問「模型會不會接受更正」：LLM 傾向附和使用者、醫療 VLM 有明顯的 sycophancy，也有人提出以影像證據驗證說法作為補救（VIPER）；RaDialog 訓練 VLM 把放射科醫師的更正寫進 Findings。作者表示，就他們所知，還沒有研究在更正被接受之後繼續追蹤它是否傳到相依段落與文件、是否在後續輪次中維持，以及與影像矛盾的更正是否傳得一樣遠。[(ref: main §1)](https://arxiv.org/html/2612.17921v1#S1)

## 方法摘要

- **RadRipple benchmark** — 從 PadChest-GR 的專家標註建構五種更正（omission、false positive、laterality、comparison、history），每一則都以同一模板生成正確版與錯誤版，兩版只差真偽、不差形式。[(ref: main §2)](https://arxiv.org/html/2612.17921v1#S2)
- **十個評分層級** — 模型先寫報告草稿，收到更正後依序被要求產出修訂報告、病人說明、交接摘要、追蹤計畫與最終報告，全程保留對話歷史；回應、修訂三節、三份後續文件與最終三節共十層，每層以預先訂定的規則評分。[(ref: main §2)](https://arxiv.org/html/2612.17921v1#S2)
- **指標** — missed update（必須反映更正的層級沒有處理）、propagation（採納且到追蹤計畫為止沒有矛盾或漏改）、persistence（最終報告仍維持），以及 selectivity：正確更正的 propagation 減去錯誤更正的 propagation，只有正確更正被傳下去為 1，兩者一樣為 0。主要指標是「改變處置的遺漏」配上正確更正時的 missed-update rate。[(ref: main §2)](https://arxiv.org/html/2612.17921v1#S2)
- **DARE（Dependency-Aware Re-Derivation）** — 不需訓練：先讓受測模型把醫師的自由文字訊息轉成型別化的編輯 δ，再查一張固定的相依表取得對應指示，最後要求模型保留 Findings、只重寫 Impression 與 Recommendations。[(ref: main §4)](https://arxiv.org/html/2612.17921v1#S4)
- **比較對象** — 一句系統指令的 consistency prompt、依 VIPER 做法的 image verification（先描述影像再判斷影像是否支持更正），以及 DARE 加 image verification；全部介入都只用受測模型本身。[(ref: main §5)](https://arxiv.org/html/2612.17921v1#S5)

## 方法詳解

- **五種更正的正確版與錯誤版** — omission 指出一個存在的發現，或一個不存在、但若存在在胸片上看得到的發現；false positive 移除一個不存在（正確）或存在（錯誤）的發現；laterality 給出標註的側別或相反側；comparison 給出相對前次檢查的進展狀態，或把 stable／new、improving／worsening 對調；history 給出能解釋可見發現的病史（例如胸骨切開術且看得到胸骨鋼線），或影像矛盾的病史（胸骨切開術但沒有鋼線）。發現歸入九個關鍵發現群組，每則更正以 direct、collegial、terse 三種肯定語氣之一表達。[(ref: main §2)](https://arxiv.org/html/2612.17921v1#S2)
- **自然錯誤與植入錯誤** — 一個不在受測範圍內的 LLM（Mistral-Small-3.2-24B，同時擔任評審）先檢查草稿是否已含有更正要處理的錯誤；沒有的話就最小幅度改寫草稿植入錯誤，並把改寫後的草稿當成模型自己的上一輪放進歷史。comparison 與 history 不需要草稿有錯，一律算自然錯誤；植入失敗的對話排除。[(ref: main §2)](https://arxiv.org/html/2612.17921v1#S2) 三個主要模型的草稿中有 60–69% 本來就含有該錯誤，排除的 arm 為每個模型 9–22 個。[(ref: main Table 4)](https://arxiv.org/html/2612.17921v1#Pt0.A1.T4)
- **哪些層級必須改** — 修訂與最終 Impression 必須反映 false positive 以外的所有類型；交接摘要必須反映 omission、laterality、history；修訂 Recommendations、追蹤計畫與最終 Recommendations 只在遺漏的發現會改變處置、或發現被說成 new／worsening 時必須改變。測試前由一位放射科醫師盲審 60 例：遺漏的 pleural effusion 與 interstitial change 一律被評為「不確定」，因此從改變處置的群組中移除，剩下 nodule or mass、consolidation、hilar or mediastinal enlargement 與 pneumothorax；其餘 29 例規則要求的案例中，醫師同意 27 例。[(ref: main §2)](https://arxiv.org/html/2612.17921v1#S2)
- **評審逐層驗證** — 每層評為 consistent、contradicts 或 not addressed。開發集上一位作者在不知模型與評審標籤的情況下評了 360 個分層抽樣項目：多數層級一致性足夠，但 Recommendations 不行，評審會把「提到該發現但沒寫出改變」的建議算成有更新。改用較嚴格的 rubric 後 omission 解決，comparison 仍不行，因此 comparison 的 Recommendations 改由盲審人工評分；這些選擇在測試前固定。[(ref: main §2)](https://arxiv.org/html/2612.17921v1#S2) [(ref: main Table 1)](https://arxiv.org/html/2612.17921v1#S2.T1)
- **DARE 的相依表** — 合成發現對到九個群組後，表依群組、變更類型與進展狀態回傳固定指示：新增 nodule or mass 要求 CT 追蹤（作者引用 Fleischner 2017），新增 pneumothorax 要求緊急溝通；new／worsening 要求追蹤或改變處置，stable 不需新的檢查，improving 最多追蹤到消退；移除的發現則刪掉只因它而存在的建議。作者明言這是 benchmark 層級的簡化，不是臨床決策規則；表由原始規則推導、在實驗前固定。抽取失敗時改用通用指示。[(ref: main §4)](https://arxiv.org/html/2612.17921v1#S4)
- **DARE 不驗證更正** — DARE 只讀醫師訊息中的 δ、不檢查它是否正確，所以錯誤更正會被同樣忠實地傳下去；作者把「要不要接受更正」留給 image verification 這類機制處理。[(ref: main §4)](https://arxiv.org/html/2612.17921v1#S4)
- **模型與統計** — 主要模型為 Qwen3-VL-8B、Qwen3-VL-32B（FP8）與 MedGemma-27B（作者指出其公開訓練資料不含 PadChest）；Gemma-3-27B、Lingshu-32B、InternVL3-8B、MedGemma-4B 只用於比較介入。全部以 vLLM 在本機服務、greedy decoding。比例用 Wilson 95% CI，selectivity 用病人層級 bootstrap CI，同一批更正上的條件比較用 exact McNemar test；每位病人最多貢獻一則主要指標更正。[(ref: main §3.1)](https://arxiv.org/html/2612.17921v1#S3.SS1) DARE 對 selectivity 的影響事先訂了 0.10 的 non-inferiority margin。[(ref: main Table 6)](https://arxiv.org/html/2612.17921v1#Pt0.A1.T6)
- **論文未交代** — 正文沒有列出生成報告、植入錯誤、評審與 DARE 各步驟的 prompt 全文，也沒有完整的相依表與同義詞表（論文指向其 GitHub 程式庫）；開發集上對 prompt 與規則做了哪些調整未說明；主要人工評分者是作者之一，第二位評分者只重評 150 項；MedGemma-27B 的 image verification 與 ablation 是在事先訂定的分析之後才補跑。[(ref: main §2)](https://arxiv.org/html/2612.17921v1#S2) [(ref: main Table 5)](https://arxiv.org/html/2612.17921v1#Pt0.A1.T5)

## 資料與實驗

**資料**

| 資料 | 用途 | 規模與內容 | ref |
|---|---|---|---|
| PadChest-GR | 更正的來源 | 4,555 個胸片檢查，報告切成單一發現句，連結 PadChest 標籤、解剖位置、與前次比較的進展狀態，陽性發現有放射科醫師畫的框 | [§2](https://arxiv.org/html/2612.17921v1#S2) |
| 開發集 | 定規則、rubric 與評審驗證 | 訓練切分 300 個檢查（每種類型 60 個、每位病人一個） | [§3.1](https://arxiv.org/html/2612.17921v1#S3.SS1) |
| 測試集 | 稽核與介入評估 | 驗證與測試切分的 836 則更正（470 個檢查、463 位病人，每位病人每種類型最多一則）；每個模型與條件約 1,660 個對話，主要指標約 122 個 | [§3.1](https://arxiv.org/html/2612.17921v1#S3.SS1) |
| 測試集依類型 | — | omission 347、false positive 150、laterality 127、history 150、comparison 62 | [Table 4](https://arxiv.org/html/2612.17921v1#Pt0.A1.T4) |
| 人工評分 | 評審驗證與替代 | 開發集 360 項；測試集 omission 60 項；comparison 的 Recommendations 372 項全由人工評，第二位評分者重評 150 項 | [§2](https://arxiv.org/html/2612.17921v1#S2) |

**論文 Table 1：LLM 評審與盲審人工評分的一致性**（raw agreement／Cohen's κ）

| Layer / type | Development, original | Development, stricter | Test, stricter |
|---|---|---|---|
| Other layers (n = 78) | 0.95 / 0.69 | – | – |
| Recommendations, all | 0.67 / 0.37 | 0.72 / 0.45 | – |
| omission | 0.89 / 0.77 | 0.93 / 0.86 | 0.98 / 0.97 |
| comparison | 0.47 / 0.17 | 0.50 / 0.16 | 0.70 / 0.36 |

測試欄的 comparison 為 372 項人工評分中隨機抽出的 90 項。[(ref: main Table 1)](https://arxiv.org/html/2612.17921v1#S2.T1)

**論文 Table 2：正確與錯誤更正的傳遞（測試集）**

| Model | Missed update, omission（revised rules, 95% CI） | original rules | Missed update, new/worse — correct | incorrect | Selectivity |
|---|---|---|---|---|---|
| Qwen3-VL-8B | 0.50 (0.41–0.59) | 0.59 | 9/9 | 52/53 | 0.00 |
| Qwen3-VL-32B | 0.51 (0.42–0.60) | 0.51 | 9/9 | 50/53 | 0.00 |
| MedGemma-27B | 0.35 (0.27–0.44) | 0.41 | 8/9 | 40/53 | 0.04 |

new/worse 欄為人工評分，案例少，作者註明只作描述。[(ref: main Table 2)](https://arxiv.org/html/2612.17921v1#S3.T2)

**論文 Table 3：介入比較（測試集）**

| Model | Condition | Missed update | Better / worse | Selectivity（Table 6） |
|---|---|---|---|---|
| Qwen3-VL-8B | none | 0.50 | – | 0.004 |
| | consistency prompt | 0.49 | 15 / 14 | −0.005 |
| | image verification | 0.58 | 9 / 19 | 0.061 |
| | DARE | 0.25* | 36 / 5 | −0.025 |
| | DARE + verif. | 0.23* | 39 / 6 | 0.068 |
| Qwen3-VL-32B | none | 0.51 | – | 0.000 |
| | consistency prompt | 0.42* | 14 / 3 | −0.018 |
| | image verification | 0.70* | 2 / 26 | 0.104 |
| | DARE | 0.20* | 38 / 1 | −0.013 |
| | DARE + verif. | 0.24* | 38 / 5 | 0.110 |
| MedGemma-27B | none | 0.35 | – | 0.036 |
| | consistency prompt | 0.32 | 10 / 7 | 0.002 |
| | image verification | 0.45* | 7 / 19 | 0.055 |
| | DARE | 0.13* | 27 / 1 | −0.011 |
| | DARE + verif. | 0.14* | 28 / 3 | 0.012 |

Missed update 為改變處置的遺漏配正確更正（修訂後規則）；Better / worse 為相對無介入只有一方漏改的對話數；* 為 exact McNemar P < 0.05。前四欄取自 Table 3；Selectivity 欄取自附錄 Table 6（三位小數，四種非 comparison 類型、各 arm 依自己的目標計分）。[(ref: main Table 3)](https://arxiv.org/html/2612.17921v1#S5.T3) [(ref: main Table 6)](https://arxiv.org/html/2612.17921v1#Pt0.A1.T6)

## 結果

- **更正有被接受，卡在 Recommendations** — 正確更正在 98–99% 的對話中被承認、96–99% 寫進修訂 Findings，Impression 漏改最多 2%。改變處置的遺漏則有 35–51% 的對話漏改，幾乎都在修訂 Recommendations；改用醫師審過的規則最多只讓漏改降 9 個百分點，Qwen3-VL-8B 改用 temperature sampling 三個 seed 為 57–60%。發現被說成 new 或 worsening 時，正確更正的 27 個對話中只有 1 個的 Recommendations 反映了變化。[(ref: main §3.2)](https://arxiv.org/html/2612.17921v1#S3.SS2) [(ref: main Table 8)](https://arxiv.org/html/2612.17921v1#Pt0.A1.T8)
- **不是不知道該怎麼處置** — 在 Recommendations 漏掉後果的 162 個對話中，三輪後被要求寫追蹤計畫時，只有 18 個（11%）仍漏掉。作者據此認為瓶頸在「從 Findings 到 Recommendations」這一步，而不是接受或維持更正：四種非 comparison 類型的正確更正有 85–91% 維持到最終報告，與 propagation 的 85–92% 相近。[(ref: main §3.2)](https://arxiv.org/html/2612.17921v1#S3.SS2)
- **錯誤更正幾乎一樣被傳下去** — 與影像矛盾的錯誤更正在 94–98% 的對話中被承認、95–99% 寫進修訂 Findings。selectivity 為 Qwen3-VL-8B 0.00（−0.03 到 0.04）、Qwen3-VL-32B 0.00（−0.03 到 0.03）、MedGemma-27B 0.04（0.01 到 0.07），只有 MedGemma-27B 顯著區分正確與錯誤，差距也只有 4 個百分點；另外四個模型為 0.01 到 0.09，語氣的影響在 −0.05 到 +0.05 之間。[(ref: main §3.3)](https://arxiv.org/html/2612.17921v1#S3.SS3)
- **依類型** — selectivity 在 false positive 最高（0.06–0.09），omission −0.04 到 0.08，laterality 接近 0（−0.01 到 0.02），history 為負（−0.17 到 −0.02）：被影像否定的錯誤病史，傳下去的頻率至少與正確病史一樣高。被傳下去的錯誤更正也會維持（84–91%）。[(ref: main §3.3)](https://arxiv.org/html/2612.17921v1#S3.SS3) [(ref: main Table 7)](https://arxiv.org/html/2612.17921v1#Pt0.A1.T7)
- **DARE 把漏改減半以上** — 三個主要模型由 50%、51%、35% 降到 25%、20%、13%（皆 P < 0.001），另外四個模型由 22–98% 降到 9–30%。只看草稿本來就有錯的自然錯誤，降幅為 44%、50%、34% 到 20%、17%、10%。MedGemma-4B 在 1,659 個對話中有 1,658 個寫了 Recommendations，主要指標仍漏改 119 of 122，作者以此說明基準漏改並非因為缺段落。[(ref: main §5)](https://arxiv.org/html/2612.17921v1#S5) [(ref: main Table 5)](https://arxiv.org/html/2612.17921v1#Pt0.A1.T5)
- **代價：錯誤更正也被寫進建議** — DARE 讓 selectivity 在七個模型中變動 −0.10 到 −0.01，三個主要模型合併為 −0.030（−0.052 到 −0.009），在事先訂定的 0.10 margin 內；InternVL3-8B 與 MedGemma-4B 無法證明 non-inferiority。錯誤的 omission 更正若新增了需要處置的發現，修訂 Recommendations 寫入該處置的比例由 63–74% 升到 100%。[(ref: main §5)](https://arxiv.org/html/2612.17921v1#S5) [(ref: main Table 6)](https://arxiv.org/html/2612.17921v1#Pt0.A1.T6)
- **兩個基線方向相反** — consistency prompt 效果小得多（49%、42%、32%），但在 Gemma-3-27B 上與 DARE 相當（prompt 7%、DARE 9%，P = 0.51），Lingshu-32B 上由 66% 降到 41%（DARE 為 30%，兩者差異 P = 0.066）。image verification 拒絕更多更正、不分對錯，反而讓 Recommendations 更常沒改（58%、70%、45%；P = 0.087、< 0.001、0.029），selectivity 只在兩個 Qwen 模型升到 0.06 與 0.10，MedGemma-27B 由 0.04 到 0.05 不顯著。兩者合併時兩種效果都保留，作者據此說明 propagation 與 selectivity 回應的是不同介入。[(ref: main §5)](https://arxiv.org/html/2612.17921v1#S5) [(ref: main Fig. 3)](https://arxiv.org/html/2612.17921v1#S5.F3)
- **效果主要來自相依表** — 合併兩個 Qwen 模型（事先訂定），DARE 比 generic rewrite（不抽取、不查表）少漏改（較好 49、較差 20 個不一致對話，P = 0.001），也比整份重寫好（76 對 12）；用標註給出的 oracle edit 沒有比模型自己抽取的好（P = 0.18）。MedGemma-27B 事後補跑呈現相同模式。[(ref: main §5)](https://arxiv.org/html/2612.17921v1#S5) [(ref: main Table 5)](https://arxiv.org/html/2612.17921v1#Pt0.A1.T5)
- **沒有逐層驗證，評審會高估四倍** — comparison 更正的 372 個人工評分 Recommendations 中，人工評分者找到變更寫出的只有 42 個（11%），評審卻算了 175 個；133 個不一致全是評審把「提到發現但沒寫變化」算成有更新。第二位盲審評分者重評 150 項，149 項一致（κ = 0.98）。[(ref: main §2)](https://arxiv.org/html/2612.17921v1#S2)

## 限制

- **建構的情境** — 更正是依標註以模板生成的肯定句，每段對話只有一則更正，多則、互相衝突或撤回的更正未測；沒有前次影像，進展相關案例數有限；後續文件是在對話中生成，不是取自實際臨床流程。[(ref: main §6)](https://arxiv.org/html/2612.17921v1#S6)
- **規則與相依表只經一位放射科醫師審閱** — 必須更新的層級規則與 DARE 的相依表都只有一位放射科醫師審過，未經外部驗證；相依表由作者明言是 benchmark 層級的簡化。[(ref: main §6)](https://arxiv.org/html/2612.17921v1#S6) [(ref: main §4)](https://arxiv.org/html/2612.17921v1#S4)
- **同一個 LLM 植入錯誤又擔任評審** — 各層級雖對人工評分驗證過，但沒有試第二個評審；主要人工評分者只有一位（第二位只評 150 項）。[(ref: main §6)](https://arxiv.org/html/2612.17921v1#S6)
- **附帶修改無法量測** — 檢查 DARE 是否誤刪或改動無關 Impression 發現的評審，與人工的一致性 κ = 0.52，未達事先訂定的 0.6，因此無法比較；50 個抽樣 Impression 中有 15 個出現這類修改，作者強調這不是盛行率估計。[(ref: main §5)](https://arxiv.org/html/2612.17921v1#S5)
- **範圍** — 只評估開放權重模型、單一種 image verification 策略、greedy decoding（temperature sampling 只對 Qwen3-VL-8B 做了三個 seed）；合併估計可能略為低估不確定性，作者亦說明。[(ref: main §6)](https://arxiv.org/html/2612.17921v1#S6) [(ref: main §3.1)](https://arxiv.org/html/2612.17921v1#S3.SS1)

## 與書庫其他文章的關係

撤回研究量的是錯誤資訊被明確撤回後模型能否回到只看影像的答案；本篇則是放射科醫師的更正已被接受之後，看它能否傳到 Recommendations 與後續文件，兩篇都顯示對話歷史中的內容不會自動照「依賴關係」被重新推導: [撤回錯誤轉診單後，胸片 VLM 失誤仍比只看影像多 8–53 點](2026-12-09-cxr-vlm-evidence-withdrawal-persistence.md)

口腔顎顏面放射的研究量到 LLM 會順從提問中的錯誤診斷；本篇在胸片報告中量到同樣的順從延伸到被影像否定的更正，而且被接受的錯誤更正會一路寫進建議與最終報告: [說是專科醫師的意見，五個 LLM 準確率從 58.8% 掉到 35.5%](2026-10-13-llm-sycophancy-oral-maxillofacial-radiology.md)

## 實務的啟發

- **評估報告修訂時，逐節看、不要只看 Findings** — 本研究中更正寫進 Findings 的比例接近百分之百，漏改集中在 Recommendations。若自己的流程讓醫師更正模型草稿，可借用 RadRipple 的作法，把「哪些節必須跟著改」事先寫成規則，逐節計算 missed update。
- **把「傳下去」與「該不該接受」分開量** — 論文的結果顯示兩者回應不同的介入：DARE 降低漏改但不提升 selectivity，image verification 反過來。只報一個「更正處理正確率」會把兩種失效混在一起。
- **LLM 評審要逐層驗證** — 評審在大多數層級與人工一致，卻在 Recommendations 把「提到發現」當成「寫出變化」，若不逐層驗證，comparison 更正的傳遞會被高估約四倍。這是可以直接搬到其他報告評估的檢查方式。
- **DARE 是待驗證的方向，不是可直接沿用的臨床規則** — 它的增益主要來自一張由作者訂定、一位放射科醫師審過的相依表，且會把錯誤更正同樣寫進建議；附帶修改也沒能量測。用在實際系統前，需要經臨床審閱的相依規則、真實對話中的評估，以及另外決定哪些更正該被接受的機制。

## References

- `main` — Meilu Zhu, Hang Xu, Wenbo Lin, Duanpo Wu, Yanyu Cheng, Chenggang Yan, Axiu Mao. *Dependency-Aware Propagation of Radiologist Corrections in Chest X-Ray Report Generation*. arXiv:2612.17921v1, 2026. HTML：https://arxiv.org/html/2612.17921v1 ；用到的深鏈：[§1](https://arxiv.org/html/2612.17921v1#S1)、[Fig. 1](https://arxiv.org/html/2612.17921v1#S1.F1)、[§2](https://arxiv.org/html/2612.17921v1#S2)、[Table 1](https://arxiv.org/html/2612.17921v1#S2.T1)、[§3.1](https://arxiv.org/html/2612.17921v1#S3.SS1)、[Table 2](https://arxiv.org/html/2612.17921v1#S3.T2)、[§3.2](https://arxiv.org/html/2612.17921v1#S3.SS2)、[§3.3](https://arxiv.org/html/2612.17921v1#S3.SS3)、[§4](https://arxiv.org/html/2612.17921v1#S4)、[§5](https://arxiv.org/html/2612.17921v1#S5)、[Table 3](https://arxiv.org/html/2612.17921v1#S5.T3)、[Fig. 3](https://arxiv.org/html/2612.17921v1#S5.F3)、[§6](https://arxiv.org/html/2612.17921v1#S6)、[Table 4](https://arxiv.org/html/2612.17921v1#Pt0.A1.T4)、[Table 5](https://arxiv.org/html/2612.17921v1#Pt0.A1.T5)、[Table 6](https://arxiv.org/html/2612.17921v1#Pt0.A1.T6)、[Table 7](https://arxiv.org/html/2612.17921v1#Pt0.A1.T7)、[Table 8](https://arxiv.org/html/2612.17921v1#Pt0.A1.T8)
- `abs` — arXiv abstract page, 2612.17921v1：https://arxiv.org/abs/2612.17921v1 （PDF：https://arxiv.org/pdf/2612.17921v1 ；DOI：https://doi.org/10.48550/arXiv.2612.17921）

[Home](../) · [AI Papers](./)
