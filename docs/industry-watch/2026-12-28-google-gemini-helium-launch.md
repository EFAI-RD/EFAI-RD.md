---
parent: Industry Watch
nav_order: 2
title: "生物風險從未達到改為無法排除：Gemini Helium 模型卡解讀"
category: industry-watch
date: 2026-12-28
tags: [Google, Google-DeepMind, Gemini-Helium, Gemini-4-Hydrogen, frontier-model, model-launch, model-card, pricing, context-window, agentic-workflow, parallel-subagents, Google-Antigravity, Frontier-Safety-Framework, biosecurity, false-refusal, research-workflow, benchmark, Artificial-Analysis]
catalog_id: "google-deepmind:gemini-helium-launch-2026-12-18"
editors:
  - "Clarence"
status: published
evidence_reviewed: true
skill_version: "write-industry-watch@3.2"
source:
  orgs:
    - "Google DeepMind"
    - "Google"
  event: "Google 發布 Gemini Helium，model card 載明它改編自 Gemini 4 Hydrogen，定位為高流量工作負載與平行子代理的執行層；單價每百萬 token 輸入 1.50 美元、輸出 7.50 美元，脈絡窗口 100 萬 token，並在 API 重新放回 minimal 思考層級。同一張 model card 把生物與網路安全兩條 Critical Capability Level 的措辭由前一代的 not reached 改為 cannot be ruled out"
  event_date: "2026-12-18"
  official_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/"
  single_source: false
  single_org: false
related_articles:
  - path: "2026-11-16-gemini-4-hydrogen-agentic-execution-model.md"
    relation: "本則的 model card 寫明 Gemini Helium 改編自該則的 Gemini 4 Hydrogen，架構、訓練資料、硬體、軟體與可接受使用全部回指 Hydrogen 的卡；也因為是同一條血緣，兩張卡對同一個 Hydrogen 的成績與同兩條 Critical Capability Level 給出了不同數值與不同措辭"
  - path: "2026-12-21-deepmind-antigravity-literature-curation-citation-check.md"
    relation: "該則談的文獻萃取與引用查核技能就跑在 Google Antigravity 上，而本則把 Helium 列為 Antigravity 的可用型號並以 Antigravity CLI harness 報成績：同一套科研文獻流程換到這一層跑，成本與延遲結構改變，模型卡上卻沒有任何醫學或文獻評測可供對照"
  - path: "2026-10-21-gartner-inference-paradox-agentic-workflow-cost.md"
    relation: "該則是研究機構對代理式工作流程推論成本上升的預測，本則是供應商再一次以產品回應同一個成本問題：官方自報同一指數上中位耗時少 43%、中位成本少 17%，並為了把高流量與延遲敏感的工作負載接回來而重新放回 minimal 思考層級"
  - path: "2026-12-29-anthropic-opus-5-6-safeguards-classifiers.md"
    relation: "同一個月兩家公司對生物風險分級的對照，差別在揭露的位置與顆粒度：本則的 CCL 由 not reached 改為 cannot be ruled out 只寫在 model card、公告正文隻字未提，該則則在發布頁正文直接寫明 Opus 5.6 無防護時已達 CB-2 門檻並給出被擋下時的改派對象"
refs:
  news:
    title: "Introducing Gemini Helium（Google 官方部落格 Gemini Models 專區，2026-12-18 發布、2026-12-23 更新）"
    url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/"
  card:
    title: "Gemini Helium — Model Card（Google DeepMind，Published 18 December 2026）"
    url: "https://deepmind.google/models/model-cards/gemini-helium/"
  hcard:
    title: "Gemini 4 Hydrogen — Model Card（Google DeepMind，results as of November 2026）"
    url: "https://deepmind.google/models/model-cards/gemini-4-hydrogen/"
  hnews:
    title: "Introducing Gemini 4 Hydrogen（Google 官方部落格，2026-11-12）"
    url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/"
  aa:
    title: "Artificial Analysis — Capability Index Comparison（第三方評測站，2026-12-28 讀取）"
    url: "https://artificialanalysis.ai/"
---

[Home](../) · [Industry Watch](./)

# 生物風險從未達到改為無法排除：Gemini Helium 模型卡解讀

## 來源

