---
parent: Industry Watch
nav_exclude: true
title: "開放權重醫療模型的四國五案：MedGemma 落地現況重點整理"
category: industry-watch
date: 2026-10-08
updated: 2026-11-12
tags: [Google, MedGemma, MedSigLIP, open-weight, global-health, screening, triage, chest-X-ray, deployment]
catalog_id: "google:medgemma-global-healthcare-2026-09-23"
editors:
  - "Clarence"
source:
  orgs:
    - "Google"
  event: "Google 在官方部落格 Health 專區公布 MedGemma 在烏干達、尚比亞、印度與印尼的五個合作案例，標題稱 MedGemma 正在協助全球醫療提供者提供更好的照護"
  event_date: "2026-09-23"
  official_url: "https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/"
related_articles:
  - path: "2026-12-23-google-embeddinggemma-biomedicine.md"
    relation: "同一個烏干達合作方在相隔八十五天的兩則官方公告裡再次出現，但敘述的階段不同：本則的 Crane AI 停在 is using MedGemma to build，該則寫的是同一機構以生醫嵌入模型建置離線裝置端檢索"
  - path: "../ai-papers/2026-09-16-medgemma-1-5.md"
    relation: "同一模型家族的技術報告與落地公告，可對照能力宣稱與實際部署階段之間的落差"
  - path: "../ai-papers/2026-09-21-cxr-tb-vlm-portability-audit.md"
    relation: "本則的印尼結核案使用 MedGemma 與 MedSigLIP，該稽核正是同家族影像文字編碼器在胸片結核篩檢上的換條件測試"
  - path: "2026-10-07-openai-gpt-6-1-sol-launch.md"
    relation: "同為大廠自報成果的發布敘事，兩則可對照標題句的涵蓋範圍與可核對數字之間的距離"
  - path: "../ai-basics/medical-vlm.md"
    relation: "概念文整理醫療視覺語言模型的技術譜系，本則是同一譜系走進公共衛生場域後的落地盤點"
  - path: "2026-10-13-siemens-accela-radiotherapy-launch.md"
    relation: "同一種閱讀問題的另一種形狀：標題句的涵蓋範圍大於同一頁的限定，兩則可對照標題與註腳並排閱讀的方法"
  - path: "2026-10-19-ge-healthcare-end-tidal-control-michigan-study.md"
    relation: "兩則都在回答「落地之後能量到什麼」：本則的五個合作案以部署階段與使用場景描述進展，該則則用電子病歷與麻醉機既有的使用紀錄，把採用率、逐位臨床人員的使用分布與變異來源拆解出來。兩則並讀可以看出落地評估的粒度差異，往往取決於現場有沒有既存的量測資料"
  - path: "2026-10-20-google-amie-lancet-primary-care-feasibility.md"
    relation: "同一家公司相隔十五天的兩則健康部落格，證據形態不同：本則是多國落地合作的盤點，該則背後有同儕審查論文、開放預印本與完整試驗登錄可供逐項回查。兩則並讀可以看出「有沒有可查核物」與「傳播時有沒有保留限定條件」是兩道各自獨立的關卡"
  - path: "2026-10-30-anthropic-ai-for-science-foundations-expansion.md"
    relation: "兩則都是大廠公布自己支持了哪些單位：本則是五個醫療落地合作，該則是擴大到基金會與研究機構的免費額度計畫。兩則並讀可以看出把公告的名單逐條點清，是閱讀這類發布最基本也最有用的一個動作"
  - path: "2026-11-09-google-ai-healthcare-professionals-certificate.md"
    relation: "同一家公司面向醫療的兩條路線：本則是把開放權重模型送進資源有限地區的落地合作，該則是給臨床人員的 AI 素養課程與繼續教育學分。兩則並讀可以看出 Google 在醫療 AI 上同時投入工具端與人員端"
  - path: "2026-12-02-deepmind-cellgemma-perturbation-prediction.md"
    relation: "兩則都是 Gemma 家族的開放權重模型，分處生命週期的兩端：本則盤點的是模型釋出一年多之後的五個落地合作與實際使用量，該則是另一個領域的模型剛釋出權重、尚無任何第三方採用或複現紀錄。值得並讀的是兩者的官方自我界定一致 —— 本則的註腳寫明模型尚未達臨床等級、輸出不得直接用於臨床診斷與治療建議，該則 model card 的限制第一條直接寫 Not for Clinical Use"
  - path: "2026-12-07-google-medgemma-2-tool-calling.md"
    relation: "同一個模型家族相隔約十四個月的兩則公告：本則盤點的是 MedGemma 1 釋出後的四國五案落地合作與實際使用量，逐案核對後只有一案報得出已完成的使用量；該則是下一代權重剛釋出、能力重心從影像問答移到工具呼叫，官方並在 model card 上建議影像分類留用 MedGemma 1.5 或 MedSigLIP。兩則引用的落地案例有重疊（Jacaranda Health 的 PROMPTS、AIIMS New Delhi），可直接對照同一批合作在十四個月之間被敘述的方式"
