---
parent: Industry Watch
nav_exclude: true
title: "候選激酶從 33 縮到 12：AlphaFold Kinome 解讀"
category: industry-watch
date: 2026-12-15
tags: [Google-DeepMind, EMBL-EBI, AlphaFold-Kinome, AlphaFold-3, AlphaFold-Database, kinase, phosphosite, phosphoproteomics, cell-signaling, Francis-Crick-Institute, Ark1, Schizosaccharomyces-pombe, CC-BY-NC, Google-Antigravity, research-workflow, abstention]
catalog_id: "google-deepmind:alphafold-kinome-2026-12-10"
editors:
  - "Clarence"
status: published
evidence_reviewed: true
skill_version: "write-industry-watch@3.2"
source:
  orgs:
    - "Google DeepMind"
    - "EMBL's European Bioinformatics Institute (EMBL-EBI)"
    - "Francis Crick Institute"
  event: "Google DeepMind 與 EMBL-EBI 發布 AlphaFold Kinome，將逾 1.5 億筆激酶—受質預測整合進 AlphaFold Protein Structure Database，涵蓋六個物種的 serine 與 threonine 磷酸化位點，並附信心分級與一個 Google Antigravity 的 Science Skill"
  event_date: "2026-12-10"
  official_url: "https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/"
  single_source: false
  single_org: false
related_articles:
  - path: "2026-11-12-deepmind-alphagenome-2-cell-type-variants.md"
    relation: "同一家公司生物模型線上相鄰的兩層：該則預測基因體序列如何被讀取，本則接在下游預測蛋白質被轉譯出來之後由誰開關；本則公告並明寫 Antigravity 內的代理程式可把兩者與表現量、定位資料串在一起"
  - path: "2026-11-06-deepmind-antigravity-cheminformatics-drug-design.md"
    relation: "兩則是同一個代理平台上的前後兩步：該則示範代理程式串接既有化學資訊學工具，本則把一個新的預測資料集做成該平台的 Science Skill，但官方指向的 Antigravity 頁面全頁未出現 Kinome 一詞"
  - path: "2026-12-07-google-medgemma-2-tool-calling.md"
    relation: "同月同一家公司的兩則發布，都把模型往「被工具與代理程式使用」的方向推，但交付物相反：該則交付的是會呼叫工具的模型權重，本則交付的是一批算好的資料外加一個掛在代理平台上的 Skill"
  - path: "2026-12-24-deepmind-gemini-4-casp17-agentic-structure-prediction.md"
    relation: "同一家公司同一週的兩則，都建在 AlphaFold 3 上但交付物相反：本則交付一批算好的激酶預測與一個 Skill，該則一行權重都沒改、交付的是代理程式怎麼餵輸入與怎麼組裝大型複合體"
refs:
  launch:
    title: "AlphaFold Kinome: Mapping the internal wiring of the cell（Google DeepMind 官方部落格，2026-12-10）"
    url: "https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/"
  embl:
    title: "AlphaFold Database to integrate kinase data（EMBL 官方新聞，2026-12-10）"
    url: "https://www.embl.org/news/science-technology/alphafold-database-to-integrate-kinase-data/"
  afdb:
    title: "AlphaFold Protein Structure Database（EMBL-EBI，含 What's new 與授權條款）"
    url: "https://alphafold.ebi.ac.uk/"
  preprint:
    title: "Structure-based prediction of kinase signalling across evolution（官方預印本 PDF，自架於 storage.googleapis.com）"
    url: "https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf"
  antigravity:
    title: "Why choose Google Antigravity for science（Google Antigravity 官方 use-case 頁，含 Structural Biology plugin 說明）"
    url: "https://antigravity.google/use-cases/science/"
---

[Home](../) · [Industry Watch](./)

# 候選激酶從 33 縮到 12：AlphaFold Kinome 解讀

## 來源