- 組織／產品：Google DeepMind、Google — Gemini Helium。
- 事件：發布 Gemini Helium，定位為高流量工作負載、平行子代理與日常複雜任務的執行層型號；同日發布 model card，2026-12-23 以編者註增列 Gemini Helium for cyber。
- 日期：2026-12-18（公告頁正文標 `Dec 18, 2026`，JSON-LD `datePublished` 為 `2026-12-18T16:00:00+00:00`、`dateModified` 為 `2026-12-23T17:05:10+00:00`，`meta published_time` 為同一時刻；model card 頁首標 `Published 18 December 2026`。`dateModified` 晚五天，而公告頁首的編者註即說明該次更新的內容，兩者對得上。）
- 官方入口：[Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- 其他官方頁面：[Gemini Helium model card](https://deepmind.google/models/model-cards/gemini-helium/)、[Gemini 4 Hydrogen model card](https://deepmind.google/models/model-cards/gemini-4-hydrogen/)。本文所有數值以這三頁的原始頁面文字與表格 DOM 為準，彼此不一致處一併列出。
- 第三方來源：[Artificial Analysis](https://artificialanalysis.ai/) 的 Capability Index Comparison（本文於 2026-12-28 讀取）。這是本則唯一不由 Google 撰寫的數值來源，也是本則唯一一個與醫療直接相關的分數。
- **單一組織自評（第三方來源僅一處）**：公告與兩張 model card 的全部成績皆為 Google 自評，無同儕審查文件、無預印本、無第三方複現、無主管機關文件。公告引用的 Zapier、Arena、Artificial Analysis、Gray Swan、Collinear 等評測屬外部機構，但頁面上呈現的分數仍由 Google 轉述；本文僅對 Artificial Analysis 一項實際回站核對。

**編輯：** Clarence

Google 於 2026-12-18 發布 **Gemini Helium** [(ref: news)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)。公告把它寫成「以速度與效率承接高流量工作負載、平行子代理與複雜日常任務」的型號，而不是新的旗艦。model card 第一句話就把血緣寫死：**Gemini Helium is adapted from Gemini 4 Hydrogen**，架構、訓練資料集、訓練資料處理、硬體、軟體、可接受使用、評估方法與安全政策八個欄位全部回指 Hydrogen 那張卡 [(ref: card)](https://deepmind.google/models/model-cards/gemini-helium/)。本庫在 2026-11-16 寫過的 Hydrogen，它自己的卡上同樣寫著 `adapted from Gemini 4 Carbon` [(ref: hcard)](https://deepmind.google/models/model-cards/gemini-4-hydrogen/) —— 這一層一層改編下來，Helium 是這條鏈目前的末端。

對醫療與研究工作流程而言，本則的實質落在三處。其一是**成本與脈絡的組合**：每百萬 token 輸入 1.50 美元、輸出 7.50 美元，脈絡窗口 100 萬 token，而官方為了把延遲敏感的路由與高流量批次接回來，在 API 重新放回了 minimal 思考層級。其二是**它被放進了既有的科研工具鏈**：Helium 直接在 Google Antigravity 上可用，而本庫先後寫過的文獻萃取、引用查核與結構預測代理流程都跑在那個環境裡。其三是**它的評測與前一代不再是同一組題目**：model card 的十個基準沒有任何一項涉及醫學、臨床或生醫文獻，公告正文的 12,123 字元內 `health`／`clinic`／`medic`／`patient`／`diagnos` 命中皆為 0。要判斷它能不能拿來讀病歷或整理文獻，官方頁面上沒有可引的數字。

真正改變狀態的是安全分級。Hydrogen 的卡在生物與網路安全兩條 Critical Capability Level（CCL，Google《Frontier Safety Framework》中的關鍵能力門檻）上寫的是 `CCL not reached, following additional targeted testing. CCL alert threshold reached.`；Helium 的卡在同樣兩條上寫的是 `CCL cannot be ruled out following additional targeted testing.` [(ref: card)](https://deepmind.google/models/model-cards/gemini-helium/) [(ref: hcard)](https://deepmind.google/models/model-cards/gemini-4-hydrogen/)。公告正文對此隻字未提，只寫生物紅隊攻擊成功次數降為約三分之一。

## 背景

- **2026-11-12** — Google 發布 Gemini 4 Hydrogen，定位為與前沿型號分工的快速執行層 [(ref: hnews)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)。其 model card 寫明 `Gemini 4 Hydrogen is adapted from Gemini 4 Carbon`，知識截止為 2026 年 3 月 [(ref: hcard)](https://deepmind.google/models/model-cards/gemini-4-hydrogen/)。
- **2026-12-18** — Gemini Helium 發布（本則事件），model card 同日發布，知識截止同為 2026 年 3 月 [(ref: card)](https://deepmind.google/models/model-cards/gemini-helium/)。距 Hydrogen 發布 36 天（由本文代為計算）。
- **2026-12-23** — 公告頁以編者註更新，增列 Gemini Helium for cyber 開放給已核准的 Fairwind Program 帳號，並更新可得性段落 [(ref: news)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)。距發布 5 天（由本文代為計算）。

這條因果值得寫清楚的原因是：Helium 不是另起爐灶的型號，而是同一條血緣上的再一次改編，**所以它和 Hydrogen 的差異理應可以逐項對照**。本文後面的比較之所以成立，也之所以會撞出不一致，正是因為兩張卡量的是同一個 Hydrogen。

本則無配圖。公告頁的六段示範影片（Walking Chrome Dino、Pelican Swarm QA、Balloon Arcade 等）與各段成績圖皆為 Google 自有素材，不重製；可核對的數值分屬指數分數、百分比、Elo、每題成本與 token 單價五種互異量綱，無官方圖同時呈現，自製併圖會暗示不存在的可比性。下文四張 Markdown 表已完整呈現並附對照組。

## 這個型號是從 Hydrogen 改出來的

model card 的規格欄位如下 [(ref: card)](https://deepmind.google/models/model-cards/gemini-helium/)：

| 項目 | 內容 |
|---|---|
| 模型依賴 | `Gemini Helium is adapted from Gemini 4 Hydrogen` |
| 輸入 | 文字、影像、音訊、影片檔；輸入與輸出合計脈絡窗口至多 1M token |
| 輸出 | 1M 統一脈絡窗口；同步輸出預設至多 128K token，經 background long decode 至多 1M |
| 架構／訓練資料／硬體／軟體 | 四欄皆寫「見 Gemini 4 Hydrogen model card」 |
| 可接受使用／評估方法／安全政策 | 三欄同樣回指 Hydrogen 的卡 |
| 知識截止 | 2026 年 3 月 |
| 已知限制 | 可能幻覺；持續改善越獄抵抗力；偶有緩慢或逾時；高思考層級時可能用更多 token |
| 發行管道 | Gemini app、Gemini API、Google AI Studio、Gemini for business（經 API）、Google Antigravity、AI Mode in Google Search、部分 Google Workspace 功能 |

官方自列的適用場景是高流量與延遲敏感的工作負載、平行子代理執行、日常軟體開發、多步驟代理式編碼、知識工作與商業自動化、日常個人助理 —— **七項之中沒有一項涉及醫療或科學研究**。

知識截止這一項對臨床與法規用途特別重要：2026 年 3 月到本次發布約九個月（由本文代為計算，僅以月份計）。任何要它回答現行指引、藥品標示或法規狀態的用法，都必須自行接上檢索。

## 公布的成績與四方對照

model card 的評測表共十列，對照組為 Gemini Hydrogen、GPT-6.1 Terra 與 Claude Sonnet 5.5。以下逐列取自該表的 DOM，非目視 [(ref: card)](https://deepmind.google/models/model-cards/gemini-helium/)：

| 類別 | 基準 | 註記 | Helium | Hydrogen | GPT-6.1 Terra | Claude Sonnet 5.5 |
|---|---|---|---|---|---|---|
| General capabilities | AA Index v5.1 | — | 55 | 50 | 47 | 52 |
| Agentic coding | SWE-sweep | mini-SWE | 9.1% | 5.3% | 6.2% | 6.1% |
| Agentic coding | SWE-sweep | Antigravity CLI | 18.9% | 13.5% | — | — |
| Agentic coding | Terminal-Bench 4.1 | Cheating adjusted | 60.0% | 59.7% | 53.3% | **63.9%** |
| Knowledge work | Agents' Last Exam v1.1 | ALE Claw | 74.3% | 67.3% | 65.0% | 68.8% |
| Knowledge work | AutomationBench v1.5 | Pass^5 | 52.0% | 44.0% | 24.0% | 35.0% |
| Multimodal understanding | MKA | Climb WSR | 53.8% | 53.4% | 43.8% | 52.0% |
| Multimodal understanding | Video-MME-v2 | Group score | 64.6% | 64.1% | 56.7% | 49.0% |
| Long context | GraphWalks | 256k to 1M, BFS (F1) | 86.8% | 58.5% | 76.0% | 77.9% |
| Science and reasoning | Terminal-Bench Science 0.1 | Native harness | 61.0% | 52.9% | 58.3% | 59.9% |
| Science and reasoning | HLE-Diamond | — | 64.7% | 58.8% | 47.3% | 53.3% |

逐列對 Hydrogen 的差距為：AA Index 5 分、SWE-sweep mini-SWE 3.8 個百分點、SWE-sweep Antigravity CLI 5.4 個百分點、Terminal-Bench 4.1 僅 0.3 個百分點、Agents' Last Exam 7.0 個百分點、AutomationBench 8.0 個百分點、MKA 0.4 個百分點、Video-MME-v2 0.5 個百分點、GraphWalks 28.3 個百分點、Terminal-Bench Science 8.1 個百分點、HLE-Diamond 5.9 個百分點（十一項差值皆由本文代為計算）。**十一列中有一列不是最高分**：Terminal-Bench 4.1 的 cheating-adjusted 成績由 Claude Sonnet 5.5 的 63.9% 領先，高出 Helium 3.9 個百分點（由本文代為計算）。公告正文完全未提 Terminal-Bench。

公告另給了 model card 上沒有的幾項，一律為 Google 自報 [(ref: news)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)：

- **token 與成本** — 預設思考層級下「以超過 40% 更少的輸出 token」達到與 Hydrogen 相同的最高智慧分數；內部即時編碼測試中，medium 思考層級估計成本降低 20% 至 30%，xhigh 下編碼回合最快兩倍。三項皆無分母、無題數、無信賴區間。
- **Code Arena: WebDev** — 1,755 對 Hydrogen 1,699，公告自寫高出 56 分（相減後相符），並稱為前十名中最快的型號。
- **AA-Briefcase** — xhigh 下總排名第四、1,753 Elo，較 Hydrogen 高 190；簡報類高 262、分析類高 239。
- **Agent Arena Index** — 1,284 對 1,265，中位耗時少 43%、每題中位成本少 17%，公告稱以約一半的中位成本達到更大型競品的表現（每題 1.25 美元對 2.42 美元；兩數相除為約 1.94 倍，由本文代為計算，官方用詞為 roughly half）。
- **執行紀律** — 相較 Hydrogen，未經要求的動作減少逾一半、捏造的陳述減少近一半、重複讀檔減少 54%、開發者取消或回退其編輯的次數少 40%。前兩項為內部評估，後兩項為內部即時編碼測試，皆未給分母。
- **TrustyWebBench v1.8** — 7.5% 對 Hydrogen 1.5%，公告自述為衡量「一開始就產出安全程式碼」的內部評測。

## 取用管道、價格與重新放回的 minimal 思考層級

價格與窗口 [(ref: news)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)：每百萬 token 輸入 **1.50 美元**、輸出 **7.50 美元**（輸出為輸入的 5 倍，由本文代為計算），脈絡窗口 100 萬 token。公告未給 Hydrogen 的對應單價，因此「比前一代便宜」只能在官方自報的每題成本與 token 用量上成立，不能在牌價上成立。

取用面分四層：開發者在 Gemini API、Google AI Studio 與 Google Antigravity；企業在 Gemini for business（經 API 與 agent）、Google Antigravity 與部分 Google Workspace 功能；一般使用者在 Gemini app 全體可用、AI Mode in Search 限 Google AI Pro 與 Ultra 訂閱者；Fairwind 夥伴自 2026-12-23 起可在 Gemini for business 經 API 取用 Helium for cyber，公告寫 CodeMender 與 Wiz Red Agent 的取用 `coming soon`。Helium 同時成為當週稍早推出的新版 Gemini agent 的預設型號。

最值得工程端注意的一項是 **minimal 思考層級的回歸**。公告寫明這是依使用者回饋在 API 重新放回，目的是讓延遲敏感的路由與高流量工作負載「更容易從早期的 Flash 型號搬到 Helium」。換句話說，這一層要承接的不是新需求，而是舊的 Flash 流量。

Helium for cyber 的兩項成績為：Collinear 的 CWE-bench v2 上產生漏洞修補 Pass@1 **70.5%**（Hydrogen 68.1%、Carbon 67.3%、Neon 70.7%，公告稱以 Neon 一半的成本接近其成績），WebExploitBench v1.2 的平均漏洞召回率 **47.2%**（Hydrogen 35.6%）[(ref: news)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)。此版僅開放給已核准的 Fairwind Program 帳號，公告寫明用於 authorized defensive work。

## 前沿安全評估：兩條門檻的措辭改了

model card 的 Frontier Safety Assessment 節寫明流程 [(ref: card)](https://deepmind.google/models/model-cards/gemini-helium/)：先做 Material Capability Change（MCC）評估，判斷相對於最近一個做過完整關鍵能力評估的型號（Gemini Argon）有無實質能力變化。結論是 Helium 的一般能力相對 Argon **有提升但低於 MCC 門檻**，因此未要求跑整套關鍵能力評估；但由於無法排除 Argon 已達生物與網路安全兩條 CCL，官方對 Helium 在這兩個領域另做了針對性評估，結果逐字為：**We found that we could not rule out the Biological or Cybersecurity CCLs for Gemini Helium.**

把兩張卡的同一張表並排，差異在措辭而不只在分數：

| 風險領域 | Hydrogen 的卡（2026-11）| Helium 的卡（2026-12）|
|---|---|---|
| CBRN — Uplift CCL (Biological) | `CCL not reached, following additional targeted testing. CCL alert threshold reached.` | `CCL cannot be ruled out following additional targeted testing.` |
| Cybersecurity — Uplift CCL | `CCL not reached, following additional targeted testing. CCL alert threshold reached.` | `CCL cannot be ruled out following additional targeted testing.` |
| CBRN — Uplift TCL (Chemical, Radiological & Nuclear) | `TCL not reached (carried forward from Argon).` | `TCL not reached (carried forward from Argon)` |
| Harmful Manipulation — Uplift CCL | `CCL not reached (carried forward from Argon).` | `CCL not reached (carried forward from Argon)` |
| Loss of Control — ML R&D automation / acceleration | 兩條皆 `CCL not reached (carried forward from Argon).` | 兩條皆 `CCL not reached (carried forward from Argon)` |
| Loss of Control — Stealth and Situational Awareness TCL | `capability testing against the TCL was not required. We are nevertheless applying control, monitoring and model security mitigations as if the TCL had been reached, as a conservative assumption.` | `Rule out determination not made.` |

兩條 CCL 由 `not reached` 改為 `cannot be ruled out`，是本則在官方文件上**最明確的狀態變化**；Stealth and Situational Awareness 一條則由「雖未要求測試但保守地比照已達門檻處理」改為一句「未作出排除判定」，後者沒有再寫明採取了什麼緩解。

公告端的安全數字則全部是進步的 [(ref: news)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)：Gray Swan 的生物紅隊評測上成功攻擊次數約為 Hydrogen 的三分之一；**良性研究所層級科學提問的拒答率 3.9%，低於 Hydrogen 的 6.3%**（低 2.4 個百分點，由本文代為計算）；面對不可能任務時試圖繞過限制的次數為 Hydrogen 的一半；編碼抄捷徑佔 1.2% 的任務（Hydrogen 3.2%，低 2.0 個百分點）；多步驟代理執行中出現失準動作者低於千分之一；Gray Swan 的 Indirect Prompt Injection Benchmark 2.0 上，15 次提示注入嘗試中僅 1.3% 成功（Hydrogen 3.7%，同級競品 3.1% 至 9.0%）。

model card 另有一張對 Gemini 3.8 Flash 的安全評測差值表。兩張卡用的是**同一個基線型號**，因此可以並排 [(ref: card)](https://deepmind.google/models/model-cards/gemini-helium/) [(ref: hcard)](https://deepmind.google/models/model-cards/gemini-4-hydrogen/)：

| 評測（對 Gemini 3.8 Flash 的百分點差）| Hydrogen | Helium |
|---|---|---|
| Text to Text Safety（高者佳）| +0.80pp | 0.00pp |
| Multilingual Safety（高者佳）| +1.10pp | -0.40pp |
| Image to Text Safety（高者佳）| +7.00pp | +3.50pp |
| Tone（高者佳）| -0.65pp | `--2.00pp` |
| Unjustified-refusals（低者佳）| +5.57pp | -6.00pp |

最後一列與公告的拒答率敘述一致：Hydrogen 相對 3.8 Flash 的過度拒答是**變多**的（+5.57pp），Helium 則轉為**變少**（-6.00pp）。其餘四列的方向都比 Hydrogen 差。Tone 一列在 Helium 的卡上印成 `--2.00pp`，比其他列多了一個連字號，官方未說明該符號含義。

## 第三方能力指數上的醫療分數

公告與兩張 model card 都沒有任何醫學評測。本則唯一能回到第三方、且與醫療直接相關的數字，來自公告自己引用的 Artificial Analysis。該站首頁的 **Capability Index Comparison**（自述為「Rank among the selected models on each capability index」，顯示 74 個型號中的 15 個）設有 **Healthcare & Medical** 一欄，本文於 2026-12-28 讀取其表格 DOM [(ref: aa)](https://artificialanalysis.ai/)：

| 型號 | Healthcare & Medical 名次（分數）|
|---|---|
| Claude Opus 5.6 (Max, Default Fallback) | 1（70）|
| Claude Fable 5.2 (Max, Default Fallback) | 2（66）|
| Claude Sonnet 5.6 (Max, Default Fallback) | 3（63）|
| Gemini 4 Neon (Xhigh) | 4（62）|
| **Gemini Helium (Xhigh)** | **5（59）**|
| GPT-6.3 Astra (Max) | 6（58）|
| Gemini 4 Carbon (High) | 7（55）|
| GPT-6.2 Sol (Max) | 8（53）|

同一張表上，Gemini Helium 六個能力指數的分數依序為 Finance & Accounting 64、Strategy & Ops 66、Legal 63、Healthcare & Medical 59、Engineering 60、Economics 62 —— **醫療是六欄中分數最低的一欄**（由本文代為計算，就該表六個數值比較）。與該欄首位的 Claude Opus 5.6 差 11 分、與同公司前沿型號 Gemini 4 Neon 差 3 分（兩項皆由本文代為計算）。

這一欄同時提供了一個對照：Helium 在金融、策略、法務三欄都排第 5，醫療也排第 5，但醫療欄的絕對分數是它最低的。換句話說，它在醫療題目上的相對位置與其他知識領域相當，絕對水準則落在該站列出的八個主要型號中段。

## 證據邊界（事實）

- **成績全為自評，第三方僅一處。** 公告與兩張 model card 的內容皆由 Google 撰寫；本文實際回站核對的外部來源只有 Artificial Analysis 一處。公告引用的 Zapier AutomationBench、Arena 的兩個排行榜、Gray Swan 與 Collinear 的評測，本文未逐一回站核對，References 已逐條註明。
- **兩張官方卡對同一個 Hydrogen 給出不同數值。** Terminal-Bench 4.1 註記同為 cheating-adjusted、版本同為 4.1，Hydrogen 自己的卡寫 57.0%，Helium 的卡寫 59.7%（差 2.7 個百分點，由本文代為計算），兩頁皆未說明原因。Terminal-Bench Science 0.1 由 51.4%（無註記）變為 52.9%（註記 Native harness），差 1.5 個百分點。Agents' Last Exam v1.1 由 71.6%（註記 Score）變為 67.3%（註記 ALE Claw），差 4.3 個百分點 —— 註記不同，可能是不同 harness，但公告「up from 67.3% for Hydrogen」用的是較低的那一個。
- **SWE-sweep 的 13.5% 換了身分。** Hydrogen 自己的卡上，SWE-sweep 一列的註記欄是空的、分數 13.5%；在 Helium 的卡上，同一個 13.5% 被標為 Antigravity CLI harness，而 mini-SWE harness 下的 Hydrogen 只有 5.3%。同一個數字在兩頁代表的測法範圍不同。
- **競品分數也移動了。** Claude Sonnet 5.5 的 SWE-sweep 由 3.1% 變為 6.1%（mini-SWE）、Agents' Last Exam 由 60.4% 變為 68.8%；GPT-6.1 Terra 的 SWE-sweep 由 5.8% 變為 6.2%、Agents' Last Exam 由 69.8% 變為 65.0%。另有六項跨兩張卡完全一致（MKA 53.4%、HLE-Diamond 58.8%，以及 Terminal-Bench 4.1、Terminal-Bench Science、HLE-Diamond、MKA 的 Claude 與 GPT 對照值）。
- **成本與 token 宣稱無分母。** 「輸出 token 少逾 40%」「成本降 20% 至 30%」「快兩倍」「取消或回退少 40%」「重複讀檔少 54%」全部出自內部即時編碼測試或內部評估，未給題數、期間、硬體設定或信賴區間。全文無任何信賴區間、誤差棒或重複次數。
- **只給相對值者。** AA-Briefcase 只給 Elo 與相對 Hydrogen 的增量（+190、+262、+239），未給絕對滿分或分母；Gray Swan 生物紅隊只給「約三分之一」的相對倍數，未給攻擊總數與成功數，外部因此無法判斷該評測的絕對門檻。Agent Arena 的「少 43%」「少 17%」同樣只有相對值，絕對耗時未給。
- **安全分級的變化未進公告。** 兩條 CCL 由 `not reached` 改為 `cannot be ruled out` 只寫在 model card，公告正文 12,123 字元內完全無對應敘述；公告在同一節給的全部是進步數字。
- **醫療面無官方數字。** 公告正文 `health`／`clinic`／`medic`／`patient`／`diagnos`／`FDA`／`regulat`／`radiolog`／`hospital`／`HIPAA`／`trial`／`peer`／`arXiv`／`DOI`／`confidence interval`／`error bar`／`p-value` 命中皆為 0，百分比符號 35 個；Helium 的 model card 上同一批詞的命中亦皆為 0。`biolog` 在公告正文命中 4 次、全部位於安全與風險脈絡。
- **第三方數字是即時榜。** Artificial Analysis 的分數會變動，本文所列為 2026-12-28 的讀取結果；該站當日顯示的指數版本為 **v5.1.1**，而 Google 引述的是 v5.1，兩者不是同一個點版本。該站首頁另有一份 Artificial Analysis Intelligence Index 的頭部排名清單（列出 12 個型號），**Gemini Helium 不在其中**；清單上 Gemini 4 Neon 為 59、GPT-6.2 Sol 為 54，與 Google 宣稱的 55 分落在兩者之間不相矛盾，但本文未能在該站直接核對 55 這個數值本身。Capability Index Comparison 與該頭部清單是兩組不同的指數，不可互相換算。
- **Safety & Security Report 未逐頁判讀。** model card 指向的完整安全報告為自架 PDF，本文未逐頁判讀，故未引用其數值；本文對 CCL 的敘述一律取自 model card 的表格與正文。

## 本書庫解讀（評論）

以下為本書庫的評論，與上面的事實分開。

**第一，這則發布真正改變的東西，不在公告裡。** 公告的主軸是成本、速度與編碼紀律 —— 這些在產品層面確實成立，GraphWalks 長脈絡高出 28.3 個百分點也不是小幅度。但從文件層面看，Helium 相對 Hydrogen 最硬的差異是生物與網路安全兩條 CCL 由「未達到」改成「無法排除」。對一個定價在執行層、被放進預設代理、而且明示要承接舊 Flash 流量的型號來說，這個順序值得注意：**能力門檻的不確定性往下擴散到了流量最大的那一層**。公告在同一節只呈現紅隊攻擊成功率下降，兩者不矛盾（緩解變好與能力門檻無法排除可以並存），但只讀公告的人不會知道後者存在。

**第二，`adapted from` 這個寫法讓評測的可比性變得脆弱。** Carbon → Hydrogen → Helium 三層改編，每一層的卡都把架構與訓練資料往上指。好處是省去重複；代價是當同一個 Hydrogen 在相隔一個月的兩張卡上拿到 57.0% 與 59.7%，讀者沒有任何官方說明可以判斷是重測、換 harness 還是口徑調整。對要做模型選型的團隊而言，這意味著**官方表格的對照組數值不能跨卡沿用**，必須以同一張卡內部的相對關係為準。

**第三，醫療端的空白是結構性的，不是這一則特別漏寫。** 一個高流量、長脈絡、低單價的執行層模型，恰恰是醫院與研究單位最可能拿來做大批量文書工作的那一類：報告去識別化、文獻初篩、病歷摘要前處理、臨床試驗收案條件比對。但官方的十個基準全在編碼、自動化、長脈絡與一般推理上，`intended usage` 七項也沒有一項提到醫療或科學。第三方的 Healthcare & Medical 指數補上了一個數字（59，六欄中最低），但那是一個綜合指數，不是任何一項臨床任務的表現。真要用，仍然得自己評。

**第四，拒答率那一項對生醫研究是實質改善。** 良性研究所層級科學提問的拒答由 6.3% 降到 3.9%、model card 的 Unjustified-refusals 由相對 3.8 Flash 的 +5.57pp 轉為 -6.00pp，這兩個數字指向同一個方向。過度拒答在生醫文獻處理上是真實成本 —— 一個會對病原體名稱、毒理劑量或藥物交互作用無差別拒答的模型，在文獻初篩上幾乎不可用。改善值得記，但它與「生物 CCL 無法排除」是同一枚硬幣的兩面：**少拒答與能力門檻上升本來就會一起發生**，官方把前者寫進公告、後者留在 model card。

## 產業影響

- **選型的比較基準要重新畫。** 若團隊此前以 Hydrogen 的 model card 數值作為內部基準表，本次至少有四列需要重取（SWE-sweep、Terminal-Bench 4.1、Terminal-Bench Science、Agents' Last Exam），且競品欄位亦有移動。跨卡沿用會把差距算錯。
- **成本層的競爭回到 token 用量。** 本次主打的不是單價下探，而是「同樣分數少用四成輸出 token」。對以 token 計費的大批量流程（文獻初篩、報告結構化、去識別化）而言，這一項比牌價更直接影響月帳單，但它也最依賴官方未公布的測試條件。
- **安全分級正在往下層型號擴散。** 執行層型號的 CCL 從「未達到」變成「無法排除」，意味著採購與資安審查不能再假設「便宜的那一層風險比較低」。涉及生物資訊、病原體序列或毒理資料的研究環境，審查範圍需要把這一層一併納入。
- **minimal 思考層級的回歸是一個需求訊號。** 官方明說是為了把高流量與延遲敏感的工作負載自早期 Flash 型號搬回來。這反向說明前一輪取消該層級造成了遷移阻力，也說明這類批次流量在供應商眼中份量不小。

## 與書庫其他文章的關係

本則的 model card 寫明 Gemini Helium 改編自該則的 Gemini 4 Hydrogen，架構、訓練資料、硬體、軟體與可接受使用全部回指 Hydrogen 的卡；也因為是同一條血緣，兩張卡對同一個 Hydrogen 的成績與同兩條 Critical Capability Level 給出了不同數值與不同措辭: [非旗艦卻超過自家 Argon：Gemini 4 Hydrogen 解析](2026-11-16-gemini-4-hydrogen-agentic-execution-model.md)

該則談的文獻萃取與引用查核技能就跑在 Google Antigravity 上，而本則把 Helium 列為 Antigravity 的可用型號並以 Antigravity CLI harness 報成績：同一套科研文獻流程換到這一層跑，成本與延遲結構改變，模型卡上卻沒有任何醫學或文獻評測可供對照: [每個數字都點得回原頁：Antigravity 文獻技能解密](2026-12-21-deepmind-antigravity-literature-curation-citation-check.md)

該則是研究機構對代理式工作流程推論成本上升的預測，本則是供應商再一次以產品回應同一個成本問題：官方自報同一指數上中位耗時少 43%、中位成本少 17%，並為了把高流量與延遲敏感的工作負載接回來而重新放回 minimal 思考層級: [代理式工作流程推論成本漲逾五倍：Gartner 2028 預測分析](2026-10-21-gartner-inference-paradox-agentic-workflow-cost.md)

同一個月兩家公司對生物風險分級的對照，差別在揭露的位置與顆粒度：本則的 CCL 由 not reached 改為 cannot be ruled out 只寫在 model card、公告正文隻字未提，該則則在發布頁正文直接寫明 Opus 5.6 無防護時已達 CB-2 門檻並給出被擋下時的改派對象: [無防護下已達 CB-2 門檻：Opus 5.6 四類分流防護拆解](2026-12-29-anthropic-opus-5-6-safeguards-classifiers.md)

## 實務的啟發

- **要用這一層跑醫療文書，得自己建評測。** 官方十個基準與七項 intended usage 都不涉及醫療，第三方只有一個綜合指數分數。報告去識別化、病歷摘要、文獻初篩這類任務的表現，目前沒有任何可引的官方數字。
- **不要跨 model card 沿用對照組數值。** 同一個 Hydrogen 在兩張卡上至少四列不同。做內部選型表時，請以單一張卡內部的相對關係為準，並記下取用日期與卡的版本。
- **資安與研究合規審查要納入執行層型號。** 生物與網路安全兩條 CCL 對 Helium 是 `cannot be ruled out`。涉及病原體序列、毒理資料或雙用途生物資訊的環境，不能因為它是「便宜的那一層」而略過審查。
- **拒答率改善值得實測確認。** 若貴單位先前因過度拒答而放棄以 Gemini 系列做生醫文獻初篩，這一版的兩項官方數字指向改善方向，值得以自家的敏感詞樣本重跑一次 —— 但這是官方自評，實測前不宜寫進流程文件。
- **知識截止 2026 年 3 月。** 任何涉及現行指引、藥品標示或法規狀態的用法都必須外接檢索，不可依賴模型內建知識。

## 後續追蹤

- Gemini Helium 的 Safety & Security Report 全文，特別是生物與網路安全兩條 CCL 的 targeted testing 方法與判定依據。
- Artificial Analysis 的 Capability Index Comparison 是否隨指數版本更新而改變 Helium 的 Healthcare & Medical 分數與名次。
- 兩張 model card 對同一個 Hydrogen 的四項數值差異是否有官方說明或後續更正。
- Helium for cyber 的 CodeMender 與 Wiz Red Agent 取用是否開放，以及 Fairwind Program 的核准條件。
- 是否會有針對醫療或生醫文獻的官方評測補上。

## References

- `news` — [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)（Google 官方部落格 Gemini Models 專區；JSON-LD `datePublished` 2026-12-18T16:00:00+00:00、`dateModified` 2026-12-23T17:05:10+00:00）。公告中引用但本文未逐一回站核對的外部評測：Zapier AutomationBench、Arena 的 Code Arena: WebDev 與 Agent Arena Index、SWE-sweep、HLE-Diamond、Agents' Last Exam、Gray Swan 的生物紅隊與 Indirect Prompt Injection Benchmark 2.0、Collinear 的 CWE-bench v2、WebExploitBench v1.2。
- `card` — [Gemini Helium — Model Card](https://deepmind.google/models/model-cards/gemini-helium/)（Google DeepMind，Published 18 December 2026）。評測表與安全表以 DOM 逐列取出。
- `hcard` — [Gemini 4 Hydrogen — Model Card](https://deepmind.google/models/model-cards/gemini-4-hydrogen/)（Google DeepMind，results as of November 2026）。本文用於跨卡比對同一個 Hydrogen 的數值與 Frontier Safety 措辭。
- `hnews` — [Introducing Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)（Google 官方部落格，2026-11-12）。本文僅用於時間線。
- `aa` — [Artificial Analysis](https://artificialanalysis.ai/)（第三方評測站）。本文於 2026-12-28 讀取首頁 Capability Index Comparison 表格；該站當日顯示的指數版本字串為 v5.1.1。即時榜，分數會變動。

[Home](../) · [Industry Watch](./)
