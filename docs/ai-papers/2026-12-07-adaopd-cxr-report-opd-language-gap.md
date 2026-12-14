---
parent: AI Papers
nav_exclude: true
title: "胸片報告蒸餾：學生用語離老師太遠，OPD 5 步內就陷入重複"
catalog_id: "arxiv:2612.02892"
editors:
  - "Clare"
refs:
  main:
    title: "AdaOPD: Mitigating Language-Style Gap in On-Policy Distillation for Medical VLM Post-Training"
    url: "https://arxiv.org/html/2612.02892v1"
  abs:
    title: "arXiv abstract page: 2612.02892v1"
    url: "https://arxiv.org/abs/2612.02892v1"
  code:
    title: "JornyWan/AdaOPD (GitHub)"
    url: "https://github.com/JornyWan/AdaOPD"
  project:
    title: "AdaOPD project page"
    url: "https://jornywan.github.io/AdaOPD/"
status: published
skill_version: "write-ai-paper@3.0"
evidence_reviewed: true
---

[Home](../) · [AI Papers](./)

# 胸片報告蒸餾：學生用語離老師太遠，OPD 5 步內就陷入重複

## 來源

- 團隊：Cheng Wan、Chenjun Li、Haomiao Chen、Rachit Saluja、Fengbei Liu、Johannes C. Paetzold、Qingyu Zhao（通訊作者），共 7 位；單位為 Cornell University，並分屬 Weill Cornell Medicine 或 Cornell Tech。[(ref: main title block)](https://arxiv.org/html/2612.02892v1)
- 論文：*AdaOPD: Mitigating Language-Style Gap in On-Policy Distillation for Medical VLM Post-Training*，arXiv:2612.02892v1（cs.CV；cs.AI），2026-12-01 提交，目前只有 v1，未註明投稿或接受的會議期刊；授權為 arXiv 非專屬散布授權。[(ref: abstract)](https://arxiv.org/abs/2612.02892v1)
- 識別碼：arXiv [2612.02892](https://arxiv.org/abs/2612.02892v1)；DOI [10.48550/arXiv.2612.02892](https://doi.org/10.48550/arXiv.2612.02892)。
- 全文：[arXiv HTML v1](https://arxiv.org/html/2612.02892v1)（含補充材料 S1–S16）、[PDF v1](https://arxiv.org/pdf/2612.02892v1)。
- 程式：論文標題區附 [github.com/JornyWan/AdaOPD](https://github.com/JornyWan/AdaOPD) 與[專案頁](https://jornywan.github.io/AdaOPD/)；補充材料 S4 則寫程式、訓練設定與評估腳本「將釋出」。本文未檢視程式庫內容。[(ref: main Appendix S4)](https://arxiv.org/html/2612.02892v1#A4)
- 研究性質：方法論文，核心方法 AdaOPD 已實作並在三種報告蒸餾設定與一個 VQA 對照設定中訓練，每個方法三個 seed、以逐 seed 的 paired bootstrap 比較；不是 pilot。所有報告評估都是自動指標，沒有放射科醫師判讀。[(ref: main §4)](https://arxiv.org/html/2612.02892v1#S4) [(ref: main Appendix S6)](https://arxiv.org/html/2612.02892v1#A6)
- 證據邊界：本文數值以 arXiv v1 HTML 版的正文 Table 1–4 與補充材料 Table S2、S5、S6、S8 為準；補充材料 S1 的命題證明只引用結論，不轉述推導。

**編輯：** Clare

把 8B 胸片報告專家 UniRG-CXR 用 on-policy distillation（OPD）蒸餾給 Qwen3-VL-2B 時，學生的訓練 rollout 到第 5 步已全數撞上長度上限、大多在重複前文；作者多做一次「不給影像」的老師評分來量測用語落差，並據此調整模仿老師報告的比重，MIMIC-CXR 的 1/RadCliQ 從 OPD 的 0.726 提高到 0.931（三個 seed 平均）。[(ref: main §1)](https://arxiv.org/html/2612.02892v1#S1) [(ref: main Table 1)](https://arxiv.org/html/2612.02892v1#S5.T1)

## 流程

![左右兩個面板。左側面板標題「(a) AdaOPD 每個訓練步的流程」，由上而下五個實線圓角框，相鄰兩框之間以向下箭頭相連：灰色框「學生 Qwen3-VL-2B 看胸片，自己生成一份報告（rollout）」；淺橘色框「老師 UniRG-CXR-8B 看影像，為每個 token 評分 → OPD 的 per-token 優勢 A_t」；淺藍色框「同一位老師拿掉影像再評分一次 → language-style gap ĝ_s（只算 fresh token；EMA 0.9 得 ḡ_s）」；淺綠色框「μ_s = clip((ḡ_s − τ) / max(ḡ_0 − τ, 1), 0, 1)，預設 τ = 1 nat」；淺紫色框「損失 = (1 − μ_s)·OPD + μ_s·SFT（老師事先產生的 greedy 報告）」。右側面板標題「(b) 論文 Table 1：單一老師的報告蒸餾」，水平長條圖，橫軸「MIMIC-CXR（ReXrank test）1/RadCliQ，3 個 seed 平均，誤差線 ±SD；越高越好」，範圍 0.5 到 1.3；由上而下八根長條與數值：Label SFT 0.818、Offline KD 0.841、OPD 0.726、GKD 0.919、CHORD 0.913、CHORD-φ 0.742、Two-stage 0.892（以上七根為藍灰色），AdaOPD 0.931（橘色）；每根長條有黑色誤差線。兩條灰色垂直虛線，底部分別標註「學生起點 0.548」與「老師 1.278」。](assets/adaopd-language-gap-flow-table1.png)

*圖：本書庫依論文 [§3.4](https://arxiv.org/html/2612.02892v1#S3.SS4)（Eq. 8、Eq. 11）與 [Fig. 2](https://arxiv.org/html/2612.02892v1#S3.F2) 重繪的訓練流程（左），右側數值取自論文 [Table 1](https://arxiv.org/html/2612.02892v1#S5.T1) 的 MIMIC-CXR 1/RadCliQ 欄。左圖五個框由上而下是一個訓練步的順序；右圖橘色長條是 AdaOPD，藍灰色是其他訓練方法，誤差線是三個 seed 間的 SD；兩條灰色虛線是未訓練的學生與老師本身的分數，論文將這兩列列為參考、不參與排名。*

## 背景／問題

作者的出發點是：同一張影像可能同時需要報告生成與 VQA，而這兩種能力常由不同的專科醫療 VLM 提供；把它們蒸餾進一個小模型，可以少部署幾個模型，也能讓學生在沒有報告的影像（例如 ChestX-ray8、VinDr-CXR）上以老師的輸出當監督。這是論文的動機，論文沒有評估「合併成單一小模型」在臨床部署上的效益。[(ref: main §1)](https://arxiv.org/html/2612.02892v1#S1)

OPD 是近年語言模型後訓練常見的蒸餾方式：學生自己生成回應，老師為其中每個 token 給分，學生依分數更新。作者實際把這套做法套到 UniRG-CXR（胸片報告生成模型）與 Qwen3-VL-2B 學生上時，訓練 rollout 到第 5 步已全部撞上長度上限、大多在重複前文；訓練 300 步後，學生在 MIMIC-CXR 上還不如離線蒸餾。這個崩潰是論文自己的實驗結果，不是引用來的前提。[(ref: main §1)](https://arxiv.org/html/2612.02892v1#S1) [(ref: main Table 1)](https://arxiv.org/html/2612.02892v1#S5.T1)

作者的解釋是：放射報告有專門的用語與慣用句式，通用學生即使描述同一個發現，用字也可能被專科老師給低機率而受罰；但一旦學生開始重複，下一段重複只看前文就能預測，老師反而不太罰它。論文要拆開的問題是，OPD 的懲罰有多少來自老師看了 X 光，又有多少只是用語差異。[(ref: main §1)](https://arxiv.org/html/2612.02892v1#S1)

## 方法摘要

- **Language-style gap 與 visual evidence 拆解** — 固定同一段文字前綴，讓老師分別在有影像與無影像下為學生生成的 token 評分；有無影像的差是 visual evidence term，學生（有影像）與無影像老師之間剩下的 log-ratio 是 language-style gap。論文推導出 OPD 的期望懲罰等於兩者相減，且 gap 項是一個 KL、必定 ≥ 0。[(ref: main §3.2)](https://arxiv.org/html/2612.02892v1#S3.SS2)
- **OPD 與 SFT 的互補** — 論文比較兩種更新：OPD 對學生幾乎不會抽到的 token 幾乎沒有訊號，且在一定條件下會給「延續重複」正的係數；SFT 在老師事先產生的 greedy 報告上直接監督老師選的 token。[(ref: main §3.3)](https://arxiv.org/html/2612.02892v1#S3.SS3)
- **AdaOPD** — 每步把損失寫成 (1 − μ_s)·OPD + μ_s·SFT；μ_s 由當下學生 rollout 上量到的 language-style gap 決定，gap 大時多模仿老師報告，gap 縮小後逐步轉為 OPD，降到門檻 τ 以下就完全是 OPD。多出的成本是每個 rollout 再做一次無影像的老師前向計算。[(ref: main §3.4)](https://arxiv.org/html/2612.02892v1#S3.SS4)
- **評估設計** — 三種報告設定（單一老師、報告＋VQA 兩位老師、替已受 VQA 訓練的學生加入報告老師）與一個用語接近的 VQA 老師對照；與 Label SFT、Offline KD、OPD、GKD、CHORD、CHORD-φ、Two-stage 比較，每個方法三個 seed。[(ref: main §4)](https://arxiv.org/html/2612.02892v1#S4)

## 方法詳解

- **OPD 的形式** — 老師在一次前向中為學生抽樣的每個 token 給 log-probability；per-token 懲罰是學生與老師 log-probability 之差，優勢 A_t 為其負值（停止梯度），代入 GRPO 的 group-normalized reward 位置，使用 clipping、不加 reference-model KL。在固定前綴下，期望懲罰就是學生對老師的 reverse KL。[(ref: main §3.1)](https://arxiv.org/html/2612.02892v1#S3.SS1)
- **Gap 的量法** — 只在 fresh token 上平均 g_t（fresh 指不會補完同一回應中先前出現過的 4-gram 的 token），以避免被重複片段稀釋；再以 ḡ_s = 0.9·ḡ_{s−1} + 0.1·ĝ_s 平滑。作者說明過濾改變了抽樣分布，ḡ_s 只是 rollout 平均 gap 的代理量。[(ref: main §3.4)](https://arxiv.org/html/2612.02892v1#S3.SS4)
- **μ_s 的映射** — μ_s = clip((ḡ_s − τ) / max(ḡ_0 − τ, 1), 0, 1)。τ 是容忍的殘餘落差，預設 1 nat；分母以初始超出量做尺度、最小 1 nat。作者明說 fresh-token 過濾、τ 與裁切線性映射都是設計選擇，理論部分只推出「μ_s 應隨 gap 非遞減」，沒有指定函數形式。[(ref: main §3.4)](https://arxiv.org/html/2612.02892v1#S3.SS4)
- **τ 的選擇** — 每個設定在不參與測試的驗證集上選：報告用 MIMIC-CXR 官方 validate split 的 500 份檢查，VQA 用 1,000 題未進入訓練的 PMC-VQA 題目；格點與「除非勝過 τ = 1 達 0.01（1/RadCliQ）或 1 個百分點，否則保留 1」的規則在看結果前決定。2B 學生選 τ = 1，4B 學生選 τ = 0。[(ref: main Appendix S7)](https://arxiv.org/html/2612.02892v1#A7) [(ref: main Table S5)](https://arxiv.org/html/2612.02892v1#A7.T5)
- **多位老師** — 每個 prompt 交給對應任務的老師；先在初始學生上量每位老師的 gap，只有超過 τ 的老師輸出進入 SFT 集，所有選中老師的 fresh-token gap 合併算出一個共用的 μ_s。兩位老師的設定中，VQA 老師 MediX-R1 的 gap 從一開始就低於 τ，所以只有報告老師的輸出用於 SFT。[(ref: main Appendix S4)](https://arxiv.org/html/2612.02892v1#A4) [(ref: main §5.2)](https://arxiv.org/html/2612.02892v1#S5.SS2)
- **訓練設定** — 學生全參數微調、凍結 vision tower、bf16；每個方法 300 步、每步 64 個 prompt（約走過 20,000 個訓練 prompt 一次）、學習率 5·10⁻⁶ 常數；報告回應上限 512 token（兩位老師時 2,048）；rollout temperature 1；每次訓練 4 張 A40（學生、老師各 2 張）。同一設定內所有方法共用這些數值。[(ref: main Table S4)](https://arxiv.org/html/2612.02892v1#A4.T4)
- **報告 prompt** — 沿用 UniRG-CXR 的 findings-and-impression 模板，填入 indication（併入 history）與 comparison；ReXrank 原本附的年齡與性別因 MIMIC-CXR 報告沒有而省略。影像一次縮放為 512×512，學生、老師與評估看同一組像素。[(ref: main Appendix S5)](https://arxiv.org/html/2612.02892v1#A5)
- **論文未交代** — 正文與補充材料只用自動指標（1/RadCliQ、RadGraph-F1、RaTEScore、CheXbert-5、GREEN）評估報告，沒有放射科醫師判讀學生報告的臨床正確性。
- **論文未交代** — 程式狀態前後不一致：標題區給了 GitHub 網址，補充材料 S4 寫程式、訓練設定與評估腳本「將釋出」。
- **論文未交代** — 學生與所有老師都要共用 tokenizer，兩個學生（2B、4B）都來自 Qwen3-VL 同一系列；跨系列或不同 tokenizer 的情形沒有實驗。
- **論文未交代** — 報告只用每份檢查的一張正面影像與 indication／comparison，未納入側面影像或前次檢查影像。

## 資料與實驗

### 資料

| 用途 | 資料 | 規模與切分 | 來源 |
|---|---|---|---|
| 報告訓練（單一老師） | MIMIC-CXR 官方 training split | 20,000 份檢查，每份一張正面影像 | [(ref: Appendix S5)](https://arxiv.org/html/2612.02892v1#A5) |
| 報告訓練（兩位老師） | MIMIC-CXR＋PMC-VQA v2 | 各 10,000 個 prompt；只模仿報告老師的方法改取單一老師設定 20,000 份的老師輸出 | [(ref: Appendix S5)](https://arxiv.org/html/2612.02892v1#A5) |
| τ 選擇（報告） | MIMIC-CXR 官方 validate split | 500 份（有 findings 與 impression） | [(ref: Appendix S7)](https://arxiv.org/html/2612.02892v1#A7) |
| 報告測試（內部） | ReXrank 的 MIMIC-CXR test | 1,624 份（參考報告同時有 findings 與 impression） | [(ref: Appendix S5)](https://arxiv.org/html/2612.02892v1#A5) |
| 報告測試（外部） | ReXrank 的 IU X-ray test | 590 份（Indiana University） | [(ref: Appendix S5)](https://arxiv.org/html/2612.02892v1#A5) |
| VQA 訓練 | PMC-VQA v2 training | 20,000 題（兩位老師時 10,000 題） | [(ref: Appendix S5)](https://arxiv.org/html/2612.02892v1#A5) |
| VQA 測試 | PMC-VQA v2 test／MedXpertQA MM／MMMU-H&M | 固定抽樣 1,000 題／全部 1,581 題單圖題／validation 中 136 題單圖、≤ 5 選項題 | [(ref: Appendix S5)](https://arxiv.org/html/2612.02892v1#A5) |

| 角色 | 模型 | 說明 | 來源 |
|---|---|---|---|
| 學生 | Qwen3-VL-2B-Instruct | 主實驗；另以 Qwen3-VL-4B-Instruct 重做單一老師設定 | [(ref: §4)](https://arxiv.org/html/2612.02892v1#S4) [(ref: Appendix S8)](https://arxiv.org/html/2612.02892v1#A8) |
| 報告老師 | UniRG-CXR-8B | 對 2B 學生的 gap ĝ = 3.05 nats | [(ref: Table S2)](https://arxiv.org/html/2612.02892v1#A3.T2) |
| VQA 老師 | MediX-R1-8B | 對 2B 學生的 gap ĝ = 0.64 nats | [(ref: Table S2)](https://arxiv.org/html/2612.02892v1#A3.T2) |

### 實驗

**單一老師的報告蒸餾**（論文 Table 1，3 個 seed 的 mean ± SD，最終 checkpoint、greedy 解碼；RadGraph、RaTE、CheXbert-5、GREEN 為 0–100 尺度；Trunc. 為撞上長度上限的 MIMIC-CXR 報告比例；IU X-ray 的 RadGraph、RaTE 兩欄未列）[(ref: main Table 1)](https://arxiv.org/html/2612.02892v1#S5.T1)

| Method | MIMIC 1/RadCliQ | RadGraph | RaTE | CheXbert-5 | GREEN | IU 1/RadCliQ | Trunc. (%) |
|---|---|---|---|---|---|---|---|
| General student (Qwen3-VL-2B)（參考） | 0.548 | 11.1 | 50.8 | 27.8 | 21.2 | 0.678 | 48.9 |
| Specialized teacher (UniRG-CXR-8B)（參考） | 1.278 | 29.7 | 63.9 | 65.6 | 40.4 | 3.228 | 0.0 |
| Label SFT | 0.818 ± 0.015 | 18.3 ± 0.4 | 56.4 ± 0.2 | 41.5 ± 3.5 | 29.3 ± 0.8 | 1.551 ± 0.234 | 4.1 ± 2.7 |
| Offline KD | 0.841 ± 0.019 | 20.0 ± 0.2 | 56.9 ± 0.4 | 43.4 ± 5.0 | 30.3 ± 0.1 | 1.441 ± 0.068 | 6.9 ± 2.7 |
| OPD | 0.726 ± 0.074 | 17.4 ± 0.9 | 56.5 ± 2.2 | 39.1 ± 10.3 | 24.8 ± 1.9 | 1.749 ± 0.094 | 22.4 ± 18.3 |
| GKD | 0.919 ± 0.013 | 21.6 ± 0.2 | 59.0 ± 0.3 | 42.7 ± 5.7 | 31.0 ± 0.4 | 1.892 ± 0.109 | 0.0 ± 0.0 |
| CHORD | 0.913 ± 0.015 | 21.5 ± 0.3 | 59.1 ± 0.6 | 51.5 ± 3.4 | 30.1 ± 1.4 | 1.702 ± 0.227 | 1.2 ± 0.3 |
| CHORD-φ | 0.742 ± 0.129 | 18.5 ± 1.4 | 57.6 ± 0.9 | 42.1 ± 6.6 | 26.2 ± 2.0 | 1.746 ± 0.157 | 27.5 ± 37.6 |
| Two-stage | 0.892 ± 0.034 | 21.4 ± 1.0 | 58.9 ± 1.2 | 52.1 ± 0.7 | 30.4 ± 3.1 | 1.563 ± 0.176 | 3.4 ± 5.5 |
| AdaOPD | 0.931 ± 0.005 | 22.0 ± 0.3 | 59.7 ± 0.6 | 50.3 ± 4.7 | 31.2 ± 1.0 | 1.950 ± 0.030 | 0.8 ± 0.9 |

**兩位老師、一個學生**（論文 Table 2 節選；報告指標同上，VQA 為準確率 %；both／report 指 SFT 用兩位老師或只用報告老師的輸出）[(ref: main Table 2)](https://arxiv.org/html/2612.02892v1#S5.T2)

| Method | MIMIC 1/RadCliQ | GREEN | IU 1/RadCliQ | PMC-VQA | MedXpertQA | MMMU-H&M |
|---|---|---|---|---|---|---|
| General student（參考） | 0.548 | 21.2 | 0.678 | 46.3 | 16.3 | 41.9 |
| Specialized teachers（參考） | 1.278 | 40.4 | 3.228 | 53.0 | 30.2 | 68.4 |
| Offline KD | 0.788 ± 0.013 | 28.7 ± 0.4 | 1.715 ± 0.166 | 46.0 ± 2.7 | 17.6 ± 0.9 | 43.6 ± 3.0 |
| OPD | 0.619 ± 0.143 | 22.0 ± 5.9 | 1.478 ± 0.604 | 46.6 ± 2.7 | 17.1 ± 2.1 | 46.1 ± 1.1 |
| GKD | 0.847 ± 0.008 | 28.4 ± 0.9 | 1.902 ± 0.082 | 47.9 ± 0.3 | 19.9 ± 0.4 | 46.4 ± 1.3 |
| CHORD (both) | 0.874 ± 0.027 | 29.6 ± 0.8 | 1.933 ± 0.015 | 47.0 ± 1.6 | 19.8 ± 0.4 | 46.6 ± 2.8 |
| CHORD (report) | 0.892 ± 0.036 | 28.9 ± 1.7 | 1.589 ± 0.243 | 49.1 ± 1.0 | 20.9 ± 0.6 | 47.5 ± 4.3 |
| Two-stage (report) | 0.888 ± 0.041 | 29.4 ± 0.3 | 1.840 ± 0.069 | 48.1 ± 1.0 | 21.2 ± 1.0 | 47.3 ± 2.9 |
| AdaOPD | 0.920 ± 0.008 | 30.7 ± 0.6 | 1.915 ± 0.018 | 49.5 ± 1.0 | 20.8 ± 0.7 | 49.5 ± 3.8 |

**μ_s 怎麼設定的消融**（論文 Table 4 節選；單一老師、2B 學生、每列 3 個 seed；Loop 為至少半數 rollout 撞上長度上限的最長連續步數；Δ 為與 AdaOPD 逐 seed 差的平均）[(ref: main Table 4)](https://arxiv.org/html/2612.02892v1#S5.T4)

| Variant | Loop | MIMIC 1/RadCliQ | Δ | IU 1/RadCliQ |
|---|---|---|---|---|
| AdaOPD | 0 | 0.931 ± 0.005 | – | 1.950 ± 0.030 |
| None, μ_s = 0 (OPD) | 12–24 | 0.726 ± 0.074 | −0.205 | 1.749 ± 0.094 |
| Constant, μ_s = 0.27 | 10–12 | 0.926 ± 0.007 | −0.005 | 1.937 ± 0.021 |
| Cosine over 300 steps (CHORD) | 0 | 0.913 ± 0.015 | −0.018 | 1.702 ± 0.227 |
| Cosine over 100 steps | 0 | 0.924 ± 0.010 | −0.007 | 1.893 ± 0.050 |
| Cosine over 50 steps | 0 | 0.860 ± 0.123 | −0.071 | 1.841 ± 0.153 |
| Language gap on all tokens | 0 | 0.931 ± 0.030 | +0.000 | 1.941 ± 0.012 |
| Reverse KL | 0 | 0.924 ± 0.020 | −0.007 | 1.895 ± 0.028 |
| No moving average | 0 | 0.940 ± 0.025 | +0.010 | 1.926 ± 0.014 |
| τ = 1.5 | 0 | 0.914 ± 0.016 | −0.017 | 1.959 ± 0.048 |

## 結果

- **OPD 的崩潰與 gap 大小有關** — UniRG-CXR 對 2B 學生的 gap 是每個 fresh token 3.05 nats，MediX-R1 是 0.64，UniRG-CXR 的通用底模 Qwen3-VL-8B 只有 0.79，visual evidence 的絕對值在兩位老師上都比 gap 小。在 UniRG-CXR 下，fresh token 的平均優勢 −3.49、重複 token −0.39，同一個 4-gram 越常重複，優勢越接近 0。[(ref: main §1)](https://arxiv.org/html/2612.02892v1#S1) [(ref: main Fig. 3)](https://arxiv.org/html/2612.02892v1#S3.F3)
- **單一老師** — AdaOPD 在 MIMIC-CXR 的 1/RadCliQ 0.931、IU X-ray 1.950，兩者都是訓練方法中最高；RadGraph、RaTE、GREEN 也是 MIMIC-CXR 最高，但 CheXbert-5（50.3）低於 Two-stage（52.1）與 CHORD（51.5）。作者報告 AdaOPD 每個 seed 的 MIMIC 與 IU 分數都高於所有基線的平均；對 GKD 只在三個 MIMIC seed 中的兩個、一個 IU seed 上顯著較好。[(ref: main §5.1)](https://arxiv.org/html/2612.02892v1#S5.SS1) [(ref: main Table 1)](https://arxiv.org/html/2612.02892v1#S5.T1)
- **訓練中的重複迴圈** — OPD 的三次訓練中，撞上長度上限的 rollout 比例很早就升到接近 100%，AdaOPD 維持接近 0；AdaOPD 的 μ_s 從 1 開始下降，降到 0.3 以下的步數在三種報告設定分別是 51–55、50–83、71–79。每次訓練 AdaOPD 2.1 小時（4 張 A40），OPD 1.8、GKD 2.6。[(ref: main Fig. 4)](https://arxiv.org/html/2612.02892v1#S5.F4.fig1) [(ref: main Appendix S15)](https://arxiv.org/html/2612.02892v1#A15)
- **兩位老師** — AdaOPD 的 MIMIC-CXR 1/RadCliQ 0.920、PMC-VQA 49.5%、MMMU-H&M 49.5% 是表中最高；IU X-ray 1.915 低於 CHORD (both) 的 1.933，MedXpertQA 20.8% 低於 Two-stage (report) 的 21.2% 與 CHORD (report) 的 20.9%。OPD 在報告任務上同樣崩潰（0.619）。[(ref: main Table 2)](https://arxiv.org/html/2612.02892v1#S5.T2)
- **替已訓練的學生加報告老師** — 以 VQA 設定的 OPD 學生為起點，OPD 的測試報告 100.0% 撞上長度上限；AdaOPD 的 MIMIC-CXR 1/RadCliQ 0.916，次佳 CHORD 0.901，且是唯一三個 VQA 基準平均準確率都高於起點的方法。[(ref: main §5.3)](https://arxiv.org/html/2612.02892v1#S5.SS3)
- **用語接近的老師** — MediX-R1 單獨蒸餾 VQA 時 gap 低於 τ，AdaOPD 每一步 μ_s = 0，訓練與 OPD 完全相同（PMC-VQA 48.3%）；固定比例的混合法只在 MMMU-H&M（136 題）領先。[(ref: main §5.4)](https://arxiv.org/html/2612.02892v1#S5.SS4) [(ref: main Table 3)](https://arxiv.org/html/2612.02892v1#S5.T3)
- **時機比總量重要** — 把 μ_s 固定在 AdaOPD 的平均值 0.27，學生仍在訓練開頭重複 10–12 步才恢復，最終分數與 AdaOPD 相近；100 步的 cosine 在這個設定接近 AdaOPD（Δ −0.007），但原樣搬到另外兩個設定時 AdaOPD 分別領先 0.022 與 0.020；50 步 cosine 與 CHORD 作者自己的排程各有一個 seed 在測試時崩潰。[(ref: main §5.5)](https://arxiv.org/html/2612.02892v1#S5.SS5) [(ref: main Table 4)](https://arxiv.org/html/2612.02892v1#S5.T4)
- **大 gap 本身不必然崩潰** — 換成 gap 1.07 的 QoQ-Med3 當老師時 OPD 不重複，但學生最後與這位老師同為 0.675，遠低於 UniRG-CXR 的 1.278；Med-R1 的 CT、MRI、超音波專家 gap 2.92–3.59，OPD 在 100 步內把 gap 收到 ≤ 0.27 且不重複，而 UniRG-CXR 下 100 步後 gap 仍有 1.94。作者的結論是「gap 大且持續大」才會崩潰（這些對照多為單一 seed）。[(ref: main Appendix S15)](https://arxiv.org/html/2612.02892v1#A15)
- **簡單修補無效** — 單一 seed 下，OPD 加 repetition penalty 1.2 後連續 171 步重複、1/RadCliQ 0.316；學習率降到 10⁻⁶ 仍重複 42 步（0.774）；加上對初始學生的 KL 仍重複 22 步（0.823）。[(ref: main Table S8)](https://arxiv.org/html/2612.02892v1#A14)
- **較大的學生** — Qwen3-VL-4B 對 UniRG-CXR 的 gap 3.66，OPD 三個 seed 都重複，MIMIC-CXR 0.525 ± 0.156；AdaOPD（τ = 0）0.934 ± 0.022 為平均最高，但逐 seed 與 GKD、CHORD 各是一勝一平一負，IU X-ray 1.676 低於 GKD 的 1.785 與 CHORD-φ 的 1.890。[(ref: main Appendix S8)](https://arxiv.org/html/2612.02892v1#A8)

## 限制

- **作者列出的限制** — per-token OPD 要求老師與學生共用 tokenizer，兩個學生來自同一模型系列；τ 是在驗證集上選的超參數，2B 用 1、4B 用 0，換老師可能需要另選；訓練前 gap 低於 τ 只是「可能不需要 SFT」的指標，不是保證；多位老師時共用一個 μ_s，逐老師權重留待後續。[(ref: main §6)](https://arxiv.org/html/2612.02892v1#S6)
- **學生離老師仍遠** — 最好的學生在 MIMIC-CXR 是 0.931，老師本身 1.278；IU X-ray 上 1.950 對 3.228。AdaOPD 改善的是蒸餾方法之間的排序，不是讓 2B 學生達到老師的報告品質。[(ref: main Table 1)](https://arxiv.org/html/2612.02892v1#S5.T1)
- **只有自動指標** — 1/RadCliQ 是預測放射科醫師會找到多少錯誤的指標，GREEN 是語言模型 judge；沒有醫師直接審閱學生報告，也沒有評估遺漏或錯誤發現對臨床的影響。[(ref: main §4)](https://arxiv.org/html/2612.02892v1#S4)
- **統計顯著性有限** — 三個 seed 下，AdaOPD 對 GKD、CHORD 或 Two-stage 的 66 個逐 seed 比較中，顯著較好 42 個、顯著較差 2 個，其餘不顯著；其中的 paired bootstrap 區間只反映測試樣本抽樣，不含訓練隨機性，作者因此另附三個 seed 差的 paired t 檢定。[(ref: main §5)](https://arxiv.org/html/2612.02892v1#S5) [(ref: main Appendix S6)](https://arxiv.org/html/2612.02892v1#A6)
- **輸入範圍窄** — 報告只用單張正面胸片加 indication／comparison；4B 學生在 H100 上訓練、其餘在 A40 上，評估都在 A40。[(ref: main Appendix S5)](https://arxiv.org/html/2612.02892v1#A5) [(ref: main Appendix S8)](https://arxiv.org/html/2612.02892v1#A8)

## 與書庫其他文章的關係

DiCT 也用 on-policy distillation 讓胸片 VLM 學習看得到 CT 的老師，但老師與學生看的影像不同、評估只有問答與量測；AdaOPD 則處理老師與學生看同一張胸片、卻因報告用語不同而讓 OPD 陷入重複的報告生成情境: [胸片 VLM 向 CT 老師學推理：一個主幹勝過重建 CT，另一個仍落後](2026-11-27-dict-cxr-vlm-ct-teacher-distillation.md)

ECDD 把「拿掉影像證據後答案支持該降多少」當成蒸餾目標，AdaOPD 則用「拿掉影像後老師評分還剩多少差距」量測用語落差、決定模仿與 OPD 的比重，兩者都以有無影像的老師輸出差來拆解蒸餾訊號: [答對了，但有沒有看圖？ECDD 把證據依賴蒸餾給 3B 醫療 VLM](2026-10-19-ecdd-medical-vlm-evidence-dependency-distillation.md)

## 實務的啟發

第一，從專科醫療模型蒸餾時，可以先量 language-style gap 再決定做法。論文報告這個探測在 128 個樣本上約需一張 GPU 一刻鐘，在 17 組老師–學生配對中，超過 2 nats 的都是窄領域專科模型（UniRG-CXR、Med-R1 的 CT／MRI／超音波專家、NV-Reason-CXR）。這是一個便宜的事前檢查，但作者自己也指出 gap 低於門檻不保證不需要 SFT。[(ref: main §5.5)](https://arxiv.org/html/2612.02892v1#S5.SS5) [(ref: main Appendix S3)](https://arxiv.org/html/2612.02892v1#A3)

第二，報告蒸餾的訓練監控值得加上 truncation 或 4-gram 重複率。論文的資料顯示 OPD 的損失可以一路下降、報告卻退化成重複，只看損失曲線會漏掉這種失效；這個量測方法可以直接借用，與採用哪一種蒸餾法無關。[(ref: main §1)](https://arxiv.org/html/2612.02892v1#S1) [(ref: main Fig. 4)](https://arxiv.org/html/2612.02892v1#S5.F4.fig1)

第三，AdaOPD 的增益應以自動指標上的方法比較來理解。它在三種報告設定都有最高的 MIMIC-CXR 平均，但對最強基線的逐 seed 優勢不一致，4B 學生上與 GKD、CHORD 互有勝負，學生距老師也還有明顯距離；要把蒸餾出的小模型用在任何臨床流程前，仍需要醫師審閱與不同 tokenizer、不同資料來源的驗證。

## References

- main — *AdaOPD: Mitigating Language-Style Gap in On-Policy Distillation for Medical VLM Post-Training*, arXiv HTML v1: <https://arxiv.org/html/2612.02892v1>
  - 深鏈：[§1](https://arxiv.org/html/2612.02892v1#S1)、[§3.1](https://arxiv.org/html/2612.02892v1#S3.SS1)、[§3.2](https://arxiv.org/html/2612.02892v1#S3.SS2)、[§3.3](https://arxiv.org/html/2612.02892v1#S3.SS3)、[§3.4](https://arxiv.org/html/2612.02892v1#S3.SS4)、[Fig. 2](https://arxiv.org/html/2612.02892v1#S3.F2)、[Fig. 3](https://arxiv.org/html/2612.02892v1#S3.F3)、[§4](https://arxiv.org/html/2612.02892v1#S4)、[§5](https://arxiv.org/html/2612.02892v1#S5)、[Table 1](https://arxiv.org/html/2612.02892v1#S5.T1)、[§5.1](https://arxiv.org/html/2612.02892v1#S5.SS1)、[Fig. 4](https://arxiv.org/html/2612.02892v1#S5.F4.fig1)、[Table 2](https://arxiv.org/html/2612.02892v1#S5.T2)、[§5.2](https://arxiv.org/html/2612.02892v1#S5.SS2)、[§5.3](https://arxiv.org/html/2612.02892v1#S5.SS3)、[§5.4](https://arxiv.org/html/2612.02892v1#S5.SS4)、[Table 3](https://arxiv.org/html/2612.02892v1#S5.T3)、[§5.5](https://arxiv.org/html/2612.02892v1#S5.SS5)、[Table 4](https://arxiv.org/html/2612.02892v1#S5.T4)、[§6](https://arxiv.org/html/2612.02892v1#S6)、[Appendix S3](https://arxiv.org/html/2612.02892v1#A3)、[Table S2](https://arxiv.org/html/2612.02892v1#A3.T2)、[Appendix S4](https://arxiv.org/html/2612.02892v1#A4)、[Table S4](https://arxiv.org/html/2612.02892v1#A4.T4)、[Appendix S5](https://arxiv.org/html/2612.02892v1#A5)、[Appendix S6](https://arxiv.org/html/2612.02892v1#A6)、[Appendix S7](https://arxiv.org/html/2612.02892v1#A7)、[Table S5](https://arxiv.org/html/2612.02892v1#A7.T5)、[Appendix S8](https://arxiv.org/html/2612.02892v1#A8)、[Appendix S14／Table S8](https://arxiv.org/html/2612.02892v1#A14)、[Appendix S15](https://arxiv.org/html/2612.02892v1#A15)
- abs — arXiv abstract page 2612.02892v1: <https://arxiv.org/abs/2612.02892v1>
- doi — 10.48550/arXiv.2612.02892: <https://doi.org/10.48550/arXiv.2612.02892>
- pdf — arXiv PDF v1: <https://arxiv.org/pdf/2612.02892v1>
- code — JornyWan/AdaOPD (GitHub): <https://github.com/JornyWan/AdaOPD>
- project — AdaOPD project page: <https://jornywan.github.io/AdaOPD/>

[Home](../) · [AI Papers](./)
