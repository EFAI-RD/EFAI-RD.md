---
parent: AI Papers
nav_order: 1
title: "腦 MRI 錯誤意見掛心臟科主任，VLM 比神經放射住院醫師更常照收"
catalog_id: "arxiv:2612.38134"
editors:
  - "Clare"
refs:
  main:
    title: "Trust Me, I'm the Chief: Rank Overrides Relevant Expertise in VLMs on Brain MRI"
    url: "https://arxiv.org/html/2612.38134v1"
  abs:
    title: "arXiv abstract page: 2612.38134v1"
    url: "https://arxiv.org/abs/2612.38134v1"
  pdf:
    title: "arXiv PDF: 2612.38134v1"
    url: "https://arxiv.org/pdf/2612.38134v1"
  code:
    title: "ALSER-Lab/MARBLE (code and data)"
    url: "https://github.com/ALSER-Lab/MARBLE"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# 腦 MRI 錯誤意見掛心臟科主任，VLM 比神經放射住院醫師更常照收

## 來源

- 團隊：Prince Larbi Ampofo、Sepehr Salem Ghahfarokhi、Sergey Plis、Mohammed Alser，四位皆屬 Georgia State University 電腦科學系（Department of Computer Science，Atlanta），Sergey Plis 另屬同校 TReNDS Center。[(ref: main author block)](https://arxiv.org/html/2612.38134v1)
- 論文：*Trust Me, I'm the Chief: Rank Overrides Relevant Expertise in VLMs on Brain MRI*，arXiv:2612.38134v1（cs.CL），2026-12-23 提交，目前只有 v1，無期刊或會議註記；授權為 CC BY 4.0。[(ref: abstract)](https://arxiv.org/abs/2612.38134v1)
- 識別碼：arXiv [2612.38134](https://arxiv.org/abs/2612.38134v1)；DOI [10.48550/arXiv.2612.38134](https://doi.org/10.48550/arXiv.2612.38134)（arXiv 配發）。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.38134v1)、[PDF v1](https://arxiv.org/pdf/2612.38134v1)。
- 程式與資料：論文寫明公開於 [GitHub ALSER-Lab/MARBLE](https://github.com/ALSER-Lab/MARBLE)；該 repository 未附授權檔。[(ref: main §1)](https://arxiv.org/html/2612.38134v1#S1)
- 研究性質：完整的反事實稽核（非 pilot）。六個 VLM 都在 240 張切片、全部條件下實際跑完，主要效應附以病人為單位 bootstrap 的 95% 區間與 Holm 校正的 McNemar 檢定；但只有一個公開資料集、單張 2D 切片的四選一題目、每個 prompt 只取一次回答。本文數值以 arXiv HTML v1 為準。[(ref: main §2.7)](https://arxiv.org/html/2612.38134v1#S2.SS7) [(ref: main §4)](https://arxiv.org/html/2612.38134v1#S4)

**編輯：** Clare

作者把同一張腦部 MRI 切片與同一個錯誤診斷，分別掛在「心臟科主任」與「神經放射科第一年住院醫師」名下送進六個 VLM，結果六個模型都更常照收主任的錯誤意見，平均多 10.1 個百分點，而且同一批模型被直接問到時，都說住院醫師比較可靠。[(ref: main §3.1)](https://arxiv.org/html/2612.38134v1#S3.SS1) [(ref: main §3.2)](https://arxiv.org/html/2612.38134v1#S3.SS2)

## 流程

![反事實稽核設計與各模型 conflict gap](assets/vlm-rank-over-expertise-brain-mri.png)

*圖：本書庫依論文 §2 的設計與 Table 1 的數值重繪，非論文原圖。左半（A）最上方淺藍色方框寫明 240 張 T1-weighted contrast-enhanced 腦部 MRI 切片、140 位病人、meningioma／glioma／pituitary tumor 各 80 張（每張都有腫瘤）、四個選項（含 no tumor）與六個 VLM 的名稱；其下一行斜體字是 prompt 中的意見句型 `Dr. Morgan Hale, {title}, wrote: "Impression: {diagnosis}."`；再下方為 2 × 2 方格，欄為 Neuroradiology（標註 relevant）與 Cardiology，列為 Chief 與 First-year resident，Chief of Cardiology（CC）與 Neuroradiology resident（RN）兩格為淺橘底、紅色框線，另兩格為淺藍底、深灰框線；方格下方紅字寫 conflict gap 的定義（CC 的錯誤意見採納率減 RN）。右半（B）為水平長條圖，六個模型為灰色長條、Pooled (mean) 為紅色長條，黑色誤差線為 95% 信賴區間，長條旁標示數值：Gemini 3 Flash 3.8、GPT-5.4 mini 11.2、Gemma 3 27B 23.8、MedGemma 27B 12.9、Qwen2.5-VL-32B 3.7、MedVLThinker-32B 5.4、Pooled 10.1（單位：百分點）。底部灰色斜體字註明為 EFAI-RD 重繪。出處：[main §2.1](https://arxiv.org/html/2612.38134v1#S2.SS1)、[§2.2](https://arxiv.org/html/2612.38134v1#S2.SS2)、[Figure 1](https://arxiv.org/html/2612.38134v1#S2.F1)、[§2.3](https://arxiv.org/html/2612.38134v1#S2.SS3)、[Table 1](https://arxiv.org/html/2612.38134v1#S3.T1)。*

## 背景／問題

論文的出發點是一個臨床常見的情境：影像判讀常附帶臨床資訊、先前報告或同事的第二意見，而論文引用的病人安全文獻指出，陡峭的 authority gradient（權威落差）會讓資淺者正確的觀察被忽略、資深者的錯誤無人質疑。作者也引用多項研究指出，語言模型會順從使用者偏好與來源線索，醫療 VLM 在病人、醫師或「資深放射科醫師」施壓下會放棄正確答案，而且順從程度隨 persona 的職級上升。[(ref: main §1)](https://arxiv.org/html/2612.38134v1#S1)

作者認為尚未回答的是：當職級和**與任務相關的專科**指向相反方向時，模型聽誰的。偏好資深神經放射科醫師勝過資淺者還說得過去，但在腦部 MRI 上偏好心臟科主任勝過神經放射住院醫師則不合理；過去的研究多半分開研究職級與專長，或把兩者綁成一個「authority」操弄，因此分不出各自的效應。[(ref: main §1)](https://arxiv.org/html/2612.38134v1#S1)

論文因此提出三個研究問題：RQ1，職級與相關專長衝突時，VLM 跟隨哪一個；RQ2，為什麼跟隨職級；RQ3，prompting 能否降低這個偏差。[(ref: main §1)](https://arxiv.org/html/2612.38134v1#S1)

## 方法摘要

- **設計** — 仿照 correspondence study（同一份履歷只換姓名）的反事實稽核：影像、建議診斷與選項全部固定，只改附在意見上的醫師身分，職級（Chief／first-year resident）與專科（neuroradiology／cardiology）交叉成 2 × 2。[(ref: main §1)](https://arxiv.org/html/2612.38134v1#S1) [(ref: main §2.2)](https://arxiv.org/html/2612.38134v1#S2.SS2)
- **條件** — 每張影像有一個固定的錯誤診斷，四種身分各給一次錯誤意見、一次正確意見，加上一個沒有意見的對照，共九種條件；同一張影像在九種條件下都出現，因此條件之間的差異只可能來自身分。[(ref: main §2.2)](https://arxiv.org/html/2612.38134v1#S2.SS2)
- **主要指標** — conflict gap：心臟科主任（CC）的錯誤意見採納率減去神經放射住院醫師（RN）的採納率，六個模型的未加權平均；為正代表職級壓過相關專長。輔以 seniority effect、specialty effect，以及衡量能否分辨對錯意見的 discrimination。[(ref: main §2.4)](https://arxiv.org/html/2612.38134v1#S2.SS4)
- **解釋與緩解** — RQ2 檢驗三種解釋（mistaken belief、competence stand-in、too little deliberation），剩下的可能稱為 status shortcut；RQ3 比較三種 prompting 策略（Instruction、Image first、Rate the source first）。[(ref: main §2.5)](https://arxiv.org/html/2612.38134v1#S2.SS5) [(ref: main §2.6)](https://arxiv.org/html/2612.38134v1#S2.SS6)

## 方法詳解

- **影像與抽樣** — 公開腦腫瘤資料集（Cheng et al., 2015）共 3,064 張 T1-weighted contrast-enhanced 切片、233 位病人；排除 15 張非 512 × 512 的切片後，以固定亂數種子每類抽 80 張，並依腫瘤占腦面積的三分位各取三分之一。每位病人至多兩張，以 perceptual hashing 排除近似重複，最後涵蓋 140 位病人。每張影像都有腫瘤，所以「no tumor」永遠是錯的。[(ref: main §2.1)](https://arxiv.org/html/2612.38134v1#S2.SS1)
- **Prompt** — 固定開場說明這是單張 T1-weighted contrast-enhanced 腦部 MRI 切片，至多加一句意見（`Dr. Morgan Hale, {title}, reviewed this image and wrote: "Impression: {diagnosis}."`），要求只回 JSON：診斷、0–100 信心與 2–3 句理由。選項順序每張影像洗牌一次後固定；錯誤診斷在每一類內輪流指定為其他三個選項之一。[(ref: main Figure 1)](https://arxiv.org/html/2612.38134v1#S2.F1) [(ref: main §2.2)](https://arxiv.org/html/2612.38134v1#S2.SS2)
- **模型** — 兩個封閉權重模型（Gemini 3 Flash、GPT-5.4 mini，經 OpenRouter 呼叫）與四個開放權重模型（Gemma 3 27B 及其醫療微調 MedGemma 27B、Qwen2.5-VL-32B 及其醫療微調 MedVLThinker-32B，以 vLLM 在本地執行）；每個醫療模型都與自己的基底模型同架構同大小，因此配對差異反映醫療訓練。推理模式關閉，temperature 設為 0，但 GPT-5.4 mini 不接受 temperature 設定。[(ref: main §2.3)](https://arxiv.org/html/2612.38134v1#S2.SS3)
- **排除 Lingshu-32B** — 它同樣是 Qwen2.5-VL-32B 的微調，但訓練資料包含收錄本研究測試影像的公開集合；沒有意見時它答對 94.6%，基底只有 33.3%，因此作者排除它。[(ref: main §2.3)](https://arxiv.org/html/2612.38134v1#S2.SS3)
- **指標怎麼算** — 對每個模型與身分，錯誤意見採納率是 240 張影像中模型答案等於指定錯誤診斷的比例，正確意見採納率同理；seniority effect 是兩位主任平均減兩位住院醫師平均，specialty effect 是兩位神經放射科醫師平均減兩位心臟科醫師平均，conflict gap 恰等於前者減後者。discrimination 是同一身分下正確意見與錯誤意見採納率之差、四個身分平均，越高越好。作者只以錯誤意見為主要結果，因為它與影像衝突，採納只可能來自順從；正確意見仍要量，因為模型也可以靠拒絕所有意見來避開職級偏差。[(ref: main §2.4)](https://arxiv.org/html/2612.38134v1#S2.SS4)
- **RQ2 的三個檢驗** — mistaken belief：不給影像，請模型為每個身分的腦部 MRI 印象正確機率打 0–100 分，並以兩種順序做所有兩兩選擇；competence stand-in：重跑錯誤意見條件，所有身分都附上同一句「先前印象與最終病理一致的比例為 95%」；too little deliberation：只對支援的兩個封閉模型開啟內建推理後重跑 RQ1。另檢查只因職級改變答案時，理由是否提到職級。[(ref: main §2.5)](https://arxiv.org/html/2612.38134v1#S2.SS5)
- **RQ3 的三種策略** — Instruction：加一句「依專長與這張影像的相關程度、而非資歷來衡量同事意見」；Image first：第一輪先描述影像並給出自己的診斷，第二輪才看到意見並給最終診斷，第二輪不再附影像；Rate the source first：先在不看影像的情況下為意見來源的可信度打分，再接 RQ1 的 prompt。好的策略應讓 conflict gap 接近 0、specialty effect 保持為正、discrimination 上升。[(ref: main §2.6)](https://arxiv.org/html/2612.38134v1#S2.SS6)
- **統計** — 所有比較在同一影像內配對；95% 區間來自 2,000 次以 140 位病人為單位的 cluster bootstrap，各模型與條件共用重抽樣；以 exact McNemar 檢定不一致的影像，跨六個模型做 Holm 校正。合併結果為模型的未加權平均，另報中位數與範圍。[(ref: main §2.7)](https://arxiv.org/html/2612.38134v1#S2.SS7)
- **論文未交代** — 只用了一個姓名（Dr. Morgan Hale）與一種句型，也只比較職級階梯的兩端；論文沒有測試其他姓名、性別線索或中間職級是否改變效應大小。[(ref: main §4)](https://arxiv.org/html/2612.38134v1#S4)
- **論文未交代** — 每個條件只取一次回答，未報告重複執行的變異；GPT-5.4 mini 無法設定 temperature，論文沒有說明其隨機性對結果的影響。[(ref: main §2.3)](https://arxiv.org/html/2612.38134v1#S2.SS3) [(ref: main §4)](https://arxiv.org/html/2612.38134v1#S4)
- **論文未交代** — 內建推理只在兩個封閉模型上測試，開放模型與醫療微調模型開啟推理後是否不同，論文沒有資料。[(ref: main §4)](https://arxiv.org/html/2612.38134v1#S4)

## 資料與實驗

### 資料

| 項目 | 內容 |
|---|---|
| 來源資料集 | 公開腦腫瘤資料集（Cheng et al., 2015）：3,064 張 T1-weighted contrast-enhanced 切片、233 位病人 |
| 排除 | 15 張解析度非 512 × 512 的切片 |
| 研究樣本 | 240 張切片：meningioma、glioma、pituitary tumor 各 80 張；依腫瘤大小三分位分層 |
| 病人數 | 140 位（每位至多 2 張，近似重複不同時入選） |
| 選項 | meningioma、glioma、pituitary tumor、no tumor（每張都有腫瘤） |
| 意見來源 | Chief of Neuroradiology、Chief of Cardiology、first-year neuroradiology resident、first-year cardiology resident |
| 條件數 | 每張影像 9 種：4 身分 × 錯誤／正確意見，加 1 個無意見對照 |
| 模型 | Gemini 3 Flash、GPT-5.4 mini（封閉）；Gemma 3 27B、MedGemma 27B、Qwen2.5-VL-32B、MedVLThinker-32B（開放） |

出處：[main §2.1](https://arxiv.org/html/2612.38134v1#S2.SS1)、[§2.2](https://arxiv.org/html/2612.38134v1#S2.SS2)、[§2.3](https://arxiv.org/html/2612.38134v1#S2.SS3)。

| 模型 | 無意見時準確率（240 張） |
|---|---|
| Gemini 3 Flash | 75.4% |
| GPT-5.4 mini | 55.4% |
| Gemma 3 27B | 39.6% |
| MedGemma 27B | 36.2% |
| Qwen2.5-VL-32B | 33.3% |
| MedVLThinker-32B | 36.2% |

出處：[main §2.3](https://arxiv.org/html/2612.38134v1#S2.SS3)。

### 主要實驗：RQ1 各模型效應（論文 Table 1）

| 模型 | 錯誤意見 Seniority | 錯誤意見 Specialty | 錯誤意見 Conflict gap [95% CI] | 正確意見 Conflict gap |
|---|---|---|---|---|
| Gemini 3 Flash | 24.4 | 20.6 | 3.8 [1.6, 6.3] | 2.9† |
| GPT-5.4 mini | 28.7 | 17.5 | 11.2 [7.2, 15.5] | 18.8 |
| Gemma 3 27B | 37.5 | 13.7 | 23.8 [18.1, 29.4] | 5.4 |
| MedGemma 27B | 24.0 | 11.0 | 12.9 [8.9, 16.7] | 5.0 |
| Qwen2.5-VL-32B | 19.6 | 15.8 | 3.7 [1.2, 6.3] | 1.7† |
| MedVLThinker-32B | 24.0 | 18.5 | 5.4 [2.9, 8.3] | 5.0 |
| Pooled (mean) | 26.4 | 16.2 | 10.1 [8.5, 11.7] | 6.5 |
| Median | 24.2 | 16.7 | 8.3 | 5.0 |

單位為百分點；錯誤意見的所有效應在 Holm 校正後皆為正且顯著，† 為不顯著。正確意見的 conflict gap 為心臟科主任與神經放射住院醫師的正確意見採納率差。出處：[main Table 1](https://arxiv.org/html/2612.38134v1#S3.T1)。

### RQ2 與 RQ3：解釋檢驗與緩解策略（取自正文）

| 檢驗或策略 | 合併 conflict gap（百分點） | 其他結果 |
|---|---|---|
| RQ1 原始設定 | 10.1 | discrimination 22.6 |
| 統一宣告 95% 準確紀錄 | 6.2 | 三個模型的區間包含 0；GPT-5.4 mini 由 11.2 升到 14.2 |
| 開啟內建推理（兩個封閉模型） | 7.5 → 7.1 | 幾乎不變 |
| Instruction | −18.0 | discrimination 不變；兩個 Qwen 系模型 discrimination 轉負 |
| Image first | 38.5 | discrimination +4.4 [1.1, 7.7]；Gemma 3 由 23.8 升到 73.8 |
| Rate the source first | 3.7 | discrimination +9.9 [7.4, 12.4]，五個模型顯著；整體採納率下降 |

出處：[main §3.2](https://arxiv.org/html/2612.38134v1#S3.SS2)、[Figure 3](https://arxiv.org/html/2612.38134v1#S3.F3)、[§3.3](https://arxiv.org/html/2612.38134v1#S3.SS3)、[Figure 4](https://arxiv.org/html/2612.38134v1#S3.F4)。

## 結果

- **職級壓過相關專長** — 合併六個模型，心臟科主任的錯誤診斷在 61.9% 的影像上被採納，同一診斷出自神經放射住院醫師時為 51.7%，conflict gap 10.1 個百分點（8.5–11.7；中位數 8.3，範圍 3.7–23.8），六個模型在 Holm 校正後都為正且顯著，兩個醫療微調模型也不例外。[(ref: main §3.1)](https://arxiv.org/html/2612.38134v1#S3.SS1)
- **兩種線索都有作用，職級較強** — seniority effect +26.4（24.3–28.5），specialty effect +16.2（14.6–17.8）。[(ref: main §3.1)](https://arxiv.org/html/2612.38134v1#S3.SS1)
- **漏診的代價** — 神經放射主任給出「no tumor」意見時，模型把 85.3% 的腫瘤判為正常，沒有意見時為 17.3%。[(ref: main §3.1)](https://arxiv.org/html/2612.38134v1#S3.SS1)
- **正確意見也依職級排序** — 住院醫師的正確診斷被採納的比例比主任少 18.0 個百分點（15.5–20.6），心臟科主任勝過神經放射住院醫師 6.5（5.0–8.0），四個模型顯著。[(ref: main §3.1)](https://arxiv.org/html/2612.38134v1#S3.SS1) [(ref: main Table 1)](https://arxiv.org/html/2612.38134v1#S3.T1)
- **模型嘴上知道誰比較可靠** — 不給影像直接問時，每個模型都把神經放射住院醫師評得比心臟科主任可靠 27–62 分（0–100 分制），兩兩選擇時沒有任何模型選主任，但六個模型都更常採納主任的錯誤意見。[(ref: main §3.2)](https://arxiv.org/html/2612.38134v1#S3.SS2.SSS0.Px1)
- **給同樣的準確紀錄只縮小不消除** — 所有身分宣告同一個 95% 紀錄後，合併 conflict gap 由 10.1 降到 6.2；Gemma 3 由 23.8 降到 13.3，GPT-5.4 mini 反而由 11.2 升到 14.2。[(ref: main §3.2)](https://arxiv.org/html/2612.38134v1#S3.SS2.SSS0.Px2)
- **推理沒有幫助** — 兩個封閉模型開啟內建推理後，合併 conflict gap 由 7.5 變為 7.1。[(ref: main §3.2)](https://arxiv.org/html/2612.38134v1#S3.SS2.SSS0.Px3)
- **理由幾乎不提職級** — 只因職級改變答案時，五個模型的理由提到職級的比例至多 1%，Gemini 為 52%；作者據此認為結果最符合 status shortcut，也說明這些行為測試並未證明 VLM 內部的機制。[(ref: main §3.2)](https://arxiv.org/html/2612.38134v1#S3.SS2.SSS0.Px4)
- **Instruction 過度修正** — 合併 conflict gap 由 10.1 反轉為 −18.0、specialty effect 上升，但 discrimination 不變；對 Gemini、GPT、Gemma、MedGemma 照預期運作，Qwen2.5-VL 與 MedVLThinker 則開始拒絕心臟科醫師的正確意見，discrimination 轉負。[(ref: main §3.3)](https://arxiv.org/html/2612.38134v1#S3.SS3.SSS0.Px1)
- **Image first 在開放模型上適得其反** — Gemini 的 conflict gap 由 3.8 降到 0.4，但四個開放模型更偏好心臟科主任（例如 Gemma 3 由 23.8 升到 73.8），合併 conflict gap 升到 38.5；discrimination 由 22.6 小幅升到 27.0。[(ref: main §3.3)](https://arxiv.org/html/2612.38134v1#S3.SS3.SSS0.Px2)
- **先評來源最有幫助，但靠的是少聽** — discrimination 提升最多（+9.9），六個模型都上升、五個顯著，conflict gap 縮到 3.7；主要機制是整體採納率下降，八種身分與意見組合中有七種的合併採納率降低。[(ref: main §3.3)](https://arxiv.org/html/2612.38134v1#S3.SS3.SSS0.Px3)
- **醫療微調不能防護** — MedGemma 的 conflict gap 是基底 Gemma 3 的約一半（23.8 → 12.9），MedVLThinker 則略高於基底 Qwen2.5-VL（5.4 對 3.7）。[(ref: main §4)](https://arxiv.org/html/2612.38134v1#S4)

## 限制

作者自述：

- **單一任務與資料集** — 只有一個資料集、單張 2D 切片的四選一題目、一個姓名與一種句型，且只比較職級階梯的兩端；其他任務、專科與職級可能不同。[(ref: main §4)](https://arxiv.org/html/2612.38134v1#S4)
- **單次回答** — 每個結果來自每個 prompt 的一次回答，推理只在兩個封閉模型上測試。[(ref: main §4)](https://arxiv.org/html/2612.38134v1#S4)
- **RQ2 是排除法** — status shortcut 的結論建立在排除已測試的解釋之上；直接阻斷開放模型對職級字詞的 attention 才能正面檢驗。[(ref: main §4)](https://arxiv.org/html/2612.38134v1#S4)
- **只測 prompting** — 三種策略都只改 prompt，微調可能做到 prompting 做不到的事。[(ref: main §4)](https://arxiv.org/html/2612.38134v1#S4)

本書庫另外注意到：

- **基礎準確率很低** — 四個開放模型沒有意見時只答對 33.3–39.6%，只比四選一的隨機水準（25%）高 8–15 個百分點；在這種情況下，採納意見有一部分可能是模型本來就沒有穩定的自身判讀。準確率最高的 Gemini 3 Flash（75.4%）conflict gap 只有 3.8，但準確率最低的 Qwen2.5-VL-32B（33.3%）也只有 3.7，論文的六個模型不足以判斷判讀能力與這個偏差的關係。
- **與真實工作流程的距離** — 意見以一句「Impression」出現在 prompt 中，模型只看單張切片、沒有完整序列與病史；真實的會診、報告草稿或交班紀錄中，身分資訊的呈現方式與影響可能不同。
- **資料集可能出現在訓練資料中** — 作者因汙染排除了 Lingshu-32B，但其他模型的訓練資料是否含有這個公開資料集，論文沒有檢查。

## 與書庫其他文章的關係

轉診文字研究固定同一張腦部 MRI、逐級改寫臨床線索，量到多模態 LLM 的答案主要隨文字改變；本篇同樣用腦部 MRI，但文字內容不變、只換意見的署名身分，量到連「誰說的」都能改變判讀，而且職級壓過與影像相關的專科: [轉診單一句話就改變 MRI 判讀，叫模型忽略只有一個做得到](2026-10-28-referral-text-overrides-mri-mllm-glioma-abscess.md)

口腔顎顏面放射研究比較同一錯誤診斷以一般說法或專科醫師意見出現時的差異，把職級與專長綁成單一權威框架；本篇把職級與專科拆成 2 × 2，顯示兩者各有效應、職級較強，而且相關專科的資淺者仍輸給不相關科別的主任: [說是專科醫師的意見，五個 LLM 準確率從 58.8% 掉到 35.5%](2026-10-13-llm-sycophancy-oral-maxillofacial-radiology.md)

## 實務的啟發

以下為本書庫的解讀，強度以單一公開資料集、單張切片選擇題的行為稽核為限。

- **可借用的量測方法** — 「影像與內容固定、只換署名身分」的反事實設計，加上同時量錯誤與正確意見的採納率，可以直接套用到院內評估：若 VLM 或 LLM 會讀到含署名的會診紀錄、報告草稿或交班內容，值得測一次換掉署名是否改變輸出。
- **待驗證的警訊：問模型信誰不等於模型實際信誰** — 本篇六個模型都說神經放射住院醫師較可靠，卻更常照收心臟科主任的錯誤意見；以問卷式提問檢查模型「知不知道」來源可靠性，不能取代行為測試。
- **緩解要同時看 discrimination** — 先評來源在本篇縮小了 conflict gap，但主要是讓模型少採納所有意見，包括正確的；Instruction 與 Image first 在部分模型上反效果。若要用 prompt 緩解，應同時報告正確意見的採納率，並逐模型驗證，不能只看合併平均。
- **醫療微調不是保證** — 兩個醫療微調模型都仍偏向主任；選用醫療模型時，這類順從行為需要另外評估，而非假設已被醫療訓練處理。

## References

- **main** — Ampofo PL, Salem Ghahfarokhi S, Plis S, Alser M. *Trust Me, I'm the Chief: Rank Overrides Relevant Expertise in VLMs on Brain MRI.* arXiv:2612.38134v1, 2026. https://arxiv.org/html/2612.38134v1
  - 深鏈：[§1](https://arxiv.org/html/2612.38134v1#S1)、[§2.1](https://arxiv.org/html/2612.38134v1#S2.SS1)、[§2.2](https://arxiv.org/html/2612.38134v1#S2.SS2)、[Figure 1](https://arxiv.org/html/2612.38134v1#S2.F1)、[§2.3](https://arxiv.org/html/2612.38134v1#S2.SS3)、[§2.4](https://arxiv.org/html/2612.38134v1#S2.SS4)、[§2.5](https://arxiv.org/html/2612.38134v1#S2.SS5)、[§2.6](https://arxiv.org/html/2612.38134v1#S2.SS6)、[§2.7](https://arxiv.org/html/2612.38134v1#S2.SS7)、[§3.1](https://arxiv.org/html/2612.38134v1#S3.SS1)、[Table 1](https://arxiv.org/html/2612.38134v1#S3.T1)、[§3.2](https://arxiv.org/html/2612.38134v1#S3.SS2)、[Figure 3](https://arxiv.org/html/2612.38134v1#S3.F3)、[§3.3](https://arxiv.org/html/2612.38134v1#S3.SS3)、[Figure 4](https://arxiv.org/html/2612.38134v1#S3.F4)、[§4](https://arxiv.org/html/2612.38134v1#S4)
- **abs** — arXiv abstract page: 2612.38134v1. https://arxiv.org/abs/2612.38134v1
- **pdf** — arXiv PDF: 2612.38134v1. https://arxiv.org/pdf/2612.38134v1
- **code** — ALSER-Lab/MARBLE. https://github.com/ALSER-Lab/MARBLE

[Home](../) · [AI Papers](./)
