---
parent: Industry Watch
nav_exclude: true
title: "發的是題目不是模型：Claude Conjectures 拆解"
category: industry-watch
date: 2026-12-18
tags: [Anthropic, Claude-Conjectures, agentic-discovery, molecular-biology, genomics, open-catalog, research-grants, mgdb, VIA-align, FRIDGE, RNase-L, gene-editing, AI-generated-content, research-workflow, life-sciences]
catalog_id: "anthropic:claude-conjectures-2026-12-17"
editors:
  - "Clarence"
status: published
evidence_reviewed: true
skill_version: "write-industry-watch@3.2"
source:
  orgs:
    - "Anthropic"
  event: "Anthropic 發布 Claude Conjectures：由分子生物學團隊與 Claude 代理程式群在公開基因體資料上產生的候選發現，首批 270 則以開放目錄形式釋出，另提供最高 1 億美元補助、一個資料庫連接器（mgdb）、一個開源結構比對工具（VIA-align）與一份自架技術報告"
  event_date: "2026-12-17"
  official_url: "https://www.anthropic.com/conjectures"
  single_source: true
  single_org: true
related_articles:
  - path: "2026-10-30-anthropic-ai-for-science-foundations-expansion.md"
    relation: "同一家公司同一條科學線上的兩步，付出的東西不同：該則給的是運算額度與模型取用資格，本則在額度之外再給現金，並且第一次把「要研究什麼」也一併給出去"
  - path: "2026-10-28-anthropic-drug-development-case-studies.md"
    relation: "兩則都在講同一家公司的生命科學成果，但舉證方向相反：該則是既有藥廠與研究組織用 Claude 做出來的案例回顧，本則是公司自家團隊先產出假說再外包驗證，兩者合起來可以看出該公司從「賣工具」轉向「出題目」的路徑"
  - path: "2026-12-02-deepmind-cellgemma-perturbation-prediction.md"
    relation: "兩則都把大規模生物預測交到實驗室手上，但交付物的形狀不同：該則交付可下載的開放權重模型與一輪自做的濕實驗前瞻驗證，本則交付的是一份已經寫成文字、附證據與參考文獻的候選清單，驗證工作明文留給外部實驗室"
refs:
  launch:
    title: "Introducing Claude Conjectures（Anthropic 官方公告，2026-12-17）"
    url: "https://www.anthropic.com/conjectures"
  catalog:
    title: "Claude Conjectures 開放目錄首頁"
    url: "https://conjectures.claude.com/"
  search:
    title: "Claude Conjectures 目錄檢索頁（含總數與 STATUS／ORGANISM／TOPIC 分面計數）"
    url: "https://conjectures.claude.com/search"
  about:
    title: "About Claude Conjectures（目錄的定位、生命週期與 AI 生成揭露）"
    url: "https://conjectures.claude.com/about"
  faq:
    title: "Grants FAQ（補助金額、資格、審查與機構簽署條件）"
    url: "https://conjectures.claude.com/grants-faq"
  mgdb:
    title: "mgdb, a protein and DNA database for scientists and their agents（方法與工具頁）"
    url: "https://conjectures.claude.com/methods/mgdb"
  via:
    title: "VIA-align, a fast structure aligner that finds shared domains in distant proteins（方法與工具頁）"
    url: "https://conjectures.claude.com/methods/via-align"
  paper:
    title: "Scaling agentic discovery reveals anomalous biological phenomena（官方技術報告 PDF，自架於 assets.claude.com）"
    url: "https://www.anthropic.com/document/scaling-agentic-discovery-reveals-anomalous-biological-phenomena"
  rnasel:
    title: "Human cells may religate and translate mRNAs cleaved by the antiviral enzyme RNase L（目錄第 26 則）"
    url: "https://conjectures.claude.com/genome-gazing/26"
  fridge:
    title: "A family of phage nucleases may use short RNA guides to cut DNA at 8-bp sites（目錄第 31 則，標為 EXPERIMENTALLY SUPPORTED）"
    url: "https://conjectures.claude.com/genome-gazing/31"
  tested:
    title: "A natural glycine tRNA may read four-base codons in an order of gut bacteria（目錄第 43 則，標為 BEING TESTED）"
    url: "https://conjectures.claude.com/genome-gazing/43"
  editors:
    title: "Nature's gene editors（目錄第二章，章內條目以羅馬數字編至 LX）"
    url: "https://conjectures.claude.com/genome-gazing/gene-editors"
