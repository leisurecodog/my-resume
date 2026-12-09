# 群聯 SoC 架構設計工程師 8100：面試準備（2026-12-09 收到邀約）

## 邀約資訊（2026-12-09 HR 來信）

- 實體面談，**竹南**（群義路 1 號，廣源科技園區），預計 **2 小時**。
- 可選時段：12/14、12/16、12/28 13:00；12/15、12/16、12/18、12/29 9:30。要回 3 個日期。
- HR 註記：團隊做 **SoC arch + Perf model**。→ 效能建模（SystemC TLM 效能模型）是核心，準備順序把「效能建模」提到第 2 位。
- 日期：2026-12-09 已回 HR：12/18 9:30、12/28 13:00、12/29 9:30，等確認。最壞情況 12/18，剩 9 天。

## JD 原文（使用者貼上，104 頁面未存 PDF）

**工作內容**：SoC 架構設計與分析團隊，從產品需求出發，做演算法設計、系統建模（如 SystemC）、效能與功耗分析、架構規劃與 SoC 系統整合。產品：企業級／車用／商用 SSD、UFS、AI 加速晶片、客製化 NRE。

- 系統與產品需求分析
- 演算法設計與軟硬體實作可行性評估
- 撰寫硬體／軟體規格文件
- SoC 架構設計（IP 功能定義、效能／功耗／資源規劃）
- 使用 SystemC 或其他建模工具進行系統模擬與分析
- 與 RTL、韌體、SoC 團隊合作，推動設計實現

**其他條件**：
- 熟悉演算法設計，具備系統與硬體思考能力
- 理解記憶體階層與快取（Cache）管理機制
- 熟悉 control/data path 架構設計與 bus traffic 分析
- 熟悉功耗分析與建模手法，能進行效能／資源預估
- 加分：DRAM、PCIe、NAND、UFS、AI 加速或大型 SoC 專案經驗

## 和已存的群聯 AI/SoC 職缺（fit-ranking #7、#9）差在哪

這份是**通用 SoC 架構**，AI 只是產品線之一；#7/#9 的基本條件要 AI 運算架構與 DL 框架原理。所以這份對 Alan 更合：SSD controller、NAND controller、DMA、SystemC 全部在主線上。缺口集中在「從 IP model 轉成架構分析」：要能用數字講頻寬、延遲、功耗、資源。

## 吻合 / 缺口

| JD 項目 | Alan 現況 | 準備重點 |
|---|---|---|
| SystemC 系統模擬 | 強（4 年、6 個 IP、VDK） | 把經驗講成「模型回答了什麼架構問題」 |
| control/data path、bus traffic | 有 NAND controller（register、DMA、arbitration）實作經驗，沒做過流量分析 | 頻寬估算、Little's law、outstanding、arbitration 對延遲的影響 |
| 記憶體階層與 cache | 課本程度 | cache 組織、write policy、AMAT；SSD 的 DRAM（L2P table、write buffer）與 DRAM-less HMB |
| 功耗分析與建模 | 無實務 | P = αCV²f + leakage、clock/power gating、DVFS、energy-per-transaction 建模、NVMe/PCIe/UFS 低功耗狀態 |
| 效能／資源預估 | 有 simulation speed profiling，沒做過架構預估 | 信封背面估算（back-of-envelope）練習 |
| 演算法設計 | 碩論 DL/CV | FTL（mapping、GC、wear leveling）、ECC 概念（LDPC 只到概念）、AI 的 matmul tiling |
| 加分：NAND／PCIe／UFS／DRAM | NAND 強、PCIe/NVMe 經由 SSD 有接觸 | NAND 時序參數、NVMe queue、UFS 架構、DRAM bank/row buffer |
| 規格文件 | 有讀 RTL spec 寫 model 的經驗 | 準備一個「我會怎麼寫 IP spec」的骨架 |

## 網路上查到的面試形式（樣本少，匿名，僅參考）

- 2022 群聯 SoC 架構設計工程師：第一關線上作答考題，之後報告碩士論文，主管依作答內容討論。（GoodJob）
- 2026 AI/SoC 架構設計工程師（竹南）：現場先筆試，再問碩論／專案。（interview.tw）
- 群聯面試常見：投影片報告自己的專案，主管就細節深挖（Dcard）；韌體職常見 C 白板題（GoodJob）。

