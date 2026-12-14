# 群聯 SoC 架構設計工程師 8100：面試準備（2026-12-09 收到邀約）

## 邀約資訊（2026-12-09 HR 來信）

- 實體面談，**竹南**（群義路 1 號，廣源科技園區），預計 **2 小時**。
- 可選時段：12/14、12/16、12/28 13:00；12/15、12/16、12/18、12/29 9:30。要回 3 個日期。
- HR 註記：團隊做 **SoC arch + Perf model**。→ 效能建模（SystemC TLM 效能模型）是核心，準備順序把「效能建模」提到第 2 位。
- 2026-12-09 已回 HR 三個時段；原定 12/18 9:30 竹南實體，**2026-12-14 更新為 12/18（五）10:00 線上面試**。

## JD（使用者提供，已對照 [104 群聯 8100 工作頁](https://www.104.com.tw/job/71wkf)）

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

## 面試最後的反問（12/18）

HR 說的是團隊方向，還不知道這個缺在團隊裡負責哪一段。只剩幾分鐘就問前兩題；面談中已經講過的直接跳過。

1. **最近一次架構決策**：「方便舉一個不涉及產品細節的例子嗎？最近團隊用 perf model 比較了哪些方案？最後怎麼選的？」
   - 接著問：「剛剛這個例子裡，這次招進來的人會負責哪一段？」聽是建模型、設計實驗、提出方案，還是也會跟 RTL、FW 一起定規格。
2. **前三個月**：「以我之前做 NAND controller 功能模型的背景，您最希望我先解決什麼問題？三個月後，做到什麼程度您會覺得我上手了？」
3. **如果主管說『架構跟建模都會做』**：「以最近一個專案來說，寫模型的人平常最花時間的是什麼？通常在規格還能改的時候就加入，還是規格定下來後才開始分析？」

**看對方聊到什麼，再挑一題追問**（例子是假設，不代表群聯內部做法）：

- **產品與範圍**：「這個缺一開始會接哪條產品線？主要負責自研 IP 的內部設計、CPU／記憶體子系統，還是跨 IP 的資料路徑？」
- **功耗、效能、面積（PPA）**：「假設加大 SRAM 能改善延遲，但會多占面積、增加功耗，這個角色要自己估到什麼程度？哪些數字會跟 RTL 團隊一起確認？」
- **軟硬體分工**：「如果瓶頸可以改 FW 排程，也可以改硬體仲裁，通常誰提方案、怎麼決定要改哪邊？」
- **模型精度**：「例如幾個 DMA 同時搶 DRAM，哪些地方需要逐拍看仲裁，哪些只要估每筆交易占用多久？怎麼判斷精度夠做決定？」若用 TLM-2.0，再追問哪些地方用 LT／AT。
- **校正與整合**：「模型跑出的結果會拿什麼來比對？如果跟實測有落差，通常誰一起查？」再問：「模型也需要跟 RTL 同步跑，或在跑的時候直接接 FPGA／實體板卡嗎？」
- **日常與時程**：「最近一次專案接近定規格或晶片回來時，這個角色主要在忙什麼？跟平常的工作節奏差多少？」
- **AI 開發工具**：先問工程師「團隊有核准哪些 AI coding 工具？公司程式碼或規格文件的使用限制是什麼？」有開放再問主管或 HR「是公司統一授權，還是每人有每月額度？額度大概多少？」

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
| Virtual Memory／MMU／TLB（2026-12-12 補查新增） | 課本程度；做過 register／interrupt，沒做過位址轉換 | `study/soc-perf-model-quiz.md` P9：VPN／offset、多層頁表、TLB reach、page fault、IOMMU、客製 MMU 設計空間 |
| Pipeline／Throughput 白板題（同上） | 有 SystemC 時序概念，沒有手算過 | P10：切 stage 的算術、CPI、valid／ready、級間 FIFO 深度 |
| 元件延遲、並行資料量／競爭分析 | NAND controller 有 arbitration 實作經驗 | P6 outstanding／in-flight 估算；P10 §5 競爭分析是自編延伸 |
| IP 中斷機制（延伸練習） | 有 interrupt 實作經驗 | P9 §8：status／enable／clear、W1C、level vs edge。另一個同代號職缺的摘要提到此職責，非目前 104 JD 的明列項目 |

## 網路上查到的面試形式（樣本少，匿名，僅參考）

下方補查表有原帖查核狀態；未核實的流程只用來規劃練習。

- 2022 群聯 SoC 架構設計工程師：第一關線上作答考題，之後報告碩士論文，主管依作答內容討論。（GoodJob）
- 2026 AI/SoC 架構設計工程師（竹南）：現場先筆試，再問碩論／專案。（interview.tw）
- 群聯面試常見：投影片報告自己的專案，主管就細節深挖（Dcard）；韌體職常見 C 白板題（GoodJob）。

準備筆試（C、計組、估算）與專案投影片；**10–15 分鐘是練習長度，不是面試方給的規定**。

### 2026-12-12 補查（面試確定為下週五 12/18 9:30）

**來源限制**：已讀前兩列的原帖；它們是匿名自述，不代表本次題目會相同。第 3–5 列仍僅作為摘要線索。

