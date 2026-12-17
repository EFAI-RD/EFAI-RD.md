---
parent: Industry Watch
nav_exclude: true
title: "自己寫軟體反而快：OpenAI CryoAnalysisBench 解析"
category: industry-watch
date: 2026-12-11
tags: [OpenAI, CryoAnalysisBench, Ligo-Biosciences, cryo-EM, structural-biology, density-map, atomic-model, RELION, Coot, Codex, GPT-6.2-Astra, GPT-6.2-Sol, benchmark, agentic-workflow, drug-discovery, research-workflow, image-reconstruction]
catalog_id: "openai:cryoanalysisbench-cryo-em-2026-12-10"
editors:
  - "Clarence"
status: published
evidence_reviewed: true
skill_version: "write-industry-watch@3.2"
source:
  orgs:
    - "OpenAI"
    - "Ligo Biosciences"
  event: "OpenAI 發布 CryoAnalysisBench 與同名預印本：一組與 Ligo Biosciences 共建的 100 題冷凍電顯（cryo-EM）分析評測，並公布 GPT-6.2 Astra 在不使用 RELION、Coot 等專用軟體下自行撰寫處理程式、重建密度圖與建構原子模型的成績"
  event_date: "2026-12-10"
  official_url: "https://openai.com/index/reconstructing-molecular-structures-with-ai/"
  single_source: true
  single_org: true
related_articles:
  - path: "2026-11-16-openai-biobasicsbench-wet-lab-agents.md"
    relation: "同一家公司的第二套 100 題評測，受測對象從濕實驗台上的原始證據換成冷凍電顯的原始影片"
  - path: "2026-12-03-openai-gpt-6-protein-design.md"
    relation: "同一條「通用模型接手專用模型工作」的路線，一則做蛋白質設計、一則做結構解析，兩則都把成績掛在未公開或未釋出的東西上"
  - path: "2026-12-02-deepmind-cellgemma-perturbation-prediction.md"
    relation: "同期兩家大廠的生物發布對照，一則釋出權重與資料 accession、一則連被比較的沉積結構編號都沒給"
refs:
  main:
    title: "Reconstructing molecular structures with AI（OpenAI 官方公告，2026-12-10）"
    url: "https://openai.com/index/reconstructing-molecular-structures-with-ai/"
  bench:
    title: "Inside CryoAnalysisBench（同一公告的題庫組成一節）"
    url: "https://openai.com/index/reconstructing-molecular-structures-with-ai/#inside-cryoanalysisbench"
  results:
    title: "Results（同一公告的成績一節）"
    url: "https://openai.com/index/reconstructing-molecular-structures-with-ai/#results"
  preprint:
    title: "CryoAnalysisBench 預印本 PDF（自架於 cdn.openai.com，無 DOI）"
    url: "https://cdn.openai.com/pdf/cryoanalysisbench.pdf"
  biobasics:
    title: "Measuring how AI agents handle everyday wet-lab science（OpenAI 官方公告，2026-11-06）"
    url: "https://openai.com/index/measuring-how-ai-agents-handle-wet-lab-science/"
  news:
    title: "OpenAI News（官方新聞列表頁，本則列為 Research、Dec 10, 2026）"
    url: "https://openai.com/news/"
---

[Home](../) · [Industry Watch](./)

# 自己寫軟體反而快：OpenAI CryoAnalysisBench 解析

## 來源