refs:
  blog:
    title: "Google：MedGemma is helping global healthcare providers deliver better care（官方公告）"
    url: "https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/"
  haidef:
    title: "Google for Developers：MedGemma — Health AI Developer Foundations（官方開發者文件）"
    url: "https://developers.google.com/health-ai-developer-foundations/medgemma"
status: published
skill_version: "write-industry-watch@3.1"
evidence_reviewed: true
---

[Home](../) · [Industry Watch](./)

# 開放權重醫療模型的四國五案：MedGemma 落地現況重點整理

## 來源

- 組織：Google。公告刊於 Google 官方部落格的 Health 專區，作者為 Richa Tiwari（Senior Program Manager）；模型本身的官方說明由 Health AI Developer Foundations 維護 [(ref: blog)](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)
- 事件：公布 MedGemma（一組開放權重／open-weight 的醫療文字與影像模型）在烏干達、尚比亞、印度與印尼的五個合作案例，官方標題句為「MedGemma is helping global healthcare providers deliver better care」 [(ref: blog)](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)
- 日期：2026-09-23。頁面標題下方標示 `Sep 23, 2026`，頁內 JSON-LD 的 `datePublished` 為 `2026-09-23T16:00:00+00:00`、`dateModified` 為 `2026-09-24` [(ref: blog)](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)
- 官方入口：[Google：MedGemma is helping global healthcare providers deliver better care](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)
- **單源，待交叉驗證**：本則的全部事實只來自 Google 自家的兩個官方頁面（公告與開發者文件）。五個合作單位與各國主管機關均未在本則中提供可獨立查核的佐證，所有使用量與進度皆為公告自報。

**編輯：** Clarence

Google 在 2026-09-23 於官方部落格的 Health 專區公布 MedGemma 在烏干達、尚比亞、印度與印尼的五個合作案例 [(ref: blog)](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)。MedGemma 是一組建立在 Gemma 之上的開放權重醫療文字與影像模型，可由採用組織下載後依當地語言與健康優先事項自行改作、在自有機房或裝置端執行，資料與基礎設施完整留在組織手上。五個案例分佈在三種場域：烏干達鄉村的離線臨床決策支援 app、尚比亞的離線子宮頸癌篩檢、印度的眼疾篩檢與 AIIMS Delhi 的皮膚科篩檢與門診分流，以及印尼衛生部的全國結核偵測模型。對資源受限地區而言，本則最實質的資訊是這一組部署條件——不必外送資料、不必穩定網路、不必支付授權費——而成本轉移到了下游的驗證能力；對台灣而言，同一組條件也決定了這類模型能不能進入本地臨床流程。五個案例的成熟度並不一致，詳見後方的證據邊界一節。

## 背景