---

[Home](../) · [Industry Watch](./)

# 發的是題目不是模型：Claude Conjectures 拆解

## 來源

- 組織／產品：Anthropic — Claude Conjectures。
- 事件：發布一份生物學候選發現的開放目錄，同時推出最高 1 億美元的研究補助、一個資料庫連接器、一個開源結構比對工具，以及一份自架的技術報告。
- 日期：2026-12-17（公告頁 `Published` 欄印出 `Dec 17, 2026`，同頁唯一的 `time` 元素 `datetime` 屬性為 `2026-12-17`，兩者一致；目錄站各則條目頁的版本紀錄同樣標 `Dec 17, 2026 (version 1)`）
- 官方入口：[Introducing Claude Conjectures](https://www.anthropic.com/conjectures)
- 其他官方頁面：[目錄首頁](https://conjectures.claude.com/)、[檢索頁](https://conjectures.claude.com/search)、[About](https://conjectures.claude.com/about)、[Grants FAQ](https://conjectures.claude.com/grants-faq)、[方法與工具頁](https://conjectures.claude.com/methods/mgdb)、[技術報告 PDF](https://www.anthropic.com/document/scaling-agentic-discovery-reveals-anomalous-biological-phenomena)。本文所有數值以這些頁面的原始文字為準。
- **單源，待交叉驗證**：本文引用的所有頁面都位於 `anthropic.com` 與 `claude.com` 兩個由同一家公司控制的網域，彼此不構成交叉驗證；公告頁內兩段外部科學家評語（Stanford 的 Michael Fischbach、Johns Hopkins 的 Stephen Fried）同樣刊載於該公司自家頁面，非獨立發表的聲明。可外部回查的只有各條目與工具頁所引用的既有文獻 DOI，以及目錄站自身的分面計數。

**編輯：** Clarence

Anthropic 於 2026-12-17 發布 Claude Conjectures。這次釋出的不是模型，而是一批**題目** —— 公司的分子生物學團隊與成群的 Claude 代理程式在公開基因體與蛋白質結構資料上跑了約兩個月，產生數以萬計的候選發現，再從中挑出一批寫成「conjecture（猜想）」，放進一個任何人都能讀的開放目錄 [(ref: launch)](https://www.anthropic.com/conjectures)。官方對這個詞給了明確定義：證據支持強、但尚未經實驗證實的陳述，比一般意義的 hypothesis（假說）更成形，且每一則都經過人類科學家修訂。

目錄站自己的計數器顯示首批共 **270 則** [(ref: search)](https://conjectures.claude.com/search)。跟著一起發出的是錢：最高 1 億美元的補助，供外部實驗室實際去做實驗 [(ref: launch)](https://www.anthropic.com/conjectures)。換句話說，這則發布把一個研究流程切成兩半 —— 出題與初步舉證由公司這邊的模型與科學家完成，驗證留給學術界，而且公司付費請人來做。

對研究工作流程而言，改變的是輸入的形狀。過去這類公司發布的是可下載的權重或可呼叫的 API，使用者得自己想題目；這次發布的是題目本身，而且每一則都附上證據段落、可點的既有文獻引用、建議的後續實驗，以及一個申請補助的按鈕。與醫療的距離則要看清楚：270 則中標記 `Humans` 的只有 **12 則**（約 4.4%，由本文代為計算）[(ref: search)](https://conjectures.claude.com/search)。

## 背景

- 2026-10 至 2026-11：公司在自家實驗室測試其中部分猜想。目錄第 31 則的狀態欄逐字寫 `Tested by Anthropic, October–November 2026`，與公告所稱的「過去兩個月」對得上 [(ref: fridge)](https://conjectures.claude.com/genome-gazing/31)。
- 2026-10-27：同公司發布六個合作組織的藥物開發案例，內容是外部單位使用 Claude 的成果回顧。
- 2026-10-28：同公司擴大 AI for Science 計畫，對研究機構提供運算額度與模型取用資格。
- 2026-12-17：本則發布。目錄站把這批內容標為 `CATALOG I`、主題 `GENOME GAZING`、`December 2026`，About 頁並寫明「計畫定期以目錄形式分批發布猜想，每份目錄依主題編排」[(ref: about)](https://conjectures.claude.com/about) —— 這是第一份，不是全部。
- 2027-01 起：補助申請開始滾動審查 [(ref: faq)](https://conjectures.claude.com/grants-faq)。

## 目錄裡有什麼

首批目錄的名稱是 Genome Gazing，分成八章，涵蓋新核苷酸與遺傳密碼、自然界的基因編輯器、剪接的異常現象、中心法則的延伸、基因體重排與染色體生物學、可移動 DNA 與基因轉移、細胞複雜性的起源，以及動物與人類生物學 [(ref: catalog)](https://conjectures.claude.com/)。

檢索頁提供三組分面計數，以下為原始頁面數值 [(ref: search)](https://conjectures.claude.com/search)：

| 分面 | 項目與計數 |
|---|---|
| 總數 | 270 則 |
| STATUS | Being tested 18；Supported findings 4 |
| ORGANISM | Bacteria 95、Protists and algae 52、Invertebrates 47、Phages 39、Vertebrates 34、Archaea 20、Fungi 19、Eukaryotic viruses 18、Humans 12、Plants 9 |
| TOPIC | Mobile elements 66、Gene evolution 49、DNA/RNA binding 47、Code and translation 46、Immunity and defense 46、RNA-guided systems 41、RNA processing 40、Genome rearrangement 39、Protein structure 39、Chromosome biology 36、Horizontal transfer 33、Organelles and symbiosis 33、RNA editing 23、DNA modification 17、Enzymes and metabolism 16、Gene regulation 14、Signaling and physiology 14 |

ORGANISM 十項相加為 345、大於總數 270（由本文代為計算），表示一則猜想可同時掛多個生物標籤，分面計數不可當作互斥分類相加。

公告點名的第二章「Nature's gene editors」，章內條目以羅馬數字編號，末項為 `LX`，即該章共 60 則 [(ref: editors)](https://conjectures.claude.com/genome-gazing/gene-editors)。

## 一則猜想長什麼樣

這是本則發布最實質的部分：目錄不是標題清單，而是每則各自成頁的證據文件。以與人類疾病最直接相關的第 26 則為例 [(ref: rnasel)](https://conjectures.claude.com/genome-gazing/26)，頁面結構為 Summary、Supporting evidence、Potential follow-ups、Data、References、Related，另附一張圖與圖說。

該則主張人類細胞可能把被抗病毒酵素 RNase L 切斷的 mRNA 重新接起來並轉譯。可核對的數值全部寫在頁面上：direct RNA sequencing 在 RNase L 活化後於編碼區找到 **703** 個相異接點，未活化的對照為 **26**（官方註明兩種條件各一個 library）；三項出自同一間實驗室的研究中，接點產生的終止密碼子占據核糖體 A site 者為 **57/63（90%）**，對照的義意密碼子為 **29/123（24%）**；其中一項研究的兩次盲性分析結果較弱，為 **78% 對 36%** 與 **63% 對 42%**。圖說最後一句明寫 `Ligation after cell lysis is not excluded`（不排除細胞裂解後才接合）。

也就是說，分母、對照組、實驗室來源與未排除的替代解釋都寫在圖說裡 —— 這些資訊在公告頁上一個字也沒有。

狀態標籤直接決定能不能申請補助，且三種狀態的頁面長得不一樣：

- 一般猜想：`TAKE PART` 區塊有可按的 `APPLY FOR A GRANT`（第 26 則即是）。
- `BEING TESTED`：狀態欄寫 `By Anthropic`，另給 `Interested in collaborating? GET IN TOUCH`；`APPLY FOR A GRANT` 按鈕存在但為 disabled，旁註 `A lab is already testing this.` [(ref: tested)](https://conjectures.claude.com/genome-gazing/43)
- `EXPERIMENTALLY SUPPORTED`：頁面多出一節 Experimental evidence，`TAKE PART` 區塊內已無申請鈕 [(ref: fridge)](https://conjectures.claude.com/genome-gazing/31)

依此，Being tested 18 則與 Supported findings 4 則合計 22 則不開放申請，其餘 248 則開放（兩個數字皆由本文代為計算）。

四則 `EXPERIMENTALLY SUPPORTED` 分別為：噬菌體核酸酶家族 FRIDGE（官方展開為 five-ribonucleotide-instructed dual-guide endonucleases，狀態欄寫 `Four homologs cut their predicted sites in cell-free assays`）、石珊瑚中具催化活性的 Eco29kI 同源物、動物基因體中可在 Polinton 轉位子的 DNA 聚合酶基因間移動的 intein，以及困擾學界 50 年的大腸桿菌第二個 β-galactosidase（Ebg）之天然受質 [(ref: fridge)](https://conjectures.claude.com/genome-gazing/31)。

## 一併釋出的兩個工具

本則發布的另一半交付物是兩個可直接拿來用的東西，兩者都有各自的方法頁。

**mgdb** 是一個蛋白質與 DNA 資料庫，以 Claude 連接器形式提供，位址為 `https://mgdb.mcp.claude.com/mcp`，並寫明在付費方案下也會出現在 Claude Code 中 [(ref: mgdb)](https://conjectures.claude.com/methods/mgdb)。方法頁列出的硬數字為：收錄超過 **150 億**個蛋白質、以 DIAMOND 分群為約 **19 億**個 cluster、序列資料為 **2026 年初的固定快照**。來源涵蓋 NCBI、ENA、JGI、Logan、GTDB、IMG/VR、UniProt、MGnify，結構來自 AlphaFold DB、ESM Atlas、BFVD、PDB 與 CATH。取用門檻值得注意：Free、Pro、Max、Ultra、Team、Enterprise 各方案皆可連接，Team 與 Enterprise 需管理者先行加入。

**VIA-align** 是一個命令列結構比對器，版本 0.3.1、Apache 2.0 授權、支援 Linux x86-64 與 ARM64，程式碼位於 `github.com/anthropics/via-align` [(ref: via)](https://conjectures.claude.com/methods/via-align)。團隊以它互比了 **227 萬**個結構（頁面註明幾乎全為預測結構）。方法頁給的效能數字是對 DALI 的比較，條件為 1% false positives：ECOD 的困難配對上找出 **41.5%** 的共享 domain（DALI 36.1%），Pfam 的較易配對上 **83.8%**（DALI 76.6%），兩組各高出 5.4 與 7.2 個百分點（由本文代為計算）；另在開發期間未見過的 **248** 組困難配對上，頁面的用詞是與 DALI `comparably`。速度方面，單次執行中每組配對的 CPU 時間約為 DALI 的 **1/380**，計入檔案準備則為 **1/84**。

方法頁同時自列限制：只比對單一蛋白質鏈而非整個複合體，且只找得到共享片段在兩條鏈中順序相同的配對；簡單形狀（尤其是螺旋）可能假性相似；搜尋會略過多數弱配對。頁面並寫明程式碼「as is」釋出、不打算維護也不接受貢獻，且建議處理來源不可信的檔案時在沙箱中執行。

## 補助的條件與可得性

Grants FAQ 與 About 頁把條件寫得比公告頁細 [(ref: faq)](https://conjectures.claude.com/grants-faq)：

- 金額：每則猜想初始 **12 萬美元**現金（含最多 2 萬美元間接費用）＋ **10 萬美元** Claude 額度；現金撥給機構，額度撥給申請者的 Claude 組織，效期 12 個月；簽約後機構開立發票，30 天內付款。
- 資格：學術與非營利機構的研究人員，明列包含大學、**醫院**與研究機構；**營利公司不符資格**。博士後與學生可在 PI 同意下申請。需有可用的 Claude Enterprise 或 Team 方案帳號與工作電子郵件。
- 審查：無固定截止日，2027 年 1 月起滾動審查；每則猜想只給一份補助，一旦選定團隊或公司自行開始測試即關閉申請。頁面明寫 `Claude helps review the applications`。
- 機構簽署：申請須由機構授權代表簽署 program terms，簽署人不得為申請者本人或其 PI，且 **機構不得議約**（`Your institution will need to accept the terms as written`）。
- 成果歸屬：實驗由實驗室自行設計執行，結果歸實驗室與機構所有，公司對發表內容無置喙權；但要求在六個月內公開分享結果，**包含 null results（陰性結果）**。
- 申請內容**不具機密性**，頁面並明寫公司自身也在這些猜想涉及的領域做研究、部分工作可能與申請內容重疊，請申請者不要放入病人與學生資料。

公告頁另建議申請者加入 Life Sciences Verification Program，以取得「安全防護措施適配生物研究」的模型版本；該項非必要 [(ref: faq)](https://conjectures.claude.com/grants-faq)。

## 證據邊界（事實）

- **全部來自同一家公司，且官方自述未經同儕審查**。About 頁逐字寫明每則猜想 `hasn't been peer reviewed or confirmed by experiment`，並寫 `Some will undoubtedly prove false; others may already be known to scientists` [(ref: about)](https://conjectures.claude.com/about)。本文把這兩句當作官方自述的範圍界定，不是本書庫的評價。
- **條目頁的文字與圖為 AI 生成**。About 頁逐字寫 `The text and figures on each conjecture's page are AI-generated and have been revised by our scientists`。目錄把這一點寫在產品頁上而非藏在註腳，但讀者引用條目內容時必須把這句一併帶走。
- **技術報告無 DOI、不在預印本伺服器上**。`technical paper` 連結解析後為自架於 `assets.claude.com` 的 PDF，無 DOI、不在 arXiv 或 bioRxiv、無同儕審查紀錄 [(ref: paper)](https://www.anthropic.com/document/scaling-agentic-discovery-reveals-anomalous-biological-phenomena)。
- **漏斗的通過率未公布**。公告稱產生 `tens of thousands of candidate discoveries`，目錄釋出 270 則，但從數萬到 270 的篩選在哪一關刷掉多少、依何標準，公告與 About 頁皆未給數字。
- **公告的量詞與目錄計數不一致**。公告正文寫 `several hundred` 與 `hundreds of conjectures`，目錄計數器寫 270 [(ref: search)](https://conjectures.claude.com/search)。公告稱第二章另有 `about 60 more conjectures like these`，而該章條目編號到 LX 為止共 60 則，且其中已包含同段點名過的數則 [(ref: editors)](https://conjectures.claude.com/genome-gazing/gene-editors)。
- **公告正文幾乎沒有醫療與法規詞彙**。以公告頁正文（14,900 字元）計，`peer`、`bioRxiv`、`arXiv`、`DOI`、`FDA`、`patient`、`diagnos`、`regulat`、`approved`、`cleared`、`validat`、`confidence interval`、`error bar` 命中皆為 0，百分比符號命中亦為 0；`clinical` 僅 1 次，位於「base editing 是一種人造方法、目前在臨床試驗中」這一句。
- **成效數字只在次級頁面**。VIA-align 對 DALI 的勝負、第 26 則的 703 對 26 與 57/63 等分母，全部位於方法頁與條目頁；公告頁對 VIA-align 的描述僅為「達到慢速工具的準確度、接近快速工具的速度」，未給任何數字 [(ref: via)](https://conjectures.claude.com/methods/via-align)。
- **補助的三項限制未出現在公告頁**：營利公司不符資格、申請不具機密性且可能與公司自身研究重疊、機構不得議約。三者均只見於 Grants FAQ [(ref: faq)](https://conjectures.claude.com/grants-faq)。公告寫審查「一月第一週開始」，FAQ 寫「2027 年 1 月起滾動審查」，兩處粒度不同。
- **1 億美元的上限與目前目錄規模不相稱**。以每則初始 12 萬美元現金加 10 萬美元額度、每則一份補助計算，270 則全數發出為 5,940 萬美元（由本文代為計算），不到公告標示上限的六成。官方未說明差額如何分配；可對照的只有 About 頁所寫的「計畫定期分批發布目錄」與「視公開進度追加更大筆補助」兩句。
- **mgdb 為固定快照**。序列資料為 2026 年初的快照，方法頁未說明更新計畫，亦未給該快照的截止日期。
- **外部科學家的評語刊於公司自家頁面**。公告列出 Michael Fischbach（Stanford University）與 Stephen Fried（Johns Hopkins University）的評語，以及四個「早期探索階段」的機構名稱（Johns Hopkins、IBE、Indiana、Chicago）；這些機構沒有對應的自家聲明可回查，參與程度與形式未說明。

## 本書庫解讀（評論）

- 這則發布的形狀在本分類中少見。大廠的生命科學公告多半是「我們做了一個模型／一台機器，你們拿去用」；本則交付的是**尚未驗證的結論本身**，並明文把實驗外包。對讀者來說，判斷它的方式也因此不同 —— 不是去看模型的評測分數，而是去看這批題目的品質、以及公司願意為自己的題目付多少錢。1 億美元的上限與目前 270 則的規模落差（見上節），實際上暗示公司預期要發的不只這一份目錄。
- **條目頁的揭露密度高於公告頁**，這一點值得單獨講。第 26 則把分母、對照、同一實驗室來源與「不排除細胞裂解後才接合」寫在圖說裡；這種寫法在新聞稿上幾乎不會出現。對本書庫長期追蹤的問題（廠商自報數字缺分母）而言，這是一個反例：資料是齊的，只是不在公告頁上。讀者若只讀公告，會錯過全部可核對的內容。
- **「AI 生成、科學家修訂」的揭露，比揭露本身更值得注意的是它所建立的引用慣例。** 目錄要求使用者「像引用任何文章或網站一樣」引用猜想，同時保留版本歷史、並說明公司會讓 Claude 定期讀新的預印本與開放取用論文、據以更新條目並加上引用。這等於是把一份**會隨時間改寫的 AI 生成文獻**放進學術引用鏈。它解決了過時的問題，卻引入另一個：被引用的那一版與讀者當下看到的那一版可能不同。目錄提供了版本檢視，使用者要不要用是另一回事。
- **與醫療的距離要如實評估。** 270 則中掛 `Humans` 標籤者 12 則，其中第 26 則提出的是感染後自體免疫的可能機轉，屬機轉層級的假說，距離任何診斷或治療決策都還很遠。真正比較近的是工具線：公告點名的「自然界的基因編輯器」一章共 60 則，而公告自己把其中一類類比為 base editing（鹼基編輯，目前已在臨床試驗中的人造方法）。若這批天然編輯器中有任何一個被證實且可工程化，受影響的會是基因治療的工具箱，而不是影像或臨床決策流程。
- **對醫療與研究 AI 團隊，本則最可直接借用的是「狀態標籤決定可操作性」這個設計。** 目錄把每一則的狀態（一般／Being tested／Experimentally supported）做成會改變頁面行為的欄位 —— 被公司自己接手的題目，申請鈕直接 disabled 並寫明原因。把「這條證據現在處於什麼階段」做成系統裡的一級欄位、而不是一段說明文字，是任何證據管理或臨床決策支援系統都該有的形狀。
- 另一面是**申請不具機密性、且公司明說自身研究可能重疊**。這對醫院與學術單位是實際的評估項目：提出要測什麼、怎麼測，等於把研究構想交給一個同時也在做同領域研究的營利機構，而機構還不得議約。這不是指控，是條款的直接後果，寫在申請流程說明裡。

## 產業影響

- **研究資助的角色換位。** 由模型公司出題、定義「值得做的實驗」並付費，這條路徑繞過了傳統的計畫書—審查—補助循環（本則的審查週期以「盡快回覆」描述，與一般公家計畫的月份級週期不同量級）。若後續目錄持續發布，影響的會是題目選擇的來源分布，而不只是經費來源。
- **把補助與特定方案綁定。** 申請者必須持有 Claude Enterprise 或 Team 方案帳號，額度也只撥進該組織。對機構採購而言，這把研究補助與供應商選擇接在同一條線上；相對地，mgdb 連接器本身對免費方案開放，兩者的門檻並不相同。
- **一個新的資料集類型出現在文獻鏈上。** 可引用、有版本、會被持續更新、且公開標示為 AI 生成的候選發現目錄，目前沒有既有的學術分類可以安置它。期刊、資料庫與機構的研究誠信規範如何對待這類來源，會是接下來一年的實際問題。
- **開源工具的「不維護」宣告。** VIA-align 以 Apache 2.0 釋出卻明言不維護、不收貢獻，這是近期數個大廠科學工具發布的共同形狀：程式碼可得，但長期可用性由使用者自行承擔。要納入正式分析管線的團隊需自行評估分支維護成本。

## 與書庫其他文章的關係

同一家公司同一條科學線上的兩步，付出的東西不同：該則給的是運算額度與模型取用資格，由研究機構自己決定拿去做什麼；本則在額度之外再加上現金，而且第一次把「要研究什麼」也一併給出去，補助對象從「有題目缺資源的實驗室」變成「願意接公司題目的實驗室」: [基金會與研究機構可申請免費額度：Anthropic 擴編重點整理](2026-10-30-anthropic-ai-for-science-foundations-expansion.md)

兩則都在講同一家公司的生命科學成果，舉證方向卻相反：該則是既有藥廠與研究組織使用 Claude 之後的案例回顧，樣本數與利益揭露藏在可展開面板裡；本則是公司自家團隊先產出假說、再外包驗證，而且把分母與未排除的替代解釋寫在條目頁上。兩則並讀可以看出該公司從「展示別人用得好」轉向「自己出題並付錢驗證」的路徑: [藥物開發端的第一批成果：Anthropic 六個合作組織大公開](2026-10-28-anthropic-drug-development-case-studies.md)

兩則都把大規模生物預測交到實驗室手上，交付物的形狀卻不同：該則交付的是可下載的開放權重模型與一輪由開發方自做的前瞻濕實驗驗證（五個受測化合物中兩個全無效果也一併見於技術報告）；本則交付的是已經寫成文字、附證據段落與參考文獻的候選清單，驗證工作明文留給外部實驗室，公司只先做了四則。兩者對照可以看出「把預測能力交出去」與「把預測結果交出去」是兩種不同的外部化方式: [七個模型贏不過平均值：DeepMind CellGemma 解讀](2026-12-02-deepmind-cellgemma-perturbation-prediction.md)

## 實務的啟發

- 要評估某則猜想值不值得投入，**讀條目頁，不要讀公告頁**。分母、對照組、資料來源實驗室數與官方自列的替代解釋都在條目頁的 Supporting evidence 與圖說裡；公告頁一個數字也沒給。
- 若實驗室考慮申請，先確認三件行政條件：所屬機構必須是學術或非營利（醫院明列在內）、需要一位非本人也非 PI 的機構授權簽署人、且機構不得議約。這三項任何一項卡住，後面的科學討論都用不上。
- 申請書內容不具機密性，且公司明說自身研究可能與之重疊。尚未發表、打算申請專利或已有產學合約約束的構想，投入前應先與所屬單位的技術移轉或研發處確認。
- 已發表過的驗證不符合申請條件，但**未發表資料可以**。手上已有相關未發表資料、打算公開的團隊，是這個計畫條件下相對有利的申請者。
- 若只是想用資料而不申請補助，mgdb 連接器對免費方案即開放，不需要通過任何審查；這是本則發布中門檻最低、可立即取得的部分。
- 把目錄的狀態標籤設計借去自家系統。證據的階段（待驗證／驗證中／已支持）應該是會改變介面行為的欄位，而不是一段說明文字 —— 這對臨床決策支援與院內 AI 模型的證據管理同樣適用。

## 後續追蹤

- 技術報告是否會投往具 DOI 與同儕審查紀錄的平台，以及四則已支持猜想的實驗資料是否會獨立公開。
- 從數萬則候選篩到 270 則的流程是否會公布通過率與篩選準則。
- 第一批補助何時發出、發給哪些機構，以及被接手的猜想在目錄上的狀態如何更新。
- 是否出現不屬於本計畫補助的第三方實驗室，獨立驗證或否證任一則猜想並公開結果。
- 承諾的「陰性結果六個月內公開」實際落實比例，以及公開在何處。
- 後續目錄（`CATALOG II` 以後）的主題與規模，以及 1 億美元上限與實際發出金額的差距。
- 期刊與研究誠信規範如何處理「可引用、有版本、公開標示為 AI 生成」的候選發現目錄。
- 台灣的醫學中心與研究單位若要申請，機構不得議約的 program terms 與既有的委託研究、智財與資安審查流程如何對接。

## References

- `launch` — Introducing Claude Conjectures（Anthropic 官方公告，2026-12-17；含 tens of thousands of candidate discoveries、several hundred、最高 1 億美元補助、兩個月、thousands of Claude agents、64,000 letters of raw DNA、genome gazing 方法、四則已有初步實驗支持的猜想，以及兩位外部科學家評語）  
  <https://www.anthropic.com/conjectures>
- `catalog` — Claude Conjectures 開放目錄首頁（`CATALOG I`／`GENOME GAZING`／`LIFE SCIENCES`／`December 2026` 標示）  
  <https://conjectures.claude.com/>
- `search` — 目錄檢索頁（`270 Conjectures` 計數，STATUS／ORGANISM／TOPIC 三組分面的逐項數字，本文表格即取自此頁）  
  <https://conjectures.claude.com/search>
- `about` — About Claude Conjectures（Lead → Conjecture → Finding 生命週期、未經同儕審查與未經實驗證實的自述、條目文字與圖為 AI 生成的揭露、定期分批發布目錄、引用與版本說明）  
  <https://conjectures.claude.com/about>
- `faq` — Grants FAQ（12 萬美元現金含 2 萬間接費用、10 萬美元額度、12 個月效期、30 天付款、營利公司不符資格、醫院列為合格機構、2027 年 1 月起滾動審查、Claude 參與審查、申請不具機密性與研究重疊揭露、機構不得議約、陰性結果六個月內公開）  
  <https://conjectures.claude.com/grants-faq>
- `mgdb` — mgdb 方法與工具頁（超過 150 億蛋白質、約 19 億 cluster、2026 年初固定快照、連接器位址與各方案可用性、資料來源與授權引用）  
  <https://conjectures.claude.com/methods/mgdb>
- `via` — VIA-align 方法與工具頁（版本 0.3.1、Apache 2.0、227 萬個結構、ECOD 41.5% 對 DALI 36.1%、Pfam 83.8% 對 76.6%、248 組未見過的困難配對、CPU 時間 1/380 與 1/84、自列限制與「不維護」宣告）  
  <https://conjectures.claude.com/methods/via-align>
- `paper` — Scaling agentic discovery reveals anomalous biological phenomena（官方技術報告；連結解析後為自架於 `assets.claude.com` 的 PDF，無 DOI、不在 arXiv 或 bioRxiv、無同儕審查紀錄）  
  <https://www.anthropic.com/document/scaling-agentic-discovery-reveals-anomalous-biological-phenomena>
- `rnasel` — 目錄第 26 則（703 對 26 個接點、各一個 library、57/63 與 29/123、兩次盲性分析的 78% 對 36% 與 63% 對 42%、`Ligation after cell lysis is not excluded`、可按的 `APPLY FOR A GRANT`）  
  <https://conjectures.claude.com/genome-gazing/26>
- `fridge` — 目錄第 31 則（`EXPERIMENTALLY SUPPORTED`、`Tested by Anthropic, October–November 2026`、FRIDGE 全名展開、Experimental evidence 一節、`TAKE PART` 區塊無申請鈕）  
  <https://conjectures.claude.com/genome-gazing/31>
- `tested` — 目錄第 43 則（`BEING TESTED By Anthropic`、`GET IN TOUCH`、disabled 的 `APPLY FOR A GRANT` 與 `A lab is already testing this.`）  
  <https://conjectures.claude.com/genome-gazing/43>
- `editors` — 目錄第二章 Nature's gene editors（章內條目以羅馬數字編至 `LX`，即 60 則）  
  <https://conjectures.claude.com/genome-gazing/gene-editors>

[Home](../) · [Industry Watch](./)
