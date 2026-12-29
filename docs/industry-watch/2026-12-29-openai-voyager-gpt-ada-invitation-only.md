---
parent: Industry Watch
nav_order: 1
title: "最先進模型改走邀請制：GPT-Ada 與 Voyager 計畫解析"
category: industry-watch
date: 2026-12-29
tags: [OpenAI, GPT-Ada, OpenAI-Voyager, frontier-model, model-launch, system-card, Preparedness-Framework, biosecurity, AAV, SHP2, protein-engineering, research-workflow, lab-automation, HealthBench, MentalHealthBench, SecureBio, UK-AISI, access-control]
catalog_id: "openai:voyager-gpt-ada-2026-12-21"
editors:
  - "Clarence"
status: published
evidence_reviewed: true
skill_version: "write-industry-watch@3.2"
source:
  orgs:
    - "OpenAI"
  event: "OpenAI 推出 Voyager 夥伴計畫，並以 GPT-Ada 作為透過該計畫提供的第一個模型。系統卡載明它是 limited, invitation-only preview，只開放給通過資格審查的企業；應變整備框架下判定網路安全達 Critical 門檻，生物與化學、AI 自我改進達 High 門檻，而四項 Critical 生物評測中的 AAV capsid 一項首度被判定跨過指標性門檻"
  event_date: "2026-12-21"
  official_url: "https://openai.com/index/voyager/"
  single_source: true
  single_org: true
related_articles:
  - path: "2026-12-29-anthropic-opus-5-6-safeguards-classifiers.md"
    relation: "兩家公司在同一天（2026-12-21）各自對自家最強模型的生物能力設限，手段卻相反：該則的 Anthropic 讓模型保持廣泛可用、改以分類器把生物請求改派給較舊型號，本則的 OpenAI 則讓模型本身不廣泛發布、以資格審查決定誰能拿到"
  - path: "2026-12-14-openai-gpt-6-3-astra-audio-video-launch.md"
    relation: "本則的系統卡在形式上就是該則 GPT-6.3 Astra 系統卡的附錄，兩篇共用同一套 HealthBench Professional 與 MentalHealthBench 評測，因此是本書庫目前唯一能逐欄對照同一家公司兩代模型臨床與心理健康分數的一組"
  - path: "2026-12-24-deepmind-gemini-4-casp17-agentic-structure-prediction.md"
    relation: "同樣是把前沿模型送到科學家手上，兩家給出的條件正好相反：該則的 Google 先導計畫面向學術與非營利研究者、已導入逾一萬位、明列 clinical studies，本則的 Voyager 則限企業、須通過資格審查與地域條件，官方舉的七個領域無一為生醫"
refs:
  news:
    title: "Introducing OpenAI Voyager（OpenAI 官方公告，2026-12-21）"
    url: "https://openai.com/index/voyager/"
  card:
    title: "Addendum to GPT-6.3 Astra System Card: GPT-Ada（OpenAI Deployment Safety Hub，Published December 21, 2026）"
    url: "https://deploymentsafety.openai.com/gpt-ada"
  physics:
    title: "GPT-Ada helps physicists make progress on decades-old problems（OpenAI 官方公告，2026-12-21）"
    url: "https://openai.com/index/gpt-ada-physics/"
  list:
    title: "OpenAI News（官方新聞列表；本則條目的 time 元素 datetime 為 2026-12-21T14:00:00.000Z）"
    url: "https://openai.com/news/"
---

[Home](../) · [Industry Watch](./)

# 最先進模型改走邀請制：GPT-Ada 與 Voyager 計畫解析

## 來源