- **模型家族** — MedGemma 是 Google 以 Gemma 3 為基礎建立的開放權重醫療模型集合。官方開發者文件列出的可用版本為 MedGemma 1.5（4B multimodal）與 MedGemma 1（4B multimodal，以及 27B 的 text-only 與 multimodal 版本）[(ref: haidef)](https://developers.google.com/health-ai-developer-foundations/medgemma)。
- **搭配的編碼器** — 本則有兩個案例同時使用 MedSigLIP，公告把它描述為「處理醫療文字與影像的輕量編碼器（a lightweight encoder for medical text and images）」[(ref: blog)](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)。
- **本則的定位** — 這不是新模型發布，也不是技術報告，而是一份使用者案例盤點。公告把案例分成三種場域：frontline care（前線照護）、high-volume hospitals（高量院所）與 nationwide public health programs（全國性公共衛生計畫），每一段各舉一到兩個合作單位 [(ref: blog)](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)。
- **三個場域是同一條因果鏈** — 公告的論證是「開放權重 → 可在本地調整與離線執行 → 資料與基礎設施留在組織手上 → 因此能進入資源受限與資料主權敏感的場域」。五個案例正是依這條鏈排列，從離線的社區衛生工作者 app，到醫學中心的試辦，再到國家級篩檢計畫 [(ref: blog)](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)。

本則無配圖。公告頁的 hero 圖、合作方照片與影片為 Google 與合作單位的自有素材，不重製。

## MedGemma 是什麼（事實）

- **定位與用途** — MedGemma 是一組開放權重模型，用於理解醫療文字與影像，建立在 Google 的 Gemma 模型之上，提供開發者、研究者與公共衛生組織作為可調整的基礎，以支援 triage（分流）與 diagnostic screenings（診斷性篩檢）等用途 [(ref: blog)](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)。
- **能力範圍** — 公告稱 MedGemma 能理解醫療文件、回答問題，並判讀包含 X 光與 CT 在內的複雜醫療影像 [(ref: blog)](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)。
- **資料主權與部署彈性** — 因模型開放，組織可依當地語言與健康優先事項調整，並完整保有自己的資料與基礎設施；模型可部署於自有機房或任何雲端伺服器 [(ref: blog)](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)。這一條是五個案例能成立的共同前提：離線執行與資料不外送，在網路不穩或資料跨境受限的場域是硬條件。
- **散佈規模** — 公告稱 MedGemma 自釋出以來「已被下載超過一千萬次，用於全球數千項研究改作」 [(ref: blog)](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)。

## 五個合作案各自在做什麼（事實）

所有案例事實均出自同一份公告 [(ref: blog)](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)。英文措辭保留原文，因為公告用的動詞時態同時說明了各案的進度。

- **Crane AI／烏干達鄉村：EaseHealth** — 給前線照護使用的臨床決策支援 app，模型在裝置端離線執行，公告措辭為 `is using MedGemma to build`。離線是這個案例的設計核心：社區衛生工作者在鄉村據點不依賴連線即可取得決策支援。
- **Dawa Health／尚比亞：DawaMom** — 可離線的子宮頸癌篩檢 app，搭配 MedSigLIP。公告寫 `has been used to screen more than 3,500 women`，即已用於篩檢超過 3,500 名女性。這是五案中唯一報出已完成使用量的案例。
- **Visilant／印度** — 以智慧型手機影像系統做白內障與其他眼疾篩檢。該系統 `has already screened more than 50,000 patients`；公告接著寫 `By incorporating MedGemma into its screening workflows, Visilant hopes to improve the detection`，即希望把 MedGemma 納入既有篩檢流程以改善偵測。
- **AIIMS Delhi／印度** — 兩個應用：IndusDerma（皮膚科篩檢，針對印度族群膚色設計）與 Aarogyam（門診分流）。公告寫臨床醫師 `are piloting`、`AIIMS clinicians hope to use`，並寫 `Following successful completion of these pilots and clinical validation, AIIMS Delhi's goal is to scale`，即以試辦完成與臨床驗證為擴大部署的前提。該醫院網絡的門診量為每日最多 15,000 人次。
- **印尼衛生部** — 以本地胸部 X 光資料訓練的結核偵測模型，同時使用 MedGemma 與 MedSigLIP，公告措辭為 `is developing`。衛生部的目標（`the ministry's goal`）是每年為 5,000 萬公民進行結核篩檢。

五案的共同技術形態是一致的：權重在本地、改作在本地、推論在本地。IndusDerma 針對印度族群膚色設計，是這條路徑最直接的用途示範——族群特異性的調整需要可改作的權重，而不是固定端點的 API。

## 官方文件如何界定使用方式（事實）

- **公告註腳 1** — 掛在 MedSigLIP 處的註腳寫明：MedGemma 與 MedSigLIP「intended to be used as a starting point」，且「not intended to be used without appropriate validation, adaptation and/or making meaningful modification by developers for their specific use case」。更關鍵的一句是，這些模型產生的輸出「are not intended to directly inform clinical diagnosis, patient management decisions, treatment recommendations, or any other direct clinical practice applications」—— 即不以直接用於臨床診斷、病人處置決策、治療建議或任何其他直接臨床實務應用為目的。註腳並說明，效能基準只呈現 baseline capabilities（基礎能力），即使在訓練資料涵蓋充分的影像與文字領域，仍可能產生不正確的輸出；所有輸出都應視為初步（preliminary），需要獨立驗證與臨床對照 [(ref: blog)](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)。
- **官方開發者文件的用字** — Health AI Developer Foundations 的 MedGemma 頁寫明該模型「isn't yet clinical-grade」（尚未達臨床等級），且「requires validation on the developer's intended use case」（需就開發者的預期用途進行驗證）；兩種尺寸都只具備「strong baseline performance」，開發者應在投入正式環境（production environment）前驗證改作後模型的效能並做必要改進 [(ref: haidef)](https://developers.google.com/health-ai-developer-foundations/medgemma)。

這兩段界定的是交付形態：Google 交付的是起點與基礎能力，臨床等級的判斷留在下游。

## 證據邊界（事實）

本則為單源自報，且公告的寫法限制了外部可核對的範圍，列在這裡供引用時參考：

- **五個案例的成熟度不一致，只有一個報出已完成的使用量。** 依公告自身的措辭，烏干達 Crane AI 的 EaseHealth 停在建置中（`is using MedGemma to build`）；印度 Visilant 把 MedGemma 納入篩檢流程屬預期（`hopes to improve the detection`）；AIIMS Delhi 的兩個應用為試辦中（`are piloting`、`hope to use`），且擴大部署以試辦完成與臨床驗證為前提；印尼衛生部的結核模型為開發中（`is developing`）。唯一報出已完成使用量的是尚比亞的 DawaMom：`has been used to screen more than 3,500 women`，即超過 3,500 名女性。引用本則時，宜以各案的階段描述部署規模，而不是以五案的總數。
- **公告裡的大數字分母各不相同，不應並列為部署規模。** 超過一千萬次下載衡量的是模型的散佈與研究改作，不是臨床使用量；每日最多 15,000 人次門診是 AIIMS Delhi 醫院網絡既有的門診負荷；每年 5,000 萬人是印尼衛生部的國家目標，不是已達成的數字。Visilant 的超過 50,000 名病人是該公司既有手機影像系統的累計篩檢量，公告並未說這些篩檢使用了 MedGemma。四者都不是 MedGemma 的處理量。
- **五個案例均未附任何效能數字。** 沒有敏感度（sensitivity）、特異度（specificity），也沒有 AUC（area under the ROC curve，接收者操作特徵曲線下面積），也沒有與既有流程的對照結果 [(ref: blog)](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)。
- **公告未指出其中任何一個案例已取得當地醫材法規許可** [(ref: blog)](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)。
- **公告標題句的時態涵蓋全部五案。** 官方標題句為「MedGemma is helping global healthcare providers deliver better care」，而上述四案仍在建置、預期或試辦階段，照護結果（outcome）則五案皆未量測。
- **沒有第二個獨立來源可比對。** 本則的兩個來源同屬 Google；合作單位與各國主管機關均未提供可獨立查核的佐證。

## 本書庫解讀（評論）

以下為本書庫的判讀，不是 Google 的結論。

1. **這則公告真正在展示的是部署形態，不是模型分數。** 五個案例的共同條件是同一組：權重可下載、可依當地語言與疾病優先序改作、可離線執行、資料不外送。對烏干達鄉村的社區衛生工作者、尚比亞的離線篩檢 app 與印尼衛生部而言，這三件事比任何排行榜名次都更決定「能不能用」。把本則讀成能力宣稱會錯過重點；它要證明的是可及性（accessibility）與主權（sovereignty）這一組採購論據。
2. **開放權重把成本從授權費轉移到驗證能力，這是結構性的，不是這篇公告的筆誤。** Google 在文件層面把界線畫得很清楚（尚未達臨床等級、需就用途驗證、輸出不以直接指導臨床決策為目的），而正文列舉的用途——社區衛生工作者的分流決策、子宮頸癌篩檢、皮膚科篩檢——正好都落在臨床決策的範圍內。能把這兩端接起來的，只有下游組織自己做的驗證，而這份公告沒有揭露任何一個案例做了什麼驗證。對資源受限地區，這正是最難補的一塊：模型免費，驗證不免費。
3. **族群特異性是開放權重最站得住的理由。** IndusDerma 針對印度族群膚色設計，說明的是固定端點的通用模型在膚色、疾病盛行率與影像設備分布上的系統性落差，只能靠本地改作補。這個論據對台灣同樣成立，而且與資料不外送這件事是同一個需求的兩面。
4. **唯一有使用量的案例，仍缺少品質面的數字。** DawaMom 的 3,500 名女性是覆蓋量（coverage），不是檢出率、偽陰性率或轉介後的確診率。在子宮頸癌篩檢這種以漏掉病例為主要代價的任務上，覆蓋量單獨出現時幾乎無法支撐效益判斷。
5. **印尼結核案是最值得後續追蹤的一個。** 它的三個條件——以本地胸部 X 光資料訓練、使用 MedSigLIP、面向全國規模篩檢——正好落在醫療影像文字編碼器最敏感的地帶：同一組編碼器在換資料集、換負類定義與換閾值之後，結論可能被改寫。全國篩檢的規模會把閾值選擇的代價放大：以 5,000 萬人為分母，偽陽性率每差一個百分點就是五十萬人次的額外複檢。

## 產業影響

- **對供應端** — 這份公告的真正產品不是模型本身，而是「開放權重 + 可離線 + 資料留在本地」這個組合在公共衛生採購上的說服力。對同樣販售醫療影像 AI 的廠商而言，競爭對手不再只是另一套 API 定價，而是一組可以被衛生部拿去自行微調、不必外送資料的權重。
- **對採用端** — 開放權重把成本從授權費轉移到驗證能力。能自行完成本地驗證、建立監測與回報機制的機構會得到最大好處；沒有這些能力的機構，拿到的是一個官方文件明寫「尚未達臨床等級」的起點，而不是一套可直接上線的系統。
- **對監管** — 五個案例中，公告沒有說明任何一個已取得當地醫材法規許可。開放權重模型在不同司法管轄區以「開發者工具」而非「醫材」的身分流通，再由下游改作成實際的篩檢與分流工具，這個路徑如何對應各國的軟體醫材（software as a medical device，SaMD）規則，本則沒有答案。能回答的是下游組織自己的法規申報文件，而不是模型提供者的公告。
- **對台灣** — 本則三種場域在台灣各有對應，但權重不同：離線執行的需求相對低，資料不外送與族群特異性改作的需求則直接成立，尤其在影像判讀與皮膚科這類表現隨族群變動的任務上。可複製性最高的是 AIIMS Delhi 的路徑——先在單一醫學中心試辦、完成臨床驗證、再談擴大；而最需要先回答的是誰出人力做本地驗證，以及改作後的模型在台灣以什麼身分申報。

## 與書庫其他文章的關係

同一個烏干達合作方在相隔 85 天的兩則官方公告裡再次出現，但被敘述的階段不同（天數由該則代為計算）：本則逐案核對五個落地案例的措辭，烏干達的 Crane AI 停在 `is using MedGemma to build`、未報出任何使用量；該則寫的是同一個機構改以生醫嵌入模型建置離線裝置端檢索，供前線衛生人員查國家臨床指引、轉診紀錄與臨床影像，同樣沒有數值。兩則並讀可以看出同一個合作在兩次公告之間，敘述從「建置生成端」移到了「建置取回端」: [不生成只做檢索：EmbeddingGemma 生醫版拆解](2026-12-23-google-embeddinggemma-biomedicine.md)

技術報告記錄 MedGemma 1.5 在 3D 影像、全切片與縱向胸片上的能力擴充，本則則是同一模型家族走到真實場域後的部署盤點，兩篇合看可以量出「能力宣稱」與「已完成使用」之間還隔著多少驗證: [MedGemma 1.5：4B 吃下 3D 影像與全切片，代價一併公開](../ai-papers/2026-09-16-medgemma-1-5.md)

本則的印尼結核案以本地胸部 X 光資料訓練並使用 MedSigLIP，該稽核正是把同一家族的影像文字編碼器放在胸片結核篩檢上換評估條件，說明全國規模部署前最需要先問哪幾個問題: [換一個評估條件，胸片結核 VLM 的結論還剩幾條站得住](../ai-papers/2026-09-21-cxr-tb-vlm-portability-audit.md)

同為大廠自報成果的發布敘事：該則的落差在標題句只涵蓋四項評測中的三項，本則的落差在標題用現在進行式概括了四個尚未完成的案例，兩則可對照同一種閱讀方法: [價格只要五分之一，但科學能力沒跟上：GPT-6.1 Sol 解剖](2026-10-07-openai-gpt-6-1-sol-launch.md)

概念文整理醫療視覺語言模型從 CLIP 對齊到有定位報告的技術譜系，本則補上譜系末端的另一個維度：同一條技術路線進入公共衛生場域後，決定成敗的變項從對齊目標換成了下游驗證能力: [醫療視覺語言模型：從 CLIP 對齊到有定位報告](../ai-basics/medical-vlm.md)

同為大廠公告的逐項核對，兩則的落差出現在同一個位置：本則的標題用現在進行式概括了四個尚未完成的案例，該則的副標題以 `pan-cancer` 概括了兩項只涵蓋胃食道癌與胰臟管腺癌的註冊試驗: [把自家代工廠買回來：GE 收購 SOFIE 與 FAPI-74 權利解析](2026-10-13-ge-healthcare-sofie-pet-radiopharma-acquisition.md)
同一種閱讀問題的另一種形狀：本則的標題用現在進行式概括了四個尚未完成的案例，該則的標題宣告未來已到來而同頁註腳寫著 510(k) 審查中、尚未在任何市場銷售，兩則都適合用「把標題句與同一頁的限定並排讀」這個方法處理: [影像到出束最快 90 秒：Siemens Accela 上市前搶先看](2026-10-13-siemens-accela-radiotherapy-launch.md)


兩則都是醫療 AI 從模型走向場域的公告，所處階段不同：本則的五個合作案各自已有可指認的進行階段與使用場景，該則的放療生成式 AI 合作仍在探索期，公告提供的唯一成效數字來自合作之前的既有工作流程軟體: [合作先行、產品未到：GE 與 MGB 放療生成式 AI 一探究竟](2026-10-15-ge-healthcare-mgb-genai-radiation-therapy.md)

兩則都在回答「落地之後能量到什麼」：本則的五個合作案以部署階段與使用場景描述進展，該則則用電子病歷與麻醉機既有的使用紀錄，把採用率、逐位臨床人員的使用分布與變異來源拆解出來。兩則並讀可以看出落地評估的粒度差異，往往取決於現場有沒有既存的量測資料: [12,818 例回溯分析自動調控麻醉氣體：ETC 密西根研究分析](2026-10-19-ge-healthcare-end-tidal-control-michigan-study.md)

同一家公司相隔十五天的兩則健康部落格，證據形態不同：本則是多國落地合作的盤點，該則背後有同儕審查論文、開放預印本與完整試驗登錄可供逐項回查。兩則並讀可以看出「有沒有可查核物」與「傳播時有沒有保留限定條件」是兩道各自獨立的關卡: [看診前先問病史的 98 人試驗：AMIE Lancet 可行性研究解讀](2026-10-20-google-amie-lancet-primary-care-feasibility.md)

兩則都是大廠公布自己支持了哪些單位：本則是五個醫療落地合作，該則是擴大到基金會與研究機構的免費額度計畫。兩則並讀可以看出把公告的名單逐條點清，是閱讀這類發布最基本也最有用的一個動作: [基金會與研究機構可申請免費額度：Anthropic 擴編重點整理](2026-10-30-anthropic-ai-for-science-foundations-expansion.md)

同一家公司面向醫療的兩條路線：本則是把開放權重模型送進資源有限地區的落地合作，該則是給臨床人員的 AI 素養課程與繼續教育學分。兩則並讀可以看出 Google 在醫療 AI 上同時投入工具端與人員端: [給臨床人員、可抵 CME 的四門課：Google 醫療 AI 認證重點整理](2026-11-09-google-ai-healthcare-professionals-certificate.md)

兩則都是 Gemma 家族的開放權重模型，分處生命週期的兩端：本則盤點的是模型釋出一年多之後的五個落地合作與實際使用量，該則是另一個領域的模型剛釋出權重、尚無任何第三方採用或複現紀錄。值得並讀的是兩者的官方自我界定一致 —— 本則的註腳寫明模型尚未達臨床等級、輸出不得直接用於臨床診斷與治療建議，該則 model card 的限制第一條直接寫 Not for Clinical Use: [七個模型贏不過平均值：DeepMind CellGemma 解讀](2026-12-02-deepmind-cellgemma-perturbation-prediction.md)

同一個模型家族相隔約十四個月的兩則公告：本則盤點的是 MedGemma 1 釋出後的四國五案落地合作與實際使用量，逐案核對後只有一案報得出已完成的使用量；該則是下一代權重剛釋出、能力重心從影像問答移到工具呼叫，官方並在 model card 上建議影像分類留用 MedGemma 1.5 或 MedSigLIP。兩則引用的落地案例有重疊（Jacaranda Health 的 PROMPTS、AIIMS New Delhi），可直接對照同一批合作在十四個月之間被敘述的方式: [從判讀影像轉向呼叫工具：Google MedGemma 2 解析](2026-12-07-google-medgemma-2-tool-calling.md)

## 實務的啟發

1. **開放權重的真實成本在驗證，不在授權。** 評估自建與採購時，把本地驗證、持續監測與模型更新後重新驗證的人力一併算進總成本，否則「免費權重」會在上線後以另一種形式付出。
2. **把廠商自己的免責註腳當成採用清單。** 「需就預期用途驗證」「尚未達臨床等級」「輸出不以直接指導臨床決策為目的」——這三句不是法務樣板，而是供應商明說的待辦事項。導入評估應該逐條問：我們打算由誰做這個驗證、用什麼資料、什麼時候做。
3. **覆蓋量不等於篩檢品質。** 要求合作方補上檢出率、偽陰性率與轉介後確診率；在以漏診為主要代價的篩檢任務上，只看覆蓋人數會把風險藏起來。
4. **全國或全院規模會放大閾值選擇的代價。** 導入前先用自家資料算一次：在預定操作點上，每多一個百分點的偽陽性率，換算成實際的複檢人次與人力是多少。這個數字通常比 AUC 更能決定計畫可不可行。
5. **每個數字都要先問分母是誰的。** 下載量是模型的、門診量是醫院的、年度篩檢目標是政府的。評估任何落地宣稱時，把分母不屬於該系統的數字先畫掉，剩下的才是證據。
6. **讀落地公告先把動詞抄下來。** `is using ... to build`、`hopes to`、`are piloting`、`is developing`、`has been used to` 是五種不同的成熟度。把每個案例的動詞列成一欄，公告的真實進度就會自己浮出來。

## 後續追蹤

- 五個案例是否會公布效能數字：敏感度、特異度、與既有流程的對照，以及各自的驗證方法。
- AIIMS Delhi 的 IndusDerma 與 Aarogyam 試辦與臨床驗證結果，以及是否真的擴大到整個醫院網絡。
- 印尼衛生部結核偵測模型的開發進度、採用的評估分母，以及是否公開本地胸片資料集的組成。
- Visilant 把 MedGemma 納入篩檢流程後，是否公布納入前後的檢出差異。
- 五個案例中是否有任一取得當地醫材法規許可，以及採取的法規路徑。
- 獨立第三方（合作單位自身、學術團隊或各國主管機關）是否出現可與本則交叉驗證的公開資料。

## References

- `blog` — [Google：MedGemma is helping global healthcare providers deliver better care（官方公告）](https://blog.google/innovation-and-ai/technology/health/medgemma-global-healthcare/)。2026-09-23，作者 Richa Tiwari。含五個合作案例的敘述與全部引用數字（一千萬次下載、3,500 名女性、50,000 名病人、15,000 人次門診、5,000 萬人年度目標），以及掛在 MedSigLIP 處的註腳 1（模型用途與輸出限制聲明）。本則所有案例事實均出自此頁。
- `haidef` — [Google for Developers：MedGemma — Health AI Developer Foundations（官方開發者文件）](https://developers.google.com/health-ai-developer-foundations/medgemma)。含 MedGemma 的可用版本（MedGemma 1.5 4B multimodal；MedGemma 1 的 4B multimodal 與 27B text-only／multimodal）、建立於 Gemma 3 的說明，以及「isn't yet clinical-grade」「requires validation on the developer's intended use case」等官方限定用語。

[Home](../) · [Industry Watch](./)
