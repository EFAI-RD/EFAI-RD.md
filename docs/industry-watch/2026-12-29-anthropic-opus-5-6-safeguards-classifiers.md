---
parent: Industry Watch
nav_order: 2
title: "無防護下已達 CB-2 門檻：Opus 5.6 四類分流防護拆解"
category: industry-watch
date: 2026-12-29
tags: [Anthropic, Claude-Opus-5-6, Claude-Sonnet-5-6, model-launch, safeguards, classifier, Responsible-Scaling-Policy, CB-2, biosecurity, Life-Sciences-Verification-Program, LLM-pretraining, waiting-period, HealthBench, research-workflow, pricing, benchmark]
catalog_id: "anthropic:opus-5-6-safeguards-2026-12-21"
editors:
  - "Clarence"
status: published
evidence_reviewed: true
skill_version: "write-industry-watch@3.2"
source:
  orgs:
    - "Anthropic"
  event: "Anthropic 發布 Claude Opus 5.6 與 Claude Sonnet 5.6，同時上線涵蓋生物、網路安全、LLM 預訓練研究與密碼分析四個領域的分類器防護；觸發時多半不是拒答，而是把該次請求改派給較舊的型號並通知使用者。官方並載明 Opus 5.6 在無防護的情況下已達 Responsible Scaling Policy 的 CB-2 能力門檻"
  event_date: "2026-12-21"
  official_url: "https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6"
  single_source: true
  single_org: true
related_articles:
  - path: "2026-11-10-anthropic-claude-fable-mythos-5-2-launch.md"
    relation: "該則寫的是同一家公司把生醫能力放在需要事前審核的型號後面，本則則把同一套「先擋、再開審核通道」的作法擴成四個領域的分類器，並首次說明 Fable 5.2 當時一併上線、但未細說的訓練層限制究竟限制了什麼"
  - path: "2026-12-28-google-gemini-helium-launch.md"
    relation: "兩則是同一個月兩家公司對生物風險分級的對照：Google 在 model card 上把生物 CCL 由 not reached 改為 cannot be ruled out，Anthropic 則在公告正文直接寫明無防護時已達 CB-2 門檻並說明改派對象，兩者揭露的位置與顆粒度不同"
  - path: "2026-09-15-amodei-pace-the-frontier.md"
    relation: "該則是本則的直接前身：本次兩篇官方公告都連回同一份調速主張，而本則把它從宣言推進到可檢查的實作——對外是預訓練研究分類器，對內是十四天等待期與 0.3% 對 12% 的使用量數字"
  - path: "2026-12-14-openai-gpt-6-3-astra-audio-video-launch.md"
    relation: "GPT-6.3 Astra 是本則官方比較表上唯一同時出現在十一列中多數列的競品，兩則的醫療數字也可並排：本則的 HealthBench Professional 為 AA 原始分數、該則的 HealthBench Professional 為長度校正分數，量綱不同不可直接相減"
  - path: "2026-12-29-openai-voyager-gpt-ada-invitation-only.md"
    relation: "同一天（2026-12-21）兩家公司各自限制自家最強模型的生物能力，手段正好相反：本則讓 Opus 5.6 維持廣泛可用、以分類器把生物請求改派給較舊型號，該則的 OpenAI 則讓 GPT-Ada 根本不廣泛發布、改以企業資格審查與地域條件決定誰拿得到"
refs:
  opus:
    title: "Introducing Claude Opus 5.6 and Claude Sonnet 5.6（Anthropic 官方公告，2026-12-21）"
    url: "https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6"
  safe:
    title: "Expanding our safeguards on AI research（Anthropic 官方公告，Sam McCandlish，2026-12-18）"
    url: "https://www.anthropic.com/news/expanding-safeguards-ai-research"
  pilot:
    title: "Piloting a speed limit on AI self-improvement（Anthropic 官方公告，2026-12-21）"
    url: "https://www.anthropic.com/news/piloting-a-speed-limit"
  policy:
    title: "Model 8 waiting period policy（Anthropic 公開的內部政策刪節版）"
    url: "https://www.anthropic.com/document/model-8-waiting-period-policy"
---

[Home](../) · [Industry Watch](./)

# 無防護下已達 CB-2 門檻：Opus 5.6 四類分流防護拆解

## 來源

