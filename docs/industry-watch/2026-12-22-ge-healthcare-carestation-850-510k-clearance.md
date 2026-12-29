---
parent: Industry Watch
nav_exclude: true
title: "歐澳紐先過、美國最後：GE Carestation 850 麻醉機解讀"
category: industry-watch
date: 2026-12-22
tags: [GE-HealthCare, Carestation-850, Serenity, anesthesia, anesthesia-delivery, 510k, CE-mark, perioperative, clinical-workflow, lung-protective-ventilation, low-flow-anesthesia, neonatal, operating-room]
catalog_id: "ge-healthcare:carestation-850-510k-clearance-2026-12-21"
editors:
  - "Clarence"
status: published
evidence_reviewed: true
skill_version: "write-industry-watch@3.2"
source:
  orgs:
    - "GE HealthCare"
  event: "宣布 Carestation 850 麻醉輸送系統取得美國 FDA 510(k) 許可，並載明該機先取得歐洲 CE 標章與澳洲、紐西蘭的法規核准，美國為最後一站"
  event_date: "2026-12-21"
  official_url: "https://www.gehealthcare.com/en-us/about/newsroom/press-releases/carestation-850-receives-fda-clearance"
  single_source: true
  single_org: true
related_articles:
  - path: "2026-10-19-ge-healthcare-end-tidal-control-michigan-study.md"
    relation: "兩則談的是同一家公司麻醉機隊的兩條線，而本次取得許可的旗艦機與該則的 End-tidal Control 沒有交集 —— 自動化新鮮氣體調控仍掛在 Aisys CS² 上，Carestation 850 的新聞稿與產品頁對它的命中皆為 0"
  - path: "2026-12-01-ge-healthcare-sonic-dl-2d-510k.md"
    relation: "同一家公司兩則以 510(k) 許可為主詞的新聞稿，都在公告當下無法從 FDA 公開資料庫回查到對應紀錄；差別在該則還有同期另一筆許可可以外部核對，本則連許可日期與案號都只有廠商一方的說法"
  - path: "2026-11-27-ge-healthcare-omni-total-body-pet-ct-510k-pending.md"
    relation: "兩則是同一條法規路徑的前後兩端：該則的全身 PET/CT 已有 CE 標章而美國仍在 pending，本則的麻醉機則已走完同一條路，公告明寫歐洲、澳洲與紐西蘭都在美國之前"
refs:
  pr:
    title: "GE HealthCare receives U.S. FDA 510(k) clearance for the Carestation 850 anesthesia delivery system（官方新聞稿，頁面印出 December 21, 2026）"
    url: "https://www.gehealthcare.com/en-us/about/newsroom/press-releases/carestation-850-receives-fda-clearance"
  prod:
    title: "Carestation 850 Anesthesia Delivery System（GE HealthCare 美國官方產品頁，頁尾代碼 JB03794XU July 2026）"
    url: "https://www.gehealthcare.com/en-us/products/anesthesia-delivery/carestation-850"
  cat:
    title: "Anesthesia Delivery（GE HealthCare 美國麻醉輸送產品線總覽頁，頁尾代碼 JB09630US May 2025）"
    url: "https://www.gehealthcare.com/en-us/products/anesthesia-delivery"
  fda:
    title: "openFDA 510(k) 資料集查詢：產品代碼 BSZ（Gas-Machine, Anesthesia）2025-01-01 至 2026-12-31 的全部許可，依裝置名稱彙總（資料更新日 2026-12-14）"
    url: "https://api.fda.gov/device/510k.json?search=product_code:BSZ+AND+decision_date:%5B2025-01-01+TO+2026-12-31%5D&count=device_name.exact"
  k750:
    title: "FDA 510(k) 公開紀錄 K213867：Carestation 750/750c（前一代機種）"
    url: "https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfPMN/pmn.cfm?ID=K213867"
  aln:
    title: "Abouleish AE 等：Closing the Chasm: Understanding and Addressing the Anesthesia Workforce Supply and Demand Imbalance（Anesthesiology, 2024；新聞稿唯一的外部引用）"
    url: "https://pubmed.ncbi.nlm.nih.gov/38884582/"
  nejm:
    title: "Futier E 等：A Trial of Intraoperative Low-Tidal-Volume Ventilation in Abdominal Surgery（IMPROVE 試驗，NEJM 2013；產品頁第 1 條引用）"
    url: "https://pubmed.ncbi.nlm.nih.gov/23902482/"