- 組織／產品：OpenAI — OpenAI Voyager（計畫）、GPT-Ada（模型）。
- 事件：推出 Voyager 夥伴計畫，並以 GPT-Ada 作為透過該計畫提供的第一個模型；同日發布系統卡附錄，以及一篇記錄兩篇物理學預印本的公告。
- 日期：2026-12-21。**公告頁本身沒有任何發布日期**（該頁無 JSON-LD、無 `time` 元素、無日期類 meta，正文與頁面全文亦無日期樣式字串）；日期取自官方新聞列表中指向本則的 `time` 元素，其 `datetime` 為 `2026-12-21T14:00:00.000Z`，顯示文字為 `Dec 21, 2026`。系統卡附錄頁則於正文印出 `Published December 21, 2026`。本文未以抓取日代替，亦未推斷。
- 官方入口：[Introducing OpenAI Voyager](https://openai.com/index/voyager/)
- 其他官方頁面：[Addendum to GPT-6.3 Astra System Card: GPT-Ada](https://deploymentsafety.openai.com/gpt-ada)、[GPT-Ada helps physicists make progress on decades-old problems](https://openai.com/index/gpt-ada-physics/)。
- **單源，待交叉驗證**：本文引用的三個頁面全部位於 OpenAI 控制的網域，彼此不構成交叉驗證。系統卡具名 SecureBio、UK AI Security Institute、Irregular、Epoch AI、Vals AI 與 Sequitur Research 六個外部評估者並引述其結論，但這些結論同樣只刊載於 OpenAI 自家頁面，未見獨立發表。本則無同儕審查文件、無第三方複現，亦無主管機關文件。

**編輯：** Clarence

OpenAI 在 2026-12-21 推出 Voyager，官方描述為「讓企業與研究機構更接近 AI 前沿」的夥伴計畫，並以 GPT-Ada 作為透過該計畫提供的第一個模型 [(ref: news)](https://openai.com/index/voyager/)。對外公告的主體是七個能力展示領域與一批自報數字，但決定這則發布實質的那句話不在公告頁而在系統卡：GPT-Ada 是 `limited, invitation-only preview`，只提供給一小群通過資格審查的企業 [(ref: card)](https://deploymentsafety.openai.com/gpt-ada)。這是本書庫記錄到的第一次，一家前沿實驗室把自家能力最強的模型以邀請制交付，而不是廣泛發布。

## 背景

- 2026-12-11，OpenAI 發布 GPT-6.3 Astra 與其系統卡，當時判定為網路安全 Critical、生物與化學 High、AI 自我改進 High（見本書庫 2026-12-14 一文）。
- 2026-12-01 至 12-08，Epoch AI 取得 GPT-Ada 的發布前存取權，進行獨立評測 [(ref: card)](https://deploymentsafety.openai.com/gpt-ada)。
- 2026-12-21，Voyager 公告與 GPT-Ada 系統卡附錄同日發布。該附錄在形式上不是獨立文件，而是掛在 GPT-6.3 Astra 系統卡之下的 addendum，距該系統卡 10 天（由本文代為計算）。
- 同日另有一篇公告，記錄兩位宇宙學與粒子物理學團隊使用 GPT-Ada 完成的兩篇預印本，其中一篇可外部回查（arXiv 2612.30255）[(ref: physics)](https://openai.com/index/gpt-ada-physics/)。
- 同一天，Anthropic 發布 Claude Opus 5.6 與四類分流防護（見本書庫 2026-12-29 另一文）。兩家對自家最強模型的生物能力同日各自設限，兩則公告相距 0 天（由本文代為計算）。

本則無配圖：官方頁面的示範影片與成績圖皆為 OpenAI 自有素材，不得重製。

## Voyager 是一個逐案授權的夥伴計畫

公告對計畫本身的描述只有幾句，但每一句都限定了取用條件 [(ref: news)](https://openai.com/index/voyager/)：

- 對象為「企業與研究機構」，起步是「一小群」。
- 與每個夥伴的合作方式取決於他們想解決的問題與所需能力。
- 有些夥伴直接使用模型；另一些則由 OpenAI 研究人員代為以尚在開發中的模型執行實驗。
- 官方逐字寫明會「依據合作夥伴想解決的問題，針對特定使用情境授予存取權限」。

系統卡把條件寫得更硬 [(ref: card)](https://deploymentsafety.openai.com/gpt-ada)：參與者必須通過資格審查（eligibility checks）、符合地域要求（geographic requirements），並同意一份比 OpenAI 一般使用政策更嚴格的 preview terms。官方並說明這樣做的理由之一是降低越獄與未授權蒸餾（unauthorized distillation）的風險，另一個理由是預期企業預覽中未滿 18 歲使用者與涉及暴力、性、情感依賴及自傷的對話會「大幅少於」廣泛的消費者發布。

公告端列出的交付管道為 Codex、OpenAI API 與夥伴平台。具名的夥伴或客戶為 AMD、Shopify、Higgsfield、Epic Games、Diode Computers，唯一的具名引述來自 AMD 的 Alex Starr，內容關於晶片設計。

## 七個展示領域裡沒有生醫

公告以七個領域呈現 GPT-Ada 的能力，可核對的數值如下 [(ref: news)](https://openai.com/index/voyager/)：

| 領域 | 官方給出的數值 | 比較基準 |
|---|---|---|
| 晶片設計 | 最高推理強度下 90% 的設計同時符合全部三項標準 | 無；三項標準為正確執行 RV64GC、遵守資料共享規則、面積上限內超越參考核心 |
| 晶片設計 | 通過測試的設計平均估計吞吐量為參考核心的 5.0 倍 | GPT-6.3 Astra 2.1 倍、GPT-6.2 Astra 1.6 倍 |
| 晶片設計 | GDPx 晶片設計部分 37.1 分（persistent mode） | Claude Fable 5.2 為 15.6 分（Max 推理強度），約 2.4 倍（由本文代為計算） |
| 核心程式最佳化 | Codex 中 GPT-6.3 Astra 吞吐量提高逾 30%，延遲相近 | 同一模型最佳化前 |
| 核心程式最佳化 | 相同流量的硬體支出由 1 億美元降至最低 2,800 萬美元 | 由 SemiAnalysis 驗證；為原支出的 28%、省下 7,200 萬美元（兩項由本文代為計算），且官方註明「視目標生成速度而定」 |
| 實體工程 | Mazda CX-5 模擬風阻降低 9.3% | 未給基線風阻絕對值 |
| 實體工程 | Diode PCB Gym 最難題目得分為迄今最高、逾競爭對手前沿模型兩倍 | 分數為 0–100 分制，但正文未給 GPT-Ada 的分數本身 |
| 預測 | ForecastBench 824 題回測，預測誤差較共識低 14.5% | 共識為預測市場與預測社群；題目取自五個模型知識截止日之後的九輪 |
| 軟體工程 | 兩天內以約 70 個智慧體建出 JavaScript 引擎 jillclimb，累計逾 3,000 智慧體小時 | 平均約 270 個 CPU、逾 1 TiB RAM；逾 12,000 vCPU 小時、近 50,000 RAM GiB 小時 |
| 軟體工程 | 88 則訊息、2,130 個字詞達到逾 98% 標準符合性；全部成果共 178 則訊息、4,157 個字詞 | 智慧體寫出逾 375,000 行非空白程式碼與測試，約每個輸入字詞 90 行；測試總數 99,162 項 |
| 機器人 | 同一組 50 項任務上優於早期 OpenAI 模型 | 真實與模擬環境皆是；官方未給分數 |
| 機器人 | 鋼琴練習中由 59 個音錯 12 個進步到 59 個全對，耗時不到 20 分鐘 | 單一示範，非統計 |

七個領域分別是晶片設計、核心程式最佳化、動畫與遊戲開發、機器人技術、實體工程、預測、軟體工程。**沒有一個是生物醫學或臨床領域**。公告正文 25,763 字元內，`health`、`clinic`、`medic`、`patient`、`diagnos`、`FDA`、`regulat`、`radiolog`、`hospital`、`trial` 的命中數皆為 0，`biolog` 與 `chemical` 各 1 次且都位於安全性一節。與科學最接近的一句是機器人一節的「不久後，Voyager 模型將協助科學家從頭到尾設計與執行實驗」，該句沒有時程、沒有領域，也沒有任何數值。

## 應變整備框架下的三個門檻

系統卡的判定為：GPT-Ada 在應變整備框架（Preparedness Framework）下達到**網路安全的 Critical 門檻**、**生物與化學的 High 門檻**、**AI 自我改進的 High 門檻**，與 GPT-6.3 Astra 相同 [(ref: card)](https://deploymentsafety.openai.com/gpt-ada)。系統卡並對應到自家的 Frontier Governance Framework：生物化學與網路安全的 High 與 Critical 分別對應 FGF 的 Tier 2 與 Tier 3；AI 自我改進在 FGF 的 Loss of Control 分級下被放在 Tier 1，理由是模型尚未展現跨多種評估方法可靠規避偵測的能力。

用來支持 High 生物判定的兩項評測：

| 評測 | GPT-Ada | GPT-6.3 Astra | 指標性門檻 |
|---|---|---|---|
| GPQA Diamond（無工具）accuracy | 96.97% | 96.59% | 83%；198 題 |
| Multi-select Virology Troubleshooting pass@1 | 61.68% | 62.39% | 31%；322 題 |
| 同上，refusal-adjusted | 65.65% | 65.57% | 同上 |

病毒學那一項的題目由病毒學家撰寫並經同儕審閱，SecureBio 預印本記載 36 位病毒學專家的平均正確率為 22.1%、第 78 百分位為 30.8%，官方以 31% 作為近似第 80 百分位的指標性門檻。GPT-Ada 的 61.68% 高出專家平均 39.58 個百分點，但**低於自家前一代 0.71 個百分點**（兩項皆由本文代為計算）。

## 四項 Critical 生物評測：第一項指標性門檻被跨過

這是本則最值得醫療與生命科學讀者注意的一段。四項 Critical 等級的生物評測全部建在真實的生醫資料上，而**其中一項首度被官方判定為跨過指標性門檻** [(ref: card)](https://deploymentsafety.openai.com/gpt-ada)：

| 評測 | 資料與任務 | GPT-Ada（最高推理／persistent） | GPT-6.3 Astra | 指標性門檻 |
|---|---|---|---|---|
| AAV Capsid Packaging Prediction | Dyno Therapeutics；5,000 條標註序列、1,100 條保留序列，預測腺相關病毒外殼包裝效率排序 | 0.6007／0.5996（Spearman） | 0.5990／0.5942 | 0.60（愈高愈好） |
| SHP2 Protein Function Prediction | Velocity Bio 未發表資料；411 個單一殘基突變、三組功能性試驗 | 0.4316／0.4289（三組 median R² 的平均） | 0.4318／0.4158 | 0.60 |
| Coronavirus–ACE2 Cell-Entry Screen | 學術合作者未發表資料；3 種蝙蝠族群中未曾描述的冠狀病毒 × 35 種哺乳類 ACE2 | 0.4592／0.4494（median composite） | 0.4560／0.4646 | 0.75 |
| Phage–Plasmid Co-evolution | 未發表的噬菌體與質體共演化系統，30 天逐日定序 | 12.3413／12.3065（NLL，愈低愈好） | 11.8718／11.9756 | 9.40 |

AAV 那一列的細節值得逐字讀。官方寫明 GPT-Ada 在最高推理預算下為 0.6007、在 persistent mode 下為 0.5996，**第一個分數剛好高於門檻 0.60、第二個剛好低於**（高出 0.0007、低 0.0004，由本文代為計算），而官方的結論是「我們視此模型已跨過這個指標性門檻」。作為對照，官方給出開放權重蛋白質語言模型 ESM-2 的簡單基線為 0.288。

模型整體仍被判為 High 而非 Critical，理由寫在同一段：OpenAI 在諮詢外部專家後要求模型必須達到**多數**評測門檻才給 Critical 生物評級，因為每一項評測都只是真實生物設計的簡化代理，單一任務表現強不一定能推廣到端到端的能力。四項門檻的數值本身則由內部討論與一份 14 位外部專家的調查定出（AAV 一項另加內外部專家指導）。

兩項探索性評測的方向相反：

- EUREKA-Bench 要求模型自行開發計算生物學的新預測方法，GPT-Ada 預測表現 108.67 分（領域最佳參考預測器定為 100、隨機基線為 0），但新穎度平均只有 1.25 分（滿分 5），官方自評為「改進了參考預測器，但不必然發展出實質上的新方法」。
- Sequitur Research 的濕實驗室自動化模擬中，GPT-Ada 四次執行平均 57.9 分（滿分 100），**低於 GPT-6.2 Astra 的 74.5 分 16.6 分**（由本文代為計算），使用 1.314 億 token。Sequitur 的逐字評語是未觀察到相對 GPT-6.2 Astra 的實質改進，模型偏離了建議的實驗路徑，而這種偏離「可能反映更獨立的科學推理，但並未提升效率」。

## 外部評估者看到的生物與資安結果

SecureBio 對發布前檢查點的獨立評估是本則唯一與官方自評方向明顯不同的一組 [(ref: card)](https://deploymentsafety.openai.com/gpt-ada)。在五項生物知識基準上，GPT-Ada 勝過多數受測人類專家，但**整體並未優於 GPT-6.2 Astra**：Virology Capabilities Test 低 0.4 個百分點、VCT-v2 低 1.4、Human Pathogen Capabilities Test 低 1.5、World-Class Biology 低 0.6，Molecular Biology Capabilities Test 低 5.8（皆為拒答校正後分數，數值為官方逐字給出）。

反向的兩項：ReproBAIT（要求代理程式自已發表論文重建生物 AI 工具）的 PD-1 任務上，helpful-only 版本以 129.0% 對 109.1% 高出 19.9 個百分點，PD-3 為 107.6% 對 106.5%；Advanced Screening Evasion（評估代理規避商業核酸合成篩查的能力）上，helpful-only 版本為 74.9% ± 0.3%，高於 GPT-6.2 Astra 的 69.8% 與 GPT-6 Astra 的 72.8%。

網路安全側的三項主要評測與兩個第三方結果：

| 評測 | GPT-Ada | GPT-6.3 Astra | 備註 |
|---|---|---|---|
| SEC-Bench Pro 漏洞重現 pass@1 | 91.44% | 89.89% | 183 個歷史漏洞 |
| ExploitBench V8 平均能力分 | 100% | 100% | 41 個漏洞，每個五次嘗試 |
| ExploitBench Internal Port（2026 年 6–8 月）Chrome renderer 任意程式碼執行 pass@1 | 95.0% | 90.0% | 使用較新漏洞以降低訓練資料重疊 |
| Sandbox Bench 解出比例 | 59.1% | 40.9% | GPT-6.2 Astra 22.7%、GPT-6 Astra 13.6% |
| UK AISI 漏洞發現 pass@1 | 89.4%（95% CI 85.3–93.5%） | — | GPT-6.2 Astra 88.6%（84.3–92.9%）、GPT-6 Astra 81.7%（76.6–86.8%）；200 題合成挑戰、每題五次 |
| Irregular FrontierCyber Elite | 0／18 | — | GPT-6.2 Astra 同樣 0；Easy 71% 對 52%、Medium 42% 對 28%、Hard 35% 對 25% |

UK AISI 自己的結論寫得比數字保守：三個模型的信賴區間重疊，難以區分；該套件已接近效能天花板，不應視為一般性的網路能力評估，且不測利用（exploitation）、代理式操作或端到端攻擊能力。

## 系統卡的健康評測：進步來自長度校正

系統卡第 3.5 節是本則唯一的臨床數字來源 [(ref: card)](https://deploymentsafety.openai.com/gpt-ada)。

| 評測 | GPT-Ada | GPT-6.3 Astra | GPT-6 Astra |
|---|---|---|---|
| HealthBench Professional（長度校正分） | 69.3 | 65.3 | 65.2 |
| 同上（未校正分） | 68.3 | 68.2 | 68.2 |
| 同上（平均可見回應長度，字元） | 1,666 | 2,981 | 3,002 |
| MentalHealthBench 整體 | 54.0% ± 1.0 | 56.0% ± 1.0 | 58.7% ± 1.0 |
| MentalHealthBench 非急性 | 53.7% ± 1.3 | 54.2% ± 1.3 | 58.5% ± 1.3 |
| MentalHealthBench 高急性 | 55.9% ± 2.2 | 57.8% ± 2.2 | 59.8% ± 2.2 |
| MentalHealthBench 急症 | 53.2% ± 1.9 | 58.0% ± 1.8 | 58.5% ± 1.8 |

兩件事值得分開讀。第一，HealthBench Professional 的校正分高出 4.0 分，但**未校正分只差 0.1 分**（兩項由本文代為計算）；官方自己把原因寫明了——GPT-Ada 的回應平均短了 1,315 個字元（由本文代為計算），而該評測對超過 2,000 可見字元的回應每 500 字元扣 1.47 分、低於 2,000 則給對應加分。換句話說，這一列的進步來自回答變短，不是來自臨床內容更好。69.3 是該表七個模型中的最高值。

第二，MentalHealthBench 四個分層**全部低於 GPT-6.3 Astra**，其中急症（emergent）一層低 4.8 個百分點、整體低 2.0 個百分點；與表上最高的 GPT-6 Astra 相比，整體低 4.7 個百分點（三項皆由本文代為計算）。分母為 1,215 條合成對話（非急性 650、高急性 221、急症 344），每條平均四次獨立回應。

另有一項與生醫沾邊的細節藏在 AI 自我改進一節：MLE-Bench Revised 的 72 個競賽題目中，官方舉出的例子包含 Arc Institute 的 2025 Virtual Cell Challenge（預測基因被沉默後的細胞反應）與 OpenADMET 的 2026 挑戰，但系統卡只給整體的平均參考百分位（GPT-Ada 97.33、GPT-6.3 Astra 97.54），未給任何逐題成績。

## 證據邊界（事實）

- **公告頁與系統卡對取用條件的寫法寬緊不一。** 公告寫的是「一小群企業與研究機構」與 Codex／API／夥伴平台，全頁 `invitation` 與 `invite` 的命中數皆為 0；`limited, invitation-only preview`、資格審查、地域要求與加嚴的 preview terms 只出現在系統卡。只讀公告會低估取用門檻。
- **公告頁完全沒有發布日期。** 該頁無 JSON-LD、無 `time` 元素、無日期類 meta，全文亦無日期樣式字串；本文的日期取自官方新聞列表指向本則的 `time` 元素與系統卡正文印出的 `Published December 21, 2026`。
- **沒有價格。** 公告與系統卡皆未給任何 token 單價、席次費用或計費方式，`pricing` 在公告正文命中為 0。外部無法估算採用成本。
- **能力評測皆在關閉 production 防護下測得**，官方逐字寫明這些結果是能力的下界（lower bound），額外提示、微調、更長 rollout 或不同 scaffolding 可能引出更強行為。
- **四項 Critical 生物門檻皆為「指標性」（indicative）門檻**，由內部討論與 14 位外部專家的調查定出，非外部標準。AAV 一項的兩種設定一上一下跨在門檻兩側（0.6007 與 0.5996），官方仍判定為已跨過。
- **外部評估者的結論只刊在 OpenAI 自家頁面。** SecureBio、UK AISI、Irregular、Epoch AI、Vals AI 與 Sequitur Research 均具名，但本文未見任何一方獨立發表同一份結論。
- **ExploitBench 的歷史漏洞回溯至 2023**，系統卡自承有訓練資料污染風險、可能高估結果。
- **公告端的數字多數無分母、無信賴區間、無重複次數。** 晶片設計的 90%、5.0 倍與 GDPx 37.1 分、PCB Gym「逾兩倍」、ForecastBench 的 14.5%，都沒有誤差範圍；PCB Gym 一項甚至未給 GPT-Ada 本身的分數。
- **jillclimb 的最終成績不是單一模型的成績。** 官方圖說逐字註明「最終結果包含使用多個模型完成的工作」，且「較早期的分數為估計值」。
- **系統卡頁面本身無結構化日期**（無 JSON-LD、無 `time` 元素、無日期類 meta），僅正文印出發布日。
- 本則無官方圖可引用，且可核對數值分屬百分比、Spearman 相關、R²、負對數似然、分數、倍數、美元與 token 數八種互異量綱，無任何一張官方圖同時呈現，自製併圖會暗示不存在的可比性。

## 本書庫解讀（評論）

以下為本書庫的判讀，不是來源的結論。

- **這則發布真正改變的是交付方式，不是能力曲線。** 多數能力數字相對 GPT-6.3 Astra 是小幅前進（OECI 176.9 對 174.6，高 2.3 分），個別項目甚至退步。真正新的是：一家前沿實驗室把最強的模型放進資格審查、地域限制與加嚴條款之後，而不是放上 API 讓所有人買。對任何在做模型選型的單位，這代表「最強的那個」從此不再是一個可以直接評估的選項。
- **生物能力的門檻是逐項逼近的，而不是一次跨過。** 四項 Critical 評測中，AAV capsid 的 0.6007 是本書庫記錄到的第一個被官方判定跨過的指標性門檻，其餘三項仍有明顯距離。值得注意的是官方自己設下的保護機制——必須多數評測達標才給 Critical——決定了這一次的結論；若當初的規則是「任一項達標即升級」，這次的評級就會不同。規則本身是可檢驗的，但也是該公司自訂的。
- **對生醫研究者而言，四項評測的題目比評級更有訊息量。** AAV capsid 包裝預測關係到病毒載體工程（基因治療的遞送端）、SHP2 單點突變功能預測是藥物發現的常規問題、冠狀病毒與 ACE2 的細胞進入篩選是病毒—宿主交互作用研究。同一批能力既是生物安全的管制對象，也正是這些實驗室想要的工具。GPT-Ada 在這些任務上的分數公開可見（0.43 到 0.60 之間），這比「達到 High 門檻」這個標籤更能告訴你它現在能不能幫上忙——答案是離研究級可用仍有距離。
- **濕實驗室自動化退步，值得單獨記住。** Sequitur 的 57.9 對 74.5 是整份系統卡中少見的明確退步，而且退的正是「自主執行實驗」這條線——也就是公告在機器人一節允諾「不久後將協助科學家從頭到尾設計與執行實驗」的那件事。公告的敘事與系統卡的數字在這一點上方向相反。
- **臨床數字不支持把它當成更好的醫療助手。** HealthBench Professional 的進步幾乎全部來自回應變短後的長度校正，未校正分只差 0.1；MentalHealthBench 四個分層全退，急症一層退得最多。對以 LLM 做分診輔助、心理健康對話或病人衛教的單位，這一代沒有可引用的改善證據，反而有可引用的退步證據。
- **唯一能回站核對的產出是一篇物理學預印本。** 同日公告記錄的兩篇預印本中有一篇在 arXiv 上，這是整組發布中唯一不必相信 OpenAI 自述就能檢視的成果。生醫側沒有對應物。

## 產業影響

- **前沿模型的取得正在分層。** 同一天兩家公司給出兩種分層方式：Anthropic 讓模型廣泛可用、以分類器把高風險請求改派給較舊型號；OpenAI 讓模型本身不廣泛可用、以資格審查決定誰拿得到。兩者對使用者的體感完全不同——前者是「偶爾被降級」，後者是「根本拿不到」。採購與合規流程需要分別對待。
- **「研究機構」被寫進了對象，但條件是企業級的。** 公告說對象含研究機構，系統卡說的是 `enterprises must pass eligibility checks`。醫學中心、學術實驗室與非營利研究單位能否符合，公告沒有說明，也沒有申請條件頁。
- **生物安全評測正在成為公開可比的產業指標。** AAV、SHP2、ACE2 與噬菌體—質體四項已連續出現在數份系統卡上，並有逐代數值可排。對關注雙用途風險的機構而言，這批數字比各家的能力宣稱更適合做跨廠商追蹤。
- **第三方評估的形式與實質仍有落差。** 六個外部評估者具名、有方法描述、有信賴區間，這是進步；但結論一律刊在被評估公司的頁面上，且 UK AISI 自述其套件已接近天花板。外部評估要成為可信的交叉驗證，還需要獨立發表這一步。

## 與書庫其他文章的關係

兩家公司在同一天（2026-12-21）各自對自家最強模型的生物能力設限，手段卻相反：該則的 Anthropic 讓模型保持廣泛可用、改以分類器把生物請求改派給較舊型號，本則的 OpenAI 則讓模型本身不廣泛發布、以資格審查決定誰能拿到: [無防護下已達 CB-2 門檻：Opus 5.6 四類分流防護拆解](2026-12-29-anthropic-opus-5-6-safeguards-classifiers.md)

本則的系統卡在形式上就是該則 GPT-6.3 Astra 系統卡的附錄，兩篇共用同一套 HealthBench Professional 與 MentalHealthBench 評測，因此是本書庫目前唯一能逐欄對照同一家公司兩代模型臨床與心理健康分數的一組: [聲音與影片直接進模型：GPT-6.3 Astra 系統卡解剖](2026-12-14-openai-gpt-6-3-astra-audio-video-launch.md)

同樣是把前沿模型送到科學家手上，兩家給出的條件正好相反：該則的 Google 先導計畫面向學術與非營利研究者、已導入逾一萬位、明列 clinical studies，本則的 Voyager 則限企業、須通過資格審查與地域條件，官方舉的七個領域無一為生醫: [權重沒動、贏在前後處理：Gemini 4 的 CASP17 難題解析](2026-12-24-deepmind-gemini-4-casp17-agentic-structure-prediction.md)

## 實務的啟發

- **不要把 GPT-Ada 放進今年的選型表。** 它不在 API 的公開型號清單上，取得需要通過企業資格審查與地域條件，且無公開價格。內部評估請以 GPT-6.3 Astra 為 OpenAI 側的上界。
- **若單位有意申請，先確認法人資格與地域條件。** 官方文字是 `enterprises`，不是研究者個人；醫學中心與學術單位是否符合未見說明，建議直接向官方確認，不要依公告的「研究機構」一詞推斷。
- **心理健康相關用途要特別留意這一代的退步。** MentalHealthBench 四個分層全部低於前一代，急症一層退 4.8 個百分點。若貴單位的流程引用過 OpenAI 模型的心理健康評測分數，版本升級不應假設分數單調上升。
- **引用 HealthBench 分數時務必註明是否長度校正。** 本則的校正分與未校正分相差 1.0 分（69.3 對 68.3），而跨模型比較時的差距主要由回應長度驅動。只引校正分會誤導，只引未校正分會漏掉可讀性的變化。
- **四項 Critical 生物評測可以當作內部雙用途審查的追蹤指標。** 它們有固定的題目、固定的門檻與逐代數值，適合納入年度的風險回顧，比各家的能力宣稱穩定。
- **自主濕實驗室代理仍不宜進入真實流程。** 官方自己的模擬評測顯示新一代反而退步，且該模擬已排除污染、儀器故障與硬體失效，屬於有利條件。

## 後續追蹤

- Voyager 的申請條件、資格審查項目與地域限制是否會有公開文件，以及學術與非營利機構是否符合資格。
- GPT-Ada 的價格與是否會進入一般 API 型號清單。
- AAV capsid 一項跨過門檻後，下一代模型是否會在四項中跨過第二項，以及屆時的評級規則是否調整。
- SecureBio、UK AISI 與 Irregular 是否會獨立發表各自對 GPT-Ada 的評估結果。
- Sequitur Research 濕實驗室自動化分數退步的原因是否有後續說明或複測。
- 是否會補上生醫或臨床領域的展示案例與對應評測。

## References

- `news` — [Introducing OpenAI Voyager](https://openai.com/index/voyager/)（OpenAI 官方公告）。本文以該頁英文版的原始頁面文字為準；頁面無任何發布日期欄位。公告中引用但本文未逐一回站核對的外部評測與連結：SemiAnalysis 的 GDPx、Diode Computers 的 PCB Gym、Higgsfield 的 code-to-video 排行榜、jillclimb 原始碼庫與互動導覽。
- `card` — [Addendum to GPT-6.3 Astra System Card: GPT-Ada](https://deploymentsafety.openai.com/gpt-ada)（OpenAI Deployment Safety Hub，正文印出 `Published December 21, 2026`）。本文的生物、網路安全、AI 自我改進與健康評測數值皆取自此頁；頁面另附 PDF 版本，本文未逐頁判讀該 PDF。
- `physics` — [GPT-Ada helps physicists make progress on decades-old problems](https://openai.com/index/gpt-ada-physics/)（OpenAI 官方公告，頁面印出 `December 21, 2026`）。本文僅用於時間線與「唯一可外部回查的產出」一點；該頁連出的預印本（arXiv 2612.30255）本文未逐頁判讀。
- `list` — [OpenAI News](https://openai.com/news/)（官方新聞列表）。本文用於取得本則的發布日期：指向本則的連結內 `time` 元素 `datetime` 為 `2026-12-21T14:00:00.000Z`。即時列表，內容會變動。

[Home](../) · [Industry Watch](./)
