---
parent: Industry Watch
nav_exclude: true
title: "每個數字都點得回原頁：Antigravity 文獻技能解密"
category: industry-watch
date: 2026-12-21
tags: [Google-DeepMind, Google-Antigravity, Gemini-4, scientific-literature, Dataset-Curator, Citation-Checker, Paper-Finder, provenance, citation-verification, hallucinated-references, research-workflow, systematic-review, evidence-grounding, agentic-workflow]
catalog_id: "google-deepmind:antigravity-scientific-literature-skills-2026-12-01"
editors:
  - "Clarence"
status: published
evidence_reviewed: true
skill_version: "write-industry-watch@3.2"
source:
  orgs:
    - "Google DeepMind"
  event: "Google DeepMind 在 Google Antigravity 的 Scientific Literature plugin 下推出 Dataset Curator 與 Citation Checker 兩個 customization，並改進 Paper Finder skill；兩者均以 provenance（出處溯源）為設計中心，同步公布自家評測數字與兩份自架白皮書"
  event_date: "2026-12-01"
  official_url: "https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/"
  single_source: false
  single_org: true
related_articles:
  - path: "2026-09-15-arxiv-ai-content-policy.md"
    relation: "該則寫的是平台端的罰則，本則寫的是投稿前的檢查工具；兩則並讀才看得出「幻覺引用」已經從規範問題變成有人賣工具的市場"
  - path: "2026-11-06-deepmind-antigravity-cheminformatics-drug-design.md"
    relation: "同一個代理工作台的兩個插件，接的東西不同：該則串的是化學資料庫與計算工具，本則串的是論文全文、補充檔與書目資料庫"
  - path: "../ai-papers/2026-11-30-pmc-pair-citation-linked-image-retrieval.md"
    relation: "兩則都把引用關係當成可用的結構，方向則相反：該文順著引用找出可配對的病例影像以產生訓練資料，本則則是逆著引用回查它到底撐不撐得住那句話"
  - path: "2026-12-24-deepmind-gemini-4-casp17-agentic-structure-prediction.md"
    relation: "同一個代理平台的兩組科學技能，查證成本落在不同時點：本則把出處座標做進輸出格式讓人當下點得回原頁，該則的查證要等實驗結構釋出或上游維護者 merge 之後才成立"
  - path: "2026-12-28-google-gemini-helium-launch.md"
    relation: "本則的文獻技能跑在 Google Antigravity 上，而該則發布的執行層型號是同一個環境新增的可用型號並以 Antigravity CLI harness 報成績；同一套科研文獻流程換到那一層跑成本與延遲結構改變，但該型號的 model card 上無任何醫學或文獻評測可對照"
refs:
  main:
    title: "Accurate scientific data curation and citation verification with Google Antigravity（Google DeepMind 官方部落格，2026-12-01）"
    url: "https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/"
  science:
    title: "Google Antigravity for science（官方使用情境頁，含 Science shelf 與免費取用候補名單條件）"
    url: "https://antigravity.google/use-cases/science"
  gptzero:
    title: "GPTZero finds over 50 new hallucinations in ICLR 2026 submissions（2025-12-06）"
    url: "https://gptzero.me/news/iclr-2026"
  wpcuration:
    title: "Accurate scientific dataset curation with Gemini（官方白皮書 PDF，自架於 storage.googleapis.com）"
    url: "https://storage.googleapis.com/deepmind-media/papers/google_deepmind_science_accurate_scientific_dataset_curation_with_gemini.pdf"
  wpcitation:
    title: "Checking scientific citations with Antigravity（官方白皮書 PDF，自架於 storage.googleapis.com）"
    url: "https://storage.googleapis.com/deepmind-media/papers/google_deepmind_science_checking_scientific_citations_with_antigravity.pdf"
  deepreview:
    title: "Analyzing technical documents with Deep Review（Google Research 部落格）"
    url: "https://research.google/blog/analyzing-technical-documents-with-deep-review/"
---

