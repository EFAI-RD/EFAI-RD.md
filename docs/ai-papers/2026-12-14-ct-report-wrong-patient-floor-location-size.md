---
parent: AI Papers
nav_exclude: true
title: "CT 報告生成：11 個模型有 5 個發現分數不高於別人的報告"
catalog_id: "arxiv:2612.18892"
editors:
  - "Clare"
refs:
  main:
    title: "No More Half Measures: CT Report Generation Needs Location, Size, and Better Baselines"
    url: "https://arxiv.org/html/2612.18892v1"
  abs:
    title: "arXiv abstract page: 2612.18892v1"
    url: "https://arxiv.org/abs/2612.18892v1"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# CT 報告生成：11 個模型有 5 個發現分數不高於別人的報告

## 來源

- 團隊：Maulik Chevli、Johannes Brandt（兩人同等貢獻）、Rickmer Braren、Daniel Rueckert、Philip Müller。論文列出的單位為 Technical University of Munich（TUM）與 TUM University Hospital 的 Chair for AI in Healthcare and Medicine（五位作者皆屬），另有 Imperial College London 計算系、Munich Center for Machine Learning（Rueckert）與 UKE Hamburg 放射科（Braren）。[(ref: main title block)](https://arxiv.org/html/2612.18892v1) [(ref: abstract)](https://arxiv.org/abs/2612.18892v1)
- 論文：*No More Half Measures: CT Report Generation Needs Location, Size, and Better Baselines*，arXiv:2612.18892v1（cs.CV；cs.CL），2026-12-11 提交，目前只有 v1；作者註記 33 頁、6 張圖，未列發表場合；授權為 arXiv 非專屬永久散布授權。[(ref: abstract)](https://arxiv.org/abs/2612.18892v1)
- 識別碼：arXiv [2612.18892](https://arxiv.org/abs/2612.18892v1)；DOI [10.48550/arXiv.2612.18892](https://doi.org/10.48550/arXiv.2612.18892)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.18892v1)、[PDF v1](https://arxiv.org/pdf/2612.18892v1)。
- 程式與資料：論文列出評估程式與作者在 CT-RATE 上產生的報告放在 [GitHub 程式庫](https://github.com/maulikchevli/rrg-metrics-baseline)（程式 Apache-2.0，報告沿用 CT-RATE 授權）；院內隊列不公開，第三方權重不轉散布。本文未檢視該儲存庫的內容。[(ref: main Code, Data, and AI Assistance)](https://arxiv.org/html/2612.18892v1#Sx2.SS0.SSS0.Px3)
- 研究性質：完整的評估研究，不是 pilot。兩個 baseline（wrong-patient report 與作者自建的 text route）與 image route 都實際建置並跑過，11 個公開權重系統在公開與院外兩個隊列上評分，數值附 patient-level bootstrap 95% CI；但所有分數都是拿生成報告與放射科醫師報告的文字比對的自動代理指標，沒有讀者研究。[(ref: main §4)](https://arxiv.org/html/2612.18892v1#S4) [(ref: main Limitations)](https://arxiv.org/html/2612.18892v1#Sx1)
- 證據邊界：本文數值以 arXiv v1 HTML 版正文、Figure 1–6 與附錄 Table 1–12 為準；Figure 1 的質性範例與 BLEU／ROUGE 明細（Table 6）只轉述結論，未逐項引用。

**編輯：** Clare

在 CT-RATE 的 1,564 例胸部 CT 上，把另一位病人的參考報告直接當成輸出，發現 macro-F1 就有 19.0；作者評估的 11 個公開權重報告生成系統中有 5 個不高於這個分數，肺葉位置與 2 mm 內的病灶尺寸上落在這條線以下的系統更多，尺寸分數最高的 FORA 也只有 22.7。[(ref: main §5)](https://arxiv.org/html/2612.18892v1#S5.SS0.SSS0.Px1) [(ref: main Table 2)](https://arxiv.org/html/2612.18892v1#A2.T2)

## 流程

![左右兩個面板。左側面板標題「(a) 評估設計：每個系統都和兩個參考點比」，由六個實線圓角框與實線箭頭組成：最上方灰色框「胸部 CT（非顯影）CT-RATE 1,564 例／院內 2,953 例」以箭頭指向下方中間淺藍色框「受測系統 CT-RATE 11 個公開權重系統（院內 10 個）」與右邊另一個淺藍色框「標竿（bar）text route：凍結編碼器＋分割工具＋18 個探針 → 工作表 → 寫手」；左邊淺紅色框「下限（floor）wrong-patient report：隨機配對另一位病人的參考報告當作輸出」沒有來自 CT 框的箭頭。三個框都以箭頭指向下方淺黃色框「四組分數，對照放射科醫師的報告：發現 macro-F1、CRG；LLM 評審 RadMatch、CT-FineBench；位置 side／lobe／segment F1（規則式抽取）；尺寸：同一發現、相差 ≤ 2 mm 才算對（linked-size F1）」，再以箭頭指向最下方淺綠色框「另加 permutation null：系統自己的報告配給其他病人，量出『不看影像』的寫作習慣能拿多少分」。右側面板標題「(b) 論文 Table 2 節錄：發現、肺葉與尺寸三種分數」，橫向長條圖，十一列由上至下為 wrong-patient report、CT-CHAT、MedGemma 1.5 4B、Reg2RG、AdaRAG-CT (8B)、Ker-VLJEPA-3B、Astra、NV-Reason-CT、FORA、text route（template）、text route（trained writer）；每列三條長條，藍色為 Macro-F1（發現）、橘色為 Lobe F1（肺葉位置）、綠色為 Size F1（≤ 2 mm），數值依序為 19.0／12.6／10.0、17.3／12.4／0.2、17.8／13.1／5.4、18.5／10.0／4.2、41.2／26.1／10.7、40.5／18.6／15.3、49.4／33.8／14.0、60.0／34.3／0.0、57.0／32.1／22.7、53.0／11.0／5.1、52.4／27.5／11.4；一條紅色垂直虛線落在 19.0，橫軸標示「分數（CT-RATE，n = 1,564）；紅色虛線＝wrong-patient report 的 Macro-F1 19.0」。](assets/ct-report-wrong-patient-floor-location-size.png)

*圖：本書庫依論文 [§3](https://arxiv.org/html/2612.18892v1#S3)、[§4](https://arxiv.org/html/2612.18892v1#S4) 與 [§4.2](https://arxiv.org/html/2612.18892v1#S4.SS2) 重繪的評估設計（左），右側數值取自論文 [Table 2](https://arxiv.org/html/2612.18892v1#A2.T2)，只節錄 11 個公開系統中的 8 個（未列 RadAgent、ClinFusion-8B、MedARC）與作者 text route 的兩個版本，信賴區間未畫出。左圖以實線箭頭表示資料流，各框以底色區分角色（受測系統與標竿兩框同為淺藍色系）；右圖紅色虛線標出 wrong-patient report 的 Macro-F1。NV-Reason-CT 的尺寸為 0.0，是因為它只用 tiny、small 等形容詞描述大小、不寫數字。*

## 背景／問題

作者以 Lung-RADS 為例說明胸部 CT 報告的位置與尺寸會直接影響處置：基線掃描上 6–8 mm 的實心結節要六個月追蹤，更小的只需年度追蹤；這一點有引用 ACR 的 Lung-RADS v2022 支持。[(ref: main §1)](https://arxiv.org/html/2612.18892v1#S1)

作者指出，3D CT 報告生成的評估大多只看有沒有寫出正確的發現：macro-F1 與 CRG 不檢查解剖位置與量測，GREEN 不計尺寸，CT-FineBench 只檢查參考報告裡出現的細節，因此不會懲罰參考報告沒寫的量測值。[(ref: main §1)](https://arxiv.org/html/2612.18892v1#S1)

另一個缺口是參考點。胸片報告生成的研究曾把另一位隨機病人的報告當成模型輸出來評分，以確認模型確實有用到影像（Boag 等人 2020、Babar 等人 2021）；作者表示 3D CT 的已發表系統幾乎都沒有報告相對於這種 wrong-patient report 的增益，也缺少一個用現成元件拼出、不需端到端訓練的模組化 baseline。這是作者對既有文獻的觀察，論文沒有系統性地統計多少篇論文缺這兩項。[(ref: main §1)](https://arxiv.org/html/2612.18892v1#S1)

## 方法摘要

- **兩個參考點** — 下限（floor）是 wrong-patient report：把隨機配對的另一位病人的參考報告當作輸出來評分；標竿（bar）是作者用現成元件拼成的 text route。[(ref: main §4.2)](https://arxiv.org/html/2612.18892v1#S4.SS2) [(ref: main §4.1)](https://arxiv.org/html/2612.18892v1#S4.SS1)
- **Permutation null** — 每個系統自己的報告配給其他病人的參考報告評分、取 100 次打亂的平均，量出這個系統「不看影像」的寫作習慣（作者稱為 habits）能拿多少分。[(ref: main §4.2)](https://arxiv.org/html/2612.18892v1#S4.SS2)
- **四組分數** — 發現（macro-F1、CRG）、兩個 LLM 評審（RadMatch、CT-FineBench）、肺部與肋膜發現的 side／lobe／segment 位置 F1，以及同一發現、與參考尺寸相差 ≤ 2 mm 才算對的 linked-size F1；位置與尺寸用規則式抽取器取得。[(ref: main §3)](https://arxiv.org/html/2612.18892v1#S3)
- **受測系統** — 有公開權重與推論說明的 3D 胸部 CT 報告生成系統：CT-RATE 上 11 個、院內隊列 10 個，其中 NV-Reason-CT 與 FORA 被列為投稿前三個月內出現的同期工作。[(ref: main §4)](https://arxiv.org/html/2612.18892v1#S4)
- **受控比較** — text route 與端到端的 image route 共用同一個凍結影像編碼器、分割工具與 Qwen3.5-2B，只改變影像資訊如何傳到語言模型。[(ref: main §4.1)](https://arxiv.org/html/2612.18892v1#S4.SS1)

## 方法詳解

- **Wrong-patient report** — 對每個研究隨機配一位其他病人，把他的參考報告當成預測來評分；它不含任何來自這張 CT 的資訊，只反映資料集本身常見發現與寫法能拿到的分數。[(ref: main §4.2)](https://arxiv.org/html/2612.18892v1#S4.SS2)
- **Headroom 比例** — 由 permutation null、系統分數與分數上限算出「高於機會水準的空間中拿到多少」，形式與 Cohen's κ 相同；Table 2、3 括號內的數字即此值，† 表示高於自身 null 的增益 95% CI 含 0。[(ref: main §4.2)](https://arxiv.org/html/2612.18892v1#S4.SS2) [(ref: main Table 2)](https://arxiv.org/html/2612.18892v1#A2.T2)
- **發現分數** — CT-RATE 用 RadBERT 抽出的 18 類標籤；院內德文報告沒有 CT-RATE 標籤，改用 RATE framework 以 Qwen3-30B-A3B 對每份報告問 87 個是非題抽出標籤。兩個隊列的標籤集不同，發現分數只能在同一隊列內比較。[(ref: main §3)](https://arxiv.org/html/2612.18892v1#S3.SS0.SSS0.Px1) [(ref: main Appendix A German reports)](https://arxiv.org/html/2612.18892v1#A1.SS0.SSS0.Px2)
- **LLM 評審** — RadMatch v0.3.9（Gemma-4-31B-it，溫度 0）抽出兩份報告中具臨床意義的發現並配對，標出狀態、側別、位置、尺寸與診斷的重大錯誤，彙整為 sRec、sPrec、sF1 與每份報告的錯誤數 sER；它只在英文的 CT-RATE 上跑。CT-FineBench（Qwen3-30B-A3B）以從參考報告產生的問答檢查發現的有無、位置、尺寸與嚴重度，兩個隊列都跑。[(ref: main §3 Language-model judges)](https://arxiv.org/html/2612.18892v1#S3.SS0.SSS0.Px2)
- **位置** — 規則式抽取器（英文與德文規則）找出肺部脈絡中的陽性發現並連到報告所寫的側別、肺葉與肺節；結節、浸潤、肺氣腫等實質發現三個層級都評分，肋膜積液、氣胸與肋膜增厚只評側別，以發現—位置配對計算 micro-F1。[(ref: main §3 Location)](https://arxiv.org/html/2612.18892v1#S3.SS0.SSS0.Px3)
- **尺寸** — 結節或腫塊、淋巴結與浸潤的尺寸，在同一研究、同一發現類別內一對一配對（先配最接近的），相差 ≤ 2 mm 才算對，得到 size P／R／F1；另有 Bin，看參考結節尺寸與配到的生成尺寸是否落在同一個 Lung-RADS 區間（<6、6–8、8–15、>15 mm）。[(ref: main §3 Size)](https://arxiv.org/html/2612.18892v1#S3.SS0.SSS0.Px4)
- **Text route** — 影像編碼器為凍結的 CoLiPRI；分割工具每張掃描算一次並快取：VISTA3D 負責器官與肺葉、TotalSegmentator 負責肋膜與心包膜積液、以 LUNA16 訓練的偵測器負責結節。由遮罩填出結構化工作表（結節直徑與側別肺葉、積液厚度與體積、心包膜積液大小、主動脈口徑），再以 CoLiPRI embedding 上的 18 個 linear probe 預測 CT-RATE 的 18 類發現。工作表再用三種方式寫成報告：不用語言模型的固定 template、以三份發現組合相同的訓練報告提示 Qwen3.5-2B，以及用 LoRA 微調的 Qwen3.5-2B（trained writer）。[(ref: main §4.1)](https://arxiv.org/html/2612.18892v1#S4.SS1)
- **探針設定** — 18 個探針為 L2 正則化 logistic regression、balanced class weight，在 CT-RATE 開發集（1,212 例、998 位病人）上訓練，以 5-fold 病人分組的 out-of-fold 預測選門檻（macro-F1 56.0），測試集上不再重新擬合；院內隊列因掃描方向不同，另在同一批開發集掃描的該方向上重新擬合。[(ref: main Appendix A probe protocol)](https://arxiv.org/html/2612.18892v1#A1.SS0.SSS0.Px5)
- **Image route** — 以 connector 把 CoLiPRI 的 patch token 轉成 Qwen3.5-2B 的視覺 token，以 LoRA 端到端訓練 16 個 epoch（前 4 個 epoch 只訓練 connector）。比較三種 connector：global Perceiver resampler（1,728 個 latent query，156 M 參數）、在每個 VISTA3D 器官與肺葉遮罩內聚合 token 的 anatomy-pooled connector（5.8 M），以及再為結節、積液與腎囊腫遮罩加專用槽位的 lesion-pooled 版本（5.8 M）。[(ref: main §4.1 Image route)](https://arxiv.org/html/2612.18892v1#S4.SS1) [(ref: main Appendix A connectors)](https://arxiv.org/html/2612.18892v1#A1.SS0.SSS0.Px4)
- **訓練與算力** — 兩條路線都以 LoRA、AdamW、cosine 排程與 bf16 微調 Qwen3.5-2B；writer 在所有線性層訓練 3 個 epoch、有效 batch 16、單張 GPU，image route 訓練注意力投影與 connector 16 個 epoch、有效 batch 24、四張 GPU。硬體為 4 張 NVIDIA H100（96 GB）；writer 約 1.4 GPU-hours，每個 image route 版本約 50 GPU-hours。[(ref: main Appendix C)](https://arxiv.org/html/2612.18892v1#A3.SS0.SSS0.Px3) [(ref: main Appendix C compute)](https://arxiv.org/html/2612.18892v1#A3.SS0.SSS0.Px2)
- **已發表系統的執行方式** — 作者釋出推論程式者照原樣執行，否則依論文或儲存庫的前處理與提示步驟；院內隊列一律以各系統釋出的提示產生英文報告，不要求以德文書寫。Reg2RG 與 AdaRAG-CT 在 CT-RATE 上評分作者公開的報告、院內則跑釋出的權重；FORA 依其論文接收一個研究的所有重建，並分別在量測模組開與關兩種狀態下執行。[(ref: main §4)](https://arxiv.org/html/2612.18892v1#S4) [(ref: main Appendix A FORA)](https://arxiv.org/html/2612.18892v1#A1.SS0.SSS0.Px3)
- **論文未交代** — 規則式位置與尺寸抽取器的具體規則只在釋出程式中，正文沒有列出；其德文規則只找到 LLM 讀者所找到側別提及的 63%。[(ref: main Appendix B Extractor check)](https://arxiv.org/html/2612.18892v1#A2.SS0.SSS0.Px1)
- **論文未交代** — 已發表系統沒有逐系統調整提示或前處理，院內隊列也沒有以德文生成或翻譯後再評分，因此跨語言的落差可能壓低院內分數。[(ref: main Limitations)](https://arxiv.org/html/2612.18892v1#Sx1)
- **論文未交代** — RadAgent 在院內隊列無法評分，論文未說明原因；RadMatch 只在 CT-RATE 上跑，沒有 study indication，也沒有對各系統計算 permutation null。[(ref: main Table 3)](https://arxiv.org/html/2612.18892v1#A2.T3) [(ref: main §3 Language-model judges)](https://arxiv.org/html/2612.18892v1#S3.SS0.SSS0.Px2)

## 資料與實驗

### 資料

| 項目 | CT-RATE 測試（官方驗證集） | CT-RATE 訓練集 | 院內（外部測試） |
|---|---|---|---|
| 醫院 | Istanbul Medipol University Mega Hospital | 同左 | TUM University Hospital, Munich |
| 研究數（病人數） | 1,564（1,304） | 24,128（20,000） | 2,953（2,064） |
| 取得期間 | 2016–2022 | 2016–2022 | 2004–2024 |
| 年齡中位數（IQR），歲 | 45（34–60） | 45（34–61） | 67（55–77） |
| 女性，% 病人 | 44.3 | 42.4 | 39.6 |
| 顯影 | 無 | 無 | 無 |
| 層厚或層距中位數 | 1.5 mm | 1.5 mm | 0.9 mm |
| CTDIvol 中位數（IQR），mGy | 7.3（4.6–10.1） | 7.5（4.6–10.3） | 3.4（2.2–5.3） |
| 報告語言 | 英文（由土耳其文機器翻譯後經審閱） | 同左 | 德文 |
| 參考標籤 | 18 類（CT-RATE） | 18 類 | 87 類（以 RATE 抽取） |
| 參考報告寫出的尺寸數 | 881 | – | 1,247 |

*資料來源：論文 [Appendix Table 1](https://arxiv.org/html/2612.18892v1#A1.T1)。作者的訓練與開發集以 95／5 的病人層級切分自官方訓練集（約 22,900 與 1,200 例），與兩個測試集沒有共同病人。[(ref: main §2)](https://arxiv.org/html/2612.18892v1#S2)*

### 實驗：CT-RATE（n = 1,564）

| 系統 | Macro-F1 | Side F1 | Lobe F1 | Size F1（≤ 2 mm） |
|---|---|---|---|---|
| Report of another patient（wrong-patient report） | 19.0 | 30.8 | 12.6 | 10.0 |
| CT-CHAT | 17.3 | 34.0 | 12.4 | 0.2† |
| RadAgent | 25.7 | 35.4 | 12.6 | 0.8† |
| MedGemma 1.5 4B | 17.8 | 25.0 | 13.1 | 5.4 |
| ClinFusion-8B | 17.1 | 29.5 | 13.1 | 6.5† |
| MedARC (4B) | 17.0 | 35.4 | 13.6 | 0.9† |
| Reg2RG | 18.5 | 28.7 | 10.0 | 4.2† |
| AdaRAG-CT (8B) | 41.2 | 54.6 | 26.1 | 10.7 |
| Ker-VLJEPA-3B | 40.5 | 45.5 | 18.6 | 15.3 |
| Astra | 49.4 | 55.6 | 33.8 | 14.0 |
| NV-Reason-CT（同期工作） | 60.0 | 62.3 | 34.3 | 0.0† |
| FORA（同期工作） | 57.0 | 60.1 | 32.1 | 22.7 |
| FORA, meas. off | 56.6 | 59.9 | 33.2 | 17.8 |
| Image route：Global (Perceiver) | 42.3 | 51.0 | 24.6 | 12.0 |
| Image route：Anatomy pool | 43.6 | 52.6 | 29.1 | 14.6 |
| Image route：Lesion pool | 44.3 | 52.7 | 30.0 | 12.5 |
| Text route：Template | 53.0 | 25.1 | 11.0 | 5.1† |
| Text route：Prompted writer | 45.7 | 47.2 | 22.8 | 5.7 |
| Text route：Trained writer | 52.4 | 57.5 | 27.5 | 11.4 |

*節錄自論文 [Table 2](https://arxiv.org/html/2612.18892v1#A2.T2)，數值為百分比尺度的點估計；原表另有 CRG、CT-FineBench、segment F1、size P／R 與 Bin 欄，以及每格的 95% CI 與 headroom 比例。† 為原表標記：該分數高於系統自身 permutation null 的增益 95% CI 含 0。*

### 實驗：院內隊列（n = 2,953，德文參考報告）

| 系統 | Macro-F1（87 類） | Side F1 | Lobe F1 | Size F1（≤ 2 mm） |
|---|---|---|---|---|
| Report of another patient | 6.2 | 19.9 | 10.7 | 4.5 |
| CT-CHAT | 3.0 | 22.4 | 8.9 | 0.0† |
| MedGemma 1.5 4B | 5.8 | 30.2 | 14.3 | 4.9 |
| ClinFusion-8B | 4.3 | 24.5 | 10.4 | 4.7 |
| MedARC (4B) | 4.3 | 32.5 | 17.5 | 1.1† |
| Reg2RG | 3.5 | 25.5 | 12.3 | 2.3† |
| AdaRAG-CT (8B) | 9.7 | 35.8 | 16.8 | 8.7 |
| Ker-VLJEPA-3B | 9.2 | 29.9 | 14.4 | 9.9 |
| Astra | 13.6 | 37.8 | 22.7 | 11.1 |
| NV-Reason-CT | 16.8 | 41.6 | 24.0 | 0.0† |
| FORA | 20.1 | 43.1 | 26.2 | 16.8 |
| Image route：Lesion pool | 12.8 | 39.1 | 25.0 | 12.7 |
| Text route：Template | 6.4 | 29.9 | 9.7 | 3.2† |
| Text route：Trained writer | 8.2 | 36.4 | 19.0 | 10.9 |

*節錄自論文 [Table 3](https://arxiv.org/html/2612.18892v1#A2.T3)；RadAgent 在此隊列無法評分，作者的模型都以 CT-RATE 訓練的狀態直接執行、未在院內資料微調。發現分數用 87 類標籤，不能與 CT-RATE 表比較。*

### 實驗：RadMatch（CT-RATE）

| 系統 | sF1 | sRec | sPrec | sER（每份報告） |
|---|---|---|---|---|
| Report of another patient | 7.7 | 7.8 | 7.7 | 3.18 |
| CT-CHAT | 12.2 | 7.5 | 31.3 | 1.89 |
| Ker-VLJEPA-3B | 23.3 | 29.0 | 19.5 | 3.84 |
| Astra | 36.1 | 30.7 | 43.9 | 1.80 |
| NV-Reason-CT | 38.9 | 31.9 | 49.9 | 1.59 |
| FORA | 40.9 | 37.1 | 45.6 | 1.65 |
| FORA, meas. off | 41.6 | 37.9 | 46.1 | 1.65 |
| Image route：Lesion pool | 33.6 | 27.6 | 42.8 | 1.77 |
| Text route：Trained writer | 32.8 | 28.4 | 38.9 | 1.81 |

*節錄自論文 [Table 10](https://arxiv.org/html/2612.18892v1#A2.T10)；sRec、sPrec、sF1 為 %，只計臨床上 critical、urgent、notable 的發現。*

## 結果

- **下限** — CT-RATE 上 11 個公開系統有 5 個（CT-CHAT、MedGemma 1.5 4B、ClinFusion-8B、MedARC、Reg2RG）的 macro-F1 不高於 wrong-patient report 的 19.0；院內隊列同樣這五個在 macro-F1 與 CRG 上低於它，而且 CT-RATE 上贏過它的系統在院內也都贏過。[(ref: main §5)](https://arxiv.org/html/2612.18892v1#S5.SS0.SSS0.Px1) [(ref: main Table 3)](https://arxiv.org/html/2612.18892v1#A2.T3)
- **位置與尺寸** — CT-RATE 上 11 個系統有 6 個在肺葉位置上不比 wrong-patient report 好；有寫數字尺寸的 10 個系統中，7 個的 size F1 不高於它的 10.0，NV-Reason-CT 只用 tiny、small、big 等形容詞。size F1 最高的 FORA 在 CT-RATE 為 22.7、院內為 16.8。以 Gemma-4-31B-it 重新抽取所有報告的位置與尺寸後，這些計數最多變動兩個系統。[(ref: main §5)](https://arxiv.org/html/2612.18892v1#S5.SS0.SSS0.Px1)
- **標竿** — 不用語言模型、也不經訓練的 template 在 CT-RATE 上達 macro-F1 53.0，已發表系統中只有 NV-Reason-CT 與 FORA 更高，但它的肺葉位置不比 wrong-patient report 好；經 1.4 GPU-hours LoRA 微調的 trained writer，任一 CT-RATE 分數上最多只有 3 個已發表系統贏它。在肺葉與 RadMatch sF1 上贏它的只有 NV-Reason-CT、FORA 與 Astra（36.1–40.9 對 32.8）。[(ref: main §5)](https://arxiv.org/html/2612.18892v1#S5.SS0.SSS0.Px1) [(ref: main Figure 3)](https://arxiv.org/html/2612.18892v1#S5.F3)
- **寫作習慣** — 贏過下限不代表有讀影像：Ker-VLJEPA-3B 領先 wrong-patient report 的部分有 37–61% 可由它自己的 permutation null 解釋，NV-Reason-CT、FORA、Astra 與 AdaRAG-CT 最多 13%。Ker-VLJEPA-3B 在 CT-FineBench 拿最高分（56.4，其中 44.2 來自寫作習慣），RadMatch 卻給它已發表系統中最高的每份報告錯誤數（sER 3.84，每份 2.52 個無參考支持的發現）。[(ref: main §5 habits)](https://arxiv.org/html/2612.18892v1#S5.SS0.SSS0.Px2) [(ref: main Figure 4)](https://arxiv.org/html/2612.18892v1#S5.F4)
- **尺寸分數受「寫多少尺寸」左右** — 系統與放射科醫師都量了同一發現時，相差 ≤ 2 mm 的比例為 47–61%，wrong-patient report 為 53%。固定 template 印出分割工具的所有量測，size F1 只有 5.1；未訓練的 prompted writer 寫出 9,253 個尺寸（參考報告共 881 個），size F1 為 5.7；微調後減為 430 個，size F1 升到 11.4。[(ref: main §5 size)](https://arxiv.org/html/2612.18892v1#S5.SS0.SSS0.Px3) [(ref: main Figure 5)](https://arxiv.org/html/2612.18892v1#S5.F5)
- **評審抓不到量測能力消失** — 關掉 FORA 的量測模組後，macro-F1、lobe F1、CT-FineBench 與 RadMatch 幾乎不變（RadMatch sF1 40.9 對 41.6），只有 linked-size F1 由 22.7 降到 17.8（CT-RATE）、由 16.8 降到 13.5（院內）。把發現的側別對調、移到另一個肺葉或尺寸偏移 5 mm，發現分數不變，BLEU-4、ROUGE-L 與 F1-RadGraph 最多只降 3.4 點。[(ref: main §5 size)](https://arxiv.org/html/2612.18892v1#S5.SS0.SSS0.Px3)
- **端到端訓練的增益與代價** — 共用元件下，image route 在遮罩內聚合 token 讓 CT-RATE lobe F1 由 24.6（global Perceiver）升到 30.0、RadMatch sF1 由 28.7 升到 33.6、錯邊錯誤由 14.0% 降到 8.8%；CT-RATE 上 trained writer 在發現與側別仍領先。院內未微調時情況反轉：template 的 macro-F1 接近下限（6.4 對 6.2），三個 image route connector 都在發現與肺葉上贏過 trained writer。image route 的訓練約 47.6–49.7 GPU-hours，約為 writer 的 35 倍。[(ref: main §5 end-to-end)](https://arxiv.org/html/2612.18892v1#S5.SS0.SSS0.Px4) [(ref: main Figure 6)](https://arxiv.org/html/2612.18892v1#S5.F6)

## 限制

- **參考報告不完整** — 所有指標都拿生成文字與放射科醫師的報告比對；醫師未必記錄每個輕微或偶發發現，因此 recall 只反映有寫進報告的內容，precision 是下界。作者指出尺寸評估本身很難：列很多尺寸可以拉高 recall，寫出醫師沒量的真實發現則會被扣 precision。[(ref: main Limitations)](https://arxiv.org/html/2612.18892v1#Sx1) [(ref: main §6)](https://arxiv.org/html/2612.18892v1#S6)
- **自動抽取的雜訊** — 位置與尺寸來自規則式抽取，發現來自標籤抽取，兩個評審都依賴 LLM、可能有評分偏誤。德文側別提及的召回只有 LLM 讀者的 63%，院內位置分數偏保守、院內 segment F1 不可靠；換成 Gemma 抽取時 trained writer 的 CT-RATE size F1 由 11.4 降到 8.0，兩個遮罩聚合 connector 因此在尺寸上高於 writer；正文「兩條路線尺寸打平」是規則式抽取器下的結果。[(ref: main Appendix B Extractor check)](https://arxiv.org/html/2612.18892v1#A2.SS0.SSS0.Px1)
- **跨系統比較的混淆** — 已發表系統的訓練資料與模型規模差異很大；院內隊列為單一醫院，所有系統都產生英文報告去比對德文參考。工作表只量結節、積液與主動脈，但 linked size 也包含淋巴結與浸潤；image route 的 patch 解析度粗，限制了量測精度。[(ref: main Limitations)](https://arxiv.org/html/2612.18892v1#Sx1)
- **沒有臨床效果的證據** — 所有分數都是自動代理指標，作者表示要驗證臨床影響需要前瞻性讀者研究；論文也聲明所有模型與流程都是研究原型，不是核准的醫療器材。[(ref: main Limitations)](https://arxiv.org/html/2612.18892v1#Sx1) [(ref: main Clinical Intended Use and Risks)](https://arxiv.org/html/2612.18892v1#Sx2.SS0.SSS0.Px2)

## 與書庫其他文章的關係

兩篇的受試名單都有 CT-CHAT、MedGemma 1.5 與 NV-Reason-CT；該篇以插入結節檢查 VLM 的分數是否隨影像改變，本篇在報告層級以另一位病人的報告當下限，前兩者在 CT-RATE 的發現 macro-F1（17.3、17.8）不高於該下限（19.0），NV-Reason-CT 最高（60.0）但不寫數字尺寸: [在 CT 裡插入肺結節：七個 VLM 有四個反應不比假編輯大](2026-12-02-ct-vlm-paired-nodule-insertion-audit.md)

CERA-Bench 以放射科醫師裁定的錯誤檢驗包括 CT-FineBench 在內的胸部 CT 報告指標；本篇補上量測這一面，關掉 FORA 的量測模組時 CT-FineBench 與 RadMatch 都幾乎不變，只有 linked-size F1 由 22.7 降到 17.8: [胸部 CT 報告的自動指標：16 種對醫師判錯最高只到 τ 0.58](2026-12-11-cera-bench-chest-ct-report-metrics.md)

CT 報告修訂規則庫以 RadBERT 18 類 CE-F1 與 CT-FineBench 評估 NV-Reason-CT 等系統的修訂；本篇在同類發現分數旁加上肺葉位置與 2 mm 尺寸檢查，NV-Reason-CT 的發現 macro-F1 雖最高，尺寸 F1 卻是 0: [CT 報告修訂規則庫：有影像證據 CE-F1 多 11.5，只看草稿學不到](2026-11-25-ct-report-rulebank-independent-evidence.md)

DeCAD 以 always-positive 基線提醒 macro-F1 在類別不平衡下會偏高，並量到 CT-CHAT、MedGemma-1.5-4B 等模型直接寫報告的分數低於逐病問答；本篇改以另一位病人的報告與各系統自己的 permutation null 當下限，同樣這兩個模型在 CT-RATE 上不高於該下限: [CT 報告模型問得出卻寫不出：先列發現再寫，F1 15.9→39.0](2026-11-26-decad-ct-diagnosis-to-report-gap.md)

## 實務的啟發

- **評估自己的 CT 報告模型時，先算兩個便宜的對照** — wrong-patient report 與 permutation null 只需要重排既有的參考報告與模型輸出，就能看出分數中有多少不必讀影像也拿得到。這是論文在公開與院外兩個隊列上直接示範、可借用的量測方法。
- **位置與尺寸要單獨評分** — 論文顯示發現分數、兩個 LLM 評審與 BLEU 類指標都對側別、肺葉與量測錯誤不敏感；若報告會寫進結節大小等影響追蹤間隔的數字，需要像 linked-size F1 這樣對數字精確度計分的指標，而且要同時看「寫了多少個尺寸」，因為作者顯示尺寸分數主要隨這個數量變動。
- **把模組化 baseline 當作門檻** — 作者的 text route 用凍結編碼器、現成分割工具與 1.4 GPU-hours 的微調，就在 CT-RATE 上超過多數已發表系統；在本地導入端到端或代理式系統前，先拼一個同等的模組化流程比較，可以看出額外的訓練成本換到什麼。這是論文的建議，其外部效度受限於單一院外隊列。
- **尺寸仍是未解的問題** — 沒有任何受測系統能可靠地寫出病灶尺寸，表現最好的 FORA 在 CT-RATE 也只有 22.7；在有放射科醫師覆核之前，生成報告中的量測值不宜直接帶入 Lung-RADS 這類依尺寸分流的流程。這一點是本書庫依論文結果的解讀，論文本身沒有做臨床流程評估。

## References

- `main` — Maulik Chevli, Johannes Brandt, Rickmer Braren, Daniel Rueckert, Philip Müller. *No More Half Measures: CT Report Generation Needs Location, Size, and Better Baselines*. arXiv:2612.18892v1, 2026. HTML：https://arxiv.org/html/2612.18892v1 ；用到的深鏈：[§1](https://arxiv.org/html/2612.18892v1#S1)、[§2](https://arxiv.org/html/2612.18892v1#S2)、[§3](https://arxiv.org/html/2612.18892v1#S3)、[§3 Text and finding scores](https://arxiv.org/html/2612.18892v1#S3.SS0.SSS0.Px1)、[§3 Language-model judges](https://arxiv.org/html/2612.18892v1#S3.SS0.SSS0.Px2)、[§3 Location](https://arxiv.org/html/2612.18892v1#S3.SS0.SSS0.Px3)、[§3 Size](https://arxiv.org/html/2612.18892v1#S3.SS0.SSS0.Px4)、[§4](https://arxiv.org/html/2612.18892v1#S4)、[§4.1](https://arxiv.org/html/2612.18892v1#S4.SS1)、[§4.2](https://arxiv.org/html/2612.18892v1#S4.SS2)、[§5 下限與標竿](https://arxiv.org/html/2612.18892v1#S5.SS0.SSS0.Px1)、[§5 habits](https://arxiv.org/html/2612.18892v1#S5.SS0.SSS0.Px2)、[§5 size](https://arxiv.org/html/2612.18892v1#S5.SS0.SSS0.Px3)、[§5 end-to-end](https://arxiv.org/html/2612.18892v1#S5.SS0.SSS0.Px4)、[Figure 3](https://arxiv.org/html/2612.18892v1#S5.F3)、[Figure 4](https://arxiv.org/html/2612.18892v1#S5.F4)、[Figure 5](https://arxiv.org/html/2612.18892v1#S5.F5)、[Figure 6](https://arxiv.org/html/2612.18892v1#S5.F6)、[§6](https://arxiv.org/html/2612.18892v1#S6)、[Limitations](https://arxiv.org/html/2612.18892v1#Sx1)、[Clinical Intended Use and Risks](https://arxiv.org/html/2612.18892v1#Sx2.SS0.SSS0.Px2)、[Code, Data, and AI Assistance](https://arxiv.org/html/2612.18892v1#Sx2.SS0.SSS0.Px3)、[Appendix A German reports](https://arxiv.org/html/2612.18892v1#A1.SS0.SSS0.Px2)、[Appendix A FORA](https://arxiv.org/html/2612.18892v1#A1.SS0.SSS0.Px3)、[Appendix A connectors](https://arxiv.org/html/2612.18892v1#A1.SS0.SSS0.Px4)、[Appendix A probe protocol](https://arxiv.org/html/2612.18892v1#A1.SS0.SSS0.Px5)、[Table 1](https://arxiv.org/html/2612.18892v1#A1.T1)、[Table 2](https://arxiv.org/html/2612.18892v1#A2.T2)、[Table 3](https://arxiv.org/html/2612.18892v1#A2.T3)、[Appendix B Extractor check](https://arxiv.org/html/2612.18892v1#A2.SS0.SSS0.Px1)、[Table 10](https://arxiv.org/html/2612.18892v1#A2.T10)、[Appendix C compute](https://arxiv.org/html/2612.18892v1#A3.SS0.SSS0.Px2)、[Appendix C hyperparameters](https://arxiv.org/html/2612.18892v1#A3.SS0.SSS0.Px3)
- `abstract` — arXiv abstract page, 2612.18892v1：https://arxiv.org/abs/2612.18892v1 （PDF：https://arxiv.org/pdf/2612.18892v1 ；DOI：https://doi.org/10.48550/arXiv.2612.18892）
- 程式（論文列出）：https://github.com/maulikchevli/rrg-metrics-baseline

[Home](../) · [AI Papers](./)
