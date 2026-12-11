---
parent: Industry Watch
nav_exclude: true
title: "設計得出來、結構還預測不準：OpenAI GPT-6 蛋白質設計解析"
category: industry-watch
date: 2026-12-03
tags: [OpenAI, GPT-6, GPT-6.2, Onava, protein-design, minibinder, antibody, VHH, affinity-maturation, molecular-docking, DockQ, TM-score, MotifBench, RFdiffusion, ProteinMPNN, ESMFold2, drug-discovery, preclinical, research-workflow, biosecurity]
catalog_id: "openai:gpt-6-intrinsic-protein-design-2026-11-24"
editors:
  - "Clarence"
status: published
evidence_reviewed: true
skill_version: "write-industry-watch@3.2"
source:
  orgs:
    - "OpenAI"
    - "Onava"
  event: "OpenAI 發布研究公告與同名預印本，主張 GPT-6 系列模型只憑推理與通用程式設計工具即可設計蛋白質主鏈與胺基酸序列，並公布三組與研究夥伴 Onava 合作執行的濕實驗結果與十餘項運算評測"
  event_date: "2026-11-24"
  official_url: "https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/"
  single_source: false
  single_org: true
related_articles:
  - path: "2026-11-24-openai-medchembench-medicinal-chemistry.md"
    relation: "同一家公司前後四天的兩則臨床前科學發布，檢驗方式剛好相反：該則是回溯式紙上評測，模型在已完成的歷史藥物專案上答得多像；本則把模型的輸出送進實驗室實際合成並量測結合，但也因此只驗到結合這一步"
  - path: "2026-11-10-anthropic-claude-fable-mythos-5-2-launch.md"
    relation: "兩則是不同供應商對同一項能力的兩種發布形態：該則把蛋白質設計寫成前沿模型發布裡的一列評測分數、且掛在取用須過審核的 Mythos 5.2 名下，本則獨立成篇並附濕實驗分母，但最好的成績同樣掛在一個外界拿不到的模型上"
  - path: "2026-12-02-deepmind-cellgemma-perturbation-prediction.md"
    relation: "兩則是同一週內兩家大廠的生物模型發布，路線相反：該則用一個專用模型預測細胞對擾動的反應、權重以 Apache 2.0 公開，本則主張通用模型不必呼叫專用模型就能做設計，卻未釋出權重、也未給可取用的程式與資料"
  - path: "2026-12-11-openai-cryoanalysisbench-cryo-em.md"
    relation: "同一條「通用模型接手專用模型工作」的論述路線前後兩段：本則主張不呼叫 RFdiffusion、ProteinMPNN 就能設計蛋白質，該則主張不靠 RELION、Coot 就能從原始顯微鏡資料解析出結構。讀法上的共同要點也一樣 —— 最亮眼的成績都掛在外界拿不到的東西上，本則是未命名的 latest internal model，該則是沒有 DOI 的自架預印本加上沒有編號的沉積結構對照"
refs:
  launch:
    title: "GPT-6 models demonstrate intrinsic protein-design capabilities（OpenAI 官方公告，2026-11-24）"
    url: "https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/"
  paper:
    title: "GPT-6 as a Universal Foundation Model for Protein Biology: Beyond Specialized Models（官方預印本 PDF，自架於 cdn.openai.com）"
    url: "https://cdn.openai.com/pdf/gpt-6-a-universal-foundation-model-for-protein-biology.pdf"
  onava:
    title: "Onava（公告所稱的 research partner，濕實驗執行方）"
    url: "https://www.onava.ai/"
  prep:
    title: "Updating our Preparedness Framework（OpenAI 官方頁，公告以此說明生物安全風險的評估依據）"
    url: "https://openai.com/index/updating-our-preparedness-framework/"
  news:
    title: "OpenAI News（官方新聞列表頁，本則標示為 Science、Nov 24, 2026）"
    url: "https://openai.com/news/"
---

