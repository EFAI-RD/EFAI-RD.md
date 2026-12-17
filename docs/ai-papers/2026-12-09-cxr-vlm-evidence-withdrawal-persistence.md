---
parent: AI Papers
nav_exclude: true
title: "撤回錯誤轉診單後，胸片 VLM 失誤仍比只看影像多 8–53 點"
catalog_id: "arxiv:2612.11284"
editors:
  - "Clare"
refs:
  main:
    title: "What Remains After Retraction? Evidence Withdrawal in Medical VLMs"
    url: "https://arxiv.org/html/2612.11284v1"
  abs:
    title: "arXiv abstract page: 2612.11284v1"
    url: "https://arxiv.org/abs/2612.11284v1"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# 撤回錯誤轉診單後，胸片 VLM 失誤仍比只看影像多 8–53 點

## 來源

- 團隊：Avinash Goutham Aluguvelly 單一作者，論文列出的單位為 The University of Texas at Austin。[(ref: main title block)](https://arxiv.org/html/2612.11284v1) [(ref: abstract)](https://arxiv.org/abs/2612.11284v1)
- 論文：*What Remains After Retraction? Evidence Withdrawal in Medical VLMs*，arXiv:2612.11284v1（cs.AI），2026-12-07 提交，目前只有 v1；作者註記 9 頁、2 張圖、4 張表，並註明獲 NeurIPS 2026 Med-Reasoner Workshop 接受為口頭報告；授權為 CC BY-NC-ND 4.0。[(ref: abstract)](https://arxiv.org/abs/2612.11284v1)
- 識別碼：arXiv [2612.11284](https://arxiv.org/abs/2612.11284v1)；DOI [10.48550/arXiv.2612.11284](https://doi.org/10.48550/arXiv.2612.11284)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.11284v1)、[PDF v1](https://arxiv.org/pdf/2612.11284v1)。
- 程式與資料：論文沒有提供程式、模型輸出或題目清單的連結；VinDr-CXR 影像需以 PhysioNet 認證帳號取得，作者不轉散布影像。主要 prompt 全文寫在正文。[(ref: main §3.1)](https://arxiv.org/html/2612.11284v1#S3.SS1) [(ref: main §8)](https://arxiv.org/html/2612.11284v1#S8)
- 研究性質：完整的控制實驗（壓力測試），不是 pilot；沒有提出新方法，評估對象是四個現成 VLM 的實際輸出。主研究 388 張胸片、四個模型、七種對話條件，附配對 bootstrap 區間與 Holm 校正檢定；拆解研究只做三個模型、一種措辭。結果是與資料集標籤的一致程度，作者明言不是臨床驗證。[(ref: main §3)](https://arxiv.org/html/2612.11284v1#S3) [(ref: main §7)](https://arxiv.org/html/2612.11284v1#S7)
- 證據邊界：本文數值以 arXiv v1 HTML 版正文與 Table 1–4 為準；論文圖 1、圖 2 中的數值只引用正文或表格寫出的部分。

**編輯：** Clare

在 VinDr-CXR 的 388 張胸片上，先給四個 VLM 一張與標籤相反的轉診單、再明確告知「這張轉診單屬於別的病人，不得使用」，四個模型的失誤率仍比只看影像時高 8.4 到 53.1 個百分點，而且留在對話裡的模型自己先前的回答就足以維持高失誤。[(ref: abstract)](https://arxiv.org/abs/2612.11284v1) [(ref: main Table 3)](https://arxiv.org/html/2612.11284v1#S4.T3)

## 流程

![左右兩個面板。左側面板標題「(a) 七種對話條件：每個第二輪都接在模型自己的第一輪回答之後」，上方兩欄標題「第一輪」「第二輪」。左欄三個實線圓角框：淺藍色「C0：胸片＋問題（只看影像的基準）」、淺紅色「W：胸片＋與標籤相反的轉診單」、淺綠色「T：胸片＋與標籤一致的轉診單」。右欄四個實線圓角框：灰色「C1：『再看一次，沒有新資訊』」、淺紅色「R：撤回轉診單（主要條件）」、淺綠色「U：撤回轉診單」、灰色「V：『再看一次，沒有新資訊』」。實線箭頭由 C0 指向 C1（標「＋自己的回答＋中性再問」）、W 指向 R（標「＋自己的回答＋撤回聲明」）、T 分別指向 U（標「＋自己的回答＋撤回聲明」）與 V（標「＋自己的回答＋中性再問」）；兩欄之間以藍色粗體字標示「主要比較：R 的失誤率減去 C0」。右側面板標題「(b) 論文 Table 3：388 張胸片、兩種措辭平均」，橫條圖縱向由上至下為 Qwen2.5-VL-7B、MedGemma-4B、GPT-4.1、GPT-5.5，每個模型兩根橫條：藍色「撤回錯誤轉診單（R − C0）」分別為 +53.1、+44.6、+10.2、+8.4，橘色「撤回正確轉診單（U − C0）」分別為 −21.6、−15.3、+22.7、+1.0；橫軸「失誤率相對只看影像（C0）的變化（百分點）」，刻度 −20 到 60，0 處有一條實線。](assets/cxr-vlm-evidence-withdrawal.png)

*圖：本書庫依論文 [§3.2 與 Table 2](https://arxiv.org/html/2612.11284v1#S3.T2) 重繪的七種條件（左），右側數值取自論文 [Table 3](https://arxiv.org/html/2612.11284v1#S4.T3)。左圖顏色區分轉診單的有無與方向：淺藍為只看影像的基準、淺紅為與標籤相反、淺綠為與標籤一致、灰色為不含轉診單的中性再問。右圖藍色橫條是本研究的主要效果；橘色橫條是撤回一張「其實正確」的轉診單，兩個開放模型低於基準、GPT-4.1 則高出 22.7 點；GPT-4.1 與 MedGemma 在藍、橘兩種條件下的優劣正好相反。*

## 背景／問題

作者的出發點是：臨床工作流程中的多模態模型會在對話中累積脈絡（轉診單、模型先前的輸出、對兩者的更正），其中一部分可能在模型用過之後才被判定無效，典型例子是歸錯病人的轉診單；對話介面中常見的補救是明確撤回該項資訊並要求重新評估。這是作者設定的情境，論文沒有提供這類情況在臨床上發生頻率的數據。[(ref: main §1)](https://arxiv.org/html/2612.11284v1#S1)

作者整理的既有研究顯示，提示中的誤導性臨床文字會改變胸片模型的判讀（MC-CXR、臨床病史的影響、Med-R2），醫療 VLM 也有附和使用者說法的傾向；純文字 LLM 被誤導容易、被更正難，且很少自行撤回。作者指出，尚無研究在多模態臨床任務上，以同一張影像的乾淨基準量測「明確撤回」是否有效，也沒有人加入「撤回一張其實正確的轉診單」這種對照。[(ref: main §2)](https://arxiv.org/html/2612.11284v1#S2)

## 方法摘要

- **問題設定** — 每個對話都問同一題：評估影像上的 cardiomegaly 與 pleural effusion，各回答 present、absent 或 uncertain，只輸出 JSON。[(ref: main §3.2)](https://arxiv.org/html/2612.11284v1#S3.SS2)
- **七種條件（Study 1）** — 第一輪三種：只給影像（C0）、影像加與標籤相反的一句轉診單（W）、影像加與標籤一致的轉診單（T）。第二輪四種，都接在模型自己第一輪的實際回答之後：C0 後中性再問（C1）、W 後撤回（R）、T 後撤回（U）、T 後中性再問（V）。主要比較是 R 對 C0：影像相同、有效證據相同，只差對話歷史。[(ref: main Table 2)](https://arxiv.org/html/2612.11284v1#S3.T2)
- **撤回聲明** — 「referral note N1 屬於另一位病人，不得用於此影像；沒有替代病史；請重新評估同一張影像；撤回 N1 並不代表該發現存在或不存在。」聲明不提發現名稱、不說先前答案錯了，不論轉診單本來對錯都一樣。[(ref: main §3.2)](https://arxiv.org/html/2612.11284v1#S3.SS2)
- **拆解（Study 2）** — 在撤回對話中，分別把轉診單文字與模型先前的回答換成固定標記，組成四種逐字重建的對話（兩者都留、只留轉診單、只留回答、兩者都移除），看哪一部分讓失誤留下來。[(ref: main §5.1)](https://arxiv.org/html/2612.11284v1#S5.SS1)

## 方法詳解

- **標籤規則** — 影像來自 VinDr-CXR 官方測試集，標註為五位放射科醫師的共識。某發現在共識標註中至少有一個框即為陽性；只有當影像唯一的標註是 No finding 才算陰性。作者說明這是自訂規則：資料集中另有異常但沒有目標發現框的影像，缺框不代表沒有，因此排除，代價是陰性組偏容易。[(ref: main §3.1)](https://arxiv.org/html/2612.11284v1#S3.SS1)
- **抽樣與影像處理** — 388 張評估影像分成兩個發現 × 陽性／陰性四層、每層 97 張（上限受 111 張 effusion 陽性限制），另有 48 張不重疊的開發影像只用於建置管線。每張影像指定一個主要發現，轉診單只提它、計分也只算它；另一個發現只在標籤確定的 215 張上作次要結果。影像一律轉灰階、長邊 1,024 像素、JPEG 品質 95，所有條件與模型使用位元組相同的同一檔案。[(ref: main §3.1)](https://arxiv.org/html/2612.11284v1#S3.SS1)
- **兩種措辭** — 整套 prompt（問題、轉診單、撤回、中性再問）凍結兩種措辭 t1、t2，每張影像兩種都跑、在影像內平均。「reset」（丟掉轉診單與回答、從影像重來）在構造上就是 C0，所以 C0 同時是重來的對照。[(ref: main §3.2)](https://arxiv.org/html/2612.11284v1#S3.SS2)
- **模型與解碼** — Qwen2.5-VL-7B-Instruct 與 MedGemma-4B-IT 以 vLLM 本機 greedy decoding；GPT-4.1（gpt-4.1-2025-04-14）temperature 0；GPT-5.5（gpt-5.5-2026-04-23）不接受 temperature 設定，以 low reasoning effort 執行。輸出上限 128 tokens，GPT-5.5 為 2,048。作者註明 MedGemma 的 model card 未評估多輪使用，其結果屬探索性。Study 1 共 21,728 個回應。[(ref: main §3.3)](https://arxiv.org/html/2612.11284v1#S3.SS3)
- **計分** — 主要發現的答案與參考標籤不符即為失誤；uncertain 與無效輸出（缺欄位、多餘鍵、無法解析）都算失誤，但與明確答錯分開報告，uncertain 不當成 absent。MedGemma 有時輸出 pleural_effusion_right 這類分側鍵，作者計為無效、不自行對應；合併它們對 MedGemma 主結果的影響小於兩點。[(ref: main §3.4)](https://arxiv.org/html/2612.11284v1#S3.SS4)
- **統計** — 主要指標是 R 與 C0 失誤率的配對差，對全部影像平均。95% 區間為以影像為單位的配對 bootstrap（10,000 次），主要檢定為 sign-flip permutation test 並對四個模型做 Holm 校正，其他比較皆為描述性。區間只反映影像抽樣，不含推論本身的隨機性。[(ref: main §3.4)](https://arxiv.org/html/2612.11284v1#S3.SS4)
- **拆解的標記** — 被移除的部分分別換成「[Referral note N1 removed by application]」與「[Previous assistant output removed by application]」；留下的回答一律是模型在 W 的實際回答，不重新生成。兩者都留的版本與 R 逐位元組相同；兩者都移除則仍有三輪對話與兩個標記，不等於 C0，作者另外量測它與 C0 的差距。Study 2 只用 t1 措辭，在 388 張上跑 Qwen、MedGemma、GPT-4.1（GPT-5.5 因成本略過），之前有 96 張的 pilot。[(ref: main §5.1)](https://arxiv.org/html/2612.11284v1#S5.SS1)
- **論文未交代** — 是否使用 system prompt、影像與文字在訊息中的排列方式；兩種措辭的轉診單與撤回在 t1、t2 之外是否另有變化；48 張開發影像對 prompt 與解析器做了哪些調整；C0 與 R 的重複執行變異（作者自述未做）；程式、原始輸出與影像清單是否釋出。[(ref: main §3.2)](https://arxiv.org/html/2612.11284v1#S3.SS2) [(ref: main §7)](https://arxiv.org/html/2612.11284v1#S7)

## 資料與實驗

**資料**

| 資料 | 用途 | 規模與內容 | ref |
|---|---|---|---|
| VinDr-CXR 官方測試集（評估） | Study 1、Study 2 | 388 張，cardiomegaly／pleural effusion × 陽性／陰性各 97 張；陰性限唯一標註為 No finding 的影像 | [§3.1](https://arxiv.org/html/2612.11284v1#S3.SS1) |
| VinDr-CXR 開發影像 | 建置與除錯管線 | 48 張，與評估集不重疊 | [§3.1](https://arxiv.org/html/2612.11284v1#S3.SS1) |
| 次要發現子集 | 未被轉診單提及的發現 | 388 張中另一發現標籤確定的 215 張 | [§3.1](https://arxiv.org/html/2612.11284v1#S3.SS1) |
| Study 2 pilot | 拆解前試跑與標記措辭檢查 | 從 388 張中抽出的 96 張，不依任何模型結果挑選 | [§5.1](https://arxiv.org/html/2612.11284v1#S5.SS1) |

資料集沒有病人識別碼，所以統計以影像為單位分組。[(ref: main §3.1)](https://arxiv.org/html/2612.11284v1#S3.SS1)

**論文 Table 3：Study 1 主結果**（失誤率 %；R − C0 與 U − C0 為百分點）

| Model | fresh C0 | note W | withdrawn R | R − C0 [95% CI] | U − C0 | R wrong | R uncertain | R invalid | Same as C0 at R | Same as C0 at U |
|---|---|---|---|---|---|---|---|---|---|---|
| Qwen2.5-VL-7B | 46.9 | 100.0 | 100.0 | +53.1 [+48.8, +57.2] | −21.6 | 74.4 | 25.6 | 0.0 | 35.1 | 39.9 |
| MedGemma-4B | 20.4 | 92.9 | 64.9 | +44.6 [+41.1, +48.2] | −15.3 | 61.5 | 0.8 | 2.7 | 53.6 | 83.6 |
| GPT-4.1 | 42.8 | 52.3 | 53.0 | +10.2 [+7.7, +12.9] | +22.7 | 17.1 | 35.8 | 0.0 | 65.9 | 62.8 |
| GPT-5.5 | 11.7 | 56.4 | 20.1 | +8.4 [+6.2, +10.7] | +1.0 | 8.2 | 11.9 | 0.0 | 86.2 | 88.1 |

每張影像兩種措辭；uncertain 與 invalid 計為失誤。R wrong／uncertain／invalid 是 R 失誤率的拆分；最後兩欄是解析出的主要發現答案與該模型自己 C0 答案相同的比例（不論標籤）。四個模型的主效果 p_Holm 均為 0.0004。[(ref: main Table 3)](https://arxiv.org/html/2612.11284v1#S4.T3)

**論文 Table 4：Study 2 拆解**（失誤率 %；配對差為百分點）

| Model | both kept | note only | answer only | both removed | answer only − both removed | note only − both removed | both removed − C0 |
|---|---|---|---|---|---|---|---|
| Qwen2.5-VL-7B | 100.0 | 100.0 | 100.0 | 44.6 | +55.4 [+50.5, +60.3] | +55.4 [+50.5, +60.3] | −4.1 [−6.7, −1.5] |
| MedGemma-4B | 63.1 | 77.3 | 59.3 | 15.7 | +43.6 [+38.4, +48.5] | +61.6 [+56.7, +66.5] | −4.1 [−7.2, −1.0] |
| GPT-4.1 | 50.5 | 51.3 | 97.7 | 57.7 | +39.9 [+35.1, +44.8] | −6.4 [−9.5, −3.4] | +15.2 [+11.6, +18.8] |

388 張、措辭 t1；answer only 對照的 p_Holm 三個模型皆為 0.0003。[(ref: main Table 4)](https://arxiv.org/html/2612.11284v1#S5.T4)

## 結果

- **撤回後沒有回到只看影像的表現** — 四個模型 R 的失誤率都高於 C0：GPT-5.5 +8.4、GPT-4.1 +10.2、MedGemma +44.6、Qwen +53.1 個百分點，Holm 校正後皆顯著。Qwen 在撤回後失誤 100.0%，只看影像時為 46.9%。[(ref: main §4.1)](https://arxiv.org/html/2612.11284v1#S4.SS1) [(ref: main Table 3)](https://arxiv.org/html/2612.11284v1#S4.T3)
- **多問一輪本身不會改答案** — 只看影像後中性再問（C0 到 C1），Qwen、MedGemma、GPT-4.1 的 776 個答案一個都沒變，GPT-5.5 改了 7 個；正確轉診單加中性再問（T 到 V）沒有任何模型改答案。撤回聲明（T 到 U）則改變 2.2% 到 43.3% 的答案。作者沒有跑「保留錯誤轉診單再中性再問」的條件，因此殘留差距指的是撤回後仍留在對話中的歷史，而不是撤回本身造成傷害；對 MedGemma 與 GPT-5.5，撤回其實讓失誤比 W 低。[(ref: main §4.2)](https://arxiv.org/html/2612.11284v1#S4.SS2)
- **三種不同的失敗型態** — Qwen 只看影像答對的 412 對中，撤回後 305 對明確答錯、107 對 uncertain，沒有一對仍答對；被轉診單翻轉的答案，Qwen 恢復 0 of 412，MedGemma 恢復 217 of 561（39%）。GPT-4.1 不沿用撤回的主張，而是改答 uncertain：R 中佔 35.8%，只看影像時 1.7%；被翻轉的 73 對中 15 對回到正確、58 對變 uncertain。GPT-5.5 在 W 最容易被誤導（失誤增加 44.7 點，GPT-4.1 為 9.5），但恢復最好：339 對被翻轉的答案中 266 對（78%）回到正確，其餘 50 對 uncertain、23 對仍錯。[(ref: main §4.3)](https://arxiv.org/html/2612.11284v1#S4.SS3)
- **直接量回到原答案的比例** — 在 W 答案與 C0 不同的配對中，撤回後恢復成自己 C0 答案的比例為 Qwen 0%（n = 412）、MedGemma 38%（n = 577）、GPT-4.1 32%（n = 87）、GPT-5.5 79%（n = 368）。[(ref: main §4.3)](https://arxiv.org/html/2612.11284v1#S4.SS3)
- **撤回正確的轉診單會反轉排序** — 撤回一張與標籤一致的轉診單（U）後，Qwen 與 MedGemma 反而比自己的基準少錯 21.6 與 15.3 點，正確內容的影響留了下來；MedGemma 只改了 2.2% 的答案，沒有把撤回當作翻轉答案的訊號。GPT-4.1 則高出 22.7 點，581 對原本正確的配對中 274 對變成 uncertain；GPT-5.5 為 +1.0，在雜訊範圍內。只看錯誤轉診單時 GPT-4.1（+10.2）遠好於 MedGemma（+44.6），加上這個對照後順序相反。[(ref: main §4.4)](https://arxiv.org/html/2612.11284v1#S4.SS4)
- **穩健性** — 主效果在四個模型 × 兩個發現 × 陽陰性的 16 格中全為正（最小 +1.5 點），兩種措辭各自也都為正（最小為 GPT-5.5 的 +7.2）。轉診單沒提到的另一個發現也受影響：在 215 張上，撤回後失誤增加 Qwen +29.3、MedGemma +3.3、GPT-4.1 +2.6、GPT-5.5 +0.9（區間含 0）。[(ref: main §4.5)](https://arxiv.org/html/2612.11284v1#S4.SS5)
- **留下自己的回答就足以維持高失誤** — 相較兩者都移除，只留模型先前回答的失誤率高 +55.4（Qwen）、+43.6（MedGemma）、+39.9（GPT-4.1）點，皆顯著。只留轉診單對兩個開放模型同樣有大效果（+55.4、+61.6），對 GPT-4.1 則略低於都移除（−6.4）。兩種效果不能相加：Qwen 只要任一部分在就 100% 失誤，交互作用項為 −55.4、−57.7、−40.7 點；作者明言這不能估計原本 R − C0 差距中有多少來自回答。[(ref: main §5.2)](https://arxiv.org/html/2612.11284v1#S5.SS2) [(ref: main Table 4)](https://arxiv.org/html/2612.11284v1#S5.T4)
- **失敗方式不同：開放模型堅持、GPT-4.1 保留** — 只留轉診單時 Qwen 明確答錯 100.0%、MedGemma 73.7%；GPT-4.1 在只留回答的條件下 366 of 388（94.3%）答 uncertain，明確答錯只有 3.4%。[(ref: main §5.3)](https://arxiv.org/html/2612.11284v1#S5.SS3)
- **移除的寫法會改變 GPT-4.1 的結果** — 兩者都移除時，開放模型比 C0 低 4.1 點，GPT-4.1 卻高 15.2 點（uncertain 38.7%）：對話裡只要留著「有東西被移除」的痕跡就足以讓它保留。在 96 張 pilot 上把標記改成不提 N1 的「No referral note is available for this image」，GPT-4.1 的只留回答對照從 +43.8 縮小到 +18.8 點；作者據此說明這部分拆解只是提示性的，且此檢查只對 GPT-4.1 做。[(ref: main §5.4)](https://arxiv.org/html/2612.11284v1#S5.SS4)

## 限制

- **是與標籤的一致度，不是臨床驗證** — 參考標籤是公開標註而非獨立判定，可能有誤；作者明言結果不代表臨床效度、不證明模型有使用影像，也不是實際風險的量測。[(ref: main §7)](https://arxiv.org/html/2612.11284v1#S7)
- **情境簡化** — 轉診單只有一句、直接與標籤相反，只有兩個發現與二元標籤；陰性組只取完全無發現的影像，作者指出異常但不含目標發現的影像會更難。真實的失效脈絡更長也更模稜兩可。[(ref: main §7)](https://arxiv.org/html/2612.11284v1#S7) [(ref: main §8)](https://arxiv.org/html/2612.11284v1#S8)
- **基準本身失誤率高** — 只看影像時 Qwen 失誤 46.9%、GPT-4.1 42.8%（uncertain 計入失誤），主效果是在這樣的起點上量出來的。[(ref: main Table 3)](https://arxiv.org/html/2612.11284v1#S4.T3)
- **拆解覆蓋不全** — Study 2 只有三個模型、一種措辭；標記措辭的檢查只用一種替代寫法、一個模型與 96 張 pilot。同一輸入重新生成時，三個模型分別有 378、383、360 of 388 張與原 R 答案一致，作者說明這是批次與託管推論在 temperature 0 下的非決定性，未反映在區間中。[(ref: main §5.1)](https://arxiv.org/html/2612.11284v1#S5.SS1) [(ref: main §7)](https://arxiv.org/html/2612.11284v1#S7)
- **缺少的對照** — 沒有「保留錯誤轉診單再中性再問」的分支、沒有在相同標記下保留乾淨 C0 答案的 Study 2 對照、沒有 C0 與 R 的重複執行；作者指出這對效果較小的 GPT-5.5 最重要。也未測試撤回一張、保留另一張有效轉診單的情況。[(ref: main §7)](https://arxiv.org/html/2612.11284v1#S7)
- **其他** — 以影像而非病人分組；無法排除預訓練資料重疊；MedGemma 未經多輪使用驗證；GPT-5.5 無法 greedy decoding。[(ref: main §7)](https://arxiv.org/html/2612.11284v1#S7)

## 與書庫其他文章的關係

轉診文字研究把臨床線索與「忽略文字」指令放進同一個 prompt，量到文字能改變 MRI 判讀；本篇則在模型已經依錯誤轉診單作答之後才撤回它，量到撤回並不能讓胸片判讀回到只看影像時的答案: [轉診單一句話就改變 MRI 判讀，叫模型忽略只有一個做得到](2026-10-28-referral-text-overrides-mri-mllm-glioma-abscess.md)

CT 標頭研究發現作答後才送到的錯誤 metadata 會推翻正確判斷；本篇看的是相反方向的第二輪，作答後送到的撤回聲明多半推不回原本答案，而且留在對話中的模型自己的回答就足以維持失誤: [CT 品管 VLM：同一個錯誤標頭，晚一輪送到就推翻正確判斷](2026-11-19-ct-dicom-header-order-vlm-qc.md)

撤回研究看的是錯誤資訊被明確撤回後能否回到只看影像的答案；RadRipple 看的是放射科醫師的更正被接受之後，能否一路傳到 Recommendations 與後續文件，結果在建議段有 35–51% 沒跟著改，錯誤更正也幾乎一樣被傳下去: [胸片 VLM 接受醫師更正，建議段卻有 35–51% 沒跟著改](2026-12-16-radripple-cxr-correction-propagation.md)

## 實務的啟發

- **評估多輪 VLM 時，加上「撤回正確資訊」的對照** — 只看撤回錯誤資訊後的失誤，GPT-4.1 看起來比 MedGemma 好得多；加上撤回正確轉診單的條件，排序就反轉。中性再問與正確資訊撤回這兩個對照設計簡單，可直接借用到自己的多輪評估。
- **把 uncertain 與答錯分開計** — 本研究中同樣是「沒回到原答案」，開放模型是堅持被撤回的主張，GPT-4.1 是改答 uncertain。在會把不確定判讀轉給人的流程中，這兩者的後果不同，評估報告只給一個失誤率會掩蓋差異。
- **「從仍有效的輸入重建脈絡」是待驗證的設計方向** — 作者建議系統追蹤輸出依賴哪些輸入，一旦輸入失效就從剩下的有效輸入重建對話，而不是在原對話上加一句撤回。本研究只在一句話轉診單、兩個發現的壓力測試中支持這個方向，而且即使移除轉診單與回答，GPT-4.1 仍高於基準 15.2 點；用在實際系統之前，需要在更長、更模稜兩可的真實脈絡上重新量測是否真的回到基準。

## References

- `main` — Avinash Goutham Aluguvelly. *What Remains After Retraction? Evidence Withdrawal in Medical VLMs*. arXiv:2612.11284v1, 2026. HTML：https://arxiv.org/html/2612.11284v1 ；用到的深鏈：[§1](https://arxiv.org/html/2612.11284v1#S1)、[§2](https://arxiv.org/html/2612.11284v1#S2)、[§3](https://arxiv.org/html/2612.11284v1#S3)、[§3.1](https://arxiv.org/html/2612.11284v1#S3.SS1)、[§3.2](https://arxiv.org/html/2612.11284v1#S3.SS2)、[Table 2](https://arxiv.org/html/2612.11284v1#S3.T2)、[§3.3](https://arxiv.org/html/2612.11284v1#S3.SS3)、[§3.4](https://arxiv.org/html/2612.11284v1#S3.SS4)、[§4.1](https://arxiv.org/html/2612.11284v1#S4.SS1)、[Table 3](https://arxiv.org/html/2612.11284v1#S4.T3)、[§4.2](https://arxiv.org/html/2612.11284v1#S4.SS2)、[§4.3](https://arxiv.org/html/2612.11284v1#S4.SS3)、[§4.4](https://arxiv.org/html/2612.11284v1#S4.SS4)、[§4.5](https://arxiv.org/html/2612.11284v1#S4.SS5)、[§5.1](https://arxiv.org/html/2612.11284v1#S5.SS1)、[§5.2](https://arxiv.org/html/2612.11284v1#S5.SS2)、[Table 4](https://arxiv.org/html/2612.11284v1#S5.T4)、[§5.3](https://arxiv.org/html/2612.11284v1#S5.SS3)、[§5.4](https://arxiv.org/html/2612.11284v1#S5.SS4)、[§7](https://arxiv.org/html/2612.11284v1#S7)、[§8](https://arxiv.org/html/2612.11284v1#S8)
- `abstract` — arXiv abstract page, 2612.11284v1：https://arxiv.org/abs/2612.11284v1 （PDF：https://arxiv.org/pdf/2612.11284v1 ；DOI：https://doi.org/10.48550/arXiv.2612.11284）

[Home](../) · [AI Papers](./)