| # | 來源 | 職缺 | 可用線索 | 查核狀態 |
|---|---|---|---|---|
| 1 | [Dcard《2024 面試心得》](https://www.dcard.tw/f/tech_job/p/255671545) | **群聯 SoC 架構設計工程師 8100**（線上一面） | PPT 及 AI／RTL 追問；**Virtual Memory／MMU** 觀念與 **Pipeline／Throughput** 白板題，未列具體題目 | 已核原帖；同職稱但僅一個個案 |
| 2 | [Dcard《2026 夏面試心得》](https://www.dcard.tw/f/tech_job/p/261997909) | 群聯兩個 FW、一個 Arch | 先筆試；合述依元件 latency 估並行資料量、情境除錯。沒有逐題標出部門；白板 coding、圖形邏輯等是作者另外提到的 **FW** 題型 | 已核原帖；不能把 FW 題當成 8100 題 |
| 3 | Interview.tw（2026） | AI/SoC 架構設計工程師（竹南） | 先筆試、問碩士專案的線索 | 未核原文 |
| 4 | GoodJob（2022） | SoC 架構設計工程師 | 線上作答、報碩論、主管針對作答討論 | 未核原文 |
| 5 | 1111 同代號 CPU／IP 微架構職缺 | 另一個 JD，非面試心得 | 摘要提到客製 MMU 與 IP 中斷 | 未核原 JD，不等於本次工作內容或考題 |

**目前沒核實的**：SystemC TLM、功耗、AXI、SSD／FTL／PCIe／UFS 的口試原題，以及本次 PPT 分鐘數、是否有英文或邏輯測驗。沒有公開證據不等於一定不考。

**防禦性題型（群聯韌體／數位 IC 職缺的常見題，不是架構職直接回報）**：C 的 bit 操作（set／clear／toggle／get）、macro 括號陷阱、`sizeof(struct)` 對齊、指標算術、`volatile`、endianness、linked list 反轉、binary search；數位部分的 CDC／Async FIFO／Gray code、setup／hold、clock gating、pipeline、cache mapping。對應教材 P11、P12。

**準備方向**：P9、P10 對應 2024 同職稱回報；P6 的 in-flight 資料量也對應 2026 合述的情境。P11、P12 是補強，不能稱為原題。

### Bus protocol（可選備查，非新增讀書項目）

JD 明列 control/data path 和 bus traffic 分析，沒有指定 AMBA 協定。目前未核實 8100 考過 AXI、AHB、APB 或 CHI 細節。原定的 P6 頻寬、在飛筆數與仲裁估算照舊，不另排協定或波形練習。

- **若被追問履歷上的 AMBA 經驗**：`study/soc-perf-model-quiz.md` P6 §1–§2 可查 AXI4／Lite、APB、AHB-Lite 與 CHI 的差異。讀過 [CI-700](https://www.arm.com/products/silicon-ip-system/corelink-interconnect/ci-700) 文件、做過 IP 整合，不說成寫過 coherent interconnect。
- **專案追問**：區分 NAND controller 內部仲裁和系統 bus 仲裁；區分減少模擬器喚醒與改善硬體吞吐。若要把功能模型拿來做架構預估，說明會補哪些共享資源、量什麼、如何用同一組 workload 和 RTL 比對，未做過的用條件式。
- **筆試備用**：參考資料的 [GoodJob 原文](https://www.goodjob.life/experiences/641abcd8c36210001296368a) 標題是「韌體工程師 0901」，內文提到架構部、C 對齊、指標、bit 操作及 FTL；不是上表第 4 列同職稱的佐證，不能當 8100 原題。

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

## 2026-12-12 重排建議（12/18 9:30，剩 6 天；Alan 可改）

**閱讀狀態以 `tasks/handoff.md` 為準**。Alan 已決定 P3 後先讀 P9；以下其餘順序為面試準備建議。

| 優先級 | 內容 | 為什麼 |
|---|---|---|
| **Tier 1** | **P3**（cache 前置）→ **P9**（MMU／TLB／IOMMU／中斷）→ **P10**（pipeline／throughput／contention）＋ **P6 §2–§3**（outstanding／仲裁） | 2024 同職稱一面回報 MMU 與 Pipeline；2026 跨部門回報提到依 latency 估並行資料量，未說哪個部門出題 |
| **Tier 2**（HR 點名主軸） | **P5**、**P6**（頻寬估算、outstanding）、**P4**（SSD 記憶體階層）、P8 的建模部分 | HR 註記團隊是 `SoC arch + Perf model`，JD 明列 bus traffic、記憶體階層、效能／功耗預估；但公開心得查不到口試原題 |
| **Tier 3**（補強） | **P11**（C）、**P12**（CDC／FIFO／時序）、P7（功耗基礎） | 沒有核實的 8100 原卷；H1–H4 視時間選練 |
| **自己動手** | 專案投影片（NAND controller＋messaging IP＋simulation speed）、P-O6 深挖演練 | 同職缺回報提到 PPT 與內容追問；2026 Arch 回報深入問自我介紹 |

**每日建議（一次只帶一小節、Alan 說讀完才推進）**：

| 日期 | 內容 |
|---|---|
| 12/12（六） | P3（接上次進度）；有餘裕再看 P9 §1–§2 |
| 12/13（日） | P9（含 §8 中斷） |
| 12/14（一） | P10；白板題要自己在紙上畫一次；口述 P-O3 |
| 12/15（二） | P6 §2–§3（outstanding／仲裁）＋ P5；口述 P-O4、P-O5 |
| 12/16（三） | P4、P8 建模部分；投影片完稿 |
| 12/17（四） | P11、P12 快速掃過＋H1–H2 手寫；P-O6 投影片深挖演練 |
| 12/18（五）上午 | 不學新東西，只看自己的投影片與錯題 |

若 HR 實際排到 12/28 或 12/29，後段多出的時間補：P7、AI 加速（matmul tiling）、DRAM bank／row buffer、PCIe／NVMe 細節。