[Home](../) · [Industry Watch](./)

# 每個數字都點得回原頁：Antigravity 文獻技能解密

## 來源

- 組織／產品：Google DeepMind —— Google Antigravity 的 Scientific Literature plugin。
- 事件：推出 Dataset Curator 與 Citation Checker 兩個 customization，並改進負責取得全文的 Paper Finder skill；同步公布自家評測數字與兩份白皮書。
- 日期：2026-12-01（正文首行印出 `December 1, 2026`，頁面 meta 欄位 `article:published_time` 為 `2026-12-01T17:00:00+00:00`，兩者一致；官方 Antigravity 使用情境頁的部落格列表同樣標 `Dec 1, 2026`）
- 官方入口：[Accurate scientific data curation and citation verification with Google Antigravity](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)
- 其他官方頁面：[Google Antigravity for science](https://antigravity.google/use-cases/science)、兩份自架白皮書 PDF。本文所有數值以這些頁面的原始文字為準。
- **單一組織自評，待交叉驗證**：本文引用的官方頁面全部位於 `deepmind.google`、`antigravity.google` 與 `storage.googleapis.com` 三個由同一家公司控制的網域，彼此不構成交叉驗證，所有成績數字皆為自家評測。例外是引用檢查評測的樣本來源 —— 其中八篇問題論文由第三方的 GPTZero 標記且該調查頁可外部回查 [(ref: gptzero)](https://gptzero.me/news/iclr-2026)。

**編輯：** Clarence

Google DeepMind 於 2026-12-01 在 Google Antigravity 上推出兩個文獻用的 customization：**Dataset Curator** 把散在論文正文、圖表與補充檔裡的數值抽成結構化資料集，**Citation Checker** 把一篇稿子的參考文獻與文內宣稱拿去跟書目資料庫和被引論文的全文對一遍 [(ref: main)](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)。官方把兩者放在同一個 Scientific Literature plugin 下，並自述它們是「建立在嚴格的 provenance 與 traceability 之上」。

變的不是「模型能讀論文」這件事 —— 語言模型早就能讀。變的是**輸出的每一格都繫回了來源座標**：子代理抽數值時，連同逐字原文、頁碼、表格與圖的位置或試算表儲存格座標一起輸出，檢視器裡點任一格就跳到原論文那一頁並畫出框。對要拿這些數字去做 meta-analysis、建訓練集或寫標案的人而言，可回溯跟抽得準一樣重要。

至於準不準，官方自己給的數字說得很清楚：多論文批次萃取的最高成績是 **0.65 F1**，引用存在性檢查的召回率是 **70.1%**。這是一個會漏、但漏得起來有跡可循的工具。

## 背景

- 2025-12-06：第三方工具商 GPTZero 掃過 ICLR 2026 的 300 篇審查中論文，找出 50 篇至少含一個明顯的 hallucitation（幻覺引用），而這些稿子每篇都已經經過三到五位同儕審查 [(ref: gptzero)](https://gptzero.me/news/iclr-2026)。本次引用檢查評測的問題論文樣本就是從這批來的。
- 2026-11-23：Antigravity 推出專用的 Science shelf，把各領域插件集中到一處 [(ref: science)](https://antigravity.google/use-cases/science)。
- 2026-11-25：同一條產品線先出質譜技能（Mass Spec Skills）。
- 2026-12-01：本則發布 —— Scientific Literature plugin 加入 Dataset Curator、Citation Checker 與改進後的 Paper Finder。
- 官方同頁並指向更早就在跑的 Deep Review：Google 用於技術文件查證的代理系統，官方稱已對超過 **16,000 篇**投向資訊與機器學習旗艦會議的稿件給過意見 [(ref: main)](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)。

## Dataset Curator：把論文變成可核對的資料表

官方先說清楚它要解決的是什麼：關鍵測量值散在正文、圖、PDF 表格與多分頁的 Excel 補充檔裡，單位與用詞不一致；而一般語言模型與臨時腳本常見的失效模式是默默假設了 schema、讀完摘要就停、不去拿 `.xlsx` 或 `.cif` 補充檔與次要分頁，以及表格跨頁時漏掉列 [(ref: main)](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)。

工作流程是四段：科學家與代理**共同設計目標 JSON schema**（要抽哪些測量值、單位、實驗條件與 ontology 對應）→ orchestrator 取得全文與補充檔（開放取用或使用者上傳）→ 平行子代理分批處理 → 每個子代理同時輸出**正規化後的數值**與**它的逐字原文、頁碼、表格／圖或試算表儲存格座標**。

成品進 Curated Dataset Viewer：資料列會邊跑邊流進來，內建查證機制以決定論的方式核對每一筆是否真的對得上它被指定的來源文字或圖，使用者點任一個儲存格就跳到原論文的那一頁並當場畫出框，最後可匯出 CSV 或 Excel。

## Citation Checker：兩層查證，先查存不存在、再查撐不撐得住

官方設定的情境是一篇含 **60 篇參考文獻與超過 100 個文內宣稱**的稿子，在投稿或出版階段做稽核 [(ref: main)](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)。檢查分兩層：

- **Reference Existence Check**（文獻存在性）—— 把每一筆書目跟 CrossRef、OpenAlex 與一般網路搜尋的最接近結果對比，分成 Major inconsistency（有問題）與 Minor inconsistency（期刊、版本等欄位的小差異）兩級；確認屬實時可直接用系統給的正確格式。
- **Claim Entailment Check**（宣稱蘊涵）—— 取得被引文獻的開放取用全文，測試該文是否真的支持被掛在它頭上的宣稱；找不到決定性證據者標為 `Inconclusive` 並請使用者自行複核。

官方在這裡寫了一句與行銷語氣不同的話：判斷一個有層次的宣稱是否真的受被引文獻支持是個模糊的工作，需要領域判斷，目標不是取代人的判斷。

支撐這兩件事的是 **Paper Finder** skill：以腳本為主的取文流程，只在必要時才呼叫代理，初始設定時可填入 OpenAlex API key 或 Unpaywall／NCBI 的聯絡信箱以取得 polite pool 資格；**若文獻僅存於付費牆或登入頁後，代理被指示告知使用者而不嘗試取得**。

## 官方公布的成績

以下數值全部出自官方部落格原文，皆為該公司自家評測 [(ref: main)](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)。

**Dataset Curator** —— 在 **12 個人工萃取的基準、共 1,036 篇論文**上評測，涵蓋自然、物理與社會科學，以程式計分而非 LLM 自動評分，指標為量化與類別欄位的 precision、recall 與 F1：

| 受測配置 | 批次萃取平均 F1 | 每篇論文 API 成本 |
|---|---|---|
| Gemini 4 Carbon on Google Antigravity | 0.65 | 約 1.05 美元 |
| Neon | 0.63 | 約 0.38 美元 |

成本欄官方註明是 2026-12-01 的公開牌價，含 prompt caching 與 thinking token，**不含** Google Antigravity、Claude Code 或 OpenAI Codex 的 harness 費用。兩者成績差 0.02、成本差約 2.76 倍（兩項皆由本文代為計算）。

官方圖表的 alt 文字另載了正文沒寫的一件事：該長條圖上 **Gemini 4 Carbon 與 Claude Fable 5.2 並列最高的 0.65**，最低為 Gemini 3.5 Flash 的 0.12。也就是說，官方自家評測裡最高分是平手而非領先；正文只寫自家型號的名字。

**Citation Checker — 文獻存在性**：樣本為 **17 篇論文**（8 篇由 GPTZero 標記為有問題者，加上 9 篇已發表的 ICLR 2026 對照組），共 **969 筆參考文獻**（74 筆有問題 + 895 筆正常）。使用 Gemini 4 Argon，成績為 **precision 90.2%（± 0.7%）、recall 70.1%（± 1.8%）**。以 74 筆有問題文獻乘上 70.1% 推算，約找出 52 筆、漏掉約 22 筆（由本文代為計算）。

**Citation Checker — 宣稱蘊涵**（均使用 Gemini 4 Carbon）：

| 子任務 | 官方數值 |
|---|---|
| Attributed Claim Identification（把逐字宣稱連同脈絡整理成可驗證的歸因宣稱） | precision 74.1%、recall 90.8%、對引用端論文的 groundedness 89.1% |
| Attributed Claim Verification（判定該宣稱是否真的被來源文獻支持） | precision 95.1%、recall 76.2%、accuracy 86.0% |

官方對第二項另註明已「相對於評審者間一致性達到飽和」。

## 使用者自述的案例（廠商頁面上的證言）

以下是官方頁面上具名研究者的自述，**無獨立查證**，數字皆為受訪者自報：

- The Sainsbury Laboratory 的 Sophien Kamoun：2021 年的 RefPlantNLR 資料庫收 481 個經實驗驗證的植物免疫受體，當年手工花了一年；用 Dataset Curator 在一週內新增 410 個（254 個來自五年間的新論文、156 個來自專利文件），總數到 891。481 加 410 等於 891、410 除以 481 約為 85.2%，與引言所稱的「85% 擴充」對得上（由本文代為核算）。
- Duke University 的 Sarah Brown：FoodSeq 參考資料庫原為 3,688 筆紀錄／3,618 個物種，萃取後新增 18,574 筆紀錄（跨 354 個來源）與 7,663 個物種，合併後為 22,262 筆／11,281 個物種。兩組加減都對得起來（由本文代為核算）。
- Simon Fraser University 的 Nick Dulvy：建置中的 SharkipediaBenchmark 計劃從約 250 篇同儕審查 PDF 抽取魚類生活史參數；26 篇開發用論文的先導評測中，Gemini 4 Argon 在主要性狀紀錄上達 0.944 recall，目標語料庫為 1 萬篇。
- Aalborg University Copenhagen 的 Cumhur Erkut：在自己的稿子上，全文比對指出 14 筆參考文獻中有 2 筆宣稱支持薄弱；複核一本自己已手工評過的 49 篇參考文獻碩士論文時，標出一筆未發表的投稿與四筆他先前漏掉的不一致。
- Makerere University 的 Eva Akurut：研究主題為小細胞肺癌的 in silico neoantigen 發現，需評估 WHO ICTRP 與 ClinicalTrials.gov 上的 39 個臨床試驗；Citation Checker 在幾分鐘內核完該論文的 69 筆參考文獻與 129 個科學宣稱。

## 取用條件

兩個技能與 Paper Finder 當日即可用：下載 Antigravity 應用程式，從 Customizations Marketplace 的 Science Shelf 安裝 Scientific Literature plugin；企業使用者選 `Use Business Account` 以 Google Cloud 憑證登入 [(ref: main)](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)。

費用部分在官方使用情境頁：合資格的研究者可申請 **6 個月的最高使用量層級與最先進 Gemini 模型免費取用**，採候補名單制；官方稱首批已給出 **10,000 位科學家**的升級取用權，後續視容量釋出 [(ref: science)](https://antigravity.google/use-cases/science)。該頁對 Scientific Literature plugin 的描述明列 `clinical trials`，是兩個官方頁面中唯一把臨床文獻寫進適用範圍的地方。

## 證據邊界（事實）

- **成績全為自家評測，無同儕審查**。兩份白皮書解析後為自架於 `storage.googleapis.com` 的 PDF，無 DOI、不在 arXiv 或 bioRxiv。**本文未逐頁判讀這兩份 PDF**，因此未引用其中任何數值；上述所有數字皆取自部落格頁面本身。
- **宣稱蘊涵那一組數字沒有分母**。文獻存在性有 17 篇／969 筆的分母與± 區間，但 74.1%、90.8%、89.1%、95.1%、76.2%、86.0% 六個數字未給受測論文數、宣稱數或誤差區間，外部無從判斷穩定性。
- **三個子任務用三個不同型號**（萃取用 Carbon 與 Neon、文獻存在性用 Argon、宣稱蘊涵用 Carbon），沒有任一型號被端到端量過整條流程。
- **對手成績只存在於圖上**。正文只寫 Carbon 與 Neon，Claude Fable 5.2 並列最高分這件事僅見於圖表的 alt 文字；各型號的逐項分數與成本座標未以文字列出。
- **0.65 F1 沒有拆到欄位層級**。官方只說指標是量化與類別欄位的 F1，但未公布哪些欄位容易、哪些困難，外部因此無從判斷「0.65」對自己手上那一種表格代表什麼。
- **使用者證言皆為自報**。上一節五則案例的數字沒有任何獨立查證，其中「一週內新增 410 個」與「幾分鐘內核完 69 筆」皆無對照組。
- **全文沒有醫療評測**。部落格正文（去重後 19,619 字元）中 FDA、patient、medical、diagnos、regulat、radiolog、systematic review 命中皆為 0；clinical 命中 3 次，分別是泛論的 `clinical hypothesis`、證言中的 `39 clinical trials` 與 `ClinicalTrials.gov`；confidence interval、error bar、p-value 命中亦皆為 0。醫學文獻特有的問題（PICO 欄位、人數與失訪、試驗登錄號、撤稿與更正）在官方評測中沒有被單獨量過。
- **萃取範圍受開放取用限制**。宣稱蘊涵檢查需要被引文獻的全文，而代理被明示不得繞過付費牆；付費牆比例較高的領域，可核對的比例會低於官方在開放語料上量得的數字，官方未給該比例。

## 本書庫解讀（評論）

以下為本書庫的觀點，不是官方結論。

**真正的產品差異在 viewer，不在模型。** 0.65 F1 不是一個可以放手的數字，70.1% 召回率也不是。但這類工具實際能不能用，取決於「複核一筆要花多久」：若每筆都要自己去翻 PDF，複核成本跟重做一次差不多，那 0.65 就是浪費；若點一下就跳到原頁並畫出框，0.65 就變成一份「已排好序、待確認」的清單。把出處座標做進輸出格式，比把準確率再拉高幾個百分點更改變工作流程。

**70.1% 的召回率決定了它的定位。** 在 74 筆已知有問題的文獻中漏掉約 22 筆（由本文代為計算），意思是「掃過沒報錯」不等於「沒有幻覺引用」。這支工具適合當投稿前的自檢，不適合當投稿後的商業保證；若有團隊拿它做「已檢查」的形式記錄，那個記錄的強度只有七成。

**兩個技能其實是同一件事的兩個方向。** Dataset Curator 是從論文抽數字出來，Citation Checker 是拿宣稱回論文裡找依據；兩者共用同一個 Paper Finder 與同一套 provenance 格式。對醫療 AI 研究者而言，這兩個方向對應的正好是寫論文時最耗時的兩段：做標準法比較表時要從幾十篇論文把 AUC、敏感度、特異度與分母抄齊，以及投稿前把引用和宣稱對一遍。兩段都不需要創意，卻都是錯了會被審查人抓的地方。

**但醫學文獻有這份評測沒測的東西。** 自然、物理與社會科學的欄位（酵素動力常數、晶體尺寸、系外行星質量、經濟彈性）通常是單一數值；醫學論文的一個「數值」往往綁著一整組條件 —— 哪一群病人、哪一個截點、排除了誰、是否為事後分組。這種條件套條件的欄位是否抽得下來，官方評測沒有回答；在有人跑出醫學語料的數字之前，0.65 這個數字不能直接搬到臨床研究上。

**「不繞付費牆」是個被低估的設計決定。** 它同時是合規立場與效能上限：醫學領域大量重要論文不在開放取用範圍內，機構訂閱的那一大塊就是代理摸不到的。實務上這代表使用者得自己把 PDF 傳上去，而上傳行為本身又受授權條款與機構資安規定管轄。

## 產業影響

幻覺引用從「平台要不要罰」變成「有人賣工具」，是這條線上真正的轉折。過去一年預印本平台與會議端的動作幾乎都是罰則，而罰則要成立，前提是投稿人有檢查的手段；現在 Google、GPTZero 與其他幾家都在做這件事，意味著「我沒有工具可以檢查」這個說詞正在消失。可以預期期刊與會議的投稿指引往「請自行檢查並申明」移動。

對設備商與醫療 AI 團隊，更直接的影響在文獻回顧的成本結構。標準法比較表、競品效能表、法規送件中的文獻回顧段落，過去是按人月計算的；若每篇約 0.38 到 1.05 美元的前提成立，這一塊的瓶頸會從「有沒有人力」變成「有沒有人會複核」。甄別團隊好壞的標準也跟著變：不再是「誰讀得多」，而是「誰的表每一格都點得回原頁」。

另一個值得注意的是模型中立性。官方自家圖表上對手模型平手最高分，成本註解也點名 Claude Code 與 OpenAI Codex 的 harness，顯示這類「文獻技能」的競爭重心已經不在底層模型，而在技能與檢視器這一層。

## 與書庫其他文章的關係

該則寫的是平台端的罰則——未核對的生成式內容被抓到可能禁投一年；本則寫的是投稿前的檢查工具。兩則並讀才看得出「幻覺引用」已經從一個規範問題變成一個有人賣工具的市場，而工具的召回率只有七成這件事，恰好說明了為什麼罰則與工具必須並存: [幻覺引用沒抓掉可能禁投一年：arXiv AI 內容政策怎麼回事](2026-09-15-arxiv-ai-content-policy.md)

同一個代理工作台的兩個插件，接的東西不同：該則串的是 RDKit、ChEMBL 這類化學資料庫與計算工具，本則串的是論文全文、補充檔與 CrossRef／OpenAlex 這類書目資料庫。兩則並讀可以看出同一套 plugin 架構怎麼把不同領域的「既有工具」收成代理可呼叫的技能: [代理程式串起既有化學工具：DeepMind 藥物設計 Skills 解剖](2026-11-06-deepmind-antigravity-cheminformatics-drug-design.md)

兩則都把引用關係當成可用的結構，方向則相反：該文順著引用找出可配對的病例影像以產生訓練資料，本則則是逆著引用回查它到底撐不撐得住那句話。同一個引用圖在兩則裡分別被當成資料來源與查證對象: [只讀文字的 LLM 循引用配對病例影像：8.6 萬組、專家判九成吻合](../ai-papers/2026-11-30-pmc-pair-citation-linked-image-retrieval.md)

同一個代理平台的兩組科學技能，查證成本落在不同的時點：本則把出處座標做進輸出格式，使用者當下點一格就跳回原論文那一頁；該則的查證要等到實驗結構釋出、或上游維護者把修補 merge 進去之後才成立。兩則合起來說明這條科學線正在用兩種方式回答同一個問題 —— 代理產出的東西憑什麼可信: [權重沒動、贏在前後處理：Gemini 4 的 CASP17 難題解析](2026-12-24-deepmind-gemini-4-casp17-agentic-structure-prediction.md)


本則的文獻萃取與引用查核技能跑在 Google Antigravity 上，而該則發布的執行層型號正是同一個環境新增的可用型號，官方還以 Antigravity CLI harness 報成績；同一套科研文獻流程換到那一層跑，成本與延遲結構改變，但該型號的 model card 上沒有任何醫學或文獻評測可供對照: [生物風險從未達到改為無法排除：Gemini Helium 模型卡解讀](2026-12-28-google-gemini-helium-launch.md)
## 實務的啟發

- 把它當投稿前的自檢程序，不要當最後一道關。官方自己的召回率是 70.1%，掃完沒報錯不等於沒問題；與其把它當保證，不如把它當成「優先複核清單」。
- 複核時先看 `Inconclusive` 那一堆。官方明寫那一類是代理找不到決定性證據、請人自行判斷的；實務上那一堆裡最容易藏著「引了真論文、但那篇沒說這件事」的案例。
- 做標準法比較表或系統性回顧時，先把 schema 跟代理談定再開跑。官方把「共同設計 JSON schema」列為流程第一步，而它也正是一般語言模型最常默默猜錯的地方；醫學欄位尤其要把分母、截點與排除條件寫進 schema，不要留給模型自己假設。
- 要用在醫學語料上，先用一批自己已經手工萃取過的論文做對照，量出自家領域的 F1 再決定要不要擴大。官方的 0.65 不涵蓋醫學欄位。
- 事前確認上傳 PDF 的合規性。付費牆內的文獻系統不替你取，得自己上傳；機構訂閱的授權條款是否允許上傳至第三方服務，要先問圖書館與資安單位，不是先傳再說。
- 把「每一格都繫回來源座標」這個設計借到自家系統。院內 AI 模型的訓練資料表、標註表與證據清單，都應該每一格帶著它的來源座標，而不是只在檔名裡寫個出處。

## 後續追蹤

- 兩份白皮書是否會投往具 DOI 與同儕審查紀錄的平台，以及 12 個萃取基準是否公開讓外部重跑。
- 是否出現醫學文獻的專屬評測（PICO 欄位、試驗登錄號、撤稿核對），以及在該類語料上的 F1 與引用檢查召回率。
- 期刊、會議與預印本平台是否把「已跑過自動引用檢查」寫進投稿要求，以及是否接受特定廠商的報告。
- 免費取用名單的實際核准條件與地區限制，以及 6 個月期滿後的計費方式。
- 付費牆文獻的處理是否會出現機構訂閱授權的正規管道，或維持由使用者自行上傳。
- 台灣的醫學中心若要導入，語料上傳與機構資安審查、電子資源授權條款如何對接。

## References

- `main` — Accurate scientific data curation and citation verification with Google Antigravity（Google DeepMind 官方部落格，2026-12-01；含 Dataset Curator／Citation Checker／Paper Finder 的工作流程與全部評測數值、1,036 篇／12 個基準、969 筆參考文獻、使用者證言與 Deep Review 的 16,000 篇）  
  <https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/>
- `science` — Google Antigravity for science（官方使用情境頁；Science shelf 插件清單、Scientific Literature 描述包含 `clinical trials`、免費取用名單的 6 個月最高層級與 10,000 位科學家首批，以及部落格列表上的 `Dec 1, 2026`）  
  <https://antigravity.google/use-cases/science>
- `gptzero` — GPTZero finds over 50 new hallucinations in ICLR 2026 submissions（2025-12-06；300 篇受檢論文中 50 篇含幻覺引用、每篇已經三到五位同儕審查；本次評測的八篇問題論文即出自此）  
  <https://gptzero.me/news/iclr-2026>
- `wpcuration` — Accurate scientific dataset curation with Gemini（官方白皮書 PDF，自架於 `storage.googleapis.com`，無 DOI、不在 arXiv 或 bioRxiv；本文未引用其內容）  
  <https://storage.googleapis.com/deepmind-media/papers/google_deepmind_science_accurate_scientific_dataset_curation_with_gemini.pdf>
- `wpcitation` — Checking scientific citations with Antigravity（官方白皮書 PDF，自架於 `storage.googleapis.com`，無 DOI、不在 arXiv 或 bioRxiv；本文未引用其內容）  
  <https://storage.googleapis.com/deepmind-media/papers/google_deepmind_science_checking_scientific_citations_with_antigravity.pdf>
- `deepreview` — Analyzing technical documents with Deep Review（Google Research 部落格；官方部落格指向的技術文件查證系統）  
  <https://research.google/blog/analyzing-technical-documents-with-deep-review/>

[Home](../) · [Industry Watch](./)