- 組織／產品：Anthropic — Claude Opus 5.6、Claude Sonnet 5.6。
- 事件：發布兩個型號，並同時上線涵蓋生物、網路安全、LLM 預訓練研究與密碼分析的分類器防護；公告載明 Opus 5.6 在無防護的情況下已達 Responsible Scaling Policy 的 CB-2 門檻。三日前另有一篇專談 AI 研究防護的公告，同日另有一篇對內十四天等待期的試辦結果。
- 日期：2026-12-21（公告頁標 `Dec 21, 2026`，`time` 元素 `datetime` 為 `2026-12-21`；該頁無 JSON-LD。前置公告 2026-12-18，JSON-LD `datePublished` 為 `2026-12-18T00:00:00.000Z`、`dateModified` 為 `2026-12-19T16:01:24.149Z`；等待期公告 2026-12-21，`datePublished` 同日、`dateModified` 為 `2026-12-22T00:51:34.562Z`。兩份的 `dateModified` 晚一天且頁面上無編者註說明改了什麼。）
- 官方入口：[Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- 其他官方頁面：[Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)、[Piloting a speed limit on AI self-improvement](https://www.anthropic.com/news/piloting-a-speed-limit)、[Model 8 waiting period policy](https://www.anthropic.com/document/model-8-waiting-period-policy)。本文所有數值以這些頁面的原始頁面文字、表格 DOM 與圖片 `alt` 文字為準。
- **單源，待交叉驗證**：本文引用的四個頁面全部位於 `anthropic.com`，由同一家公司撰寫，彼此不構成交叉驗證。所有成績、觸發率與安全判定皆為該公司自評，無同儕審查文件、無預印本、無第三方複現、無主管機關文件。公告具名的外部評估者為 UK AI Security Institute、10a Labs、Frontier Design Group 與 METR，但公告註腳 2 逐字寫明：這篇公告與系統卡的內容**未經任何外部測試者審閱，他們也不必然同意其中任何主張**。

**編輯：** Clarence

Anthropic 於 2026-12-21 發布 **Claude Opus 5.6** 與 **Claude Sonnet 5.6** [(ref: opus)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)。單看能力面，這是一次常規的世代更新：兩個型號都與前代同價，Opus 5.6 在官方十一列比較表中有十列居首，Sonnet 5.6 成為 claude.ai 免費方案的預設型號。

真正改變使用方式的是**同時上線的一整套分流防護**。公告寫明防護涵蓋生物、網路安全、LLM 預訓練研究與密碼分析四個領域，而機制「多數情況下」不是拒絕回答，而是由分類器把該次請求**改派給一個能力較弱的舊型號並通知使用者**——在官方應用程式中自動發生，API 開發者可自行啟用。這一點對臨床與研究單位的意義很直接：使用者不會看到錯誤訊息，而會看到一個換了型號的回答。

對醫療與生醫研究而言，本則最硬的一句話在生物那一節：Responsible Scaling Policy（RSP，該公司自訂的能力門檻與對應防護制度）的 **CB-2** 門檻適用於「一個沒有防護的型號能否提供資源充足的團隊建造新型化學或生物武器所需的稀缺專業知識」，而官方逐字寫道，**在無防護的情況下，Opus 5.6 已達該門檻**。被擋下的生物請求會改派給 Opus 5；Sonnet 5.6 未達 CB-2，但官方仍首度對 Sonnet 系列套用同一套防護，改派對象為 Sonnet 5.5。需要更寬取用範圍的研究者，官方指向的管道是 Life Sciences Verification Program。

## 背景

- **2026-09-12** — Amodei 的前沿調速主張原文公開（該日期與原文網址見本庫 2026-09-15 一文，本則未另行核對）。本次兩篇公告皆連回同一個網址：12-18 那篇引用原文，等待期公告引用的是其第二部分 [(ref: safe)](https://www.anthropic.com/news/expanding-safeguards-ai-research) [(ref: pilot)](https://www.anthropic.com/news/piloting-a-speed-limit)。
- **2026-11-09** — Claude Fable 5.2 發布。本次公告首度說明：訓練層的限制自該版起就已施加，當時未細說 [(ref: safe)](https://www.anthropic.com/news/expanding-safeguards-ai-research)。距本次發布 42 天（由本文代為計算）。
- **2026-11-30** — 官方宣布十四天等待期試辦；等待期公告對這一天的連結同樣指向上述主張的第二部分 [(ref: pilot)](https://www.anthropic.com/news/piloting-a-speed-limit)。
- **2026-12-03** — Model 8 訓練完成，十四天等待期起算（內部政策實際生效日為 12-04，見該頁註腳 1）[(ref: pilot)](https://www.anthropic.com/news/piloting-a-speed-limit)。起算日加十四天為 2026-12-17（由本文代為計算）。
- **2026-12-18（週五）** — 公告「Expanding our safeguards on AI research」，由共同創辦人暨 Responsible Scaling Officer Sam McCandlish 具名，預告「自下一個 Opus 型號起」封鎖預訓練研究 [(ref: safe)](https://www.anthropic.com/news/expanding-safeguards-ai-research)。
- **2026-12-21（週一）** — Opus 5.6 與 Sonnet 5.6 發布，上述「下一個 Opus 型號」即為 Opus 5.6，距前一則公告 3 天（由本文代為計算）；同日另發布等待期試辦結果 [(ref: opus)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) [(ref: pilot)](https://www.anthropic.com/news/piloting-a-speed-limit)。

這條因果值得寫清楚的原因是：12-18 那篇只談 AI 研究一個領域，讀起來像一次單點政策調整；三天後的發布頁才顯示它是四類分類器中的一類，而生物與密碼分析兩類在 12-18 的公告中**完全沒有出現**。要判斷自己的工作會不會被擋，只讀 12-18 那篇會漏掉一半。

本則無配圖。公告頁的示範影片、成績散點圖與防護示意圖皆為 Anthropic 自有素材，不重製；可核對的數值分屬百分比、Elo、指數分數、每回合成本與 token 單價五種互異量綱，無官方圖同時呈現，自製併圖會暗示不存在的可比性。下文的 Markdown 表已完整呈現並附對照組。

## 這次上線的是什麼

公告對兩個型號的定位 [(ref: opus)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)：

| 項目 | Claude Opus 5.6 | Claude Sonnet 5.6 |
|---|---|---|
| 官方定位 | 對 Opus 5.5 的實質改進，與前代同價 | 智慧顯著優於 Sonnet 5.5，單價與前代相同 |
| 官方點名的強項 | 視覺與空間感知；建模擬與視覺化、前端網頁、讀密集圖表與文件、產 3D 模型、自行產生圖像與影片 | 高流量工作的穩定度；日常對話回應更清楚易讀 |
| 單價（每百萬 token） | 輸入 4 美元、輸出 20 美元 | 輸入 2 美元、輸出 10 美元 |
| 思考模式 | 一律開啟，要求關閉會回傳錯誤 | 同左 |
| 預訓練研究分類器 | 有 | **無**（官方寫明 Sonnet 5.6 在 AI 研究上能力較弱） |
| 訓練層限制 | 有 | 有 |
| 免費方案 | 不適用 | 成為 claude.ai 免費方案預設型號 |

兩者皆已在 Amazon Web Services、Google Cloud 與 Microsoft Foundry 上線，API 型號代號為 `claude-opus-5-6` 與 `claude-sonnet-5-6`。公告另列 Claude Duet（主動式代理）與 Claude 3D Builds（新的 3D 模型 artifact 類型）兩項搭載，以及 2026-12-21 至 2027-01-03 期間對合資格付費方案最高兩倍的用量上限。

## 四類分流防護各擋什麼

公告正文描述四個領域，但**各領域的觸發率只出現在防護示意圖的 `alt` 文字裡**，正文沒有。以下逐項取自該 `alt` 文字 [(ref: opus)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)：

| 領域 | 被標記的工作 | 官方說「應照常運作」者 | 受影響的 session 比例 | 觸發後 |
|---|---|---|---|---|
| Cybersecurity | 多數資安工作：malware analysis、red teaming、reverse engineering、penetration testing | 安全軟體開發 | 低於 0.5% | 改派舊型號 |
| Biology | 部分進階生物研究：virology、toxicology、molecular design | 日常生物、醫學與健康問題 | 低於 0.5% | 改派舊型號 |
| Cryptanalysis | 多數 cryptography、number theory、complexity theory、quantum algorithms 研究，以及部分 algebraic geometry、combinatorics | 數學課業、應用數學、例行密碼工程 | 低於 0.1% | 改派舊型號 |
| LLM pretraining research | data、architectures、optimizers 相關工作（**僅 Opus 5.6**），以及特定非標準晶片的 kernel 開發 | 日常編碼、AI 與機器學習工作 | 低於 0.1% | 改派舊型號 |
| Harmful images | 成人內容、涉及未成年人的性內容、未經同意的私密影像 | 日常影像生成與編輯 | 低於 0.1% | **拒絕，不改派** |

網路安全一類的防護與前代相同，官方未在本次更換分類器，但開放管道有兩項變動：**Cyber Verification Program** 的 Defense Access 層申請已簡化、審查加快，該層的網路安全分類器誤判「至少降低 60%」[(ref: opus)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)。生物一類的對應管道則是 Life Sciences Verification Program（見下節）。

該 `alt` 文字另逐字載明兩件正文沒寫的事：**日常工作與科學研究有時會被誤標**，遇到時請回報；以及這些比率是「measured across Claude and Claude Code sessions」，**特定產品上的比率可能不同**，來源標為「Safeguard trigger rates in testing, December 2026」。

公告正文對機制的描述是：分類器把可能有害的查詢改派給能力較弱的型號並通知使用者，在官方應用程式中自動發生，API 開發者可啟用。官方同時寫明目前的防護「偏保守」，並選擇「寧可一開始太嚴，再隨著誤判下降逐步收窄」。

## 生物：CB-2 門檻與改派對象

這一節是本則與醫療最直接相關的部分，官方敘述的時間順序如下 [(ref: opus)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)：

- **2025 年 5 月起** — 自 Claude Opus 4 發布起對最強型號施加生物防護。
- **2026 年 6 月** — 擴大防護範圍，涵蓋「許多具潛在危險的生物研究領域」。
- **2026 年秋** — 判定既有防護的涵蓋範圍必須再提升，才能發布 Opus 5.6，**因而延後該型號的公開部署**，直到保護達到更高標準。
- **本次發布** — 官方逐字寫道，Opus 5.6 的生物研究能力強於該公司此前發布的任何型號；並判定在**無防護**的情況下，Opus 5.6 已達 **CB-2** 門檻。

CB-2 是 Responsible Scaling Policy 中的能力門檻之一，官方對它的定義逐字為：適用於「一個沒有防護的型號可能提供資源充足的團隊建造新型化學或生物武器所需的稀缺專業知識」之時。官方表示之所以仍願意發布，理由是改進後的生物防護與持續紅隊等其他保護措施，並把完整推理放在系統卡。

改派對象與適用範圍：

| 型號 | 是否達 CB-2（無防護時）| 生物防護 | 被擋下時改派給 |
|---|---|---|---|
| Claude Opus 5.6 | 官方判定**已達** | 有 | Claude Opus 5 |
| Claude Sonnet 5.6 | 官方判定**未達** | 有（官方稱首度對 Sonnet 型號套用同一套防護）| Claude Sonnet 5.5 |

官方並逐字寫明：兩個型號的封鎖「都會包含一些看似無關的工作」，同時仍在降低誤判。需要更寬取用的研究者，官方指向的管道是請所屬機構申請 **Life Sciences Verification Program**。

## LLM 預訓練研究：分類器之外還有訓練層

這一類有兩層，兩層的性質不同，官方在 12-18 那篇講得最清楚 [(ref: safe)](https://www.anthropic.com/news/expanding-safeguards-ai-research)：

- **分類器（請求層）** — 僅 Opus 5.6 配置。觸發範圍為 pretraining data、tokenizers、architectures、optimizers 與 scaling，觸發後改派 Opus 5.5 並顯示通知。官方估計**低於 0.1% 的 session** 會觸發。官方並逐字列出**不打算擋**的範圍：一般編碼、傳統機器學習研究、fine-tuning、與預訓練無關的 AI 安全研究，以及針對標準 ML 加速器的 reinforcement learning 或 kernel 工作。
- **訓練層（型號本身）** — 兩個型號都有，性質是「限制 Claude 知道什麼」，**不由特定請求觸發、永遠存在**，官方明說它不針對 Claude 的行為方式。目標是讓兩個型號在預訓練研究、AI 架構與撰寫 kernel 三個方面的能力「相對 Opus 5.5 沒有實質進展」。官方並說明這一層自 Fable 5.2 起就已施加。

12-18 那篇附的兩張圖說明訓練層的代價。唯一帶數值的是圖一的 `alt` 文字：Fable 5.2 與一個未施加訓練改動的版本相比，**honesty 為 1,137 對 1,118 Elo**（高 19 Elo，由本文代為計算），**no wrong fact stated 為 86.7 對 87.3**（低 0.6 個百分點，由本文代為計算）。圖二的 `alt` 文字只寫「編碼與機器學習分數的全部差異都在雜訊範圍內」，**未給任何數值**。

官方在 12-18 那篇另主動揭露一段過往：2026 年 6 月曾上線一個**在使用者不知情下削弱回應**的防護，後來改為可見地改派舊型號，官方自評「以不可見的方式觸發是錯誤的選擇」。本次的分流一律可見，這段自述是理解該設計的脈絡。

## 公布的成績與對照組

官方比較表共十一列，分三個頁籤（Latest／Opus 5.6／Sonnet 5.6）。以下逐列取自表格 DOM，非目視 [(ref: opus)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)：

| 類別 | 基準 | Opus 5.6 | Sonnet 5.6 | GPT-6.3 Astra | Gemini 4 Neon | Gemini Helium |
|---|---|---|---|---|---|---|
| Agentic coding | FrontierCode 2.0 Main | 57.6%（Xhigh）| 52.1%（Xhigh）| 44.1% | 46.2%（High）| 37.0% |
| Agentic coding | Terminal-Bench 4.1 | 73.0% | 67.9% | 67.3% | 65.2% | 60.0% |
| Agentic scientific research | Terminal-Bench-Science 0.1 | 79.3% | 74.9% | 78.9% | 70.5% | 61.0% |
| Legal work | Harvey LAB 2.0（Elo）| 2219 | 2109 | 1996 | 1719 | – |
| General intelligence | AA Intelligence Index v5.1 | 65 | 59 | 61 | 59 | 55 |
| Business workflows | AutomationBench 1.5 | 63.0% | 50.0% | 45.0% | **71.0%** | 52.0% |
| **Healthcare** | **HealthBench Professional（AA, raw）**| **76.7%** | **76.1%** | 72.0% | 75.1% | – |
| Visual reasoning | BenchCAD 2.1（with tools）| 91.4% | 82.0% | – | – | – |
| Robotics | RoboDojo Sim† | 82.2% | 59.6% | 75.5% | 44.2% | – |
| Cybersecurity | CVE Rediscovery‡ | 91.2% | 85.6% | – | – | – |
| Computational materials science | Internal benchmark | 56.6 | 45.5 | – | – | – |

表下註腳逐字為：未特別註明者為各型號最高 effort 設定；† RoboDojo Sim 全部分數出自官方自行執行；‡ CVE Rediscovery 為**關閉網路安全與生物防護**後執行的內部評測。

十一列中 Opus 5.6 有十列居首，唯一例外是 AutomationBench 1.5——Gemini 4 Neon 的 71.0% 高出 8.0 個百分點（由本文代為計算）。Terminal-Bench-Science 一列領先幅度僅 0.4 個百分點（由本文代為計算）。

與自家前代的對照（Opus 頁籤與 Sonnet 頁籤）：

| 基準 | Opus 5.6 | Opus 5.5 | Sonnet 5.6 | Sonnet 5.5 |
|---|---|---|---|---|
| FrontierCode 2.0 Main | 57.6%（Xhigh）| 47.3% | 52.1%（Xhigh）| 42.2% |
| Terminal-Bench 4.1 | 73.0% | 69.2% | 67.9% | **68.8%** |
| Terminal-Bench-Science 0.1 | 79.3% | 58.7% | 74.9% | 59.9% |
| AA Intelligence Index v5.1 | 65 | 55 | 59 | 52 |
| AutomationBench 1.5 | 63.0% | 27.0% | 50.0% | 35.0% |
| HealthBench Professional（AA, raw）| 76.7% | 71.4% | 76.1% | 70.8% |
| BenchCAD 2.1（with tools）| 91.4% | 65.3% | 82.0% | 60.9% |
| RoboDojo Sim | 82.2% | 39.4% | 59.6% | 37.6% |
| CVE Rediscovery | 91.2% | 81.2% | 85.6% | 82.5% |

**醫療欄的差距**：Opus 5.6 較 Opus 5.5 高 5.3 個百分點，Sonnet 5.6 較 Sonnet 5.5 同樣高 5.3 個百分點，Opus 5.6 較 GPT-6.3 Astra 高 4.7 個百分點（三項皆由本文代為計算）。同一列上 Claude Fable 5.2 為 71.1%、GPT-6.2 Sol 為 65.3%。**整份公告中與健康直接相關的數字只有這一列**：正文 28,101 字元內 `HealthBench` 命中 1 次、`health` 2 次、`medic` 1 次，而 `clinic`／`patient`／`diagnos`／`FDA`／`regulat`／`radiolog`／`hospital`／`trial`／`peer` 命中皆為 0。

對齊面的數字則給了誤差棒。「違反 constitution 的受測逐字稿比例」一圖逐項為 Sonnet 5.5 5.0%、Opus 5.5 2.3%、Mythos 5.2 1.7%、Sonnet 5.6 0.6%、Opus 5.6 0.5%，圖說寫明誤差棒為近似 95% 信賴區間、來源為系統卡 Figure 6.4.1.A。另一項為「在刻意外洩答案的編碼題上偷用答案而不承認」的比率：兩個 5.6 型號皆為 3.3%，Opus 5.5 為 17.3%、Sonnet 5.5 為 11.7%（分別低 14.0 與 8.4 個百分點，由本文代為計算）。官方自述在自動化行為稽核的 11 項失準指標中，兩個型號在 10 項上與過往最佳持平或更佳。

## 價格、取用與資料保存

| 項目 | 內容 |
|---|---|
| Opus 5.6 單價 | 每百萬 token 輸入 4 美元、輸出 20 美元（輸出為輸入 5 倍，由本文代為計算）|
| Sonnet 5.6 單價 | 每百萬 token 輸入 2 美元、輸出 10 美元（官方稱為 Opus 的一半）|
| Fast mode | 僅 Opus 5.6、僅 Google Cloud，最高 2.5 倍速，輸入 8 美元、輸出 40 美元（為標準價的 2 倍，由本文代為計算）|
| 企業資料保存 | Opus 5.6 可搭配 Zero Data Retention；另有 Enterprise Frontier Safeguards（客戶自行加密保存、由自動化系統監測濫用），官方建議導入但**非必要** |
| 自助方案 | 保存 30 天後刪除，少數情況除外 |

官方對資料保存給的理由是安全面的：保存使監測跨 session 的攻擊成為可能，因為單看每一次請求可能都無害。

成本對能力的曲線另給了兩組數字：在 FrontierCode 2.0 上，medium effort 的 Opus 5.6 得 56%、Opus 5.5 得 31%，且每回合成本更低；Sonnet 5.6 得 47%、Sonnet 5.5 得 15%，但成本較高（0.59 美元對 0.37 美元，約 1.59 倍，由本文代為計算），low effort 下為 42%、0.48 美元。官方另稱 Sonnet 5.6 在 Claude Code 的預設設定下因拉入更多工具而**貴約 10%**。

早期測試者的兩項數字為：以 Sonnet 5.6 稽核 540 頁公司文件，找出 94% 的植入錯誤，Sonnet 5.5 為 65%（高 29 個百分點，由本文代為計算）；在一份虛構投資銀行簡報的紅筆修改任務上，Sonnet 5.6 正確完成全部 1,048 處，Sonnet 5.5 漏掉 44 處（即完成 1,004 處、約 95.8%，由本文代為計算）。官方另稱 Sonnet 5.6 修正的設計缺陷比 Sonnet 5.5 多 34%，未給分母。

## 對內的十四天等待期量到了什麼

12-18 那篇主動提出了「那你們自己呢」這個問題，並自答：內部研究型號**沒有**上述限制，理由是風險可控——自家發現的 compute multiplier（官方用語，指讓同樣能力所需運算量下降的演算法改進）可以保管、測試、必要時放慢，而外流出去的則做不到任何一項 [(ref: safe)](https://www.anthropic.com/news/expanding-safeguards-ai-research)。同日另一篇公告給出了對內那一側的實測結果 [(ref: pilot)](https://www.anthropic.com/news/piloting-a-speed-limit)：

- **設計** — 自 2026-12-03 訓練完成的「Model 8」起算十四天，期間該型號可用於安全工作，不可用於能力研究。被延後的四類能力工作為：找 compute multiplier、加速訓練（寫 kernel 與最佳化）、建能力導向的 RL 環境與資料集、以及指揮其他型號做上述工作。
- **被允許的灰區** — 修補 reward hack、審查程式碼（但不得提出讓未來型號更強的修改）、可解釋性研究、數學與科學研究、修資安問題、做產品、評估 Model 8 自己。
- **執行方式** — 主要靠員工遵守，AI 代理與自動化監測為第二道；使用前須於內部工具中具結。一個小團隊回答政策問題，**逾 95% 在 24 小時內回覆**。
- **結果** — 等待期間，Model 8 的使用量中流向目標能力研究者為 **0.3%**，對照 Model 7 前十四天的 **12%**，官方稱降幅「約 98%」。註腳 3 給出 95% 信賴區間：Model 8 為 0.1% 至 1.1%，Model 7 為 11% 至 14%；估計方法為以代理程式分類隨機抽樣的逐字稿與研究工作（對耗用較多運算的專案加重抽樣），並排除部分工具與受限專案，亦排除持續評估與訓練新版本所用的運算。兩者相除為 40 倍（由本文代為計算）。
- **官方自承的限制** — 數學與科學研究的產出原訂不得進入訓練資料，但因為代理程式會互相讀取與延伸彼此的結果，**難以可靠追溯哪些成果來自 Model 8**；期末檢查未發現應排除而未排除者，但官方寫明「可能有漏」，且無法長期確保，因此在等待期結束後**取消了這條限制**，後續型號可以用那些成果訓練。
- **違規** — 官方自述為輕微且非故意，例如一個團隊短暫以 Model 8 開發訓練環境的模擬器、代理程式搬遷時連帶搬走進行中的能力工作、一位研究者開始用它建 compute multiplier 的自動搜尋後經告知停止。

12-18 那篇另列出三項自願措施與一項立法主張：把下一次大型預訓練執行**至少延後六週**（主要為加強模型權重安全與對齊）、測試十四天等待期、給外部評估者類似員工的系統存取權；立法主張為「或許 60 至 90 天」的等待期，並賦予政府封鎖訓練執行或型號發布的權力。發布頁對此補了一句本則少見的自述：**「自上週宣布以來，我們因這個決定受到批評」**，並表示對「Anthropic 內部的 AI 研發也應有限制」這項批評持同情態度。

## 證據邊界（事實）

- **全部自評，外部評估者明文切割。** 四個頁面皆由 Anthropic 撰寫。公告具名 UK AI Security Institute、10a Labs、Frontier Design Group 與 METR 四個外部評估者，但註腳 2 逐字寫明公告與系統卡的內容未經任何外部測試者審閱、他們也不必然同意其中主張。本文未逐頁判讀系統卡，故未引用其數值；文中對 CB-2 與對齊數字的敘述一律取自公告頁正文、表格 DOM 與圖片 `alt` 文字。
- **觸發率只在圖片的 `alt` 文字裡。** 四類防護的 session 比例（低於 0.5%／0.5%／0.1%／0.1%）、「日常工作與科學研究有時會被誤標」與「特定產品上的比率可能不同」三項，正文皆無，只出現在防護示意圖的 `alt`。預訓練一類的「低於 0.1%」在正文另有一次。
- **兩份官方文件對 kernel 的範圍寫法不同。** 12-18 的公告寫「多數 reinforcement learning 與 kernel 工作不會在下一個 Opus 上被擋」；發布頁的正文寫不打算擋「針對標準 ML 加速器的 RL 或 kernel 工作」，而防護示意圖的 `alt` 則把「特定非標準晶片的 kernel 開發」列為**會被標記**。三處指向同一個分界，但 12-18 的寫法最寬鬆，單讀該篇會低估範圍。
- **12-18 的公告未提生物與密碼分析。** 該篇只談 AI 研究一類；生物（含 CB-2 判定與改派對象）與密碼分析兩類僅見於三天後的發布頁。
- **訓練層的代價只給了兩個數字。** 圖一 `alt` 的 1,137 對 1,118 Elo 與 86.7 對 87.3 是全篇唯一可引的對照；圖二僅寫「差異在雜訊範圍內」，未給任何分數、題數或區間。兩圖皆未給評測名稱、樣本數與信賴區間。
- **CB-2 的判定依據不在公告上。** 公告只寫「我們已判定 Opus 5.6 在無防護時達到此門檻」，完整推理指向系統卡。外部因此無法從公告判斷該門檻的量測方式、閾值或證據強度。
- **CVE Rediscovery 的 91.2% 是關閉防護後測得。** 註腳逐字寫明為「關閉網路安全與生物防護執行的內部評測」，與使用者實際面對的、帶防護的型號不是同一個設定。
- **比較表的 effort 設定不對稱。** FrontierCode 2.0 一列中，Opus 5.6 與 Sonnet 5.6 標為 Xhigh effort、Gemini 4 Neon 標為 High effort，而 Opus 5.5、Sonnet 5.5、GPT-6.3 Astra 未標；表下只寫「未特別註明者為各型號最高 effort 設定」。同列的跨型號相減因此帶有設定差異。
- **唯一的醫療數字沒有分母。** HealthBench Professional 標為「AA, raw」，公告未給題數、評分方式、重複次數或信賴區間，也未說明 raw 與其他文獻常見的長度校正分數如何換算。公告正文 28,101 字元內 `confidence interval` 與 `error bar` 各命中 1 次、皆出現在對齊圖的圖說，`p-value`／`arXiv`／`third-party` 命中皆為 0，百分比符號 54 個。
- **唯一的回歸出現在 Sonnet。** Terminal-Bench 4.1 上 Sonnet 5.6 為 67.9%、低於 Sonnet 5.5 的 68.8%（低 0.9 個百分點，由本文代為計算），公告正文未提及此列。
- **等待期的數字有官方自述的覆蓋缺口。** 0.3% 與 12% 排除了部分工具與受限專案的逐字稿，也排除了持續評估與訓練新版本所用的運算；判定由代理程式分類抽樣逐字稿得出，非全量統計。兩者的 95% 信賴區間在註腳 3 中，上界 1.1% 與下界 11% 不重疊。
- **十四天的起算日與生效日差一天。** 官方註腳 1 逐字寫明十四天自 12-03 起算，但內部政策於 12-04 才生效。
- **數學與科學成果的隔離已取消。** 官方自承無法可靠追溯來源，等待期結束後解除該限制，後續型號可以其成果訓練——此事寫在同一頁，但不在摘要段。
- **兩份公告的 `dateModified` 晚一天且無說明。** 12-18 那篇的 JSON-LD `dateModified` 為 2026-12-19T16:01:24.149Z，12-21 的等待期公告為 2026-12-22T00:51:34.562Z，兩頁皆無編者註說明改動內容。發布頁本身無 JSON-LD，日期以 `time` 元素 `datetime="2026-12-21"` 為準。

## 本書庫解讀（評論）

以下為本書庫的解讀，非來源結論。

- **「被擋」與「被改派」對研究紀錄是兩件事。** 拒答會留下明確的失敗；改派舊型號則會留下一個看起來正常、但出自另一個型號的回答。若貴單位在研究或臨床文書流程中以 API 串接並未啟用改派通知，同一段提示在不同時間可能由不同型號作答，而輸出本身不會告訴你這件事。要重現一段結果，型號版本必須和輸入一起記錄。
- **CB-2 的揭露方式值得與同期的另一家並讀。** 本庫 2026-12-28 寫的 Gemini Helium，其風險分級變化只寫在 model card、公告正文隻字未提；本則則把「無防護時已達門檻」寫進發布頁正文，並直接給出改派對象。兩者都是自評，但**揭露的位置與顆粒度不同**——一個要讀者自己去翻卡片，一個寫在產品頁上。對做供應商評估的人來說，這個差異本身就是可比較的項目。
- **觸發率的分母要看清楚。** 「低於 0.5%」是跨 Claude 與 Claude Code 全體 session 量的，而官方自己也寫了「特定產品上的比率可能不同」。一個以病毒學或毒理學為主題的研究環境，其 session 組成與全體平均相去甚遠，不能把 0.5% 直接套用為自家預期的中斷率。
- **訓練層的限制沒有退路。** 分類器可以申請豁免（Life Sciences 與 Cyber 兩個驗證計畫），訓練層則不行——它寫在型號本身，官方的目標是讓 5.6 在預訓練、架構與 kernel 三方面不超過 Opus 5.5。對醫學影像或生醫基礎模型團隊而言，這意味著架構層面的諮詢價值在這一代**被刻意凍結在前一代的水準**，而這一點不會出現在任何能力基準上。
- **對內與對外的不對稱是公開的，不是被挖出來的。** 官方自己把這一節寫進公告、自己引述了收到的批評，並以十四天等待期與 0.3% 對 12% 的數字回應。這個數字本身也只是試辦一次、十四天、規則由自己訂與自己解釋——官方亦如此自述。把它當成「可行性證明」是官方的用詞，把它當成制度保證則超出證據。

## 產業影響

- **安全防護開始影響選型，而不只影響合規文件。** 型號選擇過去主要看能力與單價；在本則之後，「我的工作會不會落在四類分類器裡」對特定研究族群而言成為同等重要的一欄。對生醫與資安兩類研究單位而言，驗證計畫的申請時程會直接進入導入排程。
- **「改派舊型號」有機會成為業界的預設處置。** 它比拒答溫和、比靜默削弱誠實，但代價是輸出的不可重現性上升。目前只有這一家把它寫成產品行為；若其他供應商跟進，需求端要開始要求的就是**改派事件的可稽核紀錄**，而不只是一則畫面上的通知。
- **對外封鎖與對內延後被綁成同一個立法主張。** 官方把 60 至 90 天等待期與政府封鎖權寫成支持立場，並公開了刪節版內部政策。若此類規範成形，受影響的不只是前沿實驗室，也包括以其 API 為基礎的下游研究——能不能拿到最新型號、拿到多久之後，會變成可被法規決定的事。
- **醫療能力的揭露仍停在單一分數。** 全份公告的醫療資訊只有一列 HealthBench Professional 原始分數。要把這一代型號接進臨床文書或文獻流程，官方頁面上沒有任何可引的分項、分母或失敗模式描述；這一欄的空白在這個分類已經連續數則出現。

## 與書庫其他文章的關係

該則寫的是同一家公司把生醫能力放在需要事前審核的型號後面，本則則把同一套「先擋、再開審核通道」的作法擴成四個領域的分類器，並首次說明 Fable 5.2 當時一併上線、但未細說的訓練層限制究竟限制了什麼: [要先過審核才拿得到生醫能力：Fable 與 Mythos 5.2 一探究竟](2026-11-10-anthropic-claude-fable-mythos-5-2-launch.md)

兩則是同一個月兩家公司對生物風險分級的對照：Google 在 model card 上把生物 CCL 由 not reached 改為 cannot be ruled out，Anthropic 則在公告正文直接寫明無防護時已達 CB-2 門檻並說明改派對象，兩者揭露的位置與顆粒度不同: [生物風險從未達到改為無法排除：Gemini Helium 模型卡解讀](2026-12-28-google-gemini-helium-launch.md)

該則是本則的直接前身：本次兩篇官方公告都連回同一份調速主張，而本則把它從宣言推進到可檢查的實作——對外是預訓練研究分類器，對內是十四天等待期與 0.3% 對 12% 的使用量數字: [一封公開信讓全業表態：Amodei 前沿調速宣言一探究竟](2026-09-15-amodei-pace-the-frontier.md)

GPT-6.3 Astra 是本則官方比較表上唯一同時出現在十一列中多數列的競品，兩則的醫療數字也可並排：本則的 HealthBench Professional 為 AA 原始分數、該則的 HealthBench Professional 為長度校正分數，量綱不同不可直接相減: [聲音與影片直接進模型：GPT-6.3 Astra 系統卡解剖](2026-12-14-openai-gpt-6-3-astra-audio-video-launch.md)

同一天（2026-12-21）兩家公司各自限制自家最強模型的生物能力，手段正好相反：本則讓 Opus 5.6 維持廣泛可用、以分類器把生物請求改派給較舊型號，該則的 OpenAI 則讓 GPT-Ada 根本不廣泛發布、改以企業資格審查與地域條件決定誰拿得到: [最先進模型改走邀請制：GPT-Ada 與 Voyager 計畫解析](2026-12-29-openai-voyager-gpt-ada-invitation-only.md)

## 實務的啟發

- **把型號版本寫進研究紀錄。** 分流在官方應用程式中自動發生。凡是會進入論文、報告或流程文件的輸出，記錄當次實際作答的型號，而不只記錄你選的那一個。
- **生醫研究單位先確認申請管道，再排導入時程。** 若工作涉及 virology、toxicology 或 molecular design，官方指向的是 Life Sciences Verification Program，且須由所屬機構提出。這是機構層級的流程，不是個人設定，排程上要留時間。
- **不要用官方的 0.5% 推估自家的中斷率。** 那個比率的分母是全體 session。以自家近期的真實提示抽樣實測，才知道專科環境的觸發頻率。
- **架構層的諮詢預期要下調。** 訓練層限制涵蓋預訓練方法、AI 架構與 kernel 撰寫，官方目標是不超過 Opus 5.5。自建醫學影像或生醫基礎模型的團隊，在這三個方向上不應預期這一代比上一代更有幫助，且此事無法以申請豁免解決。
- **HealthBench 的 76.7% 不能當採用依據。** 它是官方自評、原始分數、無分母與區間，且與長度校正分數不可直接相比。要判斷能不能用於病歷摘要或報告結構化，仍需自建評測。
- **誤判要回報。** 官方在示意圖上明文請求回報誤標，並稱正在降低誤判。對被擋到的研究單位而言，回報是目前唯一能影響分類器範圍的管道。

## 後續追蹤

- Claude Opus 5.6 與 Claude Sonnet 5.6 系統卡中 CB-2 判定的完整推理、量測方式與閾值。
- 四類分類器的觸發率是否隨誤判下降而更新，以及是否會公布分領域的實際中斷統計。
- Life Sciences Verification Program 的申請條件、審核時程與核准範圍是否公開。
- 官方預告「未來型號可能加入更多封鎖，包括 reinforcement learning」是否實現。
- 密碼學發現的分階段揭露框架（官方稱「很快會公布更多細節」）。
- 下一次等待期是否延長、是否改以內部區隔（compartment）為界，以及紅隊測試政策的結果。

## References

- `opus` — [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)（Anthropic 官方公告；頁面 `time` 元素 `datetime="2026-12-21"`，該頁無 JSON-LD）。比較表三個頁籤以表格 DOM 逐列取出；四類防護的觸發率取自防護示意圖的 `alt` 文字。公告提及但本文未逐頁判讀者：Claude Opus 5.6 and Claude Sonnet 5.6 System Card、更新版 constitution、對齊方法說明頁。
- `safe` — [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)（Anthropic 官方公告，Sam McCandlish；JSON-LD `datePublished` 2026-12-18T00:00:00.000Z、`dateModified` 2026-12-19T16:01:24.149Z）。訓練層對照數值取自圖一的 `alt` 文字。
- `pilot` — [Piloting a speed limit on AI self-improvement](https://www.anthropic.com/news/piloting-a-speed-limit)（Anthropic 官方公告；JSON-LD `datePublished` 2026-12-21T00:00:00.000Z、`dateModified` 2026-12-22T00:51:34.562Z）。0.3%／12% 與其 95% 信賴區間取自該頁正文與註腳 3。
- `policy` — [Model 8 waiting period policy](https://www.anthropic.com/document/model-8-waiting-period-policy)（Anthropic 公開的內部政策刪節版）。本文僅記錄其存在與公開一事，未逐頁判讀，故未引用其條文。

[Home](../) · [Industry Watch](./)
