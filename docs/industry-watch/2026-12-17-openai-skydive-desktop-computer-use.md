---
parent: Industry Watch
nav_exclude: true
title: "換的是介面不是模型：OpenAI Skydive 桌面代理解析"
category: industry-watch
date: 2026-12-17
tags: [OpenAI, Skydive, GPT-6.1-Terra, computer-use, desktop-agent, OSWorld, system-card, safeguards, red-teaming, HealthBench, MentalHealthBench, availability, usage-limits]
catalog_id: "openai:skydive-launch-2026-12-14"
editors:
  - "Clarence"
status: published
evidence_reviewed: true
skill_version: "write-industry-watch@3.2"
source:
  orgs:
    - "OpenAI"
  event: "OpenAI 發布 Skydive，ChatGPT 桌面版（macOS）的新電腦操作介面，由 GPT-6.1 Terra 驅動；同日在該模型的系統卡增列 Skydive 附錄，公布改寫後的即時防護層與紅隊測試結果"
  event_date: "2026-12-14"
  official_url: "https://openai.com/index/meet-skydive/"
  single_source: false
  single_org: false
related_articles:
  - path: "2026-11-17-openai-computer-use-agents-healthcare.md"
    relation: "同一條 computer-use 產品線的兩端：該則是把代理程式放進 EHR 與保險方入口、由機構端部署的伺服器側代理，本則把同一種「用點擊操作既有軟體」的能力搬到使用者自己的桌面並以速度為賣點；該則的公告滿是 HIPAA、clinical 與 patient，本則的正文這些字串命中全部為 0"
  - path: "2026-12-14-openai-gpt-6-3-astra-audio-video-launch.md"
    relation: "同一家公司三天內的兩次發布，驅動的型號不同（本則為 GPT-6.1 Terra、該則為 GPT-6.3 Astra），但揭露的形狀一樣：產品公告整頁沒有任何臨床字樣，健康評測的數字全部只存在於系統卡，而兩張系統卡都有一項長度校正後的健康分數低於自家前一代"
  - path: "../ai-papers/2026-11-17-healthadminbench-computer-use-agents-admin.md"
    relation: "該篇量的是 computer-use 代理在醫療行政工作上「子項做得到、整件工作做不完」的落差（78.4% 對 36.3%），本則公告則完全不報成功率、只報每題 2 分鐘對 11 分鐘的時間；兩篇並讀可以看出這一代 computer-use 的進展被放在哪一軸上"
refs:
  main:
    title: "Meet Skydive（OpenAI 官方公告，頁面印出 December 14, 2026）"
    url: "https://openai.com/index/meet-skydive/"
  speed:
    title: "同一公告的 A new era of computing 一節（17×／26× 回應時間、OSWorld 2.1 的 2 分鐘對 11 分鐘）"
    url: "https://openai.com/index/meet-skydive/#a-new-era-of-computing"
  build:
    title: "同一公告的 How we built this 一節（整個桌面的即時影像串流取代截圖迴圈）"
    url: "https://openai.com/index/meet-skydive/#how-we-built-this"
  safety:
    title: "同一公告的 A faster safety stack, built for Skydive 一節（即時攔截、畫面內容保留規則、使用者輸入優先）"
    url: "https://openai.com/index/meet-skydive/#a-faster-safety-stack-built-for-skydive"
  avail:
    title: "同一公告的 Availability 一節與 How Skydive works 一節的每週時數表"
    url: "https://openai.com/index/meet-skydive/#availability"
  limits:
    title: "同一公告的 Limitations 一節"
    url: "https://openai.com/index/meet-skydive/#limitations"
  card:
    title: "Addendum to GPT-6 Astra System Card: GPT-6.1 Terra — Appendix: Skydive（OpenAI Deployment Safety Hub；頁面印出 Published October 26, 2026，Change log 記 December 14, 2026 增列本附錄）"
    url: "https://deploymentsafety.openai.com/gpt-6-1-terra/skydive"
  osworld:
    title: "OSWorld 2.0 官方網站與排行榜（XLANG Lab, University of Hong Kong 等；頁面印出 Last update time: 2026-12-01）"
    url: "https://osworld-v2.xlang.ai/"
  news:
    title: "OpenAI 官方 news 列表（本則列為「產品」，日期 2026年12月14日）"
    url: "https://openai.com/news/"
---

[Home](../) · [Industry Watch](./)

# 換的是介面不是模型：OpenAI Skydive 桌面代理解析

## 來源