---

[Home](../) · [Industry Watch](./)

# 歐澳紐先過、美國最後：GE Carestation 850 麻醉機解讀

## 來源

- 組織：GE HealthCare Technologies Inc.（Nasdaq: GEHC），Patient Care Solutions 事業群。
- 事件：宣布次世代麻醉輸送系統 Carestation 850 取得美國 FDA 的 510(k) 許可（Premarket Notification，上市前通知程序），並載明該機在美國之前已取得歐洲 CE 標章與澳洲、紐西蘭的法規核准 [(ref: pr)](https://www.gehealthcare.com/en-us/about/newsroom/press-releases/carestation-850-receives-fda-clearance)。
- 日期：2026-12-21（新聞稿正文電頭印出 `CHICAGO — December 21, 2026`，新聞室列表頁同日期）。
- 官方入口：[新聞稿](https://www.gehealthcare.com/en-us/about/newsroom/press-releases/carestation-850-receives-fda-clearance)、[Carestation 850 產品頁](https://www.gehealthcare.com/en-us/products/anesthesia-delivery/carestation-850)、[麻醉輸送產品線總覽頁](https://www.gehealthcare.com/en-us/products/anesthesia-delivery)。
- **單源，待交叉驗證**：許可一事只有 GE HealthCare 一方發布，新聞稿未給 510(k) 案號與決定日期，美國 FDA 公開資料庫中亦尚無對應紀錄（詳見〈證據邊界〉）。本文引用的三個頁面同屬該公司控制的網域，彼此不構成交叉驗證。
- 可外部回查的材料有三項：新聞稿唯一的外部引用（Anesthesiology 2024 的人力供需論文）[(ref: aln)](https://pubmed.ncbi.nlm.nih.gov/38884582/)、產品頁第 1 條引用的 IMPROVE 試驗 [(ref: nejm)](https://pubmed.ncbi.nlm.nih.gov/23902482/)，以及前一代機種 Carestation 750/750c 的 510(k) 公開紀錄 [(ref: k750)](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfPMN/pmn.cfm?ID=K213867)。
- 定稿數值全部以內建瀏覽器取得的原始頁面文字為準。

**編輯：** Clarence

GE HealthCare 於 2026-12-21 宣布，美國 FDA 已核發 Carestation 850 麻醉輸送系統的 510(k) 許可。這台機器被定位為「次世代」而非既有機種的小改版：產品頁列出的硬體與軟體變動集中在三件事 —— 22 吋觸控螢幕與可自訂的「case profile」工作流程、可在手術進行中補液的 Serenity 數位蒸發器，以及兩套彼此獨立的運算系統，使機器得以在不中斷照護的前提下更新。對臨床端而言，真正值得先確認的是這則公告的最後一句：該機先取得歐洲 CE 標章與澳洲、紐西蘭的核准，美國是最後一站 —— 換句話說，這則發布的新意不在產品本身首度現身，而在美國市場終於可以把它列入評估清單。至於它能不能接上同公司近年主推的低流量麻醉自動化，公告與產品頁都沒有回答。

## 背景

- **2013-08-01** — Futier 等人的 IMPROVE 試驗刊於《新英格蘭醫學期刊》，在 400 位接受腹部大手術的成人身上比較肺保護性通氣（lung-protective ventilation，LPV）與非保護性通氣，主要複合終點發生率為 10.5% 對 27.5% [(ref: nejm)](https://pubmed.ncbi.nlm.nih.gov/23902482/)。這是 Carestation 850 產品頁第 1 條引用的來源，也是機上 LPV 工具所主張之臨床效益的根據。
- **2016-01-21** — 同系列的 Carestation 620/650/650C 取得 510(k) 許可（K151570）[(ref: fda)](https://api.fda.gov/device/510k.json?search=product_code:BSZ+AND+decision_date:%5B2025-01-01+TO+2026-12-31%5D&count=device_name.exact)。
- **2023-03-28** — 前一代旗艦 Carestation 750/750c 取得 510(k) 許可（K213867），申請人為 Datex-Ohmeda, Inc.，產品代碼 BSZ、法規條號 21 CFR 868.5160、Class II、審查小組為 Anesthesiology；FDA 收件日為 2021-12-10，收件至決定歷時 473 天，Predetermined Change Control Plan（預定變更控制計畫）欄位為未授權 [(ref: k750)](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfPMN/pmn.cfm?ID=K213867)。本次的 Carestation 850 即是接在這一台之後的機種。
- **2024-08-01** — Abouleish 等人的〈Closing the Chasm〉刊於《Anesthesiology》，指出新冠疫情後麻醉照護需求（特別是手術室外的麻醉場域）成長快於臨床人力，並把「透過創新提升量能、善用科技」列為可能的解方之一 [(ref: aln)](https://pubmed.ncbi.nlm.nih.gov/38884582/)。這是本次新聞稿唯一的外部引用，距發稿 872 天（由本文代為計算）。
- **2026-07** — Carestation 850 的美國產品頁已經上線（頁尾代碼 `JB03794XU July 2026`），載明 22 吋螢幕、5 mL 潮氣容積等規格，但全頁對法規狀態隻字未提 [(ref: prod)](https://www.gehealthcare.com/en-us/products/anesthesia-delivery/carestation-850)。產品頁先行、法規狀態後補，是本則公告補上的那一塊。
- **2026-10-16** — 同公司發布 End-tidal Control 軟體的密西根大學回溯研究新聞稿，距本次公告 66 天（由本文代為計算）。該功能在美國掛在 Aisys CS² 這條產品線上。
- **2026-12-14** — openFDA 的 510(k) 資料集最後更新日，早於本次發稿 7 天（由本文代為計算）[(ref: fda)](https://api.fda.gov/device/510k.json?search=product_code:BSZ+AND+decision_date:%5B2025-01-01+TO+2026-12-31%5D&count=device_name.exact)。
- **2026-12-21** — 本則公告。歐洲 CE 標章與澳洲、紐西蘭核准的取得日期，公告未給。

## 這次取得許可的是什麼機器

新聞稿以三行重點開場，三行各管一件事 [(ref: pr)](https://www.gehealthcare.com/en-us/about/newsroom/press-releases/carestation-850-receives-fda-clearance)：

- **整機定位** — Carestation 850 結合 smart clinical tools、customizable applications 與 clear data visualization，用於支援個別化的麻醉照護。
- **通氣能力** — 搭載 advanced ventilation technology，宣稱可涵蓋包含新生兒在內的廣泛病人族群。
- **蒸發器** — 相容於新的 Serenity 數位蒸發器，以 intelligent alerts、`on the fly` 補液與定期自我校正支援麻醉氣體的不中斷輸送。

正文另補兩項與手術室外的作業有關的能力：遠端服務（remote service capabilities）用於縮短機器停機時間，網頁版服務應用程式會自動帶入資料，以減少人為錯誤並縮短文書時間。公告對這兩項都沒有給任何量測值。

機上介面的描述集中在一段：簡化的導覽、大型觸控螢幕、可自訂的 case profiles 與任務導向選單，讓臨床人員依病人與術式需求配置工作流程。公告內兩段引述分別來自 Jonathan Tan 醫師與該公司 Patient Care Solutions 的醫療長 John Beard 醫師，前者把這台機器形容為「不只是一台機器，而是一個平台、一個在手術室裡的夥伴」。

## 產品頁上可核對的規格

新聞稿本身沒有任何規格數值；可核對的數字全部在產品頁上 [(ref: prod)](https://www.gehealthcare.com/en-us/products/anesthesia-delivery/carestation-850)：

| 項目 | 產品頁載明的內容 | 該頁標註的出處 |
|---|---|---|
| 顯示器 | 22 吋觸控螢幕 | 無 |
| 最小潮氣容積 | PCV-VG 模式下低至 5 mL | 上標 2 → 使用者參考手冊 5955281-EN |
| 肺保護性通氣 | 以即時肺順應性量測支援 LPV 策略，宣稱有助減少術後肺部併發症 | 上標 1 → IMPROVE 試驗 |
| 蒸發器 | Serenity 高精度蒸發器可於不中斷照護下補液，氣體存量偏低時發出警示 | 無 |
| 模組更換 | 整合式呼吸模組與呼吸回路可免工具快速拆換 | 無 |
| 運算架構 | 兩套彼此獨立的運算系統，使更新不中斷照護 | 無 |
| 低流量麻醉 | Carestation Insights Agent Cost 應用程式「支援額外 34% 的新鮮氣體流量降幅」 | 上標 4 → 2023 年公司案例研究 JB23747XX |

幾點值得分開看：

- **5 mL 這個數字指向的是手冊而非臨床研究。** PCV-VG（pressure-controlled ventilation with volume guarantee，壓力控制合併容積保證）模式下的最小潮氣容積，產品頁的出處標註為機器自己的使用者參考手冊編號，不是量測報告或臨床資料。
- **LPV 那一條引用的是成人試驗。** IMPROVE 試驗收的是 400 位中高風險的成人腹部大手術病人 [(ref: nejm)](https://pubmed.ncbi.nlm.nih.gov/23902482/)，與同一頁強調的新生兒通氣能力不是同一個族群；產品頁把兩者寫在相鄰的條目裡，但那份證據沒有延伸到新生兒。
- **34% 是應用程式的成績，不是機器的成績。** 該數字掛在 Carestation Insights Agent Cost 這個分析應用程式上，條件寫明是「用於監測氣體耗用並促進低流量作業規範的遵循時」，出處為公司自己 2023 年的案例研究編號；「額外」相對於什麼基準，該頁未定義。

## Serenity 蒸發器與低流量這條線

蒸發器是本次唯一同時出現在三行重點與正文的硬體。新聞稿寫 Serenity 為「recently FDA cleared」，功能為 `fill-on-the-fly` 補液、視覺與聽覺的 time-to-empty 警示，以及數位控制 [(ref: pr)](https://www.gehealthcare.com/en-us/about/newsroom/press-releases/carestation-850-receives-fda-clearance)。產品頁再加上一項：定期自我校正。

同公司美國麻醉輸送總覽頁的蒸發器清單目前列出 Aladin2 cassettes、Tec 6 Plus 與 Tec 850 三項，Serenity 在該頁的命中為 0 [(ref: cat)](https://www.gehealthcare.com/en-us/products/anesthesia-delivery)。該頁頁尾代碼為 `JB09630US May 2025`，早於本次公告。

這條線與低流量麻醉直接相關：蒸發器輸出的穩定度與補液是否需要中斷手術，決定了臨床人員願不願意把新鮮氣體流量壓低。本書庫先前追蹤同公司 End-tidal Control 的那一則，量的正是這件事的下游結果（新鮮氣體流量與吸入麻醉劑耗用量），而該則有一篇開放取用的同儕審查論文可逐項回查；本則產品頁上的 34% 只回得到一個公司內部的案例研究編號。

## 法規狀態與可得性

- **美國**：公告稱已取得 510(k) 許可。新聞稿全文未出現任何 K 開頭的案號，也未給 FDA 的決定日期 [(ref: pr)](https://www.gehealthcare.com/en-us/about/newsroom/press-releases/carestation-850-receives-fda-clearance)。
- **歐洲、澳洲、紐西蘭**：公告寫明該機「received the CE mark in Europe and regulatory approval in Australia and New Zealand before its U.S. clearance」，三地皆在美國之前，但未給任何一地的取得日期、憑證編號或公告機構。
- **FDA 公開資料庫**：以產品代碼 BSZ（Gas-Machine, Anesthesia，即麻醉氣體機）查詢 2025-01-01 至 2026-12-31 決定的全部 510(k)，openFDA 回傳的裝置名稱只有三組 —— Mindray 的 A5/A7 麻醉系統、Dräger 的 Atlan 系列，以及 Codonics 的安全標籤系統；GE HealthCare 或 Datex-Ohmeda 名下的麻醉氣體機在該區間內命中為 0。該資料集的更新日為 2026-12-14，早於本次發稿 7 天 [(ref: fda)](https://api.fda.gov/device/510k.json?search=product_code:BSZ+AND+decision_date:%5B2025-01-01+TO+2026-12-31%5D&count=device_name.exact)。以 21 CFR 868.5880（麻醉蒸發器）查詢 2024 年起的許可，同一資料集中亦無 Serenity，唯一命中為另一家公司的 V80 Anesthetic Vaporizer。
- **上市範圍**：新聞稿對供應地區、時程與價格全無著墨，`available` 一詞的命中為 0；產品頁僅有一句通則 `Not all products or features are available in all markets.` [(ref: prod)](https://www.gehealthcare.com/en-us/products/anesthesia-delivery/carestation-850)。

## 證據邊界（事實）

- **新聞稿正文沒有任何可核對的量測值。** 自三行重點首句起算至 `visit www.gehealthcare.com.` 止，正文共 3,599 字元，其中出現的阿拉伯數字只有 850、21、2026、510 與註腳上標的 1；百分比符號命中 0，`data on file` 命中 0，K 開頭的案號命中 0。`study`／`trial`／`peer`／`validat`／`accuracy`／`sensitivity`／`specificity` 的命中亦皆為 0。語態方面 `designed to` 4 次、`intended to` 2 次、`help(s)` 10 次、`support(s)` 5 次、`aim` 1 次。
- **許可的時間與案號只有廠商一方的說法。** 公告未給 510(k) 案號與決定日期，而 FDA 公開資料庫在發稿時尚無對應紀錄可回查（如前節）。因此外部讀者目前無法確認許可的適用範圍（intended use，預期用途）、對照的前驅裝置，或是否授權 Predetermined Change Control Plan —— 這三項在前一代 K213867 的紀錄上都查得到。
- **三地核准的日期一律從缺。** CE 標章與澳洲、紐西蘭核准只有「在美國之前」這個相對順序，沒有絕對日期，因此無法判斷這台機器在歐洲與大洋洲實際上市了多久。
- **產品頁的註腳編號與清單對不上。** 正文三個上標依序為 1、2、4，而頁尾 References 區只列出三項（IMPROVE 試驗、使用者參考手冊 5955281-EN、2023 年案例研究 JB23747XX），沒有編號 3，也沒有第四項 [(ref: prod)](https://www.gehealthcare.com/en-us/products/anesthesia-delivery/carestation-850)。
- **產品頁引用 IMPROVE 試驗時給的 DOI 不是該篇論文的 DOI。** 頁上印出的是 `doi:10.341/f.718056191.793482037`；該篇論文的期刊卷期（NEJM 369(5), 2013）與頁上所載一致，但其 DOI 為 `10.1056/NEJMoa1301082`、PMID 為 23902482 [(ref: nejm)](https://pubmed.ncbi.nlm.nih.gov/23902482/)。讀者若直接照該頁的 DOI 檢索會找不到原文。
- **引述者的身分揭露不對稱。** 公告的兩段引述，一段註明職銜為該公司 Patient Care Solutions 的醫療長，另一段只寫 `Jonathan Tan, MD, MPH, MBI, FASA, FAAP`，未載明服務機構，也未說明其與該公司的關係。
- **新機種尚未進入自家產品線總覽頁。** 美國麻醉輸送總覽頁的機器清單目前列出 Aisys CS²、Carestation 750、650 與 620，`Carestation 850` 在該頁的命中為 0；該頁的「What's new」區塊仍以 Aisys CS² 與 Carestation 750 為主 [(ref: cat)](https://www.gehealthcare.com/en-us/products/anesthesia-delivery)。
- **同名數字的檢索風險。** 同一總覽頁的蒸發器清單中另有一項名為 `Tec 850` 的產品，與本則的 Carestation 850 是不同的東西；以「850」檢索時兩者會一起出現。
- **自動化新鮮氣體調控未出現在這台機器的任何官方頁面上。** `End-tidal` 與 `Et Control` 在新聞稿與 Carestation 850 產品頁的命中皆為 0。總覽頁對 Aisys CS² 的描述仍為「First and only anesthesia machine in the US to automate delivery of fresh gas concentrations to clinician-set targets」（該句帶有一個星號註記）[(ref: cat)](https://www.gehealthcare.com/en-us/products/anesthesia-delivery)。兩份官方頁面都沒有說明這項功能是否會、或何時會出現在新機種上。
- **「AI」只出現在制式簡介裡。** 新聞稿正文中 `AI`、`artificial intelligence`、`machine learning`、`algorithm`、`deep learning` 的命中皆為 0；`AI` 僅出現在文末的公司簡介段。Carestation 850 產品頁上 `AI` 命中 1 次，位於推薦超音波機種的交叉導購區塊，與本機無關。

## 本書庫解讀（評論）

**這則公告的主詞是法規，不是技術。** 產品頁早在 2026 年 7 月就已上線並載明規格，本次新增的唯一事實是美國的法規門檻過了。對台灣與其他以 CE 標章或美國 510(k) 許可作為採購與查驗登記參考的體系而言，這類「技術先公開、法規後補」的順序並不罕見，但它改變的是評估時程：在公告之前，這台機器在美國市場只能看、不能列入正式採購評估；公告之後可以，而配備組合、供應地區與價格仍未公開。

**「歐澳紐先過、美國最後」是這一則最具操作意義的一句話。** 它同時說明兩件事：這台機器在美國以外已有一段實際銷售期間，以及美國使用者是最後一批拿到它的人。本書庫先前追蹤的 Accela 與全身 PET/CT Omni 都停在這條路徑的中段 —— 歐洲已取得 CE 標章、美國仍是 pending；本則是同一條路徑走完之後的樣子，而公告並未說明在美國之前的那一段有多長。對有跨國院區或參考國際使用經驗的單位而言，這意味著歐洲與大洋洲的使用者回饋已經存在，值得主動去找，而不是等美國端的評估報告。

**可自訂工作流程是賣點，也是驗收難點。** `customizable case profiles` 與任務導向選單讓每個科別、甚至每位麻醉科醫師都能把機器配置成自己的樣子。這在手術室是真實需求，但它同時意味著「這台機器長什麼樣」不再由出廠設定決定。採購與教育訓練的重點因此從「學會這台機器」轉成「管理這些設定檔」：誰能建立、誰能修改、換班或換人支援時用的是哪一份、版本如何追蹤。機器本身的許可不涵蓋這些設定的治理。

**對醫療與研究工作流程的實際意義在於資料面，而不是通氣面。** 這台機器的更新裡，和資料最相關的是「兩套獨立運算系統」與「網頁版服務應用程式自動帶入資料」兩項。麻醉機在手術全程持續產生通氣、氣體濃度與給藥的結構化紀錄，而這類資料正是圍術期風險預測、術後肺部併發症模型與麻醉深度研究常用的原料。機上運算與服務層分離，理論上讓資料擷取與韌體更新互不干擾；但公告沒有說明資料的輸出介面、格式與保留方式，也沒有提到任何與電子病歷或研究資料庫的介接。想把這台機器當成資料來源的團隊，目前無法從官方材料判斷可行性。

**沒有接上低流量自動化，是這一則最值得追的缺口。** 本書庫兩個月前追蹤過同公司 End-tidal Control 的實地使用資料；就本書庫追蹤過的範圍而言，那是該公司麻醉產品線上唯一有同儕審查論文可回查的功能。新旗艦的所有官方頁面對它零命中，而產品頁改以一個應用程式的 34% 作為低流量的賣點 —— 該數字的出處是公司自己的案例研究編號，不是論文。兩相對照，新機種在低流量麻醉上的證據厚度，反而薄於它要接替的那條產品線。這不是公告寫得不好，而是一個具體的採購問題：要自動化調控，現在買的是哪一台。

## 產業影響

- 旗艦機種取得美國許可，使它得以進入美國的標案與採購評估；若「可自訂設定檔」與「可升級架構」被寫進規格書，評比的比較基礎會從單次交機時的功能清單，轉為往後數年的可擴充性，而後者難以在開標當下驗證。
- 本次最具體的硬體變化在蒸發器：官方用詞為 digital vaporizers，功能寫成不中斷補液、存量警示與定期自我校正，而該公司美國總覽頁上既有的蒸發器清單仍為 Aladin2 cassettes、Tec 6 Plus 與 Tec 850。這一項牽動的是耗材與氣體管理，不只是主機。
- 低流量麻醉的環境與成本論述，正在從「機器能不能做」轉向「分析應用程式能不能證明做了」；本次把 34% 的降幅掛在分析應用程式而非機器上，是這個轉向的一個樣本。
- 同一家公司在美國市場同時維持 Aisys CS² 與 Carestation 850 兩條線，而自動化新鮮氣體調控目前只在前者，採購端在短期內仍需就「要自動化」與「要新平台」兩者取捨。

## 與書庫其他文章的關係

兩則談的是同一家公司麻醉機隊的兩條線，而本次取得許可的旗艦機與該則的 End-tidal Control 沒有交集 —— 自動化新鮮氣體調控仍掛在 Aisys CS² 上，Carestation 850 的新聞稿與產品頁對它的命中皆為 0: [12,818 例回溯分析自動調控麻醉氣體：ETC 密西根研究分析](2026-10-19-ge-healthcare-end-tidal-control-michigan-study.md)

同一家公司兩則以 510(k) 許可為主詞的新聞稿，都在公告當下無法從 FDA 公開資料庫回查到對應紀錄；差別在該則還有同期另一筆許可可以外部核對，本則連許可日期與案號都只有廠商一方的說法: [加速從 3D 擴到例行 2D：GE Sonic DL 510(k) 解析](2026-12-01-ge-healthcare-sonic-dl-2d-510k.md)

兩則是同一條法規路徑的前後兩端：該則的全身 PET/CT 已有 CE 標章而美國仍在 pending，本則的麻醉機則已走完同一條路，公告明寫歐洲、澳洲與紐西蘭都在美國之前: [一個床位取代五六個：GE 全身 PET/CT Omni 送審解剖](2026-11-27-ge-healthcare-omni-total-body-pet-ct-510k-pending.md)

## 實務的啟發

- **先要案號再談規格。** 新聞稿沒有 510(k) 案號與決定日期，而 FDA 公開紀錄才載明預期用途、前驅裝置與是否授權 Predetermined Change Control Plan。向原廠索取案號後再回 FDA 資料庫核對，是確認「這台機器被允許用在哪些病人身上」最直接的方式。
- **把設定檔治理寫進驗收。** 可自訂的 case profile 與任務選單應視為需要版本管理的物件：誰可建立與修改、預設值是什麼、支援人力臨時進場時載入哪一份、設定變更是否留有紀錄，建議在驗收項目與院內作業規範中明訂。
- **低流量的目標要綁在量測上，而不是綁在機型上。** 34% 的降幅屬於分析應用程式且出處為公司內部案例研究。若單位的目標是降低新鮮氣體流量，應確認該分析應用程式是否納入採購、其資料來源與分母定義，以及是否需要另行採購。
- **要自動化調控就要分開評估。** 自動依臨床人員設定的目標調控新鮮氣體濃度這項功能，目前在美國掛在 Aisys CS² 這條線上，新機種的官方頁面對它沒有任何著墨。若這項功能是採購的關鍵需求，應在議價前直接向原廠確認其在新平台上的狀態與時程。
- **跨國經驗可以提前取得。** 該機在歐洲、澳洲與紐西蘭已先行上市，這些市場的使用單位已有實際操作經驗。要求原廠提供這些地區的參考單位，比等待美國端的早期使用者資料更快。
- **想用麻醉機資料做研究要先問介面。** 官方材料未說明資料輸出格式、保留方式與對外介接。若規劃以機上資料建立圍術期資料集，應在採購階段就把資料存取條款列入，而非等機器進場後再談。

## 後續追蹤

- Carestation 850 的 510(k) 案號、決定日期與預期用途敘述出現在 FDA 公開資料庫的時點，以及其 Predetermined Change Control Plan 欄位是否為已授權。
- Serenity 蒸發器的對應 510(k) 紀錄，以及它是隨主機一併送審或獨立送審。
- 歐洲 CE 標章與澳洲、紐西蘭核准的實際取得日期，以及該機在這些市場的上市時間長度。
- 自動依臨床人員設定目標調控新鮮氣體濃度的功能是否會移植到 Carestation 850，以及若移植是否需另行申請許可。
- 產品頁註腳編號與 IMPROVE 試驗 DOI 是否更正。
- 美國麻醉輸送總覽頁何時把 Carestation 850 與 Serenity 納入產品清單，以及屆時標註的供應地區與相容機型。

## References

- `pr` — GE HealthCare receives U.S. FDA 510(k) clearance for the Carestation 850 anesthesia delivery system, designed to support precise, responsive and adaptable care（官方新聞稿；電頭印出 `CHICAGO — December 21, 2026`；含三行重點、兩段引述、CE 標章與澳紐核准順序一句，以及唯一的外部註腳；頁尾代碼 `JB41161XX December 2026`）。底 URL：<https://www.gehealthcare.com/en-us/about/newsroom/press-releases>；本文使用的深鏈：<https://www.gehealthcare.com/en-us/about/newsroom/press-releases/carestation-850-receives-fda-clearance>
- `prod` — Carestation 850 Anesthesia Delivery System（GE HealthCare 美國官方產品頁；載明 22 吋觸控螢幕、PCV-VG 模式下 5 mL 潮氣容積、Serenity 蒸發器、免工具更換模組、兩套獨立運算系統、AMSORB Plus 二氧化碳吸收劑與 Carestation Insights Agent Cost 的 34% 降幅；頁尾代碼 `JB03794XU July 2026`）。底 URL：<https://www.gehealthcare.com/en-us/products/anesthesia-delivery>；本文使用的深鏈：<https://www.gehealthcare.com/en-us/products/anesthesia-delivery/carestation-850>
- `cat` — Anesthesia Delivery（GE HealthCare 美國麻醉輸送產品線總覽頁；機器清單為 Aisys CS²、Carestation 750、650、620，蒸發器清單為 Aladin2 cassettes、Tec 6 Plus、Tec 850；載有 Aisys CS² 的 15 吋觸控螢幕與 `First and only anesthesia machine in the US to automate delivery of fresh gas concentrations* to clinician-set targets` 一句；頁尾代碼 `JB09630US May 2025`）。底 URL 與本文使用的連結同為：<https://www.gehealthcare.com/en-us/products/anesthesia-delivery>
- `fda` — openFDA 510(k) 資料集（`api.fda.gov`）。本文使用兩筆查詢：產品代碼 BSZ（Gas-Machine, Anesthesia）於 2025-01-01 至 2026-12-31 決定者，依裝置名稱彙總，回傳三組名稱（Mindray A5/A7、Dräger Atlan 系列、Codonics 安全標籤系統）；以及法規條號 868.5880（麻醉蒸發器）於 2024-01-01 至 2026-12-31 決定者，回傳一組名稱（V80 Anesthetic Vaporizer）。兩次查詢回傳的 `last_updated` 皆為 2026-12-14。底 URL：<https://open.fda.gov/apis/device/510k/>；本文使用的深鏈：<https://api.fda.gov/device/510k.json?search=product_code:BSZ+AND+decision_date:%5B2025-01-01+TO+2026-12-31%5D&count=device_name.exact>
- `k750` — FDA 510(k) 公開紀錄 K213867，Carestation 750/750c（Device Classification Name `Gas-Machine, Anesthesia`；申請人 Datex-Ohmeda, Inc., Madison, WI；聯絡人機構 GE Medical Systems Information Technologies, Inc., Wauwatosa, WI；法規條號 868.5160；產品代碼 BSZ；收件 2021-12-10、決定 2023-03-28；決定為 Substantially Equivalent (SESE)；類型 Traditional；Predetermined Change Control Plan Authorized 欄位為 No）。底 URL：<https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfPMN/pmn.cfm>；本文使用的深鏈：<https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfPMN/pmn.cfm?ID=K213867>
- `aln` — Abouleish AE, Pomerantz P, Peterson MD, Cannesson M, Akeju O, Miller TR, Rathmell JP, Cole DJ. Closing the Chasm: Understanding and Addressing the Anesthesia Workforce Supply and Demand Imbalance. Anesthesiology. 2024 Aug 1;141(2):238-249. doi: 10.1097/ALN.0000000000005052. PMID: 38884582。底 URL：<https://pubmed.ncbi.nlm.nih.gov/>；本文使用的深鏈：<https://pubmed.ncbi.nlm.nih.gov/38884582/>
- `nejm` — Futier E, Constantin JM, Paugam-Burtz C, et al.; IMPROVE Study Group. A trial of intraoperative low-tidal-volume ventilation in abdominal surgery. N Engl J Med. 2013 Aug 1;369(5):428-37. doi: 10.1056/NEJMoa1301082. PMID: 23902482（隨機分派 400 位中高風險成人腹部大手術病人；主要複合終點 10.5% 對 27.5%，相對風險 0.40、95% 信賴區間 0.24 至 0.68、P=0.001）。底 URL：<https://pubmed.ncbi.nlm.nih.gov/>；本文使用的深鏈：<https://pubmed.ncbi.nlm.nih.gov/23902482/>

[Home](../) · [Industry Watch](./)