- 組織／產品：Google DeepMind 與 EMBL's European Bioinformatics Institute（EMBL-EBI，歐洲分子生物學實驗室的歐洲生物資訊研究所）— AlphaFold Kinome。
- 事件：發布以 AlphaFold 3 為底的激酶—受質預測模型，將逾 1.5 億筆預測整合進 AlphaFold Protein Structure Database，並同步推出一個 Google Antigravity 的 Science Skill。
- 日期：2026-12-10（DeepMind 公告頁正文印出 `December 10, 2026`，同頁 `meta article:published_time` 為 `2026-12-10T14:00:00+00:00`，兩處一致；EMBL 新聞頁正文亦印出 `10 December 2026`）
- 官方入口：[AlphaFold Kinome: Mapping the internal wiring of the cell](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)
- 其他官方頁面：[EMBL 官方新聞](https://www.embl.org/news/science-technology/alphafold-database-to-integrate-kinase-data/)、[AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk/)、[官方預印本 PDF](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf)。本文所有數值以這些頁面的原始文字為準，彼此不一致處一併列出。
- **兩個機構各自發稿，但不是互相獨立的驗證**：EMBL-EBI 是本資料集的託管與共同發布方，不是第三方複查者；本則所有效能數字都只回得到同一份由開發團隊自行發布、自架於 Google 網域、無 DOI 且無同儕審查紀錄的預印本（詳見〈證據邊界〉一節）。

**編輯：** Clarence

Google DeepMind 與 EMBL-EBI 於 2026-12-10 發布 AlphaFold Kinome，一個建在 AlphaFold 3 之上、專門預測「哪一個激酶（kinase）負責開關某一個蛋白質位點」的模型，並把逾 1.5 億筆預測整批放進 AlphaFold Protein Structure Database [(ref: launch)](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)。激酶的工作是把磷酸基團掛到目標蛋白質的特定位點上，等於替細胞的決策流程撥動開關；這些位點叫 phosphosite（磷酸化位點）。問題在於，位點本身早已被質譜儀大量測出來，是誰撥動的卻幾乎全是空白 —— 官方寫明跨物種有超過 95% 的已知磷酸化位點不知道上游激酶是哪一個。

對研究工作流程而言，這則發布改變的是一件很具體的事：要確認某個位點由哪個激酶負責，原本得做耗時的濕實驗，或退而求其次做 peptide（短胜肽）篩選；現在可以先查一份已經算好、依可能性排序並附信心分級的候選名單。官方給的量化說法是，在受測位點上，真正的激酶通常落在模型排序的前 12 名以內，而 peptide 篩選要到前 33 名 —— 等於把生物學家需要進實驗室逐一測試的候選名單砍掉將近三分之二 [(ref: launch)](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)。資料以非商業授權免費提供給學術使用 [(ref: afdb)](https://alphafold.ebi.ac.uk/)。

## 背景

- AlphaFold 系列原本解的是「一條胺基酸序列會折成什麼 3D 形狀」。公告自己點出這類預測的限制：它給的是靜態結構，看不出蛋白質在活細胞裡如何短暫相遇。
- 既有的替代路線是 kinome-wide peptide screen：把激酶一個一個拿出來，對短胜肽片段測試結合偏好，再據此推論激酶與蛋白質的關係。官方寫明這個方法耗時且昂貴，而且因為用的是短片段，無法完整反映全長蛋白質折疊後在 3D 空間中的相遇方式。
- 因為 peptide 篩選成本高，歷史上的篩選集中在人類與小鼠，其他物種幾乎沒有訊息傳遞圖譜可用。
- AlphaFold Kinome 的做法是把激酶、**全長**受質蛋白質與必要的催化輔因子三者當成一個互動單元一起建模。DeepMind 公告只寫 `essential chemical cofactors`，EMBL 新聞頁則具名為 Mg2+ 與 ADP [(ref: embl)](https://www.embl.org/news/science-technology/alphafold-database-to-integrate-kinase-data/)。
- 2026-12-10 當天，DeepMind 與 EMBL 各自發出一則報導，AlphaFold Database 首頁的 What's new 區塊同步掛上 `AlphaFold Kinome annotations - December 2026`。

## 這個模型預測什麼

模型處理的是 serine（絲胺酸）與 threonine（蘇胺酸）兩類磷酸化位點。EMBL 的說明寫明人體磷酸化位點主要分三類 —— serine、threonine 與 tyrosine（酪胺酸）；前兩類佔人類細胞所有磷酸化事件的 98–99%，而 tyrosine 位點稀少且需要特定類型的激酶，**不在本次資料涵蓋範圍內** [(ref: embl)](https://www.embl.org/news/science-technology/alphafold-database-to-integrate-kinase-data/)。

對每一個目標位點，模型把所有候選激酶由最可能排到最不可能。評估是在未見過的人類位點上，對照全部 372 個 active human serine and threonine kinases 進行；公告寫明這 372 個激酶負責細胞中超過 90% 的磷酸基團標記 [(ref: launch)](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)。

官方同時主張模型勝過三個對照：濕實驗 peptide 篩選、以序列為基礎的模型，以及通用版的 AlphaFold 3。

## 兩個信心分數與「不猜」的設計

公告寫明每筆排序都配兩個分數，EMBL 頁另給了它們在資料集裡的正式名稱：

- **Pairwise interaction probability** — 衡量單一激酶與某個目標位點的匹配強度；EMBL 記為 `P(k, s)` [(ref: embl)](https://www.embl.org/news/science-technology/alphafold-database-to-integrate-kinase-data/)。
- **Site trust score** — 估計某個位點的前 10 名候選激酶中會出現幾個真正的激酶夥伴，分成五級（Very High、High、Medium、Low、Very Low）；EMBL 記為 `ETD@10(s)`，並把最低一級標為 `Very Low [Abstain]`。

這套分級的用法是分流而非裝飾。官方寫明前四個可信層級涵蓋約 80% 的已編目人類蛋白質位點；在人類的 Very High 層，真正的激酶中位名次為 5。反過來，在 Very Low 的位點上，分級的作用是**標記為應該棄答（abstention），而不是推著研究者去用一個薄弱的猜測** [(ref: launch)](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)。公告另寫，在人類質譜量測資料中，低信心分數與雜訊較多的實驗偵測相關，因此棄答同時也避免研究者去追實驗假影。

## 沒訓練過的物種也排得出來

模型只用人類與小鼠資料訓練。為了測試泛化，團隊拿裂殖酵母 Schizosaccharomyces pombe 來試 —— 公告寫明這個物種與哺乳類分家超過 10 億年，蛋白質序列相似度很低。

在零筆酵母訓練樣本的條件下，模型在全部 109 個 active yeast kinases 中把真正的激酶排到中位名次 4，勝過 peptide 篩選的預測 [(ref: launch)](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)。官方稱這已足以從零重建酵母的典型訊息傳遞路徑，並在一條保守且必要的細胞分裂路徑上指出缺漏的連結。

活細胞驗證由 Francis Crick Institute 的 Sir Paul Nurse 實驗室執行：他們改造裂殖酵母，讓必要的細胞分裂激酶 Ark1 可以隨時快速關閉。關閉後數分鐘內，模型新預測出來的目標就失去磷酸基團標記；公告寫明這些目標牽涉染色體分離與細胞核 RNA 加工，先前未被連結到 Ark1。

## 取得方式、授權與涵蓋範圍

- 預測涵蓋六個物種：人類、小鼠、果蠅、線蟲、出芽酵母與裂殖酵母。EMBL 頁補上學名與另一個俗名寫法 —— `Homo sapiens`、`Mus musculus`、`Drosophila melanogaster`、`C. elegans`（該頁寫 roundworm，DeepMind 頁寫 nematode worm）、`Saccharomyces cerevisiae`、`Schizosaccharomyces pombe`。
- 預測逐筆綁定 UniProtKB 的標準化編號與位點位置 [(ref: embl)](https://www.embl.org/news/science-technology/alphafold-database-to-integrate-kinase-data/)。
- 使用介面是既有的 AlphaFold Database：點開一個 3D 結構上的磷酸化位點，就能看到排序後、附信心分級的候選激酶名單。
- **授權是本則最容易被略過的實務條件。** AlphaFold Database 的授權條款頁寫明，AlphaFold 資料整體採 Creative Commons Attribution 4.0（CC BY 4.0），**但 AlphaFold Kinome 資料除外，採 Creative Commons Attribution–NonCommercial 4.0（CC BY-NC 4.0），並明文寫 `Commercial use of AlphaFold Kinome data is not permitted under that licence`** [(ref: afdb)](https://alphafold.ebi.ac.uk/)。DeepMind 公告的對應說法只寫「免費供非商業研究使用」，未點出這與資料庫其餘部分授權不同。
- 另有一個 AlphaFold Kinome Science Skill，掛在 Google Antigravity 的 Structural Biology plugin 底下。官方舉的例子是：讓 Antigravity 裡的 Gemini 代理程式把 AlphaFold Kinome 與公開癌症資料集組合起來，追一個腫瘤抑制基因的突變如何經由激酶訊息傳遞連到一個代謝調節因子，並稱其重建出一條生物學上已確立、但 peptide 篩選模型容易漏掉激酶連結的路徑。

## 證據邊界（事實）

- **效能數字全部單源。** 公告的「Read the paper」與「Read our preprint」指向同一個自架於 `storage.googleapis.com` 的 PDF [(ref: preprint)](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf)；公告正文 11,913 字元中 `DOI`、`arXiv`、`bioRxiv`、`peer` 命中皆為 0。EMBL-EBI 雖是另一個機構並自行發稿，但其角色是託管與共同發布，該頁亦未自行重跑或複查任何效能數字。
- **主要名次數字沒有分母與區間。** 公告寫「在未見過的人類位點」上評估，但未給受測位點的數量；前 12 名對前 33 名、人類 Very High 層中位名次 5、酵母中位名次 4，三者皆無信賴區間、誤差棒或重複次數。公告正文 `confidence interval`、`error bar`、`p-value` 命中皆為 0。
- **「砍掉將近三分之二」是官方說法，可回推。** 以公告自己的兩個名次計算，12÷33≈0.3636，縮減幅度約 63.6%（由本文代為計算），與官方 `nearly two-thirds` 的說法一致。
- **兩個官方頁面對 serine／threonine 佔比給的數字不同，且量綱不同。** DeepMind 寫 372 個 active human serine and threonine kinases 負責「細胞中超過 90% 的磷酸基團標記」；EMBL 寫 serine 與 threonine 位點「佔人類細胞所有磷酸化事件的 98–99%」。前者算的是這組激酶的貢獻比例，後者算的是位點類別的比例，不是同一個量，但讀者容易混讀。
- **只有三個百分比。** 公告正文的百分比符號僅出現 3 次（95%、90%、80%），其餘主張皆以名次或敘述呈現。
- **前四層涵蓋約 80%，意味著約 20% 落在棄答層。** 公告只寫前四層約 80%，未直接給 Very Low 層的比例；由前者相減得約 20%（由本文代為計算）。公告亦未給各層的逐層位點數。
- **對照組沒有被具名。** 公告寫模型勝過「以序列為基礎的模型」，但全文未指出是哪些模型、哪個版本或哪一次評估。
- **Antigravity 那一段指向的頁面不含本則。** 公告三次把讀者導向 `antigravity.google/use-cases/science/`，該頁 Structural Biology plugin 的說明寫的是 AlphaFold 結構、功能、交互作用與路徑分析，全頁 `Kinome` 命中為 0 [(ref: antigravity)](https://antigravity.google/use-cases/science/)。該 Skill 本身的內容與取用條件無法從這個入口回查。
- **沒有臨床或法規內容。** 公告正文 `FDA`、`clinical`、`patient`、`approved`、`cleared`、`diagnos` 命中皆為 0；本則是研究用資料集，不是醫療器材，也不涉任何主管機關程序。
- **Ark1 實驗未給數量。** 活細胞驗證寫明「數分鐘內失去磷酸基團標記」，但未給被確認的目標數、重複次數或量測方法的細節。

## 本書庫解讀（評論）

以下為本書庫的判斷，不是來源的結論。

這則發布真正的產品不是模型，而是**一份算好的、可直接查的資料集**。把它放進 AlphaFold Database 而不是另闢一個網站，等於接上了研究者既有的動線：本來就會去查結構的人，現在在同一個頁面上多拿到一份候選激酶名單。對工作流程而言，這比模型本身的名次改善更有意義 —— 它把一個原本需要先知道有這個工具、再自行部署的能力，變成預設會撞見的東西。

值得醫療與臨床 AI 這一側特別留意的是**棄答設計**。Very Low 層被明文定位成 `Abstain`、而不是「信心較低的答案」，而且官方把它與質譜量測的雜訊關聯起來，等於承認在訊號本身就不乾淨的地方，模型應該不作答。這正是臨床決策支援長期缺的那塊：多數醫療模型仍被要求對每一個輸入給出一個輸出，分級只用來排序而不用來拒答。本則示範的是另一種契約 —— 先把輸入分成「可以用」與「不要用」，再談名次。這個形狀可以直接搬到影像分流或報告生成的內部評分表上：先把輸入分層、明確定義哪一層不作答，再談排序表現。

至於實質能力，要誠實看待它的位置：這是**把候選名單變短的工具，不是確認機制**。官方自己的措辭是把需要測試的候選砍掉將近三分之二，不是取代濕實驗。從 33 個降到 12 個，對一個要排實驗的實驗室是實打實的節省，但 12 個仍然是 12 個。跨物種那一段的意義反而更大一些 —— 對於根本沒有篩選試劑、也沒人做過 kinome-wide screen 的模式生物，先前是零，現在是一份有排序的名單，這是從無到有而不是從慢到快。

醫療面的接點在兩處。其一，激酶是腫瘤學最大的一類可成藥標的，激酶抑制劑是現行癌症治療的主力；而「某個磷酸化位點由誰負責」正好坐在標的選擇與抗藥機轉研究的上游 —— 腫瘤檢體的磷酸化蛋白質體學近年做得越來越多，卡住的一直是把測到的位點歸因到激酶這一步。其二，也是比較掃興的一處：CC BY-NC 的授權讓任何商業產品化路徑在這份資料上直接斷掉。對醫院的研究單位，這沒有影響；對想把它接進商用藥物發現平台或臨床軟體的團隊，這是在評估之前就該先確認的條件，而且它與 AlphaFold Database 其餘部分的授權並不相同 —— 不能因為「AlphaFold 一向是 CC BY」就假設這批資料同樣可商用。

## 產業影響

- 結構預測的競爭場域正在從「折得準不準」移到「折完之後能回答什麼問題」。AlphaFold Kinome 是把一個通用結構模型特化成單一生物學任務，再把算好的結果整批公開 —— 這條路線的門檻不在模型，而在願不願意付整個物種層級的推論成本。
- 把專用資料集做成代理平台的 Skill，是把工具收攏進自家代理生態的一步。真正的綁定不在模型授權，而在「把 Kinome、AlphaGenome 與表現量資料串在一起」這類跨資料集組合要在哪裡完成。
- 對既有的 kinome-wide peptide screening 服務與試劑供應商，這不是立刻的替代，但改變了需求形狀：客戶會帶著一份已排序的 12 個候選上門，而不是要求全套篩選。
- CC BY-NC 把商業使用擋在門外，實際上區隔出兩個市場：學術端免費取得，商業端若要使用，得另行與權利方談授權 —— 公告與資料庫頁面都未說明是否存在這樣的管道。

## 與書庫其他文章的關係

同一家公司生物模型線上相鄰的兩層：該則預測基因體序列如何被讀取、變異如何改變不同細胞類型中的調控，本則接在更下游 —— 蛋白質被轉譯出來之後由誰開關。本則公告明寫 Antigravity 裡的代理程式可以把 Kinome 的 3D 預測與細胞表現量、定位資料以及 AlphaGenome 這類互補模型組合起來，兩則因此不只是題材相鄰，官方自己就把它們寫成同一條工具鏈上的環節: [不拚通用模型拚細胞條件：AlphaGenome 2 變異預測拆解](2026-11-12-deepmind-alphagenome-2-cell-type-variants.md)

兩則是同一個代理平台上的前後兩步：該則示範代理程式如何串接既有的化學資訊學工具，本則則是把一個新的預測資料集做成該平台的 Science Skill、掛進 Structural Biology plugin。可並讀之處在於入口的可回查性 —— 該則至少能從官方頁面看到工具組成，本則公告三次指向的 Antigravity use-case 頁全頁未出現 Kinome 一詞: [代理程式串起既有化學工具：DeepMind 藥物設計 Skills 解剖](2026-11-06-deepmind-antigravity-cheminformatics-drug-design.md)

同月同一家公司的兩則發布，都把模型往「被工具與代理程式使用」的方向推，交付物卻相反：該則交付的是會自己產生 FHIR 與 SQL 查詢、呼叫外部工具的模型權重，本則交付的是一批已經算完的預測資料，外加一個掛在代理平台上的 Skill。兩則並讀可以看出「把能力放進模型」與「把結果放進資料庫」是兩種不同的落地形狀，後者不需要使用者有推論資源: [從判讀影像轉向呼叫工具：Google MedGemma 2 解析](2026-12-07-google-medgemma-2-tool-calling.md)

同一家公司同一週的兩則發布，都建在 AlphaFold 3 之上，交付物卻剛好相反：本則交付的是一批已經算完的激酶預測資料與一個掛在代理平台上的 Skill，該則則是一行權重都沒改、交付代理程式怎麼重建 Multiple Sequence Alignment 與怎麼把 17 條鏈的複合體組回去。兩則並讀可以看出同一個底座往兩個方向長 —— 一邊把結果預先算好放進資料庫，一邊把運算集中花在單一難題上: [權重沒動、贏在前後處理：Gemini 4 的 CASP17 難題解析](2026-12-24-deepmind-gemini-4-casp17-agentic-structure-prediction.md)

## 實務的啟發

- 若手上有腫瘤或疾病檢體的磷酸化蛋白質體學資料，現在可以先把位點丟進 AlphaFold Database 查上游候選，再決定要驗哪幾個。務必連 site trust score 一起看：落在 Very Low 的位點，官方的建議是不要用，而不是「湊合著用」。
- 把名次的意義讀準。前 12 名是中位數層級的敘述，不是保證；它縮短的是候選名單，不取代確認性的濕實驗。排實驗時應把它當成排序依據，不是結論。
- 動手前先確認授權。這批資料是 CC BY-NC 4.0，與 AlphaFold Database 其餘部分的 CC BY 4.0 不同，商業使用未獲許可。研究單位與公司合作的專案，應在寫進計畫書之前先釐清產出歸屬。
- tyrosine 位點不在涵蓋範圍內。做酪胺酸激酶（例如多數經典的腫瘤標靶）相關題目的團隊，不能預期在這份資料裡找到對應的候選。
- 對於正在設計臨床或影像 AI 評分機制的團隊，值得借用的是分級加棄答這個形狀：先定義「不作答」的條件，再談排序表現，而不是讓模型對每一個輸入都給答案。

## 後續追蹤

- 預印本是否會投往有 DOI 與同儕審查紀錄的平台，以及受測位點數、信賴區間與對照模型名單是否會隨之補齊。
- 是否會有不屬於本研究團隊的第三方，以獨立的磷酸化資料重跑評估並公布結果。
- tyrosine 位點與更多物種是否會納入後續版本。
- CC BY-NC 之外是否會開出商業授權管道，以及條件為何。
- AlphaFold Kinome Science Skill 的實際內容、取用條件與是否需要 Antigravity 的付費層級。
- 台灣的醫學中心與研究單位若要把這類非商業授權的公共預測資料納入研究流程，與既有的資料治理及產學合作條款如何對接。

## References

- `launch` — AlphaFold Kinome: Mapping the internal wiring of the cell（Google DeepMind 官方部落格，2026-12-10，含模型定位、372 個人類激酶的評估、前 12 名對前 33 名、兩個信心分數、前四層約 80%、人類 Very High 中位名次 5、酵母 109 個激酶中位名次 4、Ark1 活細胞驗證與六物種釋出範圍）  
  <https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/>
- `embl` — AlphaFold Database to integrate kinase data（EMBL 官方新聞，2026-12-10，含 Mg2+ 與 ADP 兩個催化輔因子、serine／threonine 佔 98–99%、tyrosine 不納入、六物種學名、UniProtKB 綁定，以及 `P(k, s)` 與 `ETD@10(s)` 兩個分數的正式名稱與五級分類）  
  <https://www.embl.org/news/science-technology/alphafold-database-to-integrate-kinase-data/>
- `afdb` — AlphaFold Protein Structure Database（EMBL-EBI，What's new 區塊的 `AlphaFold Kinome annotations - December 2026`，以及授權條款段落明列 AlphaFold Kinome 採 CC BY-NC 4.0、不得商業使用，與資料庫其餘部分的 CC BY 4.0 不同）  
  <https://alphafold.ebi.ac.uk/>
- `preprint` — Structure-based prediction of kinase signalling across evolution（官方預印本 PDF，自架於 `storage.googleapis.com`，無 DOI、不在 arXiv 或 bioRxiv、無同儕審查紀錄；為公告「Read the paper」與「Read our preprint」兩個連結的同一指向）  
  <https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf>
- `antigravity` — Why choose Google Antigravity for science（Google Antigravity 官方 use-case 頁，本則公告三次指向之處；Structural Biology plugin 說明與全頁皆未出現 Kinome）  
  <https://antigravity.google/use-cases/science/>

[Home](../) · [Industry Watch](./)