- 組織／產品：OpenAI — CryoAnalysisBench；共同建立者為 Ligo Biosciences。受測模型為 GPT-6.2 Astra，圖表中另出現 GPT-6.2 Sol。
- 事件：發布一組 100 題的冷凍電顯（cryo-electron microscopy，cryo-EM）分析評測與同名預印本，並公布代理程式在不使用該領域專用軟體的條件下重建密度圖（density map）與建構原子模型（atomic model）的成績。
- 日期：2026-12-10（公告頁標題下方可見文字印出 `December 10, 2026`，全頁日期樣式僅此一處；官方新聞列表頁指向本則的 `<time>` 元素 `datetime` 為 `2026-12-10T00:00:00-08:00`，兩處一致）
- 官方入口：[Reconstructing molecular structures with AI](https://openai.com/index/reconstructing-molecular-structures-with-ai/)
- 其他官方頁面：[預印本 PDF](https://cdn.openai.com/pdf/cryoanalysisbench.pdf)（自架於 `cdn.openai.com`）。
- **單源，待交叉驗證**：本文引用的題庫組成、實驗條件與全部數值都只出自 OpenAI 這一頁與它自架的預印本。Ligo Biosciences 是評測的共同建立者，不是獨立驗證方；公告正文區（`main` 元素）的 19 個連結全部位於 `openai.com` 及其子網域，指向其他網域者為 0（全站頁尾的社群連結不計），也沒有 Ligo Biosciences 自身的對應聲明、第三方複現或同儕審查紀錄可供比對。本文所有數值以公告英文原版的原始頁面文字與圖片 `alt` 文字為準。

**編輯：** Clarence

OpenAI 在 2026-12-10 發布 CryoAnalysisBench，一組與 Ligo Biosciences 共同建立的 100 題評測，量的是 AI 代理程式能不能獨立完成冷凍電顯的資料分析 [(ref: main)](https://openai.com/index/reconstructing-molecular-structures-with-ai/)。冷凍電顯是把生物分子凍在薄冰層裡用電子顯微鏡拍攝、再從數以萬計的雜訊二維影像反推出三維結構的方法；公告自己寫，把顯微鏡資料變成一個結構需要大量運算與專家判斷，分析一次可能耗時數週。

這則發布真正的內容有兩層。第一層是它把這件事變成一個有分母的可量測對象：100 道題目、涵蓋每一類點群對稱性、分子量從 40 kDa 到 3.4 MDa 外加一整顆腺病毒顆粒，輸出一律對照專家做出來的結構評分。第二層才是成績，而成績裡最反直覺的一項是：**GPT-6.2 Astra 在沒有 RELION、Coot 這些領域標準軟體可用時，自己寫出 GPU 版的處理程式，在密度圖重建這一類任務上平均只花了大約一半的時間** [(ref: results)](https://openai.com/index/reconstructing-molecular-structures-with-ai/#results)。

## 背景

- **2026-11-06** — 同一家公司發布 BioBasicsBench，一組 100 題的濕實驗室（wet-lab）評測，素材是實驗台上尚未整理的原始證據：膠片影像、培養皿照片、儀器螢幕翻拍（本書庫已成文）。那一則的共同建立者在公告中寫作 `Ligo`、描述為一家專注酵素設計的生技公司，本則寫作 `Ligo Biosciences`；兩則公告都沒有提供該公司的連結，名稱是否指向同一法人無法由官方頁面確認。本則公告的「Keep reading」區塊第一項就是 BioBasicsBench，日期標為 `Nov 6, 2026` [(ref: biobasics)](https://openai.com/index/measuring-how-ai-agents-handle-wet-lab-science/)。
- **2026-11-24** — 同一家公司發布 GPT-6 蛋白質設計研究，主張通用模型不呼叫 RFdiffusion、ProteinMPNN 這類專用生物模型也能生成蛋白質主鏈與序列（本書庫已成文）。那一則問的是「設計」這一段能不能由通用模型接手。
- **2026-12-10** — 本則事件。問的是另一段：**既有實驗資料的「解析」能不能由通用模型接手**。距 BioBasicsBench 34 天（由本文代為計算）。

這條線值得寫清楚的原因是本則與 BioBasicsBench 的出題形狀一致：同樣是 100 題、同樣把原始而非整理過的資料直接交給代理程式、同樣以專家產出的結果當答案。三則各自問的是科學工作的不同段落 —— 讀懂證據、設計分子、解析既有實驗資料；本則是其中唯一一條需要代理程式反覆回看中間結果才能走完的處理流程。

本則無配圖。公告頁的密度圖對照圖與圓環統計圖為 OpenAI 自有素材，不重製。

## 這套評測測的是什麼

公告把 100 道題目拆成四類工作 [(ref: bench)](https://openai.com/index/reconstructing-molecular-structures-with-ai/#inside-cryoanalysisbench)：

| 題型 | 題數 | 給代理程式什麼 |
|---|---|---|
| 密度圖重建（map reconstruction） | 50 | 原始顯微鏡影片 |
| 原子模型建構（model building） | 30 | 密度圖與蛋白質序列 |
| 端到端（原始影片 → 原子模型） | 10 | 原始顯微鏡影片 |
| 局部解析度改善（local resolution improvement） | 10 | — |

四項相加為 100（加總由本文代為計算）。題庫的多樣性另由公告的圖表標示：對稱性分布為 C1（無對稱）49、Cn（C2 至 C11）30、Dn（D2 至 D7）6、T/O/I 7、helical 8；複合體型態分布為膜蛋白 40、filament 8、protein cage 6、病毒 4、ribosome 4、其他 38。兩組各自相加亦皆為 100（加總由本文代為計算）。

執行條件寫得具體：每一題給代理程式一段指令、資料與一組科學運算工具，放進一個**沒有網路連線的隔離容器**自行完成，輸出再對照專家做出的結構評分。專用的冷凍電顯軟體（如 RELION）是一個可開可關的變項 —— 公告明寫兩種情境都測，目的是同時檢驗代理程式「會不會用既有工具」與「能不能自己把處理軟體寫出來」。

## 代理程式實際做了哪些步驟

公告描述 GPT-6.2 Astra 在沒有專用套件時自行完成的工作序列：處理數以千計的原始影片、做 motion correction（移動校正）、挑選與分類顆粒、精修密度與原子模型 [(ref: main)](https://openai.com/index/reconstructing-molecular-structures-with-ai/)。過程中它依據中間結果自行決定保留哪些顆粒、套用哪一種對稱性、以及要不要再精修一輪 —— 這幾個決定正是公告在前段描述專家判斷時列出的同一組決定。

原子模型那一側，給它密度圖與蛋白質序列，它把蛋白質鏈放進密度中並檢查幾何。公告寫明這些都在標準的 Codex 環境裡完成，沒有網路、沒有專用工具。

公告也寫了失敗的樣態：在部分表現較差的案例中，Astra 在分析早期做出的決定拖累了後續整條流程；它把「改善代理程式評估中間結果、並回頭修正早先決定的能力」列為下一步。

## 成績：標準樣本追平，難的樣本仍有差距

公告正文給了五個具名樣本的解析度；密度圖對照圖的 `alt` 文字另給了六組「Astra／沉積結構」的並列值與各自的 reward [(ref: results)](https://openai.com/index/reconstructing-molecular-structures-with-ai/#results)。

| 樣本 | Astra 解析度 | 沉積結構解析度 | 差 | reward |
|---|---|---|---|---|
| Apoferritin | 1.50 Å | 1.54 Å | Astra 細 0.04 Å | 80% |
| β-galactosidase | 1.76 Å | 1.8 Å | Astra 細 0.04 Å | 80% |
| 20S proteasome | 2.03 Å | 2.1 Å | Astra 細 0.07 Å | 93% |
| 70S ribosome | 2.68 Å | 2.9 Å | Astra 細 0.22 Å | 94% |
| Nitrite reductase（110 kDa） | 3.09 Å | 2.99 Å | Astra **粗** 0.10 Å | 89% |
| MAVS CARD filament | 2.10 Å | 4.2 Å | Astra 細 2.1 Å | 97% |

各欄差值由本文代為計算。公告正文只用前三列支撐「與沉積解析度相差在 0.1 Å 以內」這句話，並另給一個正文有、圖上沒有的樣本：150 kDa 的流感病毒血球凝集素三聚體（influenza hemagglutinin trimer）3.17 Å，該樣本全頁無對應的沉積結構數值可比。

原子模型那一側，公告寫受測複合體中**超過 80%** 的主鏈與沉積結構相當接近（Cα lDDT 至少 0.85），範圍從 60 kDa 的轉運蛋白到 360 kDa 的 ATP synthase catalytic head，而且沒有使用 Coot 這類建模工具。公告另舉兩個模型 —— huntingtin–HAP40 與 SPT–ORM1 —— 其立體衝突（steric clashes）較少、整體 MolProbity 分數優於沉積結構本身。

## 拿掉專用軟體之後，反而快了一倍

這是本則最具體的一項發現，而且它的方向與直覺相反 [(ref: results)](https://openai.com/index/reconstructing-molecular-structures-with-ai/#results)：

- 公告寫明上述所有例子都是在標準 Codex 環境產出，無網路、無專用工具。
- 在密度圖重建這一類任務上，**Astra 在沒有專用軟體可用時平均只花了大約一半的時間**（原文 `took about half as long on average when it had no access to specialized tools`）。
- 原因公告也給了：它自己寫出 GPU 原生的分析程式 —— GPU 加速的 motion correction、分類與精修 —— 因而常常能在幾小時內達到專家級解析度。
- 對照用的圖表是 30 道密度圖重建任務在裝與不裝 RELION 兩種條件下的 reward 與時間。

換句話說，這裡被量到的不是「模型會操作 RELION」，而是「模型在沒有 RELION 時自己寫了一個跑得更快的替代品」。公告據此推論 GPT-6.2 系列對原始冷凍電顯資料具備內在的推理能力。

## 證據邊界（事實）

- **全部為廠商自報，正文區沒有任何外部連結可回查** — 公告正文區（`main` 元素）共 19 個連結，全部位於 `openai.com` 及其子網域，指向其他網域者為 0；其中唯一離開 `openai.com/index/` 的是自架的預印本 PDF。Ligo Biosciences 被具名一次（評測的共同建立者），頁面未提供它的連結，也無它自己的對應聲明。
- **被比較的沉積結構沒有編號** — 六個樣本只以俗名出現（apoferritin、20S proteasome、MAVS CARD filament 等），全頁正文與圖片 `alt` 文字中 EMDB 與 PDB 形式的編號命中皆為 0，`accession` 一詞命中亦為 0。外界因此無法確認每一題對照的究竟是哪一張沉積密度圖，也就無從重跑同一題。
- **reward 這個主要指標沒有定義** — `reward` 在正文範圍內僅出現兩次，兩次都在圖說裡（六組對照圖、RELION 對照圖）。公告未說明它怎麼算、範圍是多少、與解析度的關係為何，而上表 80% 到 97% 的差異正是以它呈現。
- **同一個樣本出現三個數字** — 影片圖說寫 20S proteasome 的軌跡產出「一張與專家解析度相符的 2.2 Å 密度圖」，但 Results 一節寫 2.03 Å、對照圖標沉積結構為 2.1 Å。公告未說明三者的關係。
- **最戲劇性的那一列用的是另一套量法** — 影片圖說寫明 MAVS CARD filament 的 4.16 Å 是**對沉積密度圖在 FSC 0.5 量得**，而六組對照圖的圖說寫明該圖各欄位是「Astra 校正後的 half-map 解析度，FSC 0.143」。上表 MAVS 那一列 2.10 Å 對 4.2 Å 的落差，與同一樣本在另一張圖上的 4.16 Å 分屬不同量測慣例，公告未把兩者並列說明。
- **預印本沒有進任何預印本平台** — 公告以 `Read the preprint` 指向一份自架於 `cdn.openai.com` 的 PDF，未提供 DOI 或 arXiv／bioRxiv 編號 [(ref: preprint)](https://cdn.openai.com/pdf/cryoanalysisbench.pdf)。正文範圍內 `arXiv`、`bioRxiv`、`doi`、`peer` 四詞命中皆為 0。作者欄只寫 `OpenAI`，無具名作者或單位。
- **第二個受測模型只出現在圖說裡** — `GPT-6.2 Sol` 在正文範圍內僅出現一次，位於解析度散點圖的圖說。公告未在內文給它任何成績，因此讀者看不到兩個型號的差距有多大。
- **沒有區間、沒有重複次數、沒有程式與資料** — 正文範圍（10,411 字元）內 `confidence interval`、`error bar`、`baseline`、`reproduc`、`GitHub`、`open-source`、`available` 命中皆為 0。評測題庫是否會釋出、代理程式寫出的那些 GPU 程式是否會公開，公告皆未說明。
- **「超過 80%」的分母未定義** — 原子模型那一段寫 `in over 80% of the complexes`，但未說明這裡的 complexes 是指 30 道原子模型題、10 道端到端題，還是整個 100 題題庫。
- **本則不涉及任何醫材或臨床主張** — 正文範圍內 `FDA`、`clinical`、`regulat`、`approved`、`cleared`、`trial`、`validat`、`accuracy` 命中皆為 0，`patient` 僅 1 次（出現在「把新藥更快送到病人手上」這句願景句）。

## 本書庫解讀（評論）

本書庫認為，這則發布值得記下的第一點是**它把一個長期被當成「手藝」的流程寫成了可評分的題目**。冷凍電顯的資料處理之所以耗時數週，不是因為單一步驟難，而是因為整條流程充滿需要回看中間結果才能下的決定：這批顆粒留不留、要不要套對稱性、再精修一輪值不值得。CryoAnalysisBench 的設計把這些決定留在代理程式手上（隔離容器、無網路、自行決定），再拿專家做出來的結構當答案。這種題型比「給一張圖問這是什麼」更接近真實工作，也因此結果更值得看。

第二點是**「拿掉專用軟體反而更快」這個結果，意義不在速度本身，而在它指向一種不同的自動化形態**。過去十年醫療與科學軟體的自動化幾乎都是「把既有套件包起來、寫腳本串流程」；本則量到的是另一種 —— 模型不包裝既有工具，而是針對手上這批資料直接寫一支 GPU 程式。這對任何維護著一條老舊處理管線的單位都是值得注意的訊號：管線的價值可能正在從「這支軟體很難寫」轉移到「這批資料與這個領域的驗收標準很難定義」。

第三點必須同時講：**這則的可檢驗程度低於它的宣稱強度**。主指標 reward 沒有定義，被比較的沉積結構沒有編號，預印本沒有 DOI，程式與題庫沒有釋出，而唯一的第二個受測型號只出現在一張圖的圖說裡。這些不是「公告沒寫一個數字」的瑣碎缺漏，而是合起來讓外界無法重跑任何一題。一位冷凍電顯研究者讀完這篇，能知道有這件事，但沒有辦法驗證它。

把這一則接回醫療與研究工作流程，有兩個方向是實際的。其一是**藥物開發的上游**：分子結構是結構基礎藥物設計（structure-based drug design）的起點，而公告自己把「分析一次要數週」列為限制速度的瓶頸；如果這一段真能壓到幾小時，受影響的是轉譯研究選標的、驗證結合模式的節奏，而不只是某個實驗室的工時。其二是**醫學影像重建的類比**：冷凍電顯的 motion correction、顆粒分類與迭代精修，在工程形態上與 MRI／CT 的重建管線高度相似 —— 同樣是從雜訊的原始量測反推影像、同樣靠迭代與參數選擇、同樣有一套社群公認的套件。本則顯示的「模型自己寫重建程式且更快」如果成立，最先該被重新評估的不是判讀端的模型，而是影像重建這一層長期被視為不可動的基礎建設。但要強調，這是本書庫的推論；公告本身完全沒有觸及醫療影像，正文 `clinical` 命中為 0。

## 產業影響

- **評測的重心正從「答對」移向「跑完一條流程」** — 本則與同一家公司前一個月的濕實驗評測共用同一種形狀：原始資料、隔離環境、對照專家產出評分。這類題型量的是代理程式能不能在沒有人盯著的情況下完成多步驟工作，與過去的選擇題式評測不是同一回事。採購與研究管理端在比較「模型評測成績」時，必須先分辨對方量的是哪一種。
- **領域專用軟體的護城河被直接點名測試** — RELION 與 Coot 在本則裡不是工具而是變項。把專用套件設成可開可關、並公布關掉之後的成績，是一種明確的競爭敘事。對任何以「我們的軟體是這個領域的標準」為基礎的供應商而言，這個測法本身就是一項需要回應的事實。
- **共同建立評測的生技夥伴成為大廠科學發布的固定構件** — 同一家公司在 34 天內推出的兩套 100 題評測，共同建立者分別寫作 `Ligo` 與 `Ligo Biosciences`，兩頁皆未提供連結。這種安排讓題目具備領域可信度，但它與獨立驗證不同：出題方與發布方共同參與，外部仍無從複現。評估這類成果時，「誰出的題」與「誰能重做這一題」應分成兩個問題。
- **沉積資料庫成為評測的事實答案來源，但引用規範還沒跟上** — 本則以專家沉積的結構當答案，卻未給任何 EMDB／PDB 編號。公開結構資料庫被大量用於評測是可預期的趨勢，而資料庫社群長期要求的 accession 引用慣例，在這類公告裡目前並未被遵守。這會直接影響日後任何重跑或比較的可行性。
- **科學代理程式的瓶頸正在從「會不會做」移到「做錯了能不能回頭」** — 公告自己寫，較差的案例多半敗在早期決定拖累後續。這與臨床與研究自動化長期遇到的問題同形：單步正確率不等於整條流程可用，錯誤如何被偵測與回復才是能不能交出去的關鍵。

## 與書庫其他文章的關係

同一家公司在 34 天內的兩套 100 題評測，受測對象剛好是科學工作的兩端：該則把實驗台上尚未整理的原始證據交給代理程式判讀，量的是「看得懂不懂」；本則把顯微鏡拍出來的原始影片交給它，量的是「整條處理流程跑不跑得完」。並讀的價值在於看出同一種出題法的兩個極端，以及兩則共有的同一個限制 —— 題庫與評分都掌握在發布方與共同出題方手上: [例行實驗判讀只拿 66.7%：OpenAI BioBasicsBench 拆解](2026-11-16-openai-biobasicsbench-wet-lab-agents.md)

兩則是同一條論述路線的前後兩段：該則主張通用模型不呼叫專用生物模型就能設計蛋白質，本則主張通用模型不靠專用冷凍電顯軟體就能解析結構。共同的讀法要點也一樣 —— 最亮眼的成績都掛在外界拿不到的東西上，該則是未命名的 latest internal model，本則是沒有 DOI 的自架預印本加上沒有編號的沉積結構對照: [設計得出來、結構還預測不準：OpenAI GPT-6 蛋白質設計解析](2026-12-03-openai-gpt-6-protein-design.md)

同一週前後兩家大廠的生物題材發布，在「可被外部檢驗的程度」上剛好相反：該則釋出 Apache 2.0 權重、逐一列出訓練與評估資料的 GEO accession，外部可重跑；本則連被當成答案的沉積結構都沒給 EMDB 或 PDB 編號，題庫與程式亦未釋出。並讀可以看出宣稱強度與可複現性在同一段時間裡並不同步: [七個模型贏不過平均值：DeepMind CellGemma 解讀](2026-12-02-deepmind-cellgemma-perturbation-prediction.md)

## 實務的啟發

- **引用「追平專家」時要連樣本一起講** — 公告自己寫 Astra 主要是在較容易的複合體上達到專家水準。本則六組對照裡，三個標準樣本的差距在 0.04 到 0.07 Å、Astra 略細，而 110 kDa 的 nitrite reductase 是 3.09 Å 對 2.99 Å、Astra 反而粗 0.10 Å（差值由本文代為計算）。只引前三個會誤導。
- **把 reward 與解析度分開看** — 上表裡 reward 最高的一列（MAVS 97%）正好是量測慣例最特殊的一列，而 reward 同為 80% 的兩列解析度差距很大。在 reward 的定義公開之前，它只能當成公告的內部排序，不能當成品質指標引用。
- **要重跑就得先要到編號** — 任何單位若想以自家資料或公開資料驗證這套說法，第一件事是向發布方索取每一題對應的 EMDB／PDB accession 與資料來源。沒有編號，「對照專家結構」這句話無法被檢驗，也無法做同題比較。
- **把「模型自己寫處理程式」列入既有管線的評估項目** — 本則最可遷移的一點不是解析度，而是代理程式在沒有標準套件時寫出更快的 GPU 程式。醫學影像重建、訊號前處理、批次轉檔這類長年由固定套件承擔的環節，值得各做一次小規模比較：讓模型針對自家資料寫一支程式，與現行管線比時間與結果，再決定要不要動。這是可以在不影響臨床流程的離線環境裡做完的事。
- **流程型自動化要先設計「回頭」機制** — 公告把早期決定拖累後續列為主要失敗模式。任何要把代理程式放進多步驟處理流程的單位，應該在導入前就定義好中間檢查點與回復路徑，而不是只驗收最終輸出。
- **這類成果目前的定位是訊號，不是工具** — 沒有程式、沒有題庫、沒有可取用的說明。現階段合理的做法是把它當成「這個方向值得排進評估議程」的依據，而不是把它寫進任何採購或替換計畫。

## 後續追蹤

- CryoAnalysisBench 的題庫、評分程式與每一題對應的 EMDB／PDB 編號是否會公開。
- `reward` 指標的定義是否會公布，以及它與解析度、模型幾何品質的關係。
- 預印本是否會投往 arXiv、bioRxiv 或期刊，取得 DOI 與同儕審查紀錄。
- GPT-6.2 Sol 以及其他型號在同一套題目上的成績是否會公布，讓外界看到型號間的實際差距。
- 代理程式自行撰寫的那些 GPU 版 motion correction、分類與精修程式是否會釋出，或被第三方比較。
- 是否會出現不屬於 OpenAI 與 Ligo Biosciences 的第三方，以公開的沉積結構重跑並公布結果。
- 同樣的「模型自寫重建程式」做法若移到醫學影像重建（MRI／CT）上，是否會有可回查的評測或臨床前評估出現。

## References

- `main` — Reconstructing molecular structures with AI（OpenAI 官方公告，2026-12-10，含評測設計、執行條件、成績與限制）
  <https://openai.com/index/reconstructing-molecular-structures-with-ai/>
- `bench` — Inside CryoAnalysisBench（同一公告的題庫組成一節，含四類題型的題數與多樣性分布）
  <https://openai.com/index/reconstructing-molecular-structures-with-ai/#inside-cryoanalysisbench>
- `results` — Results（同一公告的成績一節，含各樣本解析度、Cα lDDT 比例與 RELION 對照的時間差）
  <https://openai.com/index/reconstructing-molecular-structures-with-ai/#results>
- `preprint` — CryoAnalysisBench 預印本 PDF（自架於 cdn.openai.com，公告以 Read the preprint 指向，無 DOI）
  <https://cdn.openai.com/pdf/cryoanalysisbench.pdf>
- `biobasics` — Measuring how AI agents handle everyday wet-lab science（OpenAI 官方公告，2026-11-06，本則「Keep reading」區塊第一項）
  <https://openai.com/index/measuring-how-ai-agents-handle-wet-lab-science/>
- `news` — OpenAI News（官方新聞列表頁，本則列為 Research、Dec 10, 2026，與公告頁日期互為佐證）
  <https://openai.com/news/>

[Home](../) · [Industry Watch](./)