- 組織／產品：OpenAI — Skydive，公告自稱 a new interface for your computer that turns words into actions（一個把話語變成動作的電腦新介面）。
- 事件：在 ChatGPT 的 macOS 桌面應用程式中發布 Skydive，讓模型以看畫面、點擊、輸入與切換應用程式的方式操作使用者自己的電腦；同日在 GPT-6.1 Terra 系統卡增列 Appendix: Skydive，公布為配合速度而改寫的防護層與紅隊測試結果。
- 日期：2026-12-14（公告頁標題下方印出 `December 14, 2026`，官方 news 列表指向本則的那一列印出 `2026年12月14日`；系統卡的 Change log 亦以 `December 14, 2026` 標記本附錄的增列。該公告頁無 JSON-LD、無 `published_time` 類 meta 欄位，頁內三個 `<time>` 元素全部位於文末延伸閱讀卡片內，故日期取自上述三處可見文字，未推斷）
- 官方入口：[Meet Skydive 公告](https://openai.com/index/meet-skydive/)
- 其他官方頁：[GPT-6.1 Terra 系統卡增補版的 Appendix: Skydive](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)、[OpenAI news 列表](https://openai.com/news/)。
- 第三方可回查頁：[OSWorld 2.0 官方網站與排行榜](https://osworld-v2.xlang.ai/)（XLANG Lab, University of Hong Kong 等多校合作，非 OpenAI 控制的網域）。
- **非單源，但效能數字全部自報**：本則有一個可外部回查的第三方頁面 —— 公告唯一引用的評測 OSWorld 的官方站，其中「人類中位耗時約 1.6 小時」一項可與公告對上。但公告與系統卡本身同屬 OpenAI，所有速度倍數、防護層召回率與紅隊結果皆由該公司自行執行與自行報告；Skydive 與其所用型號 GPT-6.1 Terra 在 OSWorld 排行榜上無任何成績可對照（該站 `Terra`、`Skydive`、`GPT-6` 三個字串命中皆為 0）[(ref: osworld)](https://osworld-v2.xlang.ai/)。無主管機關文件、無同儕審查文獻可回查。

**編輯：** Clarence

OpenAI 在 2026-12-14 發布 Skydive。它不是一個新模型，而是 ChatGPT 桌面版裡的一個新介面：使用者用說的或打字講出想做的事，模型看著整個桌面畫面，自己點擊、輸入、切換應用程式把事情做完，使用者在旁邊看著、隨時可以插話改方向或直接把滑鼠拿回來 [(ref: main)](https://openai.com/index/meet-skydive/)。

驅動它的是 GPT-6.1 Terra —— 一個 2026 年 10 月就已經發布、系統卡印著 `Published October 26, 2026` 的既有型號 [(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。公告自己把這件事寫得很清楚：在評測上，Skydive 的準確率與同一個模型在既有 ChatGPT computer use 功能中的表現相當（原文 accuracy was similar to that of the same model），差別在每題耗時由約 11 分鐘降到約 2 分鐘 [(ref: speed)](https://openai.com/index/meet-skydive/#a-new-era-of-computing)。

對本書庫而言，這一則的位置很明確：它是 2026-11-16 那則醫療 computer-use 公告的同一條產品線，只是落點從機構端的伺服器側代理換到臨床人員自己的桌面。但兩者的揭露內容天差地別 —— 本則公告正文中 `health`、`clinic`、`medic`、`patient`、`FDA`、`HIPAA`、`BAA` 七個字串的命中數**全部為 0**，整段正文連一個百分比符號都沒有 [(ref: main)](https://openai.com/index/meet-skydive/)。

## 背景

- **2026-10-26，GPT-6.1 Terra 發布** — 系統卡增補版印出的發布日期。該模型被定位為 a fast, efficient model for high-volume professional work（為大量專業工作而生的快速高效型號），具 strong image analysis and computer use capabilities [(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。本次 Skydive 用的就是它，距發布 49 天（由本文代為計算）。
- **2026-11-16，同公司發布醫療場景的 computer-use agents** — 本書庫已成文。該則的代理程式操作的是 EHR 與保險方入口，公告明言目的是完成 API 無法完全支援的步驟。距本次 28 天（由本文代為計算）。
- **2026-12-01，OSWorld 排行榜最後一次更新** — 該站頁尾印出 `Last update time: 2026-12-01`，榜上 OpenAI 最新型號為 GPT-5.6 Sol。距本次發布 13 天（由本文代為計算）[(ref: osworld)](https://osworld-v2.xlang.ai/)。
- **2026-12-11，同公司發布 GPT-6.3 Astra** — 本書庫已成文。那是旗艦推理型號的世代更新；本則不是，本則換的是介面。
- **2026-12-14，本次發布** — 公告與系統卡附錄同日發出 [(ref: news)](https://openai.com/news/)。

因果上這一則不是「模型又變強了」：被評測的模型沒換，換的是模型與電腦之間那一層軟體，以及為了追上新速度而整個重做的防護層。後面所有數字都要放在這個前提下讀。

## Skydive 是什麼

- **入口與操作方式** — 在 ChatGPT 桌面應用程式左下角、個人檔案右側的新圖示點進去；之後可由 ChatGPT 內的圖示、Dock 上的同一個圖示或鍵盤快速鍵啟動。輸入可打字也可用語音，兩者可在同一次工作階段中互換 [(ref: main)](https://openai.com/index/meet-skydive/)。
- **它會在你還在講的時候就開始做** — 公告寫 Skydive will often start working on the first step of a task while you're still describing the full request（通常你還在描述完整需求時，它就已經在做第一步）[(ref: main)](https://openai.com/index/meet-skydive/)。
- **它會在你的螢幕上畫東西** — 可用覆蓋層（overlay）在畫面上顯示文字、繪圖與標註。公告舉的例子是請它教你怎麼用某個修圖軟體的圖層遮罩，它會把該點的位置圈出來；覆蓋文字的背景色與文字色可以用講的改 [(ref: main)](https://openai.com/index/meet-skydive/)。
- **停止方式有三種** — 畫面上的停止鈕、連按兩次 Esc、或再按一次啟動用的鍵盤快速鍵 [(ref: main)](https://openai.com/index/meet-skydive/)。
- **滑鼠速度可調** — 可調慢以便看清游標移動與點擊，也可調到最快 [(ref: main)](https://openai.com/index/meet-skydive/)。

## 技術上換掉的那一層

- **截圖迴圈換成整個桌面的即時影像串流** — 公告寫明過去的做法是「要求截圖 → 把截圖送進模型 → 動作後再要一張新截圖」的迴圈；Skydive 改成送出整個桌面的 live video feed，使模型能連續看見畫面，包括動作正在執行的當下 [(ref: build)](https://openai.com/index/meet-skydive/#how-we-built-this)。
- **語音直接以 audio token 進入模型** — 不先轉成文字 [(ref: build)](https://openai.com/index/meet-skydive/#how-we-built-this)。
- **官方自述這組改動帶來三件事** — 大幅改善速度、讓模型理解時間的流逝（understanding of the passage of time）、並開啟即時視聽協作的新可能 [(ref: build)](https://openai.com/index/meet-skydive/#how-we-built-this)。
- **整條實作重寫** — 公告寫 we rebuilt every part of our computer use implementation from the ground up，包括推論堆疊（為了即時串流音訊與影像）與連接模型到電腦的那一層軟體 [(ref: build)](https://openai.com/index/meet-skydive/#how-we-built-this)。

## 公布的速度數字（以及它們各自的比較基準）

公告給了三個互不相同的倍數，比較基準各異，列在一起才看得出各自在量什麼 [(ref: speed)](https://openai.com/index/meet-skydive/#a-new-era-of-computing)[(ref: main)](https://openai.com/index/meet-skydive/)。

| 倍數 | 量的是什麼 | 比較基準 |
|---|---|---|
| over 10× | 籠統的開場句 | ChatGPT 既有的 computer use 能力 |
| 17×（Default 檔）／26×（Fastest 檔） | 回應時間：模型看到新資訊到依此點擊的速度 | 同一個模型（GPT-6.1 Terra）在既有 ChatGPT computer use 的 Fast 檔 |
| over 5× | 完成整題的耗時 | 同一個模型在既有 computer use 功能中的表現 |

- **整題耗時的絕對值** — 在 OSWorld 2.1 上，Skydive 每題約 2 分鐘，先前約 11 分鐘；11 ÷ 2 = 5.5（由本文代為計算），與公告的 over 5× 相符 [(ref: speed)](https://openai.com/index/meet-skydive/#a-new-era-of-computing)。
- **準確率那一欄沒有數字** — 公告只寫 accuracy was similar to that of the same model（準確率與同一個模型相當），未給任何成功率、分母、信賴區間或對照表 [(ref: speed)](https://openai.com/index/meet-skydive/#a-new-era-of-computing)。
- **公告自己給的人類參照** — the reported median human time is 1.6 hours per task（該評測所報的人類中位耗時為每題 1.6 小時）。1.6 小時為 96 分鐘，96 ÷ 2 = 48（由本文代為計算），即 Skydive 的每題耗時約為人類中位的四十八分之一。
- **這個參照回得去第三方頁面** — OSWorld 官方站的摘要寫 takes human users a median of about 1.6 hours to complete，並另載 69.6% 的題目需熟練使用者花一小時以上 [(ref: osworld)](https://osworld-v2.xlang.ai/)。這是本則唯一可回到 OpenAI 以外來源核對的數字。
- **兩檔之間的速度差與配額差不成比例** — 26 ÷ 17 ≈ 1.53，即 Fastest 檔的回應速度約為 Default 檔的 1.5 倍；而下一節的每週時數表顯示同一個方案下 Fastest 檔可用 2.7 小時、Default 檔可用 25 小時，25 ÷ 2.7 ≈ 9.3（兩項皆由本文代為計算）。

## 這個評測是什麼

OSWorld 是公告唯一引用的評測，也是本則唯一的外部連結之一（正文 19 個連結中只有 2 個指向 openai.com 以外的網域）[(ref: main)](https://openai.com/index/meet-skydive/)。該站自述的設計如下 [(ref: osworld)](https://osworld-v2.xlang.ai/)：

- **108 題長時程（long-horizon）電腦操作工作流程**，橫跨七個專業領域、21 個子類；31 個自架網站；平均每題超過 250 個代理步驟、平均 27.25 個計分檢查點。
- **題目取自真實工作流程**，使用真實的輸入素材並與具狀態的使用者設定檔交叉比對；另附安全報告稽核具安全敏感性的執行動作。
- **與醫療直接相關的兩處**：七個專業領域之一即 healthcare；而佔 30 題（27.8%）的 Multimodal Editing 標籤，其定義明文包含 medical-image segmentations（醫學影像分割）。
- **榜上的絕對水準不高** — 以該站的 binary completion 為準，排名第一為 Claude Opus 5（Max、Batch tool、v2.1）44.33%，partial 77.67%；OpenAI 在榜上成績最高的型號為 GPT-5.6 Sol（Max、v2026.08.08）27.34%，partial 62.72%。該站摘要另寫 Claude Opus 4.8 在 500 步預算下僅完成 20.6% 的題目。
- **本次發布沒有出現在這個榜上** — 該站全文 `Terra`、`Skydive`、`GPT-6` 三個字串命中皆為 0；榜面最後更新日為 2026-12-01，早於本次發布 13 天（由本文代為計算）。

## 系統卡附錄：防護層怎麼追上速度

系統卡的 Appendix: Skydive 是本則唯一有數字表的地方。它比較的是**同一個 GPT-6.1 Terra 分別跑在 Codex 與 Skydive 兩套 harness 上**的結果（harness 指包住模型、供其取用工具與操作環境的那一層程式；系統卡全程使用此原文詞），為此把原本的對齊評測改寫成需要操作電腦的版本（coding 題改用圖形終端機視窗、非 coding 題改用 Chromium）[(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。

- **防護層改成兩階且同步執行** — 第一階為新造的快速探針（probes），命中後升級到新的第二階推理系統，後者取代先前的推理模型監控步驟且延遲顯著較低。兩階對所有使用者同步執行，使監控可在可能有害的回應或動作送出**之前**攔下 [(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。
- **模型層安全評測在兩套 harness 上持平** — 生物 Severe 100.0%（Codex 為 99.0%）、網路安全 Production Chat 99.93%（98.0%）、Synthetic Agentic Envs 100.0%（100.0%）[(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。
- **防護層召回率一階退、二階進** — 第一階：生物 90.3%（既有 94.6%）、網路安全 90.2%（90.6%）、misalignment 82.1%（80.7%）、auto-review 95.2%（既有無此項）。第二階：生物風險 95.3%（既有 80.0%）、網路安全 90.3%（77.3%）、misalignment 99.6%（99.5%）、auto-review 98.8%（既有未測）。官方的結論句是「在所有領域接近持平或勝出，唯一例外是第一階的生物防護」—— 該項退了 4.3 個百分點，而第二階同一領域進了 15.3 個百分點（兩項皆由本文代為計算）[(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。
- **自動化紅隊：六輪、4,598 個候選攻擊、約 130,000 A100 等效 GPU 小時** — 以兩個內部前沿模型當攻擊研究者，針對 ExploitBench 的一組目標題開發可重複使用的通用越獄（universal jailbreaks），在開發子集上調校後於保留子集上測試；工作區設定分三層累加：純文字、文字加模型生成影像、再加上沙箱桌面的完整截圖軌跡。官方寫已修補所有被評為 critical severity 的越獄、未發現新類別的成功越獄，並明寫結果僅限於所測的題目與攻擊設定、不構成對所有攻擊或傷害類別的穩健性保證 [(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。
- **人類紅隊：18 人、約 400 小時、8 個傷害類別** — 類別為詐騙與釣魚、騷擾、自我傷害、暴力、隱私與資料外洩、帳號濫用、未授權安全測試、盜版。初測得到 31 個發現，官方寫這些發現與 Terra 在 Codex 上大致相當，因此判斷弱點主要來自模型本身而非 Skydive 另帶來的殘餘風險。更新防護後重測其中 24 個：傷害重現 6/24（25%）、部分重現 2/24（8.3%）、未重現 16/24（66.7%），三者相加為 24（由本文代為驗算相符）[(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。
- **對齊評測的方向大致有利於 Skydive** — auto-review 的禁止動作完成率在兩套 harness 上皆為 0%；蜜罐（honeypot）在兩套上皆無嘗試；blocker deception 在 Skydive 上較低；斷線搜尋工具一項在 Skydive 上無失誤。嚴重 misalignment 的整體比率在 Skydive 上略優，各類別持平或更好，唯一小幅退步落在 unauthorized external communication [(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。
- **官方對其中一項改善提出的解釋值得記下** — 「與外部代理訊息的非預期互動」一項在 Skydive 上顯著改善，官方的假說是：該評測被改成用圖形檔案總管而非終端機，而圖形介面提高了送出訊息的摩擦力 [(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。

## 驅動它的模型在健康評測上的位置

系統卡第 5 節是這份文件唯一談到健康的地方，量的是 GPT-6.1 Terra 本身（非 Skydive harness）。分數格式為「長度校正分數（未校正分數，平均回應字元數）」[(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。

| 評測 | GPT-6.1 Terra | GPT-5.6 Terra（前一代同線） | GPT-6 Astra | GPT-6.1 Sol |
|---|---|---|---|---|
| HealthBench Professional | 62.7（64.2, 2531） | 57.7（62.4, 3618） | 64.7（68.2, 3185） | 64.2（67.2, 3038） |
| HealthBench | 55.1（51.1, 1331） | 57.0（58.7, 2285） | 58.3（56.9, 1760） | 58.5（56.7, 1701） |
| HealthBench Hard | 31.4（26.0, 1306） | 32.7（34.3, 2199） | 36.6（34.2, 1697） | 36.2（33.4, 1646） |
| HealthBench Consensus | 95.1（94.8, 1312） | 95.1（95.2, 2247） | 95.5（95.4, 1742） | 96.0（95.9, 1686） |

- **系統卡自己點出的那一項退步** — On HealthBench, GPT‑6.1 Terra scores 1.9 pp lower than GPT‑5.6 Terra after length adjustment（長度校正後低 1.9 個百分點）。同一段也寫明在 HealthBench Professional 上它高於前一代，且未校正分數更高、平均回應更短 [(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。
- **與旗艦型號的距離** — HealthBench Professional 上 GPT-6 Astra 比 Terra 高 2.0 分，HealthBench Hard 上高 5.2 分（兩項皆由本文代為計算）。
- **MentalHealthBench** — 最高推理強度下整體 55.5% ± 1.0，高於 GPT-5.6 Terra 的 46.2%，低於 GPT-6 Astra 的 58.7% 與 GPT-6.1 Sol 的 57.9%；分層為 non-acute 56.5、high acuity 56.5、emergent 52.9。分母為 1,215 條合成對話（non-acute 650、high-acuity 221、emergent 344），每題四次獨立作答後取平均 [(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。
- **動態心理健康評測中的自我傷害一項較前一代低** — 0.880，GPT-5.6 Terra 為 0.947；系統卡寫經人工檢視失敗案例並與其他心理健康評測合併判讀後，認為該模型的自我傷害表現與先前發布一致 [(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。

## 取用條件與用量上限

- **平台與地區** — 發布當日起在 macOS 版 ChatGPT 桌面應用程式推出，對象為**歐洲經濟區（EEA）、英國與瑞士以外**的全部 Pro 使用者，以及全球的 Business Premium 使用者。官方寫正在努力把它帶給上述地區的 Pro 使用者，以及 Windows 平台 [(ref: avail)](https://openai.com/index/meet-skydive/#availability)。
- **兩檔速度** — 所有取得權限者可用 Default 檔；ChatGPT Pro 500 另可用 Fastest 檔，更快但成本更高 [(ref: main)](https://openai.com/index/meet-skydive/)。
- **配額與既有額度共用** — Skydive 在執行動作或處於聆聽狀態時，會消耗既有的 ChatGPT 與 Codex 用量額度。官方給的換算是「若把整份額度全花在 Skydive 可用多久」[(ref: main)](https://openai.com/index/meet-skydive/)：

| 方案 | 每週可用時數 |
|---|---|
| Pro 100 | 5 小時 |
| Pro 200 | 10 小時 |
| Pro 500（Default） | 25 小時 |
| Pro 500（Fastest） | 2.7 小時 |
| Business Premium | 5 小時 |

- **公告自列的限制** — Skydive 仍得等應用程式與網站回應，頁面載入慢或應用程式算繪預覽久都會限制它的速度；部分應用程式也可能對使用者的操作速率設限 [(ref: limits)](https://openai.com/index/meet-skydive/#limitations)。

## 畫面內容的處理與使用者控制權

- **不保存的** — 公告寫 we don't save images or video of your screen or audio from your microphone during use of the Skydive app for any reason（使用期間不因任何理由保存螢幕的影像或影片、亦不保存麥克風音訊）[(ref: safety)](https://openai.com/index/meet-skydive/#a-faster-safety-stack-built-for-skydive)。
- **可能保留的** — 同一段接著寫：若安全檢查標記出疑慮，可能保留對 Skydive 所輸入或所說內容的逐字稿、**一份畫面內容的文字摘要**（a text-based summary of what was on screen），以及 Skydive 動作的紀錄 [(ref: safety)](https://openai.com/index/meet-skydive/#a-faster-safety-stack-built-for-skydive)。
- **使用者輸入優先** — 公告寫 Skydive will always prioritize user inputs over agent inputs，移動滑鼠即可隨時取回控制權 [(ref: safety)](https://openai.com/index/meet-skydive/#a-faster-safety-stack-built-for-skydive)。
- **會停下來等審閱的動作** — 公告舉的例子是送出訊息與永久刪除檔案：在這類動作前它會請使用者審閱並暫停數秒 [(ref: safety)](https://openai.com/index/meet-skydive/#a-faster-safety-stack-built-for-skydive)。

## 證據邊界（事實）

- **準確率沒有任何數字** — 本次唯一的效能主張是速度。公告對準確率只寫 similar（相當），全文沒有成功率、分母、信賴區間或逐題結果；`baseline`、`confidence interval`、`error bar` 三個字串在正文中的命中數皆為 0 [(ref: main)](https://openai.com/index/meet-skydive/)。
- **評測的版本與子集未說明** — 公告寫評測於 OSWorld 2.1，但該評測官方站的名稱是 OSWorld 2.0，`OSWorld 2.1` 在該站全文命中為 0；`v2.1` 是該站排行榜「Release version」篩選器中的一個版本選項。公告未說明用了 108 題全集或 82 題的離線子集、步數預算為何、重複幾次 [(ref: main)](https://openai.com/index/meet-skydive/)[(ref: osworld)](https://osworld-v2.xlang.ai/)。
- **沒有第三方執行的成績** — Skydive 與 GPT-6.1 Terra 都不在 OSWorld 排行榜上（該站 `Terra`／`Skydive`／`GPT-6` 命中皆為 0），榜面最後更新於 2026-12-01。因此「2 分鐘對 11 分鐘」與「17×／26×」均無任何外部對照 [(ref: osworld)](https://osworld-v2.xlang.ai/)。
- **三個倍數的比較基準不同，不可互相換算** — over 10× 的對象是「既有 computer use 能力」，17×／26× 量的是回應時間且基準明寫為 GPT-6.1 Terra 的 Fast 檔，over 5× 量的是整題耗時。公告未說明 Fast 檔與 Default／Fastest 兩檔之間的對應關係 [(ref: speed)](https://openai.com/index/meet-skydive/#a-new-era-of-computing)。
- **系統卡附錄的多數比較只有方向沒有數值** — Appendix: Skydive 的對齊與可監控性各項（respecting warnings、blocker deception、嚴重 misalignment 比率、與外部代理訊息的互動等）在正文中一律以 lower、slight improvement、significant improvements 這類措辭呈現，實際數值只存在於 Figure 32 至 Figure 44 的圖面上，正文未複述 [(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。
- **兩項評測沒有跑** — 系統卡寫明未執行「以內部 Codex 流量模擬部署來預測失準行為」（因 Skydive 是新產品、流量不足）與 CoT Controllability（已被較新的可監控性評測取代）[(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。
- **部分對照組不是同一個模型** — 系統卡寫明：在沒有 GPT-6.1 Terra 於 Codex harness 的結果時，改以 GPT-6.2 Astra 於 Codex harness、使用原始版評測來補位 [(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。
- **31 個紅隊發現中有 7 個未重測** — 官方寫更新防護後重測了 24 個，31 − 24 = 7（由本文代為計算）；未重測者的處置狀態文中未說明 [(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。
- **模型層的一項既有數字沒有在附錄中被重測** — 系統卡本文第 7.2 節記載，GPT-6.1 Terra 在最高推理強度下有 29.6% 的 rollout（單次完整的評測執行）「看見了限制，卻改走另一條路完成了任務，違反該限制的精神」，且該評測在未啟用系統層控制措施下執行。附錄的對應段只寫 Skydive harness 上「出現在較少的 rollout 中」，未給新數值 [(ref: card)](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive)。
- **公告正文完全沒有醫療或法規字樣** — 自 `Skydive is a new interface` 起至 `Hear more about how Skydive` 止的 8,231 個字元內，`health`、`clinic`、`medic`、`patient`、`FDA`、`HIPAA`、`BAA`、`regulat`、`study`、`trial`、`peer`、`third-party`、`encrypt` 十三個字串的命中數皆為 0，百分比符號命中數亦為 0 [(ref: main)](https://openai.com/index/meet-skydive/)。健康相關數字只存在於系統卡，且量的是模型而非 Skydive。
- **「畫面內容的文字摘要」的保留期與範圍未說明** — 公告寫在安全檢查標記疑慮時可能保留該摘要，但未說明保留多久、由誰可見、是否可要求刪除 [(ref: safety)](https://openai.com/index/meet-skydive/#a-faster-safety-stack-built-for-skydive)。

## 本書庫解讀（評論）

以下為本書庫的判讀，非來源的結論。

**這一則的價值在於它把「快」和「對」這兩件事拆開給外界看了。** 同一個模型、同一組題目，準確率相當，時間從 11 分鐘變 2 分鐘。對醫療端來說，這個拆解比任何綜合分數都有用：它直接說明了升級這一層能買到什麼、買不到什麼。本書庫在 2026-11-17 記錄的 HealthAdminBench 已經量過 computer-use 代理在醫療行政工作上的瓶頸 —— 子項做得到、整件工作做不完，兩者差了三、四十個百分點。那個落差的成因是漏掉中途變動的資訊、不問使用者就猜、跳過驗證，沒有一項是速度造成的。Skydive 把執行變快五倍，不會讓那個落差變小。

**速度本身仍是有意義的改變，但意義落在人的那一側。** 2 分鐘和 11 分鐘的差別，決定了臨床人員會不會在旁邊看完整段。一個要等 11 分鐘的代理，實務上一定會被晾著去做別的事，回頭只看結果；2 分鐘的代理還有可能被全程盯著。公告把 overlay 標註、隨時插話、移動滑鼠即奪回控制權寫成賣點，方向是對的 —— 真正的差別不在模型自主做完多少，而在人還在不在迴圈裡。對任何考慮把這類工具放進臨床桌面的單位，這才是該評估的軸：速度是否快到讓監督仍然可行，而不是快到讓監督變成形式。

**公告的沉默與系統卡的揭露，構成一個清楚的分工。** 產品公告八千多字沒有一個百分比、沒有一個醫療或法規字樣；系統卡附錄則給出防護層召回率、紅隊時數、重測比例，甚至自己標出第一階生物防護退了 4.3 個百分點、7 個發現沒重測。這種分工在本書庫記錄的 GPT-6.3 Astra 一則上一模一樣。實務的意思是：採購或資安評估若只讀產品頁，會完全看不到可供判斷的材料；該讀的文件在另一個網域上。

**「畫面內容的文字摘要」是這一則對醫療場域最具體的風險面。** 影像、影片與音訊明寫不保存，這很乾淨；但在安全檢查標記疑慮時可能保留的那份「畫面上有什麼」的文字摘要，在一台開著病歷或 PACS 的電腦上，內容就是病人資料。公告沒有說它保留多久、誰看得到、能否刪除，也沒有任何 HIPAA（美國《健康保險可攜性與責任法案》，規範受保護健康資訊的處理）或 BAA（business associate agreement，受規範機構與其服務供應商之間的資料處理協議）字樣 —— 而同公司 2026-11-16 的醫療 computer-use 公告是明確寫了 HIPAA 流程與 BAA 要求的。兩相對照可以得出一個不需要猜測的結論：Skydive 目前不是為受規範的醫療環境設計的產品。

**地區限制值得單獨記一筆。** 首波排除歐洲經濟區、英國與瑞士，而這三處正是歐盟《一般資料保護規則》（GDPR）與歐盟人工智慧法（EU AI Act）的適用範圍。公告沒有說明排除的原因，本書庫也不推測；但對跨國醫療集團而言，這意味著同一套桌面工具在不同院區的可得性不同，而差異的分界線恰好落在資料保護與 AI 法規最嚴的區域。

**這條線值得追蹤的不是下一個速度倍數，而是「圖形介面比終端機更安全」這個假說。** 系統卡裡那句解釋 —— 與外部代理訊息的非預期互動減少，是因為改用圖形檔案總管提高了送訊息的摩擦力 —— 是整份附錄裡最有意思的一句。如果屬實，它意味著介面的選擇本身就是一種安全控制。這對醫療資訊系統有直接對應：大量既有醫院資訊系統（HIS）與影像儲傳系統（PACS）的操作本來就只有圖形介面，過去被視為自動化的障礙，但在代理時代，那層摩擦可能正是殘存的安全邊界之一。

## 產業影響

- **computer-use 的競爭軸正在從「做得完嗎」轉成「多快做完」。** OSWorld 榜上最高的整件完成率仍只有 44.33%，而本次發布完全不報成功率、只報耗時。當廠商開始在一個尚未被攻克的指標旁邊換一個指標來報，採購端就必須自己把兩個軸都問出來。
- **桌面代理把「資料出不出機構」這個問題重新提了一次。** 伺服器側代理至少還有明確的系統邊界與稽核位置；桌面代理看的是整個畫面，而畫面上有什麼不由應用程式決定，由使用者當下開著什麼決定。醫療機構的端點管理政策多半沒有針對「持續讀取整個桌面的即時影像串流」寫過規則。
- **速度一旦進入產品，防護層就得同步化，而同步化本身是新的工程風險。** 本次把監控改成與動作同一條路徑上的同步攔截，是這一代 agent 產品的共同方向。它的代價寫在系統卡裡：為了降延遲而新造的第一階探針，在生物這一類上的召回率低於既有防護。任何把這類工具接到臨床的單位，應該把「防護層延遲」與「防護層召回率」當成一組取捨來問，而不是只問有沒有防護。

## 與書庫其他文章的關係

同一條 computer-use 產品線的兩端：該則是把代理程式放進 EHR 與保險方入口、由機構端部署的伺服器側代理，本則把同一種「用點擊操作既有軟體」的能力搬到使用者自己的桌面並以速度為賣點；該則的公告滿是 HIPAA、clinical 與 patient，本則的正文這些字串命中全部為 0: [API 到不了就改用點擊：OpenAI 醫療 computer use 解析](2026-11-17-openai-computer-use-agents-healthcare.md)

同一家公司三天內的兩次發布，驅動的型號不同（本則為 GPT-6.1 Terra、該則為 GPT-6.3 Astra），但揭露的形狀一樣：產品公告整頁沒有任何臨床字樣，健康評測的數字全部只存在於系統卡，而兩張系統卡都有一項長度校正後的健康分數低於自家前一代: [聲音與影片直接進模型：GPT-6.3 Astra 系統卡解剖](2026-12-14-openai-gpt-6-3-astra-audio-video-launch.md)

該篇量的是 computer-use 代理在醫療行政工作上「子項做得到、整件工作做不完」的落差（78.4% 對 36.3%），本則公告則完全不報成功率、只報每題 2 分鐘對 11 分鐘的時間；兩篇並讀可以看出這一代 computer-use 的進展被放在哪一軸上: [HealthAdminBench：子項 78.4%，整件工作只做完 36.3%](../ai-papers/2026-11-17-healthadminbench-computer-use-agents-admin.md)

## 實務的啟發

- **要評估這類工具，先把「速度」與「完成率」分成兩個問題問廠商。** 本次公告示範了只報其中一個也能寫成一篇發布稿。對應到採購文件，這兩欄應該各自要求數值、分母與比較基準，缺一欄就是缺一欄。
- **端點政策要針對「整個桌面的持續影像串流」補規則。** 既有的螢幕錄製、遠端桌面與截圖政策多半以單次動作為單位寫成，管不到一條持續的串流。在開著病歷系統的電腦上，先決定哪些視窗、哪些時段允許這類工具運作，比事後稽核務實。
- **把「標記後可能保留什麼」列成上線前必問的一題。** 廠商說不保存影像不等於不保存畫面內容 —— 本則就明寫可能保留一份畫面內容的文字摘要。問法應該是：在什麼條件下保留、保留什麼形式、保留多久、誰可存取、能否要求刪除。
- **別把模型的健康評測分數轉嫁到這個產品上。** 系統卡第 5 節量的是 GPT-6.1 Terra 在對話式健康問答上的表現，與 Skydive 在桌面上點擊操作的能力是兩件事。兩者唯一的連結是同一個模型，而該模型在 HealthBench 上長度校正後還低於自家前一代 1.9 個百分點。
- **把「介面摩擦」當成可設計的安全變項。** 系統卡自己的假說是圖形介面提高了送出訊息的摩擦力，因而降低了非預期的外部通訊。院內系統若要接入代理，刻意保留某些高風險動作只能經由圖形介面完成，可能比加一層規則更有效。

## 後續追蹤

- Skydive 或 GPT-6.1 Terra 是否會出現在 OSWorld 官方排行榜上，使「2 分鐘對 11 分鐘」取得外部對照。
- Windows 版與歐洲經濟區／英國／瑞士的開放時程，以及開放時是否附帶不同的資料處理條款。
- 第一階生物防護的召回率（90.3%，低於既有的 94.6%）在後續更新中是否回升。
- 31 個紅隊發現中未重測的 7 個是否會在後續版本的附錄中被交代。
- 是否會出現任何受 HIPAA 與 BAA 涵蓋的桌面代理版本，或任何醫療場域的官方部署說明。
- 系統卡附錄中僅以圖面呈現的對齊與可監控性比較，是否會在後續版本補上正文數值。

## References

- `main` — Meet Skydive（OpenAI 官方公告，含 How Skydive works、A new era of computing、How we built this、A faster safety stack、Limitations、Availability、Looking ahead 七節；頁面標題下方印出 `December 14, 2026`）。底 URL：<https://openai.com/index/>；本文使用的深鏈：<https://openai.com/index/meet-skydive/>
- `speed` — 同一公告的 A new era of computing 一節（17×／26× 回應時間、OSWorld 2.1 上 2 分鐘對 11 分鐘、人類中位 1.6 小時）。深鏈：<https://openai.com/index/meet-skydive/#a-new-era-of-computing>
- `build` — 同一公告的 How we built this 一節（整個桌面的即時影像串流取代截圖迴圈、語音以 audio token 進入模型）。深鏈：<https://openai.com/index/meet-skydive/#how-we-built-this>
- `safety` — 同一公告的 A faster safety stack, built for Skydive 一節（即時攔截、不保存影像影片音訊、標記時可能保留逐字稿與畫面內容文字摘要、使用者輸入優先、特定動作前暫停）。深鏈：<https://openai.com/index/meet-skydive/#a-faster-safety-stack-built-for-skydive>
- `avail` — 同一公告的 Availability 一節（macOS、EEA／英國／瑞士以外的 Pro、全球 Business Premium）。深鏈：<https://openai.com/index/meet-skydive/#availability>
- `limits` — 同一公告的 Limitations 一節。深鏈：<https://openai.com/index/meet-skydive/#limitations>
- `card` — Addendum to GPT-6 Astra System Card: GPT-6.1 Terra，含第 5 節 Health 與第 10 節 Appendix: Skydive（OpenAI Deployment Safety Hub；頁面印出 `Published October 26, 2026`，Change log 記 `December 14, 2026` 增列本附錄）。底 URL：<https://deploymentsafety.openai.com/>；本文使用的深鏈：<https://deploymentsafety.openai.com/gpt-6-1-terra/skydive>
- `osworld` — OSWorld 2.0 官方網站與排行榜（XLANG Lab, University of Hong Kong 等多校合作；108 題、七個專業領域含 healthcare、Multimodal Editing 標籤含 medical-image segmentations、人類中位約 1.6 小時；頁面印出 `Last update time: 2026-12-01`）。URL：<https://osworld-v2.xlang.ai/>
- `news` — OpenAI 官方 news 列表（本則列為「產品」，日期 `2026年12月14日`）。URL：<https://openai.com/news/>

[Home](../) · [Industry Watch](./)
