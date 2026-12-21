---
parent: AI Papers
nav_exclude: true
title: "MSK-CRAFT：骨骼 X 光代理叫得對工具，彙整證據仍卡在 58%"
catalog_id: "arxiv:2612.16092"
editors:
  - "Clare"
refs:
  main:
    title: "MSK-CRAFT: Benchmarking Tool-Using Agents for Structured Musculoskeletal Radiograph Assessment"
    url: "https://arxiv.org/html/2612.16092v1"
  abs:
    title: "arXiv abstract page: 2612.16092v1"
    url: "https://arxiv.org/abs/2612.16092v1"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# MSK-CRAFT：骨骼 X 光代理叫得對工具，彙整證據仍卡在 58%

## 來源

- 團隊：Songxiao Yang（Institute of Science Tokyo）、Pengyu Dai（RIKEN；University of Tokyo）、Haolin Wang（Hokkaido University）三位為共同第一作者，另有 Junmu Peng（Hokkaido University）、Jian Song、Hongruixuan Chen（RIKEN）、Shinya Takamaeda-Yamazaki（RIKEN；University of Tokyo）；通訊作者為 Yafei Ou（RIKEN）。作者與單位的對應以 PDF v1 首頁為準。[(ref: pdf title block)](https://arxiv.org/pdf/2612.16092v1) [(ref: main title block)](https://arxiv.org/html/2612.16092v1)
- 論文：*MSK-CRAFT: Benchmarking Tool-Using Agents for Structured Musculoskeletal Radiograph Assessment*，arXiv:2612.16092v1（cs.CV），2026-12-10 提交，目前只有 v1；arXiv 註記為 Accepted by AAAI 2027；授權為 CC BY-NC-SA 4.0。[(ref: abstract)](https://arxiv.org/abs/2612.16092v1)
- 識別碼：arXiv [2612.16092](https://arxiv.org/abs/2612.16092v1)；DOI [10.48550/arXiv.2612.16092](https://doi.org/10.48550/arXiv.2612.16092)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.16092v1)、[PDF v1](https://arxiv.org/pdf/2612.16092v1)。
- 資料與程式：論文列出 benchmark 與程式在 [GitHub（YSongxiao/MSK-CRAFT）](https://github.com/YSongxiao/MSK-CRAFT)、資料集在 [Hugging Face（TokyoTechMagicYang/MSK-CRAFT）](https://huggingface.co/datasets/TokyoTechMagicYang/MSK-CRAFT)；本文未檢視這兩個儲存庫的內容。[(ref: main title block)](https://arxiv.org/html/2612.16092v1)
- 研究性質：完整的 benchmark 論文，不是 pilot。題庫、48 個工具、參考軌跡與評分程式都已實作，十個 backbone 在同一協定下實際執行；但各設定以 greedy decoding 執行，論文沒有報告重複執行，所有準確率都沒有信賴區間，資料全部來自五個公開資料集，作者也明言部署前仍需在目標臨床場域做獨立驗證。[(ref: main §Benchmark and Results)](https://arxiv.org/html/2612.16092v1#Sx3) [(ref: main §Conclusions)](https://arxiv.org/html/2612.16092v1#Sx4)
- 證據邊界：本文數值以 arXiv v1 HTML 版正文、Table 1–2 與附錄 A–I 為準；VQA-Bank 全庫的逐題結果未納入，所有模型比較都只在 574 題 Hard-Bench 上。

**編輯：** Clare

MSK-CRAFT 用 574 題骨骼肌肉 X 光題目與 48 個專科工具測試十個工具代理，同一個 Qwen3-VL 給了工具後準確率由 0.36 升到 0.54，但最好的代理也只有 0.58、案例層級彙整最高 0.35，而且作者分析代理多半叫得到該用的工具，錯在把工具輸出組合成答案。[(ref: abstract)](https://arxiv.org/abs/2612.16092v1) [(ref: main Table 1)](https://arxiv.org/html/2612.16092v1#Sx2.T1)

## 流程

![左右兩個面板。左側面板標題「(a) MSK-CRAFT 的評估流程」，由六個實線圓角框與實線箭頭組成：左上灰色框「問題 Q＋case manifest D（一張或多張 X 光，加上側別、投照、性別、檢查順序等）」向下指向淺藍色框「ReAct 代理（10 個 backbone）每題最多 10 次工具呼叫 greedy decoding、溫度 0」；右上灰色框「574 題 Hard-Bench（由 18,351 題 VQA-Bank 中經臨床專家挑選）」以斜向箭頭指向同一個淺藍色框；淺藍色框與右側淺黃色框「48 個 MCP 工具 案例資訊、解剖分割、專科分析、定量、比較與彙整、可靠度與路由、最終提交」之間有兩個方向相反的箭頭，分別標「呼叫」與「輸出」；淺藍色框向下指向淺綠色框「結構化答案或拒答（布林、部位集合、分級、數值、框、報告）」，淺綠色框向右指向淺粉紅色框「三層評分 答案：ans_acc、Std. Acc.、mScore 軌跡：Any、In、Prefix 可靠度：ECE、Eff.」。框下方文字說明對照組：同一 Qwen3-VL-235B-A22B 不給工具（vision-only），以及依參考軌跡固定執行同一套工具的 Reference Workflow（414 題）。右側面板標題「(b) 論文 Table 1 節錄：Hard-Bench 574 題」，橫向長條圖，橫軸「conditional answer accuracy（零容忍）」刻度 0.0–1.0，七列由上至下為 Qwen3-VL-235B-A22B（不給工具）、Qwen3-VL-235B-A22B、Gemini-3.5-Flash、Kimi-K2.6、Gemma-4-31B、Claude-Sonnet-5、GPT-5.4-Nano；每列上方藍色長條為整體 ans_acc（AVG），下方橘色長條為 G4 案例層級彙整，長條末端標數值：0.36／0.09、0.54／0.34、0.58／0.35、0.58／0.31、0.56／0.25、0.53／0.32、0.47／0.25。](assets/msk-craft-agent-benchmark-workflow.png)

*圖：本書庫依論文 [Overview 與 Annotation Pipeline](https://arxiv.org/html/2612.16092v1#Sx2)、[Benchmark and Results](https://arxiv.org/html/2612.16092v1#Sx3) 重繪的評估流程（左），右側數值取自論文 [Table 1](https://arxiv.org/html/2612.16092v1#Sx2.T1)，只節錄十個工具代理中的六個與不給工具的基線。左圖以實線箭頭表示資料流，各框以不同底色區分；右圖第二列的 Qwen3-VL-235B-A22B 是同一模型接上工具後的結果。每列上方藍色長條為整體條件準確率，下方橘色長條為 G4（案例層級彙整）的條件準確率；條件準確率只以有可評分答案的題目為分母。*

## 背景／問題

作者指出，骨骼肌肉（musculoskeletal，MSK）X 光的判讀不是單一分類：類風濕性關節炎要以 Sharp/van der Heijde（SvdH）方法逐個關節給骨侵蝕與關節間隙狹窄分級再加總，骨齡要估計數值，骨折要偵測、定位、計數並給 AO/OTA 分類，骨腫瘤要定位並判斷良惡性與亞型，雙側、多視角與縱向檢查還要跨影像比較，必要時還得拒答。[(ref: main §Introduction)](https://arxiv.org/html/2612.16092v1#Sx1)

論文整理的既有資源，例如 MURA、Digital Hand Atlas、GRAZPEDWRI-DX、FracAtlas、BTXRD 與 RAM-H1200，各自只評估預先定義的任務與輸出；醫療代理 benchmark（MedAgentBench、AgentClinic、ABRA、MedCTA 等）則不是針對「代理能否調度不完美的專科影像模型、產出標準化且可稽核的 MSK 判讀」。這是作者依其文獻回顧提出的缺口，不是本研究量出的結論。[(ref: main §Introduction)](https://arxiv.org/html/2612.16092v1#Sx1)

作者把工具代理看成一種可能的共用架構：代理從自然語言請求判斷要做哪種評估、選擇專科工具、整合局部或跨影像證據，並在解剖部位、影像品質或工具不足時拒答。作者同時提醒，調度本身無法補回影像中沒有的資訊。[(ref: main §Introduction)](https://arxiv.org/html/2612.16092v1#Sx1)

## 方法摘要

- **題庫** — 從五個公開 X 光資料集的子集建出 VQA-Bank：4,234 張影像、4,654 筆 case record、18,351 題，涵蓋類風濕性關節炎（SvdH）、骨齡、骨折、骨腫瘤與 out-of-scope 五類任務、23 個子任務、27 種原始題型。主要評估只用臨床專家從中挑出的 574 題 Hard-Bench。[(ref: main §Data Distribution)](https://arxiv.org/html/2612.16092v1#Sx2.SSx2)
- **G0–G4 分層** — 依回答需要的資訊量分五級：G0 讀 metadata、路由與拒答，G1 偵測與定位，G2 計數與中間推理，G3 細緻評估（分級、骨齡、AO/OTA、縱向進展），G4 把多項發現彙整成案例層級的結構化報告。[(ref: main §Agentic Tasks in MSK)](https://arxiv.org/html/2612.16092v1#Sx2.SSx3) [(ref: main App. E)](https://arxiv.org/html/2612.16092v1#A5)
- **工具環境** — 48 個 MCP-compatible 工具，影像感知與專科分析工具是深度學習模型，其餘為確定性程式；每類原始題型配一條經專家審閱的參考軌跡，作者把它定位為「一條可接受、但不是唯一」的流程。[(ref: main §Tool Library)](https://arxiv.org/html/2612.16092v1#Sx2.SSx4) [(ref: main App. A)](https://arxiv.org/html/2612.16092v1#A1)
- **三層評分** — 答案層以五種型別算子評分；軌跡層比對工具是否被叫到、順序與開頭是否一致；可靠度層看 ECE 與工具呼叫是否精簡。答案指標是主結果，軌跡指標只作診斷。[(ref: main §Benchmark and Results)](https://arxiv.org/html/2612.16092v1#Sx3)
- **比較對象** — 十個 backbone 作為 ReAct 工具代理；同一個 Qwen3-VL-235B-A22B 不給工具作為 vision-only 基線；另有依參考軌跡固定執行的 Reference Workflow，只涵蓋其中 414 題。[(ref: main §Benchmark and Results)](https://arxiv.org/html/2612.16092v1#Sx3)

## 方法詳解

- **題目建構** — 各資料集依可用的 granularity level 套用專家設計的模板，以原資料集標註填入答案；LLM 只負責把模板改寫成自然的臨床語句，之後由臨床專家審閱才進題庫。[(ref: main §Annotation Pipeline)](https://arxiv.org/html/2612.16092v1#Sx2.SSx5.SSSx1)
- **參考軌跡** — 給一個多模態 LLM 影像、題目與完整工具庫，讓它產生可執行的工具呼叫序列；記錄的是 MCP 呼叫與中間結構化輸出，不是自由推理文字。領域專家審閱、必要時修正後，每種原始題型標準化成一條參考軌跡模板。[(ref: main §Annotation Pipeline)](https://arxiv.org/html/2612.16092v1#Sx2.SSx5.SSSx2) 附錄另說明，專家審閱只能看出明顯不相關的工具或不相容的輸出型別，不能保證每個實例的參數與執行狀態都有效，所以參考軌跡不是逐一重播驗證過的金標準。[(ref: main App. B)](https://arxiv.org/html/2612.16092v1#A2.SSx6)
- **品質控管** — 先以自動檢查標出欄位缺漏、識別碼不一致或證據衝突的樣本，再由領域專家審閱被標出者與其餘樣本的一部分，處置分保留、修正後重審、排除三種，建構階段的決定以共識達成。Hard-Bench 完成後，第三位臨床專家獨立審閱全部 574 題：答案同意 565 題（98.43%），參考軌跡同意 549 題（95.64%）。[(ref: main Quality Control)](https://arxiv.org/html/2612.16092v1#Sx2.SSx5.SSSx3) [(ref: main App. B)](https://arxiv.org/html/2612.16092v1#A2.SSx7)
- **Hard-Bench 的挑選** — 臨床專家依臨床品質、可回答性、診斷涵蓋與去除重複挑題，作者表示挑選與模型評估結果無關。挑選後的組成改變很多：tumor 由 16.5% 升到 26.5%、out-of-scope 由 1.1% 升到 10.1%、G4 由 10.8% 升到 19.5%。[(ref: main App. C)](https://arxiv.org/html/2612.16092v1#A3.SSx4) [(ref: main App. D)](https://arxiv.org/html/2612.16092v1#A4)
- **工具與資料分隔** — 每個資料集的 benchmark 影像都不在服務該資料集的學習型工具訓練資料中；分隔層級依資料集提供的最強識別碼而定（RAM-H1200 與 GRAZPEDWRI-DX 以病人、DHA 以不同資料集訓練的骨齡模型、FracAtlas 與 BTXRD 只能以影像層級與 out-of-fold）。代理只看到化名的 case 識別碼。[(ref: main App. C Table 5)](https://arxiv.org/html/2612.16092v1#A3.T5)
- **代理設定** — 所有代理使用 ReAct 迴圈、同一份不含 few-shot 的系統 prompt、同樣的 case manifest、工具說明與可靠度 metadata，每題最多 10 次工具呼叫，greedy decoding、溫度 0。vision-only 基線使用同一 prompt，只拿掉工具相關指示。[(ref: main §Benchmark and Results)](https://arxiv.org/html/2612.16092v1#Sx3) [(ref: main App. F)](https://arxiv.org/html/2612.16092v1#A6)
- **答案評分** — 字串與類別以完全相符、集合以 F1、框以 IoU、SvdH 分級以等級距離（骨侵蝕的 0/1/2/3/5 先映射為連續等級）、數值以誤差容忍帶評分；AO/OTA、腫瘤亞型等階層標籤在 mScore 中有部分給分，但 ans_acc 一律要求完全正確。G4 的敘述式報告由一個 LLM judge 依 must_mention／must_not_claim 答案鍵評分。out-of-scope 題正確拒答得滿分；in-scope 題拒答不計入條件準確率，在 end-to-end 準確率中算錯。[(ref: main App. H)](https://arxiv.org/html/2612.16092v1#A8) [(ref: main App. H Table 7)](https://arxiv.org/html/2612.16092v1#A8.T7)
- **分母** — Table 1 的 AVG 與 G0–G4 是 conditional accuracy，只以有可評分答案的題目為分母；未提交、預算用完或拒答（in-scope）的題目另以 acc@N（end-to-end）計為錯。作者以 ans_acc 而非 mScore 作主指標，理由是部分給分會抬高亂猜的底線：AO/OTA 四選一亂猜的 mScore 就有 0.56。[(ref: main App. H Aggregation)](https://arxiv.org/html/2612.16092v1#A8.SSx2)
- **軌跡與校準** — Tool-Any-Order 是參考工具被叫到的比例，Tool-In-Order 是最長共同子序列長度除以參考長度，Reference-Prefix Agreement 是與參考開頭連續相符的比例；開頭多叫一個工具就可能讓 Prefix 變 0。ECE 以代理自報的 confidence、10 個等寬區間計算，只納入有 confidence、可確定性評分的 in-scope 答案。[(ref: main App. H Trajectory Metrics)](https://arxiv.org/html/2612.16092v1#A8.SSx3)
- **論文未交代** — 沒有任何信賴區間或重複執行，模型間 0.01–0.02 的差距無法判斷是否穩定；評分 G4 報告的 LLM judge 與產生參考軌跡的多模態 LLM 都沒有寫出是哪個模型；參與建構、挑題與審閱的臨床專家（建構時兩位共同審閱、完成後一位獨立審閱）沒有說明專科與資歷，建構階段抽審了多少未被標出的樣本也沒有交代；48 個工具中學習型專科工具本身的準確率沒有在論文中報告，因此無法拆開「工具錯」與「代理組合錯」各佔多少；建構階段各輪的通過與修正比例，作者說明無法取得。[(ref: main App. H)](https://arxiv.org/html/2612.16092v1#A8) [(ref: main §Annotation Pipeline)](https://arxiv.org/html/2612.16092v1#Sx2.SSx5) [(ref: main App. B)](https://arxiv.org/html/2612.16092v1#A2)

## 資料與實驗

**資料**

| 來源資料集 | 任務 | VQA-Bank 影像（病人） | Hard-Bench 影像（病人） | 工具訓練的分隔方式 | ref |
|---|---|---|---|---|---|
| RAM-H1200 | 類風濕性關節炎 SvdH（含縱向、雙側） | 407（137） | 139（68） | 病人層級；工具以官方訓練集 793 張、154 人訓練 | [Table 5](https://arxiv.org/html/2612.16092v1#A3.T5) |
| Digital Hand Atlas（DHA） | 骨齡 | 1,203 | 56 | 資料集層級；骨齡模型只以 RSNA Pediatric Bone Age 14,036 張訓練 | [Table 5](https://arxiv.org/html/2612.16092v1#A3.T5) |
| GRAZPEDWRI-DX | 兒童腕部骨折偵測、定位、AO/OTA | 1,201（376） | 106（92） | 病人層級；benchmark 病人的所有影像都從工具訓練中移除 | [Table 5](https://arxiv.org/html/2612.16092v1#A3.T5) |
| FracAtlas | 骨折；下肢影像作 out-of-scope | 551（骨折 356、out-of-scope 200） | 114（骨折 56、out-of-scope 58） | 影像層級（無病人 ID）；題目影像全取自 800 張保留測試集 | [Table 5](https://arxiv.org/html/2612.16092v1#A3.T5) |
| BTXRD | 骨腫瘤定位、良惡性、亞型 | 872（腫瘤 436、無腫瘤 436） | 134（腫瘤 124、無腫瘤 10） | 惡性分類器只以非上肢腫瘤訓練；定位與亞型為 5-fold out-of-fold | [Table 5](https://arxiv.org/html/2612.16092v1#A3.T5) |

全庫 18,351 題中骨折佔 38.1%、類風濕性關節炎 35.5%、腫瘤 16.5%、骨齡 8.8%、out-of-scope 1.1%；RAM-H1200 只佔 9.6% 的影像，卻佔 35.5% 的題目。Hard-Bench 574 題為類風濕性關節炎 140、骨折 166、腫瘤 152、骨齡 58、out-of-scope 58。題數代表題庫工作量，不是 18,351 位獨立病人。[(ref: main App. C)](https://arxiv.org/html/2612.16092v1#A3) [(ref: main App. D)](https://arxiv.org/html/2612.16092v1#A4)

**論文 Table 1：Hard-Bench 主結果**

| Model / Method | AVG | G0 | G1 | G2 | G3 | G4 | Any | In | Prefix | ECE↓ | Eff. | acc@414 | Std. Acc. | mScore |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Reference Workflow（deterministic） | – | – | – | – | – | – | – | – | – | – | 0.88 | 0.58 | 0.61 | 0.67 |
| Qwen3-VL-235B-A22B（vision-only） | 0.36 | 0.90 | 0.28 | 0.36 | 0.23 | 0.09 | – | – | – | 0.60 | – | 0.35 | 0.40 | 0.46 |
| Gemini-3.1-Flash-Lite | 0.57 | 0.92 | 0.50 | 0.60 | 0.55 | 0.31 | 0.78 | 0.77 | 0.38 | 0.34 | 0.88 | 0.55 | 0.58 | 0.61 |
| Gemini-3.5-Flash | 0.58 | 0.93 | 0.55 | 0.60 | 0.54 | 0.35 | 0.82 | 0.81 | 0.27 | 0.32 | 0.77 | 0.58 | 0.61 | 0.65 |
| Qwen3-VL-235B-A22B | 0.54 | 0.89 | 0.50 | 0.69 | 0.43 | 0.34 | 0.81 | 0.80 | 0.53 | 0.37 | 0.93 | 0.55 | 0.57 | 0.64 |
| MiniMax-M3 | 0.52 | 0.81 | 0.51 | 0.59 | 0.48 | 0.29 | 0.75 | 0.73 | 0.40 | 0.28 | 0.89 | 0.49 | 0.51 | 0.56 |
| Kimi-K2.6 | 0.58 | 0.90 | 0.55 | 0.64 | 0.55 | 0.31 | 0.82 | 0.81 | 0.37 | 0.23 | 0.85 | 0.57 | 0.60 | 0.64 |
| Claude-Sonnet-5 | 0.53 | 0.85 | 0.48 | 0.63 | 0.49 | 0.32 | 0.79 | 0.78 | 0.34 | 0.20 | 0.85 | 0.55 | 0.57 | 0.62 |
| Gemma-4-31B | 0.56 | 0.93 | 0.51 | 0.67 | 0.47 | 0.25 | 0.76 | 0.76 | 0.43 | 0.29 | 0.90 | 0.54 | 0.56 | 0.62 |
| Step-3.7-Flash | 0.50 | 0.83 | 0.42 | 0.60 | 0.49 | 0.23 | 0.72 | 0.72 | 0.36 | 0.38 | 0.88 | 0.44 | 0.47 | 0.50 |
| Qwen3.6-35B-A3B | 0.56 | 0.90 | 0.51 | 0.61 | 0.49 | 0.32 | 0.71 | 0.70 | 0.35 | 0.30 | 0.87 | 0.50 | 0.52 | 0.55 |
| GPT-5.4-Nano | 0.47 | 0.68 | 0.37 | 0.65 | 0.50 | 0.25 | 0.73 | 0.73 | 0.33 | 0.26 | 0.85 | 0.43 | 0.45 | 0.48 |

AVG 與 G0–G4 為 conditional answer accuracy（零容忍）；Any、In、Prefix 分別為 Tool-Any-Order、Tool-In-Order、Reference-Prefix Agreement；最右四欄（Eff.、acc@414、Std. Acc.、mScore）只在 Reference Workflow 涵蓋的 414 題上計算。第三列起為十個工具代理。[(ref: main Table 1)](https://arxiv.org/html/2612.16092v1#Sx2.T1)

**論文 Table 2：Qwen3-VL-235B-A22B 的調度策略比較**

| Strategy | ans_acc | acc@N | Ans. | Prefix | Eff. | kTok |
|---|---|---|---|---|---|---|
| ReAct（baseline） | 0.541 | 0.517 | 549 | 0.53 | 0.92 | 80 |
| + Instruction Following | 0.545 | 0.540 | 569 | 0.93 | 0.94 | 97 |
| Plan-and-Execute | 0.474 | 0.390 | 473 | 0.31 | 0.72 | 286 |
| Reflexion | 0.480 | 0.462 | 552 | 0.43 | 0.86 | 180 |

acc@N 把沒有提交答案的題目算錯；Ans. 為可評分答案數；kTok 為 token 用量（千）。表頭標示 N=414，但 Ans. 欄的數值超過 414，論文未說明兩者的關係。[(ref: main Table 2)](https://arxiv.org/html/2612.16092v1#Sx3.T2)

**論文 Table 8（節錄）：答案涵蓋率與校準**

| Configuration | Scored | Coverage (%) | Cond. acc. | acc@574 | ECE↓ | n_ECE | ECE_189↓ |
|---|---|---|---|---|---|---|---|
| Qwen3-VL-235B-A22B（vision-only） | 531 | 92.5 | 0.362 | 0.334 | 0.602 | 363 | 0.562 |
| Gemini-3.5-Flash | 550 | 95.8 | 0.582 | 0.557 | 0.317 | 393 | 0.234 |
| Qwen3-VL-235B-A22B | 549 | 95.6 | 0.541 | 0.517 | 0.370 | 404 | 0.281 |
| Kimi-K2.6 | 520 | 90.6 | 0.585 | 0.530 | 0.227 | 367 | 0.188 |
| Claude-Sonnet-5 | 547 | 95.3 | 0.534 | 0.509 | 0.195 | 377 | 0.168 |
| Step-3.7-Flash | 476 | 82.9 | 0.504 | 0.418 | 0.379 | 334 | 0.311 |
| GPT-5.4-Nano | 514 | 89.5 | 0.467 | 0.418 | 0.263 | 358 | 0.222 |

acc@574 = 涵蓋率 × 條件準確率；ECE_189 只用 11 個設定都給出可確定性評分、附 confidence 的 189 題。表中省略其餘 4 個工具代理。[(ref: main App. H Table 8)](https://arxiv.org/html/2612.16092v1#A8.T8)

## 結果

- **給工具有幫助，但題目仍未解** — 十個工具代理的條件準確率 0.47–0.58，全部高於不給工具的 Qwen3-VL（0.36）；同一 backbone 接上工具後由 0.36 升到 0.54，G1–G4 分別增加 0.22、0.33、0.20、0.25，路由題（G0）則相近（0.90 對 0.89）。最好的代理只到 0.58，G4 最高 0.35。[(ref: main §Overall Performance)](https://arxiv.org/html/2612.16092v1#Sx3.SSx1) [(ref: main Table 1)](https://arxiv.org/html/2612.16092v1#Sx2.T1)
- **叫得到工具，組不起答案** — Tool-Any-Order 與 Tool-In-Order 平均約 0.77 與 0.76，Prefix 只有 0.38：代理大多叫到需要的專科工具，但會多叫、換路徑或給錯參數。Gemini-3.5-Flash 的 Prefix 最低（0.27），準確率卻並列最高（0.58）；作者認為取回必要的證據比照抄參考順序更重要。[(ref: main §Overall Performance)](https://arxiv.org/html/2612.16092v1#Sx3.SSx1)
- **固定流程與最好的代理打平** — 在 414 題上，最好的代理 acc@414 0.58、mScore 0.65，與依參考軌跡固定執行同一套工具的 Reference Workflow（0.58／0.67）相當，只是走的路徑不同。[(ref: main §Overall Performance)](https://arxiv.org/html/2612.16092v1#Sx3.SSx1) [(ref: main Table 1)](https://arxiv.org/html/2612.16092v1#Sx2.T1)
- **要求照參考流程做，軌跡變了、答案沒變** — 加上參考流程指示後，Prefix 由 0.53 升到 0.93、可評分答案由 549 升到 569，條件準確率只由 0.541 變 0.545；end-to-end 由 0.517 升到 0.540，主要來自答案涵蓋率。Plan-and-Execute 與 Reflexion 的 token 用量是 baseline 的約 3.6 倍與 2.3 倍，準確率反而較低。[(ref: main §Error Analysis)](https://arxiv.org/html/2612.16092v1#Sx3.SSx2) [(ref: main Table 2)](https://arxiv.org/html/2612.16092v1#Sx3.T2)
- **校準改善，但與準確率分開** — ECE 由 vision-only 的 0.60 降到工具代理的 0.20–0.38（同一 Qwen backbone 為 0.37）。校準最好的 Claude-Sonnet-5（ECE 0.20）準確率 0.53，準確率最高之一的 Kimi-K2.6（0.58）ECE 0.23。[(ref: main §Overall Performance)](https://arxiv.org/html/2612.16092v1#Sx3.SSx1)
- **失敗在哪裡** — 5,740 個模型×題目的執行中，334 個（5.8%）既沒有可評分答案也沒有主動拒答；工具呼叫失敗共 939 次，其中 403 次參數不符 schema、103 次引用了無效或過期的前一步結果、433 次是工具後端錯誤。沒有代理呼叫工具庫外的工具，也沒有無法解析的最終回答。答錯的軌跡集中在部位或側別綁錯、序位量表混淆、引用過期的區域或檢查、彙整不完整或重複，以及該拒答時沒有拒答。作者強調這些歸因是診斷性的，不是嚴格的因果。[(ref: main §Error Analysis)](https://arxiv.org/html/2612.16092v1#Sx3.SSx2)
- **兩個個案** — 一題正解為「沒有關節間隙狹窄」的 SvdH 題，JSN 分類器在 15 個關節中給 PIP-M 一個 confidence 0.921 的 grade 1，其餘代理都答錯，唯一答對的 Qwen3.6-35B-A3B 根本沒叫感知工具；作者據此提醒單題答對不代表推理較強。另一題良性骨腫瘤，十個代理都呼叫惡性分類器（輸出惡性機率 0.8055），九個照抄、八個直接把這個機率當成自己的 confidence；唯一答對的 Gemini-3.5-Flash 另外呼叫定位與亞型分類器，看到兩個病灶都指向良性後推翻分類器，Kimi-K2.6 拿到同樣的亞型證據仍採信分類器。[(ref: main App. I)](https://arxiv.org/html/2612.16092v1#A9)

## 限制

- **只有上肢、只有公開資料** — 題目來自五個公開資料集的上肢 X 光（另以下肢影像作 out-of-scope），作者表示未來要擴大解剖與影像涵蓋，並明言部署前需要在目標臨床場域做獨立臨床驗證。[(ref: main §Conclusions)](https://arxiv.org/html/2612.16092v1#Sx4)
- **資料集與任務綁在一起** — 每個資料集只支援一類任務，「資料集效應」無法與任務、標註體系與影像外觀分開；各資料集每張影像產生的題數相差 12 倍。[(ref: main App. C)](https://arxiv.org/html/2612.16092v1#A3)
- **Hard-Bench 是挑過的子集** — 574 題的任務與層級比例與全庫不同，整體分數反映的是這個挑選後的組合；部分資料集只能做到影像層級的分隔，因為沒有病人識別碼。[(ref: main App. C)](https://arxiv.org/html/2612.16092v1#A3.SSx4) [(ref: main Table 5)](https://arxiv.org/html/2612.16092v1#A3.T5)
- **參考軌跡不是唯一解** — 參考軌跡由多模態 LLM 產生再經專家修正，作者明言它不是逐一重播驗證的金標準，因此軌跡指標只作描述；Reference Workflow 只涵蓋 414 題。[(ref: main App. B)](https://arxiv.org/html/2612.16092v1#A2.SSx6)
- **沒有不確定性估計** — 各設定以 greedy decoding 執行，論文沒有報告重複執行或信賴區間；ECE 只計入附 confidence 的部分答案，各模型的計算題數不同（334–404 題）。[(ref: main §Benchmark and Results)](https://arxiv.org/html/2612.16092v1#Sx3) [(ref: main Table 8)](https://arxiv.org/html/2612.16092v1#A8.T8)
- **工具錯與代理錯沒有拆開** — 作者把後端錯誤與專科工具覆蓋不足視為工具側問題，把參數錯、過期引用、彙整錯與不終止視為代理側問題，但沒有量化工具本身的準確率，個案分析也明言無法單獨分離調度的貢獻。[(ref: main §Error Analysis)](https://arxiv.org/html/2612.16092v1#Sx3.SSx2) [(ref: main App. I)](https://arxiv.org/html/2612.16092v1#A9)

## 與書庫其他文章的關係

MedRAX 把既有胸片模型包成工具交給代理、以問答總分呈現改善；MSK-CRAFT 在骨骼 X 光上同樣看到工具讓同一 backbone 由 0.36 升到 0.54，另外逐層評分軌跡與校準，指出剩下的困難在把多個工具輸出組合成案例層級答案: [MedRAX：工具代理拉高胸片問答總分，細項落差還在](2026-09-15-medrax-chest-xray-agent.md)

MammoClaw 只給確定性工具時 macro-F1 沒有提升；MSK-CRAFT 的感知與專科分析工具是訓練過的深度學習模型，十個代理都勝過不給工具的基線，但要求照參考流程做只讓條件準確率由 0.541 變 0.545，兩篇一起顯示工具代理的效益主要取決於工具內容與證據整合，而不是更多流程指示: [MammoClaw：給工具沒用，技能演化後仍可能輸給全猜一類](2026-10-01-mammoclaw-skill-evolving-mammography-agent.md)

皮膚科代理稽核指出工具輸出可能替錯誤背書、而不是獨立查核；MSK-CRAFT 的骨腫瘤個案中，十個代理都呼叫同一個惡性分類器，九個照抄它錯誤的判斷、八個直接把分類器機率當成自己的信心值: [先裁切再檢索，兩條路「錯得一樣」：交叉比對只抓得到 29%](2026-11-03-agentic-derm-vlm-fault-coupling.md)

## 實務的啟發

- **評估工具代理時分開報答案、軌跡與涵蓋率** — 本研究中 Prefix 由 0.53 升到 0.93 幾乎沒有帶動條件準確率，而 end-to-end 的提升主要來自答案涵蓋率；只報一個總分會把這些變化混在一起。conditional accuracy 與 acc@N 並列、軌跡指標只作診斷，是可直接借用的報告方式。
- **代理照抄工具的信心值是待驗證的警訊** — 骨腫瘤個案中多數代理直接沿用分類器機率作為自己的 confidence，ECE 的改善可能部分反映專科工具本身的校準，而不是代理的判斷。個案只有兩題、沒有量化，這一點需要在自家流程中另行檢查，例如比較代理 confidence 與工具輸出機率是否相同。
- **工具衝突時要不要調解，值得設計成明確步驟** — 唯一答對骨腫瘤題的代理，是多叫了定位與亞型工具並處理它們與惡性分類器的矛盾；這是個案層級的觀察，不足以證明某種流程較好，但提示在流程中要求「相關工具交叉比對」是可測試的設計。
- **0.58 是上肢公開資料上的研究數字** — 結果沒有信賴區間、模型之間差 0.01–0.02 無法排序，題目也都來自公開資料集；這些數字可用來比較代理設計的方向，不能用來推論任何代理已可用於臨床 MSK 判讀。

## References

- `main` — Songxiao Yang, Pengyu Dai, Haolin Wang, Junmu Peng, Jian Song, Hongruixuan Chen, Shinya Takamaeda-Yamazaki, Yafei Ou. *MSK-CRAFT: Benchmarking Tool-Using Agents for Structured Musculoskeletal Radiograph Assessment*. arXiv:2612.16092v1, 2026（Accepted by AAAI 2027）. HTML：https://arxiv.org/html/2612.16092v1 ；用到的深鏈：[Introduction](https://arxiv.org/html/2612.16092v1#Sx1)、[Overview](https://arxiv.org/html/2612.16092v1#Sx2)、[Data Distribution](https://arxiv.org/html/2612.16092v1#Sx2.SSx2)、[Agentic Tasks in MSK](https://arxiv.org/html/2612.16092v1#Sx2.SSx3)、[Tool Library](https://arxiv.org/html/2612.16092v1#Sx2.SSx4)、[Annotation Pipeline](https://arxiv.org/html/2612.16092v1#Sx2.SSx5)、[Question–Answer Annotation](https://arxiv.org/html/2612.16092v1#Sx2.SSx5.SSSx1)、[Reference Trajectory Annotation](https://arxiv.org/html/2612.16092v1#Sx2.SSx5.SSSx2)、[Quality Control](https://arxiv.org/html/2612.16092v1#Sx2.SSx5.SSSx3)、[Table 1](https://arxiv.org/html/2612.16092v1#Sx2.T1)、[Benchmark and Results](https://arxiv.org/html/2612.16092v1#Sx3)、[Overall Performance](https://arxiv.org/html/2612.16092v1#Sx3.SSx1)、[Table 2](https://arxiv.org/html/2612.16092v1#Sx3.T2)、[Error Analysis](https://arxiv.org/html/2612.16092v1#Sx3.SSx2)、[Conclusions](https://arxiv.org/html/2612.16092v1#Sx4)、[App. A](https://arxiv.org/html/2612.16092v1#A1)、[App. B](https://arxiv.org/html/2612.16092v1#A2)、[App. B Claim Boundaries](https://arxiv.org/html/2612.16092v1#A2.SSx6)、[App. B Independent Review](https://arxiv.org/html/2612.16092v1#A2.SSx7)、[App. C](https://arxiv.org/html/2612.16092v1#A3)、[Table 5](https://arxiv.org/html/2612.16092v1#A3.T5)、[Hard-Bench Reweighting](https://arxiv.org/html/2612.16092v1#A3.SSx4)、[App. D](https://arxiv.org/html/2612.16092v1#A4)、[App. E](https://arxiv.org/html/2612.16092v1#A5)、[App. F](https://arxiv.org/html/2612.16092v1#A6)、[App. H](https://arxiv.org/html/2612.16092v1#A8)、[Table 7](https://arxiv.org/html/2612.16092v1#A8.T7)、[Aggregation](https://arxiv.org/html/2612.16092v1#A8.SSx2)、[Table 8](https://arxiv.org/html/2612.16092v1#A8.T8)、[Trajectory Metrics](https://arxiv.org/html/2612.16092v1#A8.SSx3)、[App. I](https://arxiv.org/html/2612.16092v1#A9)
- `abs` — arXiv abstract page, 2612.16092v1：https://arxiv.org/abs/2612.16092v1 （PDF：https://arxiv.org/pdf/2612.16092v1 ；DOI：https://doi.org/10.48550/arXiv.2612.16092）
- 資料與程式（論文列出）：https://github.com/YSongxiao/MSK-CRAFT ；https://huggingface.co/datasets/TokyoTechMagicYang/MSK-CRAFT

[Home](../) · [AI Papers](./)