結論：**準備筆試（C、計組、估算）＋ 一份 10–15 分鐘的專案投影片**。

## 準備順序（建議）

1. **專案投影片**（最高優先）：NAND controller model＋messaging IP＋simulation speed 優化。每頁都回答「data path 長怎樣、瓶頸在哪、我怎麼量的、數字是多少」。碩論 1–2 頁備用。
2. **SystemC 效能建模（Perf model）**：traffic generator、AT/LT 與 timing 精度取捨、latency/throughput/utilization 統計、contention 與 queueing 建模、模型怎麼和 RTL/silicon 校正（correlation）。這是 HR 點名的團隊主軸，也是你最容易拿分的地方。
3. **記憶體階層與 cache**：教學＋選擇題（照 study mode 80/20）。
4. **Bus traffic 與頻寬估算**：PCIe／NAND／DRAM 的頻寬換算、Little's law、AXI outstanding。
5. **功耗建模**：從公式到「怎麼在 SystemC model 裡掛 power」。
6. **SSD 架構全貌**：host → NVMe → FTL → NAND channel/way，DRAM 用途，UFS 和 NVMe 的差異。
7. **筆試補強**：C 指標／bit 操作、cache 計算題、一兩題演算法。

## 要能隨手算的數字（面試前自己再推一次）

- PCIe Gen4 x4 ≈ 16 GT/s × 4 × 128/130 ÷ 8 ≈ 7.9 GB/s；Gen5 x4 約兩倍。這只扣了 line encoding；再乘 TLP 效率（256 B payload 約 92%，Intel AN 855）≈ 7.3 GB/s，還要再扣 DLLP、流量控制等幾個百分點。
- L2P table（page-level，4 KB mapping，4 B entry）：1 TB → 256M entries → 約 1 GB DRAM，也就是業界「1 GB DRAM / 1 TB」的由來。
- Little's law：所需 outstanding = 頻寬 × 延遲 ÷ 每筆大小。例：16 GB/s、200 ns、64 B burst → 50 筆。
- Dynamic power ∝ α·C·V²·f：電壓降 10%，動態功耗約降 19%。

## 參考資料

- SSDExplorer（SystemC 的 SSD 全平台模型，可選抽象層級、分析 bus contention）：https://iris.polito.it/retrieve/handle/11583/2622079/70285/TCAD_FINAL.pdf
- Amber（MICRO 2018，模擬 SSD 內部 CPU、DRAM controller、system bus）
- LearnedFTL（page-level FTL、double read 問題、DRAM 容量限制）：https://arxiv.org/pdf/2303.13226
- 群聯面試心得：https://interview.tw/c/rpo3 、https://www.goodjob.life/experiences/641abcd8c36210001296368a

## 9 天計畫（以最早的 12/18 9:30 倒推，2026-12-09 訂）

投影片大綱 Alan 從第 1 天就自己並行寫，內容只有他知道。

| 日期 | 主題 | 形式 |
|---|---|---|
| 12/9–10 | SystemC 效能建模（perf vs functional model、traffic gen、統計、contention、correlation） | 教 → 選擇題 |
| 12/11 | 記憶體階層與 cache（含 SSD DRAM、HMB） | 教 → 選擇題＋cache 計算 |
| 12/12 | Bus traffic、頻寬估算、Little's law | 教 → 估算口述題 |
| 12/13 | 功耗分析與建模 | 教 → 選擇題 |
| 12/14 | SSD 架構全貌（NVMe、FTL、NAND、UFS） | 教 → 選擇題 |
| 12/15 | 投影片 review（架構面試官角度挑問題） | 口述 |
| 12/16 | 模擬面試：報告＋深挖＋估算題 | 口述 |
| 12/17 | 筆試演練（C、cache 計算）、輕鬆收尾 | 手寫 |

若 HR 排到 12/28 或 12/29，後段多出的時間補：AI 加速（matmul tiling）、DRAM bank/row buffer、PCIe/NVMe 細節。