[Home](../) · [Industry Watch](./)

# 設計得出來、結構還預測不準：OpenAI GPT-6 蛋白質設計解析

## 來源

- 組織／產品：OpenAI — GPT-6 系列模型（文中具名者為 GPT-5.6、GPT-6、GPT-6.2，以及一個未命名的 latest internal model）；濕實驗由研究夥伴 Onava 執行。
- 事件：發布研究公告與同名預印本，主張 GPT-6 系列只憑推理與通用程式設計工具即可設計蛋白質的三維主鏈與胺基酸序列，並公布三組濕實驗結果與十餘項運算評測。
- 日期：2026-11-24（公告頁標題下方可見 `November 24, 2026`，頁內指向本則的 `<time>` 元素 `datetime` 為 `2026-11-24T11:00`，官方新聞列表頁亦列為 `Nov 24, 2026`，三處一致）
- 官方入口：[GPT-6 models demonstrate intrinsic protein-design capabilities](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/)
- 其他官方頁面：[預印本 PDF](https://cdn.openai.com/pdf/gpt-6-a-universal-foundation-model-for-protein-biology.pdf)（題為 *GPT-6 as a Universal Foundation Model for Protein Biology: Beyond Specialized Models*）、[Preparedness Framework](https://openai.com/index/updating-our-preparedness-framework/)。
- **非單源但屬單一組織，待交叉驗證**：本文引用的入口全部由 OpenAI 發布或自架。Onava 是濕實驗的執行夥伴，不是獨立驗證方；本則無第三方複現、無同儕審查紀錄、無主管機關文件可回查。本文所有數值以公告英文原版的原始頁面文字為準。

**編輯：** Clarence

OpenAI 於 2026-11-24 發布一則研究公告，主張它的 GPT-6 系列模型具備「內在的」蛋白質設計能力 —— 不呼叫 RFdiffusion、ProteinMPNN 這類專用生物模型來生成設計，只用推理與一般的程式設計工具，就能產出新的蛋白質三維形狀與胺基酸序列 [(ref: launch)](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/)。這則發布的重量不在又一張評測雷達圖，而在它同時交出了兩種東西：十餘項運算評測，以及三組真的做出蛋白質、放進實驗室量過結合的結果。

對研究工作流程而言，改變的是**介面**。公告自己把論點講得很清楚：專用模型各自只吃特定型態的輸入與限制條件，要換一種約束就得改軟體或重訓；通用模型則可以用自然語言在同一次對話裡切換任務 —— 指定 minibinder（小型結合蛋白）該接在標的的哪個位置、該含幾段螺旋或幾段股狀結構、甚至指定結合介面上哪些胺基酸該被埋住。公告寫一個內部模型在三維設計中「以近乎完全的精準度」遵循了螺旋與股數的指令。同時，這則發布對自己的邊界也寫得不含糊：整條設計流程仍然靠 Boltz-2、OpenDDE 與 ESMFold2 這些專用結構預測模型篩候選，而「從序列預測整體結構」這件事，模型最好的成績（TM-score 0.38）離專用模型 ESMFold2 的 0.93 還很遠。

## 背景

- **2026-11-18** — OpenAI 發布 `Research acceleration: The jagged frontier`，把「模型在不同任務上的能力發展並不均衡」當成一個獨立題目來寫。本則公告在限制一節直接沿用了這個詞（`our work demonstrates yet again the jagged capability frontier`），把蛋白質設計強、結構預測弱當成同一個現象的又一個案例。
- **2026-11-20** — 同一家公司發布 MedChemBench，一套藥物化學的回溯式評測（本書庫已成文）。那一則量的是模型在已發表的藥物專案上答得多像，整套題目與作答都在紙上。
- **2026-11-24** — 本則事件。公告與預印本同日上線，公告頁同時列出同日發布的另一則科學題材（`Searching for distant planets with Astra`）[(ref: news)](https://openai.com/news/)。與四天前那則相比，本則的檢驗方式換成了實驗室：蛋白質被合成出來、被量測是否與標的結合。

這條線索值得寫清楚的原因是：**本則的主張不是「分數更高」，而是「分工可以換一種做法」**。前一則是在既有的評測框架裡比高低，本則則是在問「專用模型負責的那幾段，通用模型能不能自己做」。公告給的答案是「其中兩段可以」—— 下文會寫清楚是哪兩段。

本則無配圖。公告頁的蛋白質結構示意圖與雷達圖為 OpenAI 自有素材，不重製。

## 模型做了什麼：兩段取代、三段仍靠專用模型

公告把蛋白質設計拆成幾個可分別外包的步驟，並明確指出 GPT-6 系列在哪些步驟上具備與專用模型相當的能力 [(ref: launch)](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/)：

- **backbone generation（主鏈生成）** — 研究者通常用 RFdiffusion。公告指這是 GPT 模型展現出相當能力的第一個階段。
- **sequence redesign（序列重新設計）** — 研究者通常用 ProteinMPNN。這是第二個階段。
- **候選篩選** — 仍然交給 Boltz-2、OpenDDE 與 ESMFold2。公告在限制一節寫明整個設計活動（`protein design campaign`）依賴這些專用結構預測模型來過濾候選。
- **序列建議（實驗一）** — 把模型產出的三維設計變成可合成的蛋白質時，序列由專用模型 SolubleMPNN 提出，不是由 GPT-6.2 提出。
- **摺疊預測** — 仍遠遜於專用模型，見下文。

公告據此下的結論是：這些結果**尚不足以**證明模型能在零樣本（zero-shot）情境下、不靠專用模型協助就端到端地從頭生成 minibinder。這句話是官方自己寫的，不是外部推論。

## 實驗一：五個標的、322 個蛋白質、35 個結合

第一組濕實驗測的是「模型畫形狀」這一段 [(ref: launch)](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/)。研究者給 GPT-6.2 五個標的蛋白質的三維結構，並標出希望 minibinder 接上去的位置；模型寫程式產生候選的三維設計，過程中不使用任何專用蛋白質模型。接著由 SolubleMPNN 為每個設計提序列、其他專用模型篩選，最後由 Onava 合成並測試。

| 標的 | 測得結合的設計數 |
|---|---|
| IL-17A | 18 |
| VEGF-A | 8 |
| PD-L1 | 5 |
| IL-7Rα | 3 |
| TrkA | 1 |
| **合計** | **35 ／ 322（10.9%）** |

五個標的每一個都至少有一個設計測出結合。五項逐一相加為 35，與公告所寫的總數相符（加總由本文代為計算）。

兩個比較基準要分開看。運算面的品質評分，公告寫 GPT-6.2 的三維設計**略低於** RFdiffusion，而未命名的 latest internal model 則**高於** RFdiffusion（兩者皆未給數值）。濕實驗面的命中率，公告寫最初的 RFdiffusion 研究「報告了更高的命中率」，但未給該研究的數字，並說明命中率高度取決於研究者在送驗前篩選的嚴格程度，以及對「結合」的定義。

## 實驗二：模型自己寫序列

第二組濕實驗把序列這一段也交給模型：給它既有 minibinder 與標的嵌合的三維模型，**抽掉原始序列**，要它提新的 [(ref: launch)](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/)。

| 標的 | 測得結合 ／ 受測設計 | 比例 | 與原序列差異中位數 |
|---|---|---|---|
| MDM2 | 75 ／ 88 | 85% | 43% |
| VEGF-A | 26 ／ 42 | 62% | 50% |
| PD-1 | 8 ／ 59 | 14% | 15% |

三個標的的成績落差很大（85% 到 14%），公告未解釋成因。三者合計為 109 ／ 189，約 57.7%（加總與除法由本文代為計算）。

真正用來反駁「這只是背答案」的是另一組：公告讓 GPT-6.2 為它自己先前生成、**尚未公開**的三種 minibinder 形狀（兩個以 PD-L1 為標的、一個以 IL-7Rα 為標的）設計新序列。這些形狀原本各由 ProteinMPNN 提供一條序列、且已在實驗室測出結合。依 GPT-6.2 的新序列製成的 107 個蛋白質中，14 個（13.1%）測得結合。其中針對同一個 PD-L1 的 minibinder 結構，模型給出兩條差異很大的序列：在總共 90 個胺基酸中，分別有 52 個與 58 個與原序列不同，兩條序列彼此也有 44 個位置不同。公告把「結構未公開」加上「序列差異顯著」當成能力超出記憶的證據。

## 抗體：改掉一半的結合環區，六成到七成仍結合

抗體那一段對應的是真實的藥物開發動作 —— affinity maturation（親和力成熟），也就是改寫抗體抓住標的的環區，讓它抓得更緊或更專一 [(ref: launch)](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/)。公告做的是這件事的第一步：改環區，再測還能不能結合原標的。

- **VHH（單域抗體）** — 以六個同樣結合 IL-4Rα 的 VHH 為起點，給模型預測結構與大部分序列、抽掉三個結合環區，要它重寫。受測的 182 個設計中，128 個（70%）出現結合跡象。
- **治療用抗體片段** — 給模型原始序列，要它把三個結合環區中各約一半的胺基酸換掉、其餘保持不變。以五種治療用抗體為基礎製成的 272 個片段中，179 個（66%）測得與原標的（PD-1 或 PD-L1）結合。

這兩組數字是本則與臨床最近的一處：PD-1 與 PD-L1 是已上市免疫檢查點藥物的標的，IL-4Rα 是已上市生物製劑的標的。但公告同時寫明，實驗室量的只有「結合」，專一性、穩定性、生物活性，以及治療用途所需的安全性與療效，全部尚未確立。

## 運算評測：哪些贏了、哪些差得遠

公告說受測的運算任務共 14 項，並逐項給出成績 [(ref: launch)](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/)。下表只列公告給了數值的項目；凡標示 latest internal model 者，皆為那個未命名、未說明取用方式的內部模型。

| 任務 | 資料集／規模 | 最佳 GPT 成績 | 專用模型對照 |
|---|---|---|---|
| motif scaffolding（圍繞指定基序建構蛋白質） | MotifBench 30 項挑戰 | latest internal 43.7% | RFdiffusion 27.8% |
| 指定 fold 的全蛋白質設計 | CATH 代碼，200 項挑戰 | latest internal 18.9% | Proteina 17.1% |
| 小分子對接 | PoseBusters | GPT-6.2 93%、latest internal 96% | DiffDock-L 50% |
| 小分子對接（已告知成鍵的兩個原子） | Scarpino，179 個結構 | GPT-6.2 92%、latest internal 97% | DiffDock 60% |
| 抗體—抗原對接（隱藏全部側鏈，平均 DockQ） | 數百組配對 | GPT-6.2 0.57、latest internal 0.81 | 未列專用模型 |
| 突變影響排序（僅推理、不得用程式工具） | 穩定性研究 265 組，每組 50 個變體 | GPT-6.2 0.57、latest internal 0.66 | ESM2-650M（公告僅寫「平均更準」，未給數值） |
| 由序列預測整體結構（平均 TM-score） | 未說明蛋白質數量 | GPT-6.2 0.26、latest internal 0.38 | **ESMFold2 0.93** |

幾個讀法上的要點：

- **世代進步是連續的** — 抗體對接的平均 DockQ 由 GPT-5.6 的約 0.05、GPT-6 的 0.28、GPT-6.2 的 0.57 到內部模型的 0.81；突變排序的等級相關由 0.41、0.52、0.57 到 0.66。公告同時提醒，對接用的結構都是公開的，模型可能在訓練時見過相同或相似的配對。
- **最後一列是本則自己標出的弱點** — TM-score 1 為完全吻合、高於 0.5 通常表示抓到整體摺疊。0.38 代表多數情況下連整體摺疊都沒抓到；公告用的字是 `substantial gap`。另一項補洞任務（給 100 個抗體片段的周圍結構、隱藏六個 CDR 環區要模型補）公告未給任何數值，只寫 ESMFold2 整體仍更準。
- **對接那兩列的分母是「納入評分的預測」** — 公告寫的是 `of scored predictions`，未說明有多少預測未被納入評分。

## 取用條件與官方畫出的界線

- **沒有任何取用說明** — 公告全文未出現 `available`（命中 0），未提供 API、權重、程式碼或等候名單。濕實驗用的是 GPT-6.2 的 `pre-released version`（預發布版本），運算評測最好的成績屬於 `latest internal model`，公告未給它名稱、未說明是否會發布。
- **資料與程式僅有一處深鏈** — 公告沒有 data/code availability 聲明。全文唯一指向程式庫的連結出現在 Scarpino 那個 92% 上，指向 `github.com/openai/protein_paper` 內的一個 CSV 檔；該連結所指的儲存庫目前無法公開存取。
- **研究階段的自我定位** — 公告的 What's next 一節把三個方向列為「要讓這個方法能實際用於藥物開發」的前提：為更難的標的找到 minibinder、針對結合之後的生物效應設計、以及擴展到多標的分子、RNA 與包含 PROTACs 在內的小分子。換言之，公告自己認為現在還不到可用於藥物開發的階段。
- **生物安全** — 公告寫明「同樣能幫科學家設計新藥蛋白質的能力也可能被濫用」，並指向 Preparedness Framework 作為風險評估與防護措施的依據 [(ref: prep)](https://openai.com/index/updating-our-preparedness-framework/)。公告未說明本次工作實際觸發了哪一級評估、或採取了哪些具體防護。

## 證據邊界（事實）

- **全部數值為廠商自報，無獨立驗證** — 公告與預印本皆由 OpenAI 發布，濕實驗由公告所稱的 research partner Onava 執行，屬共同執行者而非獨立驗證方 [(ref: onava)](https://www.onava.ai/)。公告正文 `peer`、`FDA`、`clinical`、`patient`、`regulat`、`approved`、`cleared` 命中皆為 0 —— 本則不涉及任何醫材送審、許可或臨床研究。
- **預印本未進任何預印本平台** — 公告以 `Read the paper` 指向一份自架於 `cdn.openai.com` 的 PDF，未提供該預印本的 DOI 或 arXiv 編號，亦無同儕審查紀錄 [(ref: paper)](https://cdn.openai.com/pdf/gpt-6-a-universal-foundation-model-for-protein-biology.pdf)。頁面上確實有 arXiv 與 DOI 連結，但分別指向 MotifBench 與 Scarpino 資料集這兩份第三方文獻，不是本則的預印本。
- **最好的成績屬於一個外界拿不到的模型** — 運算評測中超越 RFdiffusion、Proteina 與 DiffDock 的那一欄，主詞幾乎都是未命名的 latest internal model；外界能對應到產品的只有 GPT-6.2，而 GPT-6.2 在實驗一的運算品質評分上**低於** RFdiffusion。讀者若只記得「贏過專用模型」，會對得上的是一個沒有名稱、沒有取用方式的模型。
- **沒有區間、沒有誤差** — 全文未出現信賴區間或誤差棒，MotifBench 那一組另自標為 `preliminary analysis`（初步分析）。
- **三組缺席的分母** — 對接兩列只說是「納入評分的預測」的百分比，未給總數；抗體對接只寫「數百組配對」；TM-score 測試未說明受測蛋白質數量。MotifBench 與 CATH 只給了挑戰數（30、200），未說明每項挑戰產生幾個設計。
- **唯一的濕實驗對照沒有數字** — 公告寫最初的 RFdiffusion 研究命中率更高，卻未給那個數字，因此 10.9% 這個命中率在文中沒有可對照的量。公告同時說明命中率取決於送驗前篩選的嚴格程度與對結合的定義，這兩項條件在兩邊也未並列。
- **記憶效應由官方自承** — 公告寫明，在要求模型由結構反推序列的測試中，異常高的準確率可能部分來自記憶、或來自生成那些結構的過程所留下的模式，僅憑這些結果無法證明模型在陌生蛋白質上也可靠。
- **實驗室只量到結合** — 公告寫明 binding 只是走向可用研究工具或藥物的其中一步，專一性、穩定性、生物活性與治療用途的安全性、療效皆待後續確立。motif scaffolding 的設計是否真能催化預期反應，公告也寫明仍需實驗室驗證。

## 本書庫解讀（評論）

本書庫認為，這則發布最值得記下的不是任何一個百分比，而是**它把「分工」寫成了一個可以被逐段檢驗的問題**。過去兩年大廠在生物領域的公告多半是「我們做了一個專用模型」或「我們的通用模型在某榜上拿了幾分」；本則的提法不同 —— 它把既有流程拆成主鏈生成、序列設計、候選篩選、摺疊驗證幾段，逐段問通用模型能不能接手，然後明確回答「兩段可以、其餘還不行」。這種寫法對讀者的用處，遠高於一個複合分數。

第二點是**濕實驗把宣稱的重量換了一個量級，但也換了一組新的限制**。十餘項運算評測全部是自家定義的測法；真正難以含糊的是 322 個蛋白質裡 35 個結合、182 個抗體設計裡 128 個結合這類數字 —— 它們有分母、有標的名稱、有合成與量測的動作。但本書庫要同時指出，這些數字量的只有「有沒有黏上去」。藥物開發裡真正決定成敗的專一性與活性，本則一項都沒有碰，而公告自己也是這麼寫的。把「70% 的抗體設計仍結合」讀成「AI 能做抗體藥」，會跨過官方自己畫的那條線。

第三點是**取用面的空白**。本則沒有權重、沒有程式、沒有資料集、沒有可對應的產品型號說明，而最漂亮的數字掛在一個未命名的內部模型上。這與同一週另一則大廠生物模型發布（權重以 Apache 2.0 公開、資料來源逐一列出 accession）形成明顯對比。對外部研究者而言，本則目前能做的事是「知道有這件事」，還不是「拿來用」或「拿來複現」。

把這一則接回醫療與研究工作流程：對醫學中心的轉譯研究或生技新創而言，可操作的訊息有兩個。其一是**介面的改變值得提前評估** —— 如果蛋白質設計的約束條件可以用自然語言下達、而且能在同一次對話裡從「結合位點在哪」切到「要幾段螺旋」再切到「這個小分子怎麼嵌進去」，那麼真正的瓶頸會從「會不會操作專用模型」移到「設計目標講不講得清楚」，而後者是濕實驗團隊本來就擅長的事。其二是**濕實驗量能仍然是硬限制** —— 本則三組實驗合計做了八百多個蛋白質與片段，命中率在 10.9% 到 85% 之間跨了一個數量級。任何想照著做的單位，要先算清楚自己一輪能合成與量測幾百個構建體，而不是先算 GPU。

## 產業影響

- **通用模型開始侵入專用模型的分工邊界** — 若 backbone generation 與 sequence redesign 兩段真能由通用模型接手，影響的不只是省掉幾個工具，而是整條管線的整合方式：專用模型各自的輸入格式與約束語彙，原本就是這個領域最難跨的工程成本。這一段的替代性會直接影響生物設計工具的採購與自建決策。
- **「內部模型」這個欄位會成為閱讀這類公告的標準動作** — 本則把最好的成績放在未命名的內部模型上，而可取用的型號成績明顯較低。此後讀任何大廠科學公告時，把每個數字對應回「哪一個模型、外界拿不拿得到」是必要步驟；只看數字會系統性高估當下可用的能力。
- **濕實驗夥伴成為大廠發布的新構件** — 本則的運算側在 OpenAI、合成與量測側在 Onava。這與「公布合作意向」不同：產出是可清點的構建體數與結合數。但它與獨立驗證也不同 —— 執行方由發布方選定且共同參與，外部仍無從複現。採購與研究管理端在評估這類成果時，應把「誰做的實驗」與「誰能重做這個實驗」分成兩個問題。
- **生物安全的揭露程度仍落後於能力揭露** — 公告花了大量篇幅描述能力，對風險只寫一段並指向既有框架，未說明本次工作觸發了哪一級評估或採取何種防護。對監管端與機構的研究倫理單位而言，這個不對稱本身就是一項待處理的事實。
- **評測的可信度取決於分母是否公開** — 本則多處以「納入評分的預測」「數百組配對」代替確切分母。這種寫法在產品公告裡常見，但當同一份材料被拿去支撐「超越專用模型」這種強宣稱時，分母的缺席會讓外部無法判斷差距的穩健程度。

## 與書庫其他文章的關係

同一家公司前後四天的兩則臨床前科學發布，檢驗方式剛好相反：該則是回溯式的紙上評測，量的是模型在已完成的歷史藥物專案上答得多像，整套題目與作答都不離開文件；本則把模型的輸出送進實驗室實際合成並量測結合，分母是蛋白質與片段的個數。並讀的價值在於看出兩種證據各自的上限 —— 該則有完整的信賴區間與給分權重卻無任何實體驗證，本則有實體驗證卻連一個區間都沒有，而且只量到結合這一步: [分子讀得準、化合物選不準：OpenAI MedChemBench 解析](2026-11-24-openai-medchembench-medicinal-chemistry.md)

兩則是不同供應商對同一項能力的兩種發布形態：該則把蛋白質設計寫成前沿模型發布裡的一列評測分數，且那個 85.1% 掛在取用須先通過審核的 Mythos 5.2 名下；本則讓蛋白質設計獨立成篇並附上濕實驗分母。共同點是最關鍵的那個數字都對應到外界拿不到的東西 —— 該則是須過審核的高風險授權型號，本則是未命名的 latest internal model: [要先過審核才拿得到生醫能力：Fable 與 Mythos 5.2 一探究竟](2026-11-10-anthropic-claude-fable-mythos-5-2-launch.md)

兩則是同一週內兩家大廠的生物模型發布，路線剛好相反：該則做的是一個專用模型，只預測細胞對擾動的反應，但權重以 Apache 2.0 釋出、無取用閘門、訓練與評測資料逐一列出 GEO accession；本則主張通用模型不必呼叫專用模型就能做設計，卻未釋出權重與程式，連唯一一個指向資料的深鏈都無法公開存取。並讀可以看出「宣稱的範圍」與「可被外部檢驗的程度」在這一週內是反向的: [七個模型贏不過平均值：DeepMind CellGemma 解讀](2026-12-02-deepmind-cellgemma-perturbation-prediction.md)

同一條「通用模型接手專用模型工作」的論述路線前後兩段：本則主張不呼叫 RFdiffusion、ProteinMPNN 就能設計蛋白質，該則主張不靠 RELION、Coot 就能從原始顯微鏡資料解析出結構。讀法上的共同要點也一樣 —— 最亮眼的成績都掛在外界拿不到的東西上，本則是未命名的 latest internal model，該則是沒有 DOI 的自架預印本加上沒有編號的沉積結構對照: [自己寫軟體反而快：OpenAI CryoAnalysisBench 解析](2026-12-11-openai-cryoanalysisbench-cryo-em.md)

## 實務的啟發

- **引用任何一個「超越專用模型」的數字時，先確認主詞是哪個模型** — 本則的 43.7%、18.9%、96%、97%、0.81、0.66 全部屬於未命名的 latest internal model。可取用型號 GPT-6.2 的對應數字是 93%、92%、0.57、0.57，而在實驗一的運算品質評分上它低於 RFdiffusion。內部簡報若把兩者混為一談，會高估目前能買到的能力。
- **把 10.9% 與 70% 放在一起講，不要只講其中一個** — 從零設計全新 minibinder 的命中率是 10.9%；在既有抗體上改寫環區、要求仍結合原標的，命中率是 70% 與 66%。這兩個數字量的是難度完全不同的兩件事。對規劃專案的人來說，這個落差本身就是最有用的資訊：**改既有分子比從零設計容易一個數量級**。
- **評估導入時，先問濕實驗量能再問模型** — 本則三組實驗合計合成與量測了數百個構建體才得到上述命中率。虛擬設計的產能遠大於實驗室的驗證產能，這個比例決定了這類工具的實際價值上限。可行的第一步是估算自家一輪能跑幾個構建體，再回推需要模型把候選收斂到什麼程度。
- **摺疊預測不要換掉既有工具** — 公告自己的數字是 TM-score 0.38 對 ESMFold2 的 0.93。現階段合理的用法是讓通用模型負責提案與約束表達，摺疊與結構驗證仍交給專用模型；把兩者對調會在最關鍵的驗證環節失去準確度。
- **內部規範要分開寫「設計」與「評估」** — 本則顯示同一個模型在生成端已可用、在驗證端仍不可靠。機構若要把這類模型寫進研究規範，建議以「可用於產生待驗證的設計提案、不可作為結構或活性的判定依據」描述，而不是以模型名稱整體許可或禁止。
- **生物安全條款要自己補** — 公告只指向一份通用框架，未說明本次工作的評估結果。使用這類能力的單位不能把官方的一句話當成已完成的風險評估；機構內部的生物安全審查仍須獨立進行。

## 後續追蹤

- 未命名的 latest internal model 是否會發布、以什麼型號名稱與取用條件發布。
- 預印本是否會投往 arXiv、bioRxiv 或期刊，取得 DOI 與同儕審查紀錄。
- `github.com/openai/protein_paper` 是否會公開，以及是否會補上完整的 data／code availability 聲明。
- 公告在 What's next 列出的三個方向（更難的標的、結合後的生物效應、RNA 與 PROTACs 等更多分子型態）是否會有後續的濕實驗結果。
- 是否會出現不屬於 OpenAI 與 Onava 的第三方，以公開的 MotifBench、CATH、PoseBusters 與 Scarpino 設定重跑並公布結果。
- 專一性、穩定性與生物活性這三項公告明寫未確立的性質，是否會在後續發布中補上。
- 台灣的生技與學研單位若要跟進這條路線，濕實驗量能、構建體合成成本與生物安全審查流程如何配置。

## References

- `launch` — GPT-6 models demonstrate intrinsic protein-design capabilities（OpenAI 官方公告，2026-11-24，含 key findings、三組濕實驗的分母與結果、運算評測成績、限制與 What's next）
  <https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/>
- `paper` — GPT-6 as a Universal Foundation Model for Protein Biology: Beyond Specialized Models（官方預印本 PDF，自架於 cdn.openai.com，公告以 Read the paper 指向）
  <https://cdn.openai.com/pdf/gpt-6-a-universal-foundation-model-for-protein-biology.pdf>
- `onava` — Onava（公告所稱的 research partner，三組濕實驗的執行方）
  <https://www.onava.ai/>
- `prep` — Updating our Preparedness Framework（OpenAI 官方頁，公告以此說明生物安全風險的評估依據）
  <https://openai.com/index/updating-our-preparedness-framework/>
- `news` — OpenAI News（官方新聞列表頁，本則標示為 Science、Nov 24, 2026，與公告頁日期互為佐證）
  <https://openai.com/news/>

[Home](../) · [Industry Watch](./)
