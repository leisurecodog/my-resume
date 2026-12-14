# SoC 架構／效能建模題庫（群聯 SoC arch + Perf model 面試準備，2026-12-09 起）

依 study mode：預設為**純讀書模式**（讀教學導讀、隨時提問討論，問答釐清直接補回導讀）；切換到**測驗模式**時再做題（選擇題約 80%，每題寫一句理由並自己檢查理由推不推得出選擇；口述約 20%）。
SystemC 範例用本機 SystemC 2.3.3、`-std=c++11` 實跑。P9–P12 範例用 C 或 C++11，不需 SystemC；輸出與假設見各節。

```
S=/home/alan/cpp_practice/side_project/uArch/systemc-2.3.3
g++ -std=c++11 -O2 -I$S/include x.cpp -L$S/lib-linux64 -lsystemc -Wl,-rpath,$S/lib-linux64 -o x
```

---

## 教學導讀

### P1：Performance model 和 functional model 差在哪

| | Functional model（你做過的 IP model / VDK） | Performance model（這個團隊做的） |
|---|---|---|
| 回答的問題 | 行為對不對？韌體能不能跑？ | 頻寬夠不夠？延遲多少？瓶頸在哪？要幾個 channel、多大 buffer？ |
| 資料 | 真的搬資料、算 register 值 | 常常只帶 size、address、timestamp（「token」），不搬內容 |
| 時間 | LT 粗略即可，求模擬快 | 時間就是輸出，要準（AT、cycle-approximate，或對過 RTL 的參數） |
| 輸入 | 韌體、測試程式 | workload：trace（實際錄下來的存取序列）或 synthetic（參數化產生器） |
| 輸出 | pass / fail、log | latency（平均、p99、max）、throughput、utilization、queue 深度 |
| 怎麼用 | 交給 FW 開發 | 掃參數（design space exploration）做架構決策 |

一個 perf model 通常四塊：**traffic generator**（負載）、**resource model**（bus、memory、queue、arbiter，核心是「被佔用多久」）、**statistics**（量測）、**校正 correlation**（和 RTL／silicon 對數字，確認 model 可信）。

**面試用語：functional、cycle-accurate、LT、AT 不是四選一。** 分開問模型要回答什麼（功能、效能或兩者）、時間要多準（例如仲裁結果是否要逐拍對得上），以及若用 TLM-2.0，交易如何表達時間（[LT／AT 建模風格](https://github.com/accellera-official/systemc/tree/main/examples/tlm)）。例如下面的 bus 能估排隊時間，並不代表它能重現每一拍誰拿到 bus。拿相同負載的 RTL／實測數據事後比對（correlation），也不表示兩邊需要在執行時連動（co-simulation）。

### 範例：兩個 master 共用一條 16 B/ns 的 bus

Bus 不搬資料，只記「忙到什麼時候」（`busy_until`），每筆 64 B 佔 4 ns。延遲 = 排隊等待 + 傳輸時間。

```cpp
#include <systemc>
#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <random>
#include <algorithm>
using namespace sc_core;

// 共享 bus：只模擬「佔用多久」，不搬資料
struct Bus {
  double bytes_per_ns;
  sc_time busy_until = SC_ZERO_TIME;
  sc_time busy_total = SC_ZERO_TIME;
  explicit Bus(double bw) : bytes_per_ns(bw) {}
  // 回傳這筆 transaction 的延遲 = 排隊等待 + 傳輸時間
  sc_time reserve(unsigned bytes) {
    sc_time now   = sc_time_stamp();
    sc_time start = (now > busy_until) ? now : busy_until;
    sc_time dur(bytes / bytes_per_ns, SC_NS);
    busy_until  = start + dur;
    busy_total += dur;
    return busy_until - now;
  }
};

// 固定速率的 traffic generator（open-loop：不等回應就發下一筆）
SC_MODULE(Gen) {
  Bus* bus = nullptr;
  sc_time period;
  bool random_gap = false;  // true：間隔為指數分佈（平均仍是 period）
  std::mt19937 rng{1};
  int count = 0;
  double lat_sum = 0, lat_max = 0;
  SC_CTOR(Gen) { SC_THREAD(run); }
  void run() {
    for (int i = 0; i < count; ++i) {
      double lat = bus->reserve(64).to_seconds() * 1e9;
      lat_sum += lat;
      if (lat > lat_max) lat_max = lat;
      if (random_gap) {
        std::exponential_distribution<double> gap(1.0 / period.to_seconds());
        wait(sc_time(gap(rng), SC_SEC));
      } else {
        wait(period);
      }
    }
  }
};

int sc_main(int argc, char* argv[]) {
  double period_ns = (argc > 1) ? std::atof(argv[1]) : 10.0;
  Bus bus(16.0);  // 16 B/ns，一筆 64 B 佔 4 ns
  bool rnd = (argc > 2) && std::strcmp(argv[2], "rand") == 0;
  Gen a("a"), b("b");
  b.rng.seed(2);
  for (Gen* g : {&a, &b}) { g->bus = &bus; g->period = sc_time(period_ns, SC_NS); g->count = 100000; g->random_gap = rnd; }
  sc_start();
  double sim_ns = std::max(sc_time_stamp(), bus.busy_until).to_seconds() * 1e9;
  std::printf("%s period=%4.1f ns  offered=%5.1f%%  util=%5.1f%%  avg_lat=%7.1f ns  max_lat=%7.1f ns\n",
              rnd ? "rand " : "fixed", period_ns, 2 * 4.0 / period_ns * 100,
              bus.busy_total.to_seconds() * 1e9 / sim_ns * 100,
              (a.lat_sum + b.lat_sum) / 200000, std::max(a.lat_max, b.lat_max));
  return 0;
}
```

實跑輸出（每個 master 各 100,000 筆；`fixed` 為固定間隔，`rand` 為指數分佈間隔、平均相同）：

```
fixed period=20.0 ns  offered= 40.0%  util= 40.0%  avg_lat=    6.0 ns  max_lat=    8.0 ns
fixed period=10.0 ns  offered= 80.0%  util= 80.0%  avg_lat=    6.0 ns  max_lat=    8.0 ns
fixed period= 8.9 ns  offered= 89.9%  util= 89.9%  avg_lat=    6.0 ns  max_lat=    8.0 ns
fixed period= 8.0 ns  offered=100.0%  util=100.0%  avg_lat=    6.0 ns  max_lat=    8.0 ns
fixed period= 6.0 ns  offered=133.3%  util=100.0%  avg_lat=100005.0 ns  max_lat=200006.0 ns
rand  period=20.0 ns  offered= 40.0%  util= 40.0%  avg_lat=    5.3 ns  max_lat=   32.1 ns
rand  period=10.0 ns  offered= 80.0%  util= 80.0%  avg_lat=   12.1 ns  max_lat=   78.6 ns
rand  period= 8.9 ns  offered= 89.9%  util= 89.9%  avg_lat=   21.9 ns  max_lat=  158.2 ns
rand  period= 8.0 ns  offered=100.0%  util=100.0%  avg_lat= 1367.9 ns  max_lat= 2404.9 ns
rand  period= 6.0 ns  offered=133.3%  util=100.0%  avg_lat=100915.0 ns  max_lat=200675.4 ns
```

讀這張表的三個重點：
1. **固定間隔也會排隊，但本例不跨批累積**：兩個 master 都先發再 `wait(period)`，所以每批同時到。兩筆各等 0、4 ns，加上各自的 4 ns 傳輸，平均延遲是 `(4 + 8) / 2 = 6 ns`。只要週期 ≥ 8 ns，下批到時 bus 已能接手。若把第二個 master 錯開 4 ns，兩筆就都不用等。參考 [SystemC 2.3.3 初始化](https://github.com/accellera-official/systemc/blob/2.3.3/src/sysc/kernel/sc_simcontext.cpp#L751-L773)。
2. **隨機到達時延遲在飽和前就非線性上升**：80% → 12.1 ns、90% → 21.9 ns。這和排隊理論 M/D/1 的公式吻合：等待時間 Wq = ρ·S / (2(1−ρ))，S = 4 ns，ρ = 0.8 時 Wq = 8 ns，加上傳輸 4 ns 得 12 ns。架構含義：**利用率要留 headroom**，不要規劃在 100%。
3. **超過 100%（offered 133%）延遲無上限**：open-loop generator 不管回應一直發，queue 一直長。真實 master 有 outstanding 上限（closed-loop），會自己被壓慢，這時延遲由 Little's law 決定：outstanding = throughput × latency。

### P2：排隊理論最小工具箱（ρ、Little's law、1/(1−ρ)、Kingman）

面試不會要你推導，但要會**用**這四個東西估算。

**名詞**：一個 server（bus、DRAM channel、NAND die）＋前面一條 queue。
- λ（lambda）：平均到達率，每單位時間來幾筆。
- S：每筆的服務時間（佔用 server 多久）。
- **ρ = λ × S**：單一 server 的需求負載（`S` 取平均值）。穩態且不丟請求時等於忙碌比例，實際忙碌比例最多 100%。無背壓、無限佇列下，`ρ > 1` 會一直積壓；`ρ = 1` 是臨界點，M/D/1 沒有有限的穩態平均等待，但 P1 固定每 8 ns 到兩筆，剛好做完，不會越積越多。
- 記號 A/S/c：到達分佈／服務分佈／server 數。**M** = 隨機（Poisson，間隔是指數分佈），**D** = 固定。M/D/1 = 隨機到達、固定服務時間、一個 server。

**工具 1：Little's law　L = λ × W**
系統裡平均有幾筆（L）＝ 實際進入系統的速率（λ）× 每筆在系統裡待多久（W）。不限定分佈，但要對同一批流量、同一段系統取存在且有限的長期平均；被入口擋下的請求不算進入。[MIT §4.4](https://web.mit.edu/urban_or_book/www/book/chapter4/4.4.html)
例：SSD 目標 1M IOPS，每筆延遲 100 µs → 平均要有 1e6 × 100e-6 = **100 筆在飛**（queue depth / outstanding）。

**工具 2：等待時間和 ρ/(1−ρ) 成正比**
直覺：burst 來時堆出一段積壓，server 只能用「空閒的那 (1−ρ)」去消化它。積壓 10 ns 的工作：ρ = 0.8 有 20% 空閒，要 50 ns 才清完；ρ = 0.9 要 100 ns；ρ = 0.99 要 1000 ns。

| ρ | 0.5 | 0.7 | 0.8 | 0.9 | 0.95 | 0.99 |
|---|---|---|---|---|---|---|
| ρ/(1−ρ) | 1 | 2.3 | 4 | 9 | 19 | 99 |

**工具 3：Kingman 近似式（把變異度放進來）**

```
Wq ≈ [ρ/(1−ρ)] × [(Ca² + Cs²)/2] × S
```
Ca、Cs 是到達間隔、服務時間的變異係數（標準差 ÷ 平均）。固定 = 0，Poisson（指數分佈）= 1，比 Poisson 更 burst 的流量 > 1。
M/D/1：Ca = 1、Cs = 0 → Wq = ρ·S / (2(1−ρ))，就是教材範例對上的那條。

**算一次範例**（對應 P1 程式碼中 `Gen a("a"), b("b")` 各設 `period = 10 ns`、`rand` 模式；2026-12-11 Alan 提問補充 `λ` 拆解）：
1. **單一 master 的平均到達率**：每 `10 ns` 平均發 `1` 筆（間隔 `T = 10 ns` 與速率 `λ = 1/T` 互為倒數）→ `λ_a = 1 筆 ÷ 10 ns = 0.1 筆/ns`，`λ_b = 0.1 筆/ns`。
2. **兩路匯進同一條共用 bus，總到達率相加**：站在 bus 入口往外看，每 `10 ns` 平均收到 A 的 1 筆＋B 的 1 筆＝共 2 筆 → `λ = λ_a + λ_b = 2 × (1 / 10 ns) = 0.2 筆/ns`（等價於平均每 `5 ns` 進來 1 筆；且兩股獨立 Poisson 流合併後依然是 Poisson 流，所以可以直接套單一 `M/D/1` 公式）。
3. **代回 Kingman / M/D/1 公式**（`Wq = [ρ/(1−ρ)] × [(Ca² + Cs²)/2] × S`；注意算式裡出現兩個 `4` 意義不同）：
   - 單筆服務時間：`S = 64 B ÷ 16 B/ns = 4 ns`
   - 利用率與塞車倍率：`ρ = λ × S = 0.2 × 4 = 0.8` → `ρ/(1−ρ) = 0.8 / (1 − 0.8) = 4`（無單位）
   - 變異度因子：隨機 Poisson 到達 `Ca = 1`、固定服務時間 `Cs = 0` → `(1² + 0²) / 2 = ½`（物理直覺：隨機撞進來時，平均剛好撞到正在傳那筆的「正中間」，剩餘時間只有 `½ S`）
   - 相乘得平均排隊等待：`Wq = [ρ/(1−ρ) = 4] × [(Ca²+Cs²)/2 = ½] × [S = 4 ns] = 8 ns`
   - 加上自己被傳輸的時間 `S = 4 ns` → 總延遲 `W = 8 + 4 = 12 ns`（P1 實跑 `12.1 ns`）。Little's law：`L = 0.2 × 12.1 ≈ 2.4` 筆在系統裡。

**陷阱**
- 公式給的是**平均**，p99 會大很多（範例 90% 時平均 22 ns、max 158 ns）。
- 上面的 M/D/1 等待公式與 Kingman 近似用在 `ρ < 1` 的穩態，這不是 Little's law 的限制。每個 server 要用自己的到達率與平均服務時間算負載。
- 真實流量常比 Poisson 還 burst（Ca > 1），實際延遲比 M/D/1 估的更差。
- 經驗法則：延遲敏感的資源常規劃在 ρ ≈ 0.7–0.8 以下。**這不是任何標準或規範定的**，是排隊曲線的「膝蓋」加上工程習慣；實際門檻要由延遲目標反推（2026-12-09 Alan 問「八成誰規定的」後補）：
  - 例：S = 4 ns、M/D/1，要求平均總延遲 ≤ 12 ns → Wq ≤ 8 → 2ρ/(1−ρ) ≤ 8 → **ρ ≤ 0.8**；要求 ≤ 8 ns → Wq ≤ 4 → **ρ ≤ 2/3**（約 66.67%，直接取 67% 已超標）。p99 要另外看延遲分佈，不能用平均公式保證。
  - 另一個常被混在一起的「八成」：DRAM、PCIe 的**可達效率**本來就到不了峰值（DRAM refresh、row miss、讀寫切換；PCIe 的封包標頭與流量控制）。這是硬體開銷，和排隊 headroom 是兩回事，估算時兩個要分開乘。
  - 網路查證（2026-12-09）：Kingman 式出自 Kingman 1961（[Wikipedia](https://en.wikipedia.org/wiki/Kingman%27s_formula)）；「70–80% 是膝蓋」只見於部落格／wiki 類二手資料（[John D. Cook](https://www.johndcook.com/blog/?p=1395)、[grokdevops](https://grokdatum.github.io/grokdevops-wiki/library/mental-models/system-behavior/queueing-theory)），沒有一手規範。PCIe TLP 效率：Intel AN 855 以 256 B payload、20 B 開銷算出約 92%（[Intel](https://www.intel.com/content/www/us/en/docs/programmable/683504/current/throughput-for-posted-writes.html)），Microchip 表列 128 B 約 86%、256 B 約 92%（[Microchip](https://onlinedocs.microchip.com/oxy/GUID-E54C85EF-C33B-4E1E-A006-276B04B0FF9B-en-US-12/GUID-F670E97B-3E86-4B54-9A66-270D8BB424BB.html)）。DRAM 沒找到一個公認的效率百分比，只有分項：refresh 約 1%（專利背景段）、讀寫切換約 22 ns（[HPCA 2026](https://fast.cc.gatech.edu/papers/HPCA_2026_3.pdf)）、row hit rate 依 workload 8–95%（[ISCA 99](https://pages.cs.wisc.edu/~markhill/restricted/isca99_dram.pdf)）；效率定義也因來源而異（[MOBS 2009](https://people.ece.ubc.ca/aamodt/papers/gyuan.mobs2009.pdf)：非閒置時間中資料腳位在傳輸的比例）。

### 常見陷阱
- **只看平均**：架構規格常看 p99 或 max latency（例如 QoS、即時性要求）。
- **沒有 warm-up**：開頭 queue 是空的，統計要扣掉暖機期。
- **LT + temporal decoupling 可能誤判 contention**：initiator 可在同步前用自己的 local time 往前跑。若漏算別人佔用 bus 的時間，延遲會偏低；若按呼叫順序預約，較晚到的交易反而先佔位，也可能偏高。P1 用全域時間排隊，沒有這段時間差。參考 [SystemC 2.3.3 `tlm_quantumkeeper`](https://github.com/accellera-official/systemc/blob/2.3.3/src/tlm_utils/tlm_quantumkeeper.h#L86-L140)。
- **沒有校正**：model 跑得出數字不代表數字對。要用同一份 workload 對 RTL sim 或 silicon，訂誤差目標（例如 ±10%），差太多就找漏掉的機制（DRAM refresh、arbitration 策略、pipeline bubble）。

### P3：記憶體階層與 Cache（組織、Write Policy、AMAT、DMA 一致性）

#### 1. 為什麼要有記憶體階層
快的記憶體（片上 SRAM）面積大、貴、耗電，做不大；便宜又大的記憶體（DRAM、NAND Flash）物理延遲高很多。以典型數量級來看：
- 片上 L1 / Controller SRAM：約 **1–5 ns**（KB 到數 MB）
- L2 / L3 Cache：約 **5–20 ns**（數百 KB 到數十 MB）
- 板載 DRAM：約 **50–100 ns**（數百 MB 到數十 GB）
- TLC NAND Flash 讀取（tR）：約 **數十 µs**（TB 級，比 SRAM 慢了四個數量級）

分層能成立靠的是程式存取的兩個局部性（locality）：
- **Temporal locality（時間局部性）**：剛用過的資料／指令，不久後很可能再用（例如迴圈變數、熱區 mapping entry）。
- **Spatial locality（空間局部性）**：摸了位址 `X`，接下來很可能摸 `X+4`、`X+8`（例如陣列掃描、連續封包）。所以 cache 搬資料不是 1 byte 1 byte 搬，而是一次搬一整條 **cache line**（常見 64 B）。

#### 2. Cache 組織：把位址切三段（`Tag` / `Index` / `Offset`）
硬體拿到一個實體位址，把它從低位到高位切成三塊，直接用 bit 索引 SRAM：

以 **32 KB（32,768 B）cache、64 B cache line、4-way set-associative、32-bit 位址**為例：
- **Offset（低 6 bits，`addr[5:0]`）**：一條 cache line 有 64 B = 2⁶ B，用來指這條 line 裡的第幾個 byte。
- **Index（中 7 bits，`addr[12:6]`）**：整個 cache 共有 32,768 ÷ 64 = **512 條 line**；每 4 條編成 1 個 set（4-way）→ 512 ÷ 4 = **128 個 set**（2⁷），用來選出「要去哪一櫃找」。
- **Tag（高 19 bits，`addr[31:13]`）**：剩下 32 − 7 − 6 = **19 bits**。同一個 set 裡有 4 個格子（4 ways），硬體同時把這 4 格的 `Tag` 和 `Valid` bit 拿出來跟位址的 Tag 比對；有一個對上且 `Valid = 1` 就是 **Hit**，四個都沒中就是 **Miss**。

**Tag 釐清（2026-12-12 Alan 提問：「看不懂 Tag 在幹嘛」）**：Index 只說「去哪一櫃」，但**很多位址共用同一櫃**；Tag 就是貼在格子上的「這格現在住的是誰」名牌，用來分辨櫃裡那條 line 到底是不是你要的位址。迷你例子：8-bit 位址、16 B line、4 個 set、1-way → `Offset` 4 bits、`Index` 2 bits、`Tag` 2 bits。`0x10`(`00|01|0000`)、`0x50`(`01|01|0000`)、`0x90`(`10|01|0000`)、`0xD0`(`11|01|0000`) 的 Index 都是 `01`，搶同一格；格子只放得下一條，靠存下來的 Tag（`00`/`01`/`10`/`11`）判斷現在放的是哪一個。查 `0x50` 時：去 set 1 → 格子 Tag 是 `00` → 不等於 `01` → Miss（裡面放的是 `0x10` 那條）。不存 Tag 就會把別人的資料當成自己的。位址裡已經被 Index、Offset 用掉的位元不必存，所以 Tag 只存「剩下的高位」。

**4-way 迷你例子（2026-12-12 Alan 要求，本機用上方 `Cache` 類別 `Cache(128, 16, 4)` 實跑驗證）**：8-bit 位址、128 B cache、16 B line、4-way → 8 條 line ÷ 4 = 2 個 set → `Tag` 3 bits `addr[7:5]` | `Index` 1 bit `addr[4]` | `Offset` 4 bits `addr[3:0]`。序列 `0x00 0x20 0x40 0x60 0x20 0x80 0x00 0x24 0x10` 的結果：前四個都進 set 0、Tag 分別 `000/001/010/011`，四格各放一條（4 次 cold MISS，1-way 的話只會剩一條）；`0x20` HIT；`0x80`（Tag `100`）第五個搶 set 0，踢掉最久沒用的 `0x00`（LRU）→ MISS；`0x00` 回來又 MISS，踢掉此時最久沒用的 `0x40`；`0x24` 與 `0x20` 同 Tag 同 Index、只差 Offset → HIT（空間局部性）；`0x10`（`addr[4]=1`）去 set 1 → cold MISS。重點：way 數 = 同一個 Index 能同時住幾個不同 Tag；第 way+1 個才開始互踢。

架構開銷提醒：除了 64 B（512 bits）資料本體，每條 line 還得在 Tag SRAM 裡多存 19-bit Tag + 1-bit Valid + 1-bit Dirty（Write-Back 時），再加上每個 set 的替換狀態（如 LRU / pseudo-LRU bits）。Way 數越高，每次查詢要平行啟動的比較器與 SRAM 讀取越多，功耗和 hit time 都會上升。

#### 3. 3C Miss 分類與衝突實測（Conflict Miss）
把 miss 原因分成三類，才知道該怎麼改架構：
1. **Compulsory（Cold）miss**：這條 cache line 第一次被摸到，不管 cache 多大都一定 miss。解方：加大 line size（吃空間局部性）或硬體 prefetcher。
2. **Capacity miss**：程式當下活躍的資料量（working set）大於整個 cache 容量，就算全關聯（fully-associative，任何 line 都能放任意格）也塞不下。解方：加大 cache 容量或改演算法（例如 tiling）。
3. **Conflict miss**：整個 cache 明明很空，但多個熱門位址的 `Index` 撞在一起，反覆把對方踢出同一個 set（ping-pong thrashing）。解方：提高 associativity（1-way → 4-way/8-way），或把陣列起點微調（padding）錯開 `Index`。

**實跑小範例（本機 `g++ -std=c++11 -O2` 實測）**：同樣 32 KB、64 B line 的 cache，迴圈依序讀兩個各 4 KB（共 8 KB，遠小於 32 KB）的 `float[1024]` 陣列 `A[i]`、`B[i]`：

```cpp
#include <cstdint>
#include <cstdio>
#include <vector>

struct Cache {
  unsigned offset_bits, index_bits, tag_bits, ways;
  uint32_t index_mask;
  struct Line { bool valid; uint32_t tag; uint64_t lru; };
  std::vector<std::vector<Line>> sets;
  uint64_t tick = 0, accesses = 0, misses = 0;

  static unsigned log2u(unsigned x) { unsigned n = 0; while (x >>= 1) ++n; return n; }

  Cache(unsigned size_b, unsigned line_b, unsigned w) : ways(w) {
    unsigned num_sets = (size_b / line_b) / w;
    offset_bits = log2u(line_b);
    index_bits  = log2u(num_sets);
    tag_bits    = 32 - offset_bits - index_bits;
    index_mask  = num_sets - 1;
    sets.assign(num_sets, std::vector<Line>(w, Line{false, 0, 0}));
  }

  void access(uint32_t addr) {
    ++accesses; ++tick;
    uint32_t idx = (addr >> offset_bits) & index_mask;
    uint32_t tag = addr >> (offset_bits + index_bits);
    auto& set = sets[idx];
    for (auto& line : set) {
      if (line.valid && line.tag == tag) { line.lru = tick; return; }
    }
    ++misses;
    unsigned victim = 0;
    for (unsigned i = 0; i < ways; ++i) {
      if (!set[i].valid) { victim = i; break; }
      if (set[i].lru < set[victim].lru) victim = i;
    }
    set[victim] = Line{true, tag, tick};
  }
};

void run_case(const char* label, unsigned ways, uint32_t baseA, uint32_t baseB) {
  Cache c(32768, 64, ways);  // 32 KB, 64 B line
  for (uint32_t i = 0; i < 1024; ++i) {
    c.access(baseA + i * 4);
    c.access(baseB + i * 4);
  }
  std::printf("%-22s  tag=%2u idx=%u off=%u  misses=%4llu/%llu (%6.2f%%)\n",
              label, c.tag_bits, c.index_bits, c.offset_bits,
              static_cast<unsigned long long>(c.misses),
              static_cast<unsigned long long>(c.accesses),
              100.0 * c.misses / c.accesses);
}

int main() {
  run_case("1-way (+32KB stride)",  1, 0x0000, 0x8000);
  run_case("4-way (+32KB stride)",  4, 0x0000, 0x8000);
  run_case("1-way (+32KB+64B pad)", 1, 0x0000, 0x8040);
  return 0;
}
```

實跑輸出（`/usr/bin/g++ -std=c++11 -O2 -Wall -Wextra`）：

```
1-way (+32KB stride)    tag=17 idx=9 off=6  misses=2048/2048 (100.00%)
4-way (+32KB stride)    tag=19 idx=7 off=6  misses= 128/2048 (  6.25%)
1-way (+32KB+64B pad)   tag=17 idx=9 off=6  misses= 128/2048 (  6.25%)
```

解讀：`A` 和 `B` 合計只佔 8 KB，但起點剛好差 32 KB（2 的次方常見踩坑），在 1-way direct-mapped 裡 `A[i]` 和 `B[i]` 每次都撞到同一個 set，把剛拉進來的 64 B line 互相踢掉，連下一輪同條 line 的 `A[i+1]` 都吃不到空間局部性，miss rate 飆到 **100%**。換成 4-way 或把 `B` 錯開 64 B（1 條 line），就只剩每 16 個 `float` 一次的 cold miss（128/2048 = **6.25%**）。

#### 4. Write Policy（寫入策略：Hit 與 Miss 兩組選擇）

| 情境 | 策略 | 做法 | 優缺點與常見搭配 |
|---|---|---|---|
| **Write Hit** | **Write-Through（寫穿）** | 更新 cache，也將寫入送往下一層 | 不必等 dirty line 被替換；有 write buffer 時，下一層不一定立即可見，也不一定每筆都到 DRAM |
| **Write Hit** | **Write-Back（回寫）** | 只寫 cache 並標 `Dirty = 1`，等這條 line 被替換（evict）或 flush 時才整條寫回 | 同條 line 反覆改寫只消耗一次下一層寫頻寬；但需要 dirty bit，且多 master／DMA 要處理一致性 |
| **Write Miss** | **Write-Allocate（寫配置）** | 在 cache 配置該 line；常見做法是取回舊資料並取得寫入權（**RFO, Read-For-Ownership**） | 常配 **Write-Back**，適合寫完很快又會再讀寫同條 line 的場景 |
| **Write Miss** | **No-Write-Allocate（寫不配置）** | 直接寫往下一層，不把該 line 拉進 cache | 常配 **Write-Through**，避免只寫一次的資料把 cache 裡熱門資料擠掉 |

**常見頻寬陷阱（RFO 白讀）**：整條覆寫時，取回來的舊資料可能馬上被蓋掉。**取寫入權不等於讀 DRAM**：資料可能來自 L2、末級 cache 或另一顆核心。Intel 甚至分開計數 [`L2_RQSTS.RFO_HIT` 與 `OCR.DEMAND_RFO.LOCAL_DRAM`](https://github.com/intel/perfmon/blob/main/ICX/events/icelakex_core.json)。

**RFO 詳解（2026-12-12 Alan 要求）**：
- **為什麼部分寫入常要先讀**：假設每條 64 B line 只有一個 Valid bit，且 miss 時要配置完整 line。只改 4 B，還得取得其餘 60 B 的舊內容。若不配置這條 line，或硬體能追蹤部分有效資料，就不能直接套用這個推論。
- **名字裡的 Ownership**：多核心有硬體 coherency（MESI）時，RFO 除了讀資料，還會叫其他核心作廢手上的副本，讓本核心拿到獨佔（Exclusive/Modified）權，之後才能放心改寫。單核心或沒有 coherency 時，就只剩「先讀整條」這件事。
- **本機實跑（簡化模型：32 KiB、64 B line、4-way、Write-Back，`g++ -std=c++11 -O2`）**：下表假設冷啟動，配置時一律從 DRAM 讀整條，不做整行覆寫最佳化，並計入最後仍在 cache 的 dirty line 寫回。這是模型輸出，不是實機 DRAM 計數器。
  ```
  memset 64KB, WB+write-allocate     DRAM read= 65536 B  write= 65536 B  total=131072 B
  memset 64KB, no-write-allocate     DRAM read=     0 B  write= 65536 B  total= 65536 B
  4B per line x1024, WB+write-alloc  DRAM read= 65536 B  write= 65536 B  total=131072 B
  ```
  `memset` 只需要寫 64 KB，Write-Allocate 卻讓 DRAM 總流量變成 128 KB（讀寫各一半），**流量翻倍**。第三行是每條 line 只改 4 B：有用的資料只有 4 KB，DRAM 卻跑了 128 KB。這時 RFO 是必要的，但也說明了 partial write 的放大效應。
- **解法**：可考慮 non-temporal store、write-combining buffer，或 Arm `DC ZVA`（清零區塊大小看 [`DCZID_EL0`](https://support.arm.com/documentation/111107/2026-09/AArch64-Registers/DCZID-EL0--Data-Cache-Zero-ID-Register)）。能省掉多少讀取要看實作。
- **Perf model 意義**：分開統計寫入權請求、哪一層提供資料，以及 dirty line 最後寫到哪裡。只有在上表假設下，把每條覆寫只算成一次 DRAM write 才會低估一半流量。

#### 5. AMAT（Average Memory Access Time，平均記憶體存取時間）
**白話**：每次存取都一定先花「查本層 cache 的時間（Hit Time）」；如果沒中（機率 = Miss Rate），才多付一筆「去下一層搬資料的額外時間（Miss Penalty）」。

```
AMAT = Hit Time + Miss Rate × Miss Penalty
```

有 L1 與 L2 兩層時，L1 的 Miss Penalty 就是「去查 L2 的平均耗時（L2 的 AMAT）」：

```
AMAT = T_L1 + MR_L1 × (T_L2 + MR_L2_local × T_DRAM)
```

**算一次例子**：假設 `T_L1 = 1 ns`、`MR_L1 = 5%`、`T_L2 = 5 ns`、`MR_L2_local = 20%`、`T_DRAM = 100 ns`：
- L2 平均耗時 = `5 + 0.20 × 100 = 25 ns`
- 整體 `AMAT = 1 + 0.05 × 25 = 2.25 ns`（比直連 DRAM 的 100 ns 快約 44 倍；但只要 `MR_L1` 惡化到 20%，AMAT 就會變 `1 + 0.20 × 25 = 6.0 ns`）

**AMAT 兩個必考陷阱**：
1. **Local vs Global Miss Rate（分母不同）**：
   - **Local miss rate**：分母是「**進到這一層**的存取次數」（上例 L2 local = 20%）。
   - **Global miss rate**：分母是「**CPU 發出的總存取次數**」（上例 L2 global = `5% × 20% = 1%`）。用 global 寫法展開是 `1 + 0.05 × 5 + 0.01 × 100 = 2.25 ns`，結果一致；但題目或規格給「L2 miss rate」時沒看清分母會算錯 20 倍。
2. **AMAT 假設一次一筆、且延遲是常數**：
   - 真實高效能 cache 是 **non-blocking cache**，透過 **MSHR（Miss Status Holding Registers，記錄多筆進行中的 miss）** 讓多筆 miss 同時在飛（**MLP, Memory-Level Parallelism**，把等待時間重疊藏起來，概念同 P2 的 Little's law outstanding）。
   - 反過來，高並發下 DRAM 利用率拉高，`T_DRAM` 會因為排隊（P2 的 `ρ/(1−ρ)`）暴增，不再是固定的 100 ns。這就是為什麼 SoC 架構師不能只按公式算 AMAT，還要建 SystemC perf model 跑實際流量。

#### 6. SoC 實務陷阱：CPU Cache 與 DMA 的一致性（Coherency）
在 SSD controller 這類嵌入式 SoC 裡，DMA 引擎（例如 NAND controller DMA、PCIe DMA）常走**非 coherent 的 AXI port** 直接讀寫 SRAM/DRAM，不會經過 CPU 的 D-cache，也沒做硬體 snooping（ACE/CHI 面積和功耗成本高）。當 CPU D-cache 用 Write-Back 時，會有兩個經典 bug：
1. **TX（CPU 寫好資料／descriptor → 通知 DMA 搬走）**：CPU 寫完的資料可能還停在 CPU D-cache 的 dirty line，DMA 看不到新值。啟動 DMA 前，要把 CPU 的修改 **clean** 到裝置可見的位置，再依平台規定完成同步；或把 descriptor 配在 DMA 可達的 coherent／適當的 non-cacheable 記憶體。
2. **RX（DMA 搬完資料 → CPU 讀）**：把 buffer 交給裝置前，需按平台做對應方向的同步，避免 CPU 留下的 dirty line 之後蓋掉 DMA 寫入。DMA 擁有 buffer 時 CPU 不碰它；確認裝置寫完後，再同步給 CPU（在非 coherent 平台上可能需要 **invalidate** 舊 line），才讀 buffer。
   - **隱藏坑（Cache line alignment）**：Invalidate 是整條 64 B line 一起作廢。如果 DMA buffer 的頭尾沒有對齊 64 B，跟旁邊別的變數共用同一條 cache line，Invalidate 會把旁邊變數尚未寫回 DRAM 的 dirty 修改一起洗掉，變成極難抓的隨機資料損毀。

**釐清（2026-12-12 Alan 問：「直接設成 non-cacheable 不是比較安全嗎？」）**：如果 CPU 沒有另用 cacheable 映射存取同一塊記憶體、DMA 也能存取該區，non-cacheable 能避開 CPU D-cache 副本問題。小型控制結構（例如 descriptor ring）適合用 coherent 配置，在有些非 coherent 平台上會以 non-cacheable 映射實作；大 buffer 則看 CPU 會不會反覆使用。
- **Non-cacheable**：CPU 不從這個映射取用 D-cache 副本，代價是吃不到 cache 的重複使用和整條 line 的空間局部性。以串行、每個 word 都各自到 DRAM 的簡化例估算（DRAM 約 100 ns、cache hit 約 1 ns）：逐 word 讀 4 KiB 共 1024 次約 `1024 × 100 ns ≈ 100 µs`；cacheable 首遍約 `64 次 line fill × 100 ns + 其餘 hit ≈ 7 µs`，仍在 cache 時第二遍約 1 µs。這不是實際總線延遲預測。
- **Cacheable + Clean/Invalidate（軟體維護）**：CPU 要大量處理的資料（例如 FW 讀寫的 L2P mapping table、要計算／解析的 buffer）用這個；代價是維護指令本身的成本（按 line 逐條 clean/invalidate）和容易寫錯。
- **硬體 coherency（IO-coherent port / ACE-Lite + CCI）**：DMA 會 snoop CPU cache，軟體不用維護；代價是面積、功耗、snoop 延遲。
- **SSD 實務**：使用者資料路徑（PCIe → DRAM/SRAM buffer → NAND）CPU 通常不碰內容，所以本來就沒有 cache 問題；真正要小心的是 CPU 和 DMA 都會碰的 metadata／descriptor。
- **Linux 的對照（[Dynamic DMA Mapping Guide](https://docs.kernel.org/core-api/dma-api-howto.html)）**：`dma_alloc_coherent` 適合長期共享的 descriptor ring；`dma_map_single`／`dma_unmap_single` 適合一次性的 streaming buffer。若保留 streaming mapping 並在傳輸間由 CPU 存取，就用 `dma_sync_single_for_cpu`／`dma_sync_single_for_device` 交接，方向按實際傳輸設定。
- **non-cacheable 也沒有一勞永逸**：① **可見性和順序是兩件事**。例如 SSD FW 要 DMA 搬 4096 B，先寫 descriptor 的位址和長度，再把 ownership 交給 DMA，最後寫 MMIO doorbell（通知裝置工作的暫存器）。即使沒有舊 cache line，裝置也不能先看到 ownership 或通知，再看到位址和長度。Linux 的 [memory barriers 文件](https://docs.kernel.org/core-api/wrappers/memory-barriers.html) 示範 coherent descriptor 先用 `dma_wmb()` 排序欄位與 ownership，再用 `writel()` 通知裝置；`dma_wmb()` 本身不保證 MMIO 順序，也不替非 coherent buffer 做 clean。② **不要混用不相容的映射屬性**：若 CPU 也用 cacheable alias 存取同一塊實體記憶體，就不能假設沒有快取副本。

#### 7. P3 其他要注意的點（2026-12-12 Alan 問：「這章還有什麼要注意的？」）
1. **Line size 取捨**：line 變大，連續存取可能減少 cold miss，但每次填入要搬更多資料，總容量不變時能存的 line 也變少。conflict 是否增加取決於位址序列和 set 映射。64 B 是常見的折衷。
2. **替換策略的硬體成本**：真正的 LRU 要記住同一個 set 裡所有 way 的先後順序，way 數一多，狀態位元和更新邏輯就變貴。所以高 way 數常用 pseudo-LRU（tree-PLRU）或 random，命中率稍差但便宜很多。
3. **False sharing（多核心）**：兩顆核心存取不同變數，卻因同一條 cache line 被反覆作廢而變慢。只要一方常寫，另一方只讀也可能發生。SSD controller 的 per-core 計數器和 queue 指標是常見例子，可用 padding 隔開。[Linux False Sharing](https://docs.kernel.org/kernel-hacking/false-sharing.html)
4. **TCM vs Cache**：TCM（Tightly Coupled Memory）是 CPU 旁邊直接定址的記憶體，沒有 cache miss，延遲較可預測，適合即時路徑。若多個來源共用同一埠，仍可能等仲裁，不保證每筆延遲相同。見 [Arm TCM arbitration](https://support.arm.com/documentation/ddi0460/d/Level-One-Memory-System/About-the-TCMs/TCM-arbitration)。
5. **Perf model 裡 cache 怎麼建**：
   - **固定命中率**：用一個數字（例如 L1 hit 95%）隨機決定 hit/miss。很快，適合早期架構探索，但抓不到 conflict（如上面 2 的次方 stride 的 100% miss）。
   - **Trace-driven cache 模擬**：照真實位址跑 Tag/Index 比對（像本節的 `Cache` 類別）。準，但慢，也需要有代表性的位址 trace。
   - 不管哪一種，**都要把 cache 對下游產生的流量建出來**：如 line fill、取得寫入權與 dirty line 寫回。上層的 miss 不一定穿透到 DRAM，RFO 若已帶回資料，不能把同一次填入再算一筆 read。
   - **Prefetcher** 是雙面刃：猜對時藏起延遲，猜錯時白白佔用 DRAM 頻寬，還可能把有用的 line 擠掉（cache pollution）。
6. **超出本節、被問到再補**：virtual vs physical 位址查 cache（VIPT/PIPT、TLB）、inclusive／exclusive 多層 cache、多核心 MESI 狀態轉移細節。

**False sharing 詳解（2026-12-12 Alan 要求）**：
- **前提：coherency 的單位是整條 line，不是變數**。MESI 最小版：`M`（Modified，獨佔且已修改）、`E`（Exclusive，獨佔且乾淨）、`S`（Shared，**可能**還有其他副本）、`I`（Invalid）。已有 `M` 可直接寫，`E` 可在本地轉成 `M`；`S` 要先取得獨佔權。見 [Intel SDM Vol. 3A 表 14-4](https://cdrdv2-public.intel.com/929359/253668-093-sdm-vol-3a.pdf#page=483)。
- **過程**：`a`、`b` 在同一條 line。core 0 連寫 `a` 十次，期間一直保有 `M`，不必每次發 RFO。換 core 1 寫 `b` 時，才要取得該 line 的寫入權並使 core 0 的副本失效。兩邊交替越頻繁，來回移轉（ping-pong）的代價越大。若兩邊存取的是同一份資料，且至少一邊寫，則是 true sharing。
- **只讀不會發生**：大家都讀，line 可以同時以 `S` 狀態存在多顆核心；至少有一方在寫才會 ping-pong。
- **本機實跑（Apple M4，`sysctl hw.cachelinesize` = **128 B**；`/usr/bin/g++ -std=c++11 -O2 -pthread`；兩個 thread 各對自己的 `std::atomic<uint64_t>` 做 1e8 次 `fetch_add(relaxed)`，跑 3 輪）**：
  ```
  packed   dist=  8 B    1237.0 ms / 1290.0 ms / 1231.2 ms
  padded   dist=128 B     335.9 ms /  336.0 ms /  335.9 ms
  ```
  這次 packed 比 padded 慢約 **3.7 倍**。相距 8 B 不保證同一條 line（可能剛好跨界），要看兩個位址除以 line 大小的整數商是否相同。倍數會隨平台與排程而變。
- **陷阱**：
  1. **Line size 不一定是 64 B**：這台 Apple M4 回報 128 B；寫死 64 可能不夠。C++17 的 [`std::hardware_destructive_interference_size`](https://eel.is/c++draft/hardware.interference) 是實作建議的最小間距，不是執行時查到的硬體 line 大小。
  2. **C++11 的 `new` 不保證 over-aligned**：`alignas(128)` 對全域／堆疊變數有效，但 C++11/14 用 `new` 配置超過 `alignof(std::max_align_t)` 的型別不保證對齊（C++17 才補上 aligned `new`），heap 上要自己用 `posix_memalign` 之類配置。
  3. **Padding 有記憶體成本**：per-core 結構陣列每格補到整條 line，核心數一多就是好幾 KB；只對「高頻寫」的欄位做。
- **SSD FW 實例**：
  - **Per-core 統計計數器**：`uint32_t io_cnt[4];` 四顆核心各自 `++`，相鄰計數器容易共用 line。可用每核心一個對齊到目標平台 line 大小的 struct 隔開。
  - **Producer/consumer ring**：producer 一直寫 `tail`、consumer 一直寫 `head`，兩個指標放在一起就會互搶 → 分到不同 line。
  - **和 §6 是同一個根源**：§6 的 DMA buffer 沒對齊、Invalidate 洗掉隔壁變數，也是「硬體以整條 line 處理，軟體以變數思考」造成的；一個是正確性 bug，一個是效能 bug。
- **怎麼抓**：Linux 有 `perf c2c` 專門找被多核心搶的 cache line；perf model 裡若建了 coherent interconnect，false sharing 會表現成大量 snoop／invalidate 流量。

---

### P4：SSD 裡的記憶體階層（Controller SRAM、外掛 DRAM、DRAM-less HMB）

#### 1. SSD Controller 的三層記憶體對照

| 階層 | 位置 | 典型容量 | 典型延遲數量級 | 主要放什麼 |
|---|---|---|---|---|
| **Controller SRAM** | SSD ASIC 片上 | 數百 KB ～ 數 MB | 個位數 ～ 10 ns 級 | 最熱的 L2P cache、FW code/stack、DMA descriptor、小資料緩衝 |
| **板載外掛 DRAM** | SSD PCB 上獨立顆粒 | 約 **1 GB / 1 TB NAND** | ~50–100 ns 級 | 完整 FTL L2P 映射表、Write Buffer（資料快取）、GC / metadata |
| **HMB（Host Memory Buffer）** | **主機系統 RAM**（走 PCIe） | 常見 16–64 MB（Linux 預設上限 128 MiB） | **~1 µs 級**（PCIe 往返） | DRAM-less SSD 的第二層熱區 L2P 映射快取 |

#### 2. 外掛 DRAM 在 SSD 裡做哪兩件事？
1. **存 FTL 的 L2P（Logical-to-Physical）映射表**：
   - NAND Flash 不能原地覆寫（**out-of-place update**：必須先把整個大塊 block 擦除才能重寫裡面的 page）。所以 OS 每次改寫同一個 4 KB 邏輯位址（LBA），FTL 其實都把它寫到另一個新的實體位址（PBA：channel / die / plane / block / page），再用一張 L2P 表記錄「現在每個 LBA 對應到哪個 PBA」。
   - **「1 TB 配 1 GB DRAM（0.1% 比例）」怎麼來的**（參考 LearnedFTL, Wang et al. 2023, <https://arxiv.org/pdf/2303.13226>）：
     - 二進位範例：1 TiB（2⁴⁰ B）÷ 4 KiB 映射粒度（2¹² B）= **2²⁸ ≈ 2.68 億筆**。
     - 假設每筆實體頁號 **4 B**（若 32 bits 全用來編號，可表示 2³² 個 4 KiB 頁，共 16 TiB）。
     - `2²⁸ × 4 B = 1 GiB`。若用市售標示的 1 TB（10¹² B）代入，則約 0.977 GB。兩者比例都是 `4/4096 = 1/1024`。
2. **當 Write Buffer（資料快取）與 PLP（Power Loss Protection）**：
   - Host 寫進來的資料先收進 DRAM，可以：(a) 湊滿整個 NAND page / 跨多 channel 與 plane 的 superpage 再一次平行寫入；(b) 吸收對同一個 LBA 的短時間重複覆寫，減少真正寫進 NAND 的量（降低 Write Amplification, WAF）。
   - **Enterprise vs Consumer 差別**：企業級 SSD 在 PCB 上裝有大電容做 **PLP（斷電保護）**，突然拔電時殘餘電力夠把 DRAM 裡「已回覆 Host 完成（committed）、但尚未落盤」的 dirty data 與 L2P 更新刷進 NAND；消費級 SSD 沒有 PLP 電容，必須靠 Flush / FUA（Force Unit Access）指令與 FTL journal 控制斷電後的一致性，不能無限制把未落盤資料堆在揮發性 RAM 裡。

#### 3. DRAM-less SSD 為什麼痛：「Double NAND Read」問題
省掉外掛 DRAM 可以壓低 BOM 成本、縮小板面積（例如 M.2 2230）、降低待機功耗；但代價是 1 GB 的完整 L2P 表放不下片上 SRAM，只能存在 **NAND Flash** 裡，片上 SRAM 只放得下幾 MB 的熱區 L2P cache。

當 Host 發起大範圍 **4 KB 隨機讀**、在 SRAM 查不到 L2P（cache miss）時：
1. Controller 必須先發**第 1 次 NAND 讀取**，把該 LBA 所屬的 L2P 映射頁從 NAND 讀出來；
2. 查出真正的 PBA 後，再發**第 2 次 NAND 讀取**，才拿到真正的用戶資料。

這就是 **Double Read（雙重讀取）** 問題（[LearnedFTL](https://arxiv.org/pdf/2303.13226)）。兩次相依的 NAND 讀取若耗時相近，該筆的 NAND 讀取延遲接近兩倍。整體 IOPS 是否減半還要看映射命中率、跨 die 並行與其他瓶頸。

#### 4. NVMe HMB（Host Memory Buffer）機制與 AMAT 估算
**規格機制**（NVMe Base Specification rev 1.2 引入，Feature Identifier `0Dh`）：
1. **宣告需求**：初始化時 Host 發 `Identify Controller`，讀出 SSD 支援的建議容量 `HMPRE`（Preferred Size）與最小容量 `HMMIN`（Minimum Size）。
2. **分配與描述清單**：Host OS 撥出一或多塊 RAM，填成 **Host Memory Descriptor List**。每塊記的是裝置可見的 DMA 基底位址與長度，不一定是 CPU 實體位址（P9 §5）。[Linux NVMe driver](https://github.com/torvalds/linux/blob/master/drivers/nvme/host/pci.c#L2874-L2886) 填入 `dma_addr`；模組參數 `max_host_mem_size_mb` 預設上限 **128 MiB**。
3. **啟用與運作**：Host 下 `Set Features`（opcode `09h`，Feature ID `0Dh`），帶入啟用位元 `EHM`、總大小 `HSIZE`、清單位址 `HMDLLA`/`HMDLUA` 與項目數 `HMDLEC`。啟用後，controller 用 DMA 存取這塊 RAM，不需 Host CPU 逐筆查表；停用前 Host 不得改寫清單或對應區域。

**用 P3 的 AMAT 算一次：隔著 PCIe 借 RAM 為什麼還是划算？**
以下用數量級示意參數估算「查 L2P 表」這一步的平均耗時（**註：以下為展示階層數量級的模型假設參數**，實際數值依 PCIe 代數/省電態、NAND 世代與 workload 而異）：
- 假設 `T_SRAM = 0.01 µs`（10 ns）、`T_HMB = 1 µs`（PCIe DMA 往返主機 RAM）、`T_NAND = 50 µs`（單次 NAND 讀取），且大範圍隨機讀使片上 SRAM miss rate = `80%`。
- **沒有 HMB**：查表平均耗時 = `0.01 + 0.80 × 50 ≈ 40.0 µs`；加上最後必做的一次讀資料 `50 µs`，總讀取約 **90.0 µs**。
- **有 64 MiB HMB**（全放 4 B 映射可存 `2²⁴` 筆，覆蓋 **64 GiB** 邏輯範圍；假設 SRAM miss 的 80% 裡有 90% 落在 HMB 熱區，即 `MR_HMB_local = 10%`）：
  - HMB 層平均耗時 = `1 + 0.10 × 50 = 6.0 µs`
  - 查表平均耗時 = `0.01 + 0.80 × 6.0 = 4.81 µs`；加上讀資料 `50 µs`，總讀取降到約 **54.8 µs**。

**核心直覺**：走 PCIe 讀主機 RAM（~1 µs）雖然比板載 DRAM（~0.05–0.1 µs）慢了十幾倍，但比去 NAND 讀表（~50 µs）快了幾十倍，拿來擋在 SRAM 與 NAND 中間當 L2 L2P cache 依然非常划算。

#### 5. HMB 的三個架構陷阱 ＋ UFS 3.1 HPB 對照
1. **為什麼 HMB 主要放 L2P read cache，通常不拿來當 uncommitted user write buffer？**
   - HMB 是主機的揮發性記憶體，SSD 的電容不能保證主機斷電後資料仍在。**失去存取權不等於 RAM 歸零**：[Linux kdump](https://docs.kernel.org/admin-guide/kdump/kdump.html) 能在 panic 後保留記憶體映像；reset 後若 Host 滿足原內容等條件，也可用 `MR=1` 交還原 HMB。
   - HMB 用途由廠商決定，但不能只靠它保存必須持久化的唯一副本。可從 NAND 重建的 L2P 快取比較合適。見 [NVMe Base 2.0e §5.27.1.10、§8.9](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-2.0e-2024.07.29-Ratified.pdf)。
2. **PCIe 小封包開銷與低功耗喚醒**：
   - 查一筆或一小段 L2P 只搬幾十 bytes，封包標頭（TLP header）佔比遠高於 4 KB 資料傳輸（回呼 P2 的 PCIe TLP 效率），高 IOPS 下會額外佔用 PCIe 頻寬與 controller DMA outstanding slots。
   - 若筆電平台開啟 PCIe L1 / L1.2 低功耗省電狀態，喚醒 link 的時間會讓原本 ~1 µs 的 HMB 查詢暴增到數十 µs 級。
3. **Working set 超過 HMB 容量時的 thrashing**：
   - 本例 1 TiB 全盤需要 1 GiB L2P，64 MiB HMB 最多涵蓋 64 GiB（6.25%）。全盤均勻獨立隨機讀時，單靠 HMB 的命中率很低；是否還要走 PCIe 才知道 miss，取決於索引放在哪裡。
4. **順手對照 UFS 3.1 HPB（Host Performance Booster，JESD220-3A）**：
   - 手機／嵌入式常用的 UFS 一樣多為 DRAM-less，同樣靠借主機 RAM 快取 L2P 解 double read，但因為介面不同，**主控權剛好相反**：
     - **NVMe HMB（Device-driven）**：Host 只借出一塊 DMA 區域，由 **SSD controller 自己透過 PCIe Bus Master DMA** 維護與查詢 L2P cache，Host 讀資料仍發普通 NVMe Read。
     - **UFS 3.1 HPB（Host-assisted）**：UFS 介面不讓裝置自由 DMA 去掃主機 RAM，改由 **Host driver 先在手機 RAM 查好該 LBA 的實體位址提示（physical hint）**，塞進專用的 **`HPB READ`** 指令裡一起送給 UFS controller，讓 controller 直接跳過查表去讀 NAND（映射表失效／更新則透過 `HPB READ/WRITE BUFFER` 同步）。

---

### P5：Bus Traffic 與端到端頻寬估算（PCIe、片上 AXI、DRAM、NAND）

#### 1. 頻寬估算的三層折扣（為什麼規格峰值 ≠ 實拿速度）
做 SoC 架構估算時，**單位先對齊**可以省去一半算錯的風險：
- **頻寬／傳輸率**（PCIe、AXI、DRAM、NAND IO）習慣用**十進位**：`1 GB/s = 10⁹ B/s = 1 B/ns`（超好心算：`16 GB/s` 就是每奈秒搬 `16 B`）。
- **容量**要分清十進位和二進位：`1 GB = 10⁹ B`、`1 GiB = 2³⁰ B`。下文沿用硬體文件的 `4 KB / 16 KB page` 寫法，分別指 4 KiB（4,096 B）與 16 KiB（16,384 B）。見 [NIST 二進位前綴](https://physics.nist.gov/cuu/Units/binary.html)。

任何介面從「規格書上的接腳速率」到「系統設計敢排的穩態目標」，都要過**三層折扣**：
1. **第一層 — 實體層編碼（Line Encoding）與 bit 換 Byte**：高速序列介面為了維持時脈同步與直流平衡（DC balance），會在原始資料外加編碼位元（如 PCIe `128b/130b`），扣掉編碼再除以 8 才得到原始 Byte 速率。
2. **第二層 — 協定與硬體開銷（Effective Payload Efficiency）**：封包標頭與校驗（PCIe TLP/DLLP header、CRC、流量控制）、記憶體狀態機開銷（DRAM refresh、row miss、讀寫切換 turnaround）、儲存後端開銷（NAND 指令/位址週期、陣列讀取 `tR`、LDPC ECC parity）。這一層決定**硬體實拿有效天花板**。
3. **第三層 — 排隊餘裕（Queueing Headroom，回呼 P2 的 `ρ/(1−ρ)`）**：
   - **位址順序與到達時間是兩件事**：可以每 10 ns 固定送一個隨機位址（`Ca = 0`），也可以一次送一批連續位址。循序串流若供料充足、服務規律，可接近硬體的有效上限。
   - **延遲敏感路徑**：用實際到達間隔、服務時間和 p99 目標決定餘裕。`ρ ≈ 0.7–0.8` 只是探索起點（P2），不要把協定開銷和排隊餘裕混成一次「打八折」。

#### 2. SSD 四大介面頻寬隨手算（公式、手算推導與踩坑）

| 介面 | 常見規格範例 | 讀寫方向特性 | 理論峰值公式（扣 line encoding） | 主要硬體／協定開銷 |
|---|---|---|---|---|
| **Host PCIe** | Gen4 x4 / Gen5 x4 | **全雙工**（TX/RX 獨立差動對，常講單向） | `GT/s × Lanes × (128/130) ÷ 8` | TLP header/LCRC、DLLP Ack/FC、小封包效率崩跌 |
| **片上 AXI** | 256-bit @ 500 MHz | **全雙工**（`R` 與 `W` 通道物理分離） | `Bus Width (B) × Freq (Hz)` | Narrow transfer、burst 切換、仲裁泡泡、slave back-pressure |
| **板載 DRAM** | 32-bit DDR4-3200 | **半雙工**（DQ 腳位讀寫共用） | `MT/s × Width (B)` | Refresh、row conflict（`tRP`+`tRCD`）、寫轉讀（`tWTR`） |
| **後端 NAND** | 4–8 ch × 8-bit 1600–2400 MT/s | **半雙工**（每條 channel 共用 IO 線） | `Ch數 × MT/s × 1 B` | Die 感測 `tR`／寫入 `tPROG`、LDPC ECC spare、背景 GC |

##### ① Host 前端：PCIe Gen4 x4 / Gen5 x4
先講白三個名詞：`GT/s`（Gigatransfers/s，每秒幾十億次符號傳輸；Gen1–Gen5 每 lane 每次傳 1 bit）、**Lane**（一對 TX + 一對 RX 差動線，全雙工）、**Line encoding**（Gen1/2 用 `8b/10b` 耗掉 20%；PCIe Base Spec 3.0 起 **Gen3 / Gen4 / Gen5 皆用 `128b/130b`**，每 128 bits 資料只加 2 bits sync header，只扣約 `1.54%`）。

- **PCIe Gen4 x4 手算**（16.0 GT/s/lane，4 lanes）：
  1. 扣 line encoding 單向頻寬：`16 × 10⁹ × 4 × (128 / 130) ÷ 8 = 7.877 GB/s`（面試隨手記 **`≈ 7.88 GB/s`** 或 **`7.9 GB/s`**）。
  2. 扣 **TLP（Transaction Layer Packet）** 與流控開銷：資料包進 TLP 時，除了 payload（常見 Max Payload Size, MPS = 256 B 或 512 B），外層還要加 TLP Header（12–16 B）、Data Link Layer Sequence + LCRC（6 B）、實體層 Framing 等約 20–24 B 固定開銷。依 Intel AN 855（256 B payload 配 20 B 開銷：`256 / (256 + 20) ≈ 92.8%`，再扣 DLLP Ack / UpdateFC 幾個百分點，整體有效效率約 **90–92%**）：
     `7.88 GB/s × 0.92 ≈ 7.25 GB/s`（若用 `7.9` 概算約 `7.3 GB/s`）——這就是為什麼市面旗艦 PCIe Gen4 x4 SSD 循序讀標稱上限都落在 **7.0–7.45 GB/s**。
- **PCIe Gen5 x4（32.0 GT/s/lane）**：扣 line encoding `≈ 15.75 GB/s`，假設效率 92% 約 **`14.5 GB/s`**。這不是實測上限；例如 [Samsung 9100 PRO 規格表](https://download.semiconductor.samsung.com/resources/data-sheet/Samsung_NVMe_SSD_9100_PRO_Datasheet_Rev.2.0.pdf) 部分容量標示循序讀最高 14,800 MB/s。
- **小封包陷阱**：用同樣 20 B 固定開銷估算，如果 payload 縮成 `64 B`（例如 P4 的 HMB 單條 cache line 查詢），單包效率掉到 `64 / (64 + 20) ≈ 76.2%`；若是 CPU 單筆 `4 B` MMIO register 存取，效率只剩 `4 / (4 + 20) ≈ 16.7%`！

##### ② 片上互連：AXI Bus
- 公式最單純：`單向峰值 = Bus 資料寬度 (Bytes) × 時脈頻率 (Hz)`。因 AXI 讀資料（`R`）與寫資料（`W`）是兩組獨立訊號線，讀和寫可同時各跑滿這個峰值。
- 手算例子：`256-bit`（`= 32 B`）AXI @ `500 MHz`（`0.5 GHz`）→ `32 B × 0.5 × 10⁹ = 16.0 GB/s`（即 **`16 B/ns`**）。
- 架構選型直覺：若前端 14.5 GB/s 都經過同一條單向主幹，`128-bit @ 500 MHz`（8 GB/s）不夠。可加寬到 `256-bit @ 500 MHz`（16 GB/s）、升頻或分流；選 16 GB/s 方案還要確認有效效率至少 `14.5/16 ≈ 90.6%`。

##### ③ 板載外掛 DRAM（DDR4 / LPDDR4x）
- 公式：`理論峰值 = Data Rate (MT/s) × Bus 資料寬度 (Bytes)`。
- 例子：`32-bit`（`4 B`）DDR4-3200 → `3.2 × 10⁹ × 4 B = 12.8 GB/s`；`32-bit` LPDDR4x-4266 → `4.266 × 4 ≈ 17.1 GB/s`。
- **兩大必防踩坑**：
  1. **`MT/s` 不要再乘 2**：DDR（Double Data Rate）在時脈上下緣各傳一次，`DDR4-3200` 標的就是 `3200 MT/s`（實際時脈是 `1600 MHz`），雙倍已經算進 `3200` 裡了，面試再乘 2 會當場高估一倍。
  2. **DQ 腳位半雙工＋「雙趟流量（Double-Traversal）」陷阱**：假設一筆 4 KB 用戶寫入走「PCIe DMA 先寫進外掛 DRAM buffer → NAND DMA 再從外掛 DRAM 讀出來寫進 NAND」，**同一筆資料會在外掛 DRAM 的半雙工腳位上走兩趟（1 寫 + 1 讀）**！前端跑 `7 GB/s` 寫入時，光資料繞行就吃掉 DRAM `14 GB/s`，還沒加 FTL 查改 L2P 與讀寫切換 turnaround，就已經爆掉 `12.8 GB/s` 的 DDR4-3200 峰值。這就是為什麼高速 SSD controller 常把 **streaming data buffer 放在片上高速 SRAM（零 DRAM 繞行）**，外掛 DRAM 主要留給 L2P 表與必要的 cache/metadata。

##### ④ 後端儲存：NAND Flash（Channel × Die/Way 交錯）
為什麼後端 NAND 要同時算「幾條 Channel」和「每條 Channel 掛幾顆 Die（Way）」？以下用**數量級示意參數**拆解一次讀取一個 `16 KB`（`16,384 B`）page 的時間：
1. **Die 內部感測時間 `tR`**（取 **`48 µs`** 示意）：Die 在內部把資料讀到 page register。這筆感測不佔外部資料線，同一條 channel 此時可以服務其他 die。
2. **Channel IO 傳輸時間 `tIO`**：單條 8-bit（`1 B`）Toggle/ONFI channel 跑 `1600 MT/s`（原始 IO 峰值 `1.6 GB/s`），傳 `16,384 B` 純用戶資料約 `10.24 µs`，加上指令／位址與 LDPC ECC spare bytes 假設共佔用 channel **`12 µs`**。
3. **單 Die vs 多 Die Interleaving（Way 交錯）**：
   - **只有 1 顆 die**：每 `48 + 12 = 60 µs` 才吐出 `16 KB` → 單 die 吞吐只有 `16,384 B ÷ 60 µs ≈ 273 MB/s`，channel 利用率只有 `12 / 60 = 20%`！
   - **同 channel 掛多顆 die（ways）交錯**：Controller 連續對 Die 0, 1, 2, 3, 4 下 Read 指令，讓它們的 `48 µs` `tR` 在背景**平行重疊**，channel 就能一顆接一顆連續收資料。要塞滿單條 channel 至少要 `(48 + 12) ÷ 12 = 5` 顆 die（實務常配 **4 或 8 dies/channel** 搭配 multi-plane read），單 channel 有效用戶頻寬拉高到 `16,384 B ÷ 12 µs ≈ 1.37 GB/s`（若 IO 拉到 `2400 MT/s`，單 channel 有效用戶頻寬約 `~1.8–2.0 GB/s`）。
   - **需要幾條 Channel？** 若單 channel 有效用戶頻寬為 `~2.0 GB/s`：餵飽 PCIe Gen4 x4（`~7.25 GB/s`）至少要 **4 channels**（`8.0 GB/s`）；餵飽 PCIe Gen5 x4（`~14.5 GB/s`）就需要 **8 channels**（`16.0 GB/s`）。（寫入 `tPROG` 更長，TLC 典型數百 µs 到 >1 ms，靠更多 die/plane 平行或先寫進高速 SLC cache 吸收！）
- **後端頻寬兩個必考陷阱**：
  1. **LDPC ECC Parity / Spare Area 開銷**：每 `4 KB` 用戶資料在 NAND 實際儲存與搬移時，都要額外附帶約 **10–12%** 的 ECC 校驗碼與 metadata（例如 16 KB user page 背後常配約 2 KB spare），所以後端 raw NAND IO 頻寬必須明顯大於前端用戶 payload 頻寬。
  2. **背景 GC（Garbage Collection）搶頻寬**：當 SSD 寫滿進入穩態，GC 要「讀出舊 block 的有效頁＋寫到新 block」，直接與 Host 流量搶同一批 NAND die 與 channel 頻寬，這就是為什麼滿盤穩態隨機寫 IOPS 會大幅下降。

#### 3. Control Path vs Data Path 分離（對應 JD「熟悉 control/data path 架構設計」）
在 SSD controller 這類資料密集型 SoC 裡，先區分控制與資料流量，再決定是否分開實體路徑。以下是分開設計的例子：
- **Control Path（控制路徑）**：CPU 讀寫 IP 的 MMIO control/status register、收發中斷、解析 NVMe/UFS command、查改 L2P、填寫 DMA descriptor。特性：**每筆很小（4 B / 8 B）、總頻寬極低，但對延遲極度敏感**（CPU 讀不到狀態暫存器就停下來空等）。硬體常走獨立的 **32-bit APB / AHB / AXI-Lite**，熱程式碼與小表格放緊耦合記憶體（TCM）。
- **Data Path（資料路徑）**：4 KB / 16 KB 用戶 payload 在 PCIe DMA ↔ 片上 Data Buffer SRAM ↔ AES/LDPC 硬體引擎 ↔ NAND Channel DMA 之間流動。特性：**長 burst、高吞吐（數 GB/s～十幾 GB/s）、CPU 完全不碰 payload（Zero-copy / Hardware-assisted data path）**。硬體走 **128/256-bit 主幹 AXI Interconnect**。
- **共用佇列的風險（Head-of-Line Blocking）**：若隊首 DMA 因目的端忙而送不出去，排在後面的 4 B `STATUS` 讀取即使目的端可接收也不能先走。若只是共用 bus 正在傳一筆不可搶佔的資料，則是在等剩餘服務時間（P6 §3）。

---

### P6：AXI Outstanding、Little's Law 反推緩衝區與 Arbitration 延遲效應

#### 1. AXI 五通道、Multiple Outstanding 與 Out-of-Order 基礎
以 [AMBA AXI4（Arm IHI 0022E，A3.4、A5、A6）](https://documentation-service.arm.com/static/6425706579edab6d64fb6f54) 為準，從「接線」切入「流量分析」只要先抓牢四件事：
1. **五條獨立通道**（每條各自用 `VALID` / `READY` 雙向握手，兩者在同一個 clock edge 同為 1 才完成一拍傳輸）：
   - 讀路徑：**`AR`**（Read Address）→ **`R`**（Read Data，最後一拍拉高 `RLAST`）
   - 寫路徑：**`AW`**（Write Address）＋ **`W`**（Write Data，最後一拍拉高 `WLAST`）→ **`B`**（Write Response，整筆 burst 回一次 `B`）
2. **Beat（拍） vs Burst（筆交易）與 4 KB 邊界限制**：
   - 一筆 `AR` / `AW` 請求代表一個 **Burst（交易）**，包含 `AxLEN + 1` 拍 **Beats**。AXI4 的 INCR 可用 1–256 拍，FIXED 為 1–16 拍，WRAP 限 2、4、8、16 拍。每拍最多 `2^AxSIZE` B；256-bit bus 對齊、滿寬時每拍 32 B，`LEN = 1` 是 64 B，`LEN = 7` 是 256 B。比 bus 窄稱 **narrow transfer**。
   - **單一 burst 不可跨越 4 KiB 位址邊界**。例如從 `0x0FE0` 連續搬 64 B，要在 `0x1000` 分開。規範限制的是送上介面的 burst，不保證 DMA 會自動拆單；有的要由軟體先拆（[AMD AXI DMA PG021，Micro DMA](https://china.xilinx.com/content/dam/xilinx/support/documents/ip_documentation/axi_dma/v7_1/pg021_axi_dma.pdf)）。
3. **為什麼把位址（`AR`/`AW`）與資料（`R`/`W`）拆開？**
   - 為了支援 **Multiple Outstanding（多筆未完成交易同時在飛）**：Master 送出第 1 筆 `AR` 後，不必呆等 200 ns 後 `R` 資料回來，下一拍就能連續送第 2、3、…、N 筆 `AR`，把漫長的記憶體往返延遲（RTT）重疊藏進管線裡。
4. **AXI ID（`ARID` / `AWID`）與 Out-of-Order（亂序完成）**：
   - 在同一 master 介面，**同方向、同 ID 的回應**要按請求順序返回：同 `ARID` 看 `R`，同 `AWID` 看 `B`。不同 ID 的回應可以亂序。**即使 `ARID = AWID`，也不能靠 ID 保證先寫後讀**；若讀取依賴該寫入，須先等寫入回應再發讀請求。
   - 架構意義：DRAM 有多個獨立 bank，如果 `ARID=0` 撞到 Bank 0 row miss 要等很久，而 `ARID=1` 命中 Bank 1 已開啟的 row，DRAM controller 就能先把 `ARID=1` 的資料推上 `R` 通道，大幅提升 DRAM 與 bus 利用率。
   - 硬體代價：若回應會亂序、下游卻只能依原順序消費，先回來的資料可能要在交付前暫存或讓回應等候。需要多少重排空間取決於允許的亂序程度與流控，不能只用 Little's law 算出。

##### 延伸：從 SSD controller 看 AXI、APB、AHB 和 CHI

**先分清 protocol 和 traffic**：前者規定「哪一拍算收到、沒準備好怎麼等、能不能換順序」，後者分析「每秒搬多少、卡在哪裡」。以下是一個假想的 SSD 設計，不代表特定產品的接線。

| 介面 | 用途與最小時序例子 | 容易說錯的地方 |
|---|---|---|
| [AXI4，A3.2–A3.3](https://documentation-service.arm.com/static/6425706579edab6d64fb6f54) | DMA 搬資料。每個通道各自看上升緣的 `VALID && READY`。例如讀資料已備妥但 `RREADY=0`，送方須保持 `RVALID` 和該拍資料、控制資訊直到成交 | 送方不能等 `READY` 才拉 `VALID`。寫位址 `AW` 和寫資料 `W` 不必同拍，資料可先到；接收端收完位址和最後一拍資料後才能拉 `BVALID` 回應 |
| AXI4-Lite（同上 B1.1） | 適合零星暫存器存取。仍有五通道，但每筆只有一拍資料 | **單拍不等於只准一筆在飛**；接收端可用握手限制在飛數 |
| [APB，IHI 0024E §3](https://documentation-service.arm.com/static/63fe2c1356ea36189d4e79f3) | 以 APB3 以後的暫存器寫入為例：先 Setup（`PSEL=1, PENABLE=0`），再 Access（兩者皆 1）；Access 時 `PREADY=1` 才在上升緣成交 | 至少兩拍。`PREADY=0` 時延長 Access，位址、方向、寫資料保持不變。下一筆仍要重新經過 Setup |
| [AHB-Lite，IHI 0033C §3.1](https://documentation-service.arm.com/static/6141bf0d674a052ae36ca811) | 位址和資料分階段，可重疊。連續兩筆寫入 A、B：第 1 拍送 A 位址，第 2 拍送 A 資料與 B 位址，第 3 拍送 B 資料（無等待） | 同拍的 `HADDR` 和 `HWDATA` 不一定屬同一筆。`HREADY=0` 延長目前資料階段，也讓下一筆位址階段無法結束 |
| [CHI，Arm 102407 §§2–4](https://documentation-service.arm.com/static/68590853961937560be90eb2) | 協調多個 cache 的一致性。發起端 RN 送讀請求，負責該位址的 HN-F 協調順序，必要時詢問其他快取（snoop）；記憶體控制器是 SN-F 的例子 | 另一顆 CPU 的 cache 可能握有最新資料，不一定從 DRAM 回。CHI 傳送單位叫 flit，送前須有接收方給的額度（credit），不是把 AXI 的 `READY` 換個名字 |

**把觀念串起來**：FW 先填 DMA descriptor（位址、長度等工作描述），再寫 doorbell 暫存器通知裝置。暫存器存取可以走 AXI4-Lite 或經 bridge 轉 APB；DMA 本身可另外當 AXI4 master 搬資料。**doorbell 寫入有回應，不代表整批 DMA 已完成**。資料何時可交給 CPU，要看裝置的完成條件、狀態／中斷與記憶體同步規則（P3 §6、P9 §8）。有硬體一致性也要處理寫入順序，見 [Linux DMA 指南](https://docs.kernel.org/core-api/dma-api-howto.html)。

#### 2. 用 Little's Law 反推 AXI Outstanding 筆數；另算回應緩衝
把 P2 的 `L = λ × W` 換成硬體架構師白板最常用的頻寬形式：設目標頻寬為 `BW`（單位 `B/ns` = `GB/s`）、每筆 burst 大小為 `Burst_Bytes`、發出 `AR` 到收完 `R` 的平均往返延遲為 `RTT`（單位 `ns`），則完成速率 `λ = BW ÷ Burst_Bytes`。代入 `L = λ × W` 得到兩條必背公式：

```
在飛請求所代表的平均 payload 量（BDP）= BW × RTT                    [Bytes]
Outstanding 槽位下限 = ceil((BW × RTT) ÷ Burst_Bytes)                [筆]
```

**Outstanding 槽位不是 payload SRAM**：
- `BW × RTT` 算的是未完成交易所代表的平均 payload，不是 master 已經收到、正存在 SRAM 裡的資料。固定 `BW` 與 `RTT` 時，64 B → 256 B 會讓本例的槽位下限從 50 降到 13；實機的 `RTT` 也可能隨 burst 大小改變。由平均量推的槽位下限不保證在延遲抖動時仍維持目標吞吐。
- **發請求前須為每筆在飛交易預留完整回應空間**時，才需要至少 `槽位數 × Burst_Bytes` 的預留容量。本例 50 × 64 B = 3,200 B，或 13 × 256 B = 3,328 B。若回應依序、每拍到達就由下游消費，仍可同時有多筆在飛，但不需為這些請求儲存所有 payload；FIFO／ROB 大小另由回應排隊、重排、下游停頓及信用額度決定。

**三個白板數字與常見陷阱**：
1. **基準計算**：256-bit AXI @ 500 MHz（`16 GB/s = 16 B/ns`）、`64 B` burst、無負載 `RTT = 200 ns` → `N = (16 × 200) ÷ 64 = 50` 筆（`BDP = 3,200 B`）。
2. **陷阱 A — Outstanding 不夠造成 Latency-bound**：若只有 `N = 16`，固定 `RTT = 200 ns` 時，上限是 `16 × 64 B ÷ 200 ns = 5.12 GB/s`（16 GB/s 的 32%）。只加寬 bus、但不改變 `N`、`Burst_Bytes` 或 `RTT`，不會解除此上限。
3. **陷阱 B — 有負載時 RTT 會變**：若排隊使 `RTT` 從 200 ns 拉到 300 ns，目標 `12.8 GB/s` 需 `12.8 × 300 ÷ 64 = 60` 筆，64 槽可涵蓋這個算術下限；目標 `16 GB/s` 則需 75 筆，64 槽不夠，若只能選 2 的冪就要 128 槽。
4. **陷阱 C — Burst 切太大的副作用**：若每筆只用 64 B，硬拉 256 B 會浪費 75% 頻寬（Read Amplification）。在下節整筆不可搶佔的模型中，其他請求也可能要等更久。

**從頻寬不足反查原因（P-O3 的延伸）**：假設 DMA 透過 128-bit、500 MHz 的 AXI4 讀取，每筆 128 B，從 `AR` 成交到 `RLAST` 成交平均 200 ns。滿寬每拍 16 B，單向峰值 `16 B × 0.5 拍/ns = 8 GB/s`。但若同時最多 4 筆，固定這個往返時間下最多 `4 × 128 / 200 = 2.56 GB/s`。目標 4 GB/s 至少要 `⌈4 × 200 / 128⌉ = 7` 筆。**若每筆大小、在飛上限和往返時間不變，只加寬 bus 也突破不了 2.56 GB/s。**

看波形或模型統計時，在有持續讀取需求的區間分開算：

- `RVALID && RREADY`：這拍有資料成交；滿寬、無多讀時，成交拍數 × 16 B ÷ 觀測時間就是讀取頻寬。
- `RVALID && !RREADY`：資料已到但接收端沒收，查 DMA 的接收 FIFO 和後段消費速度。
- `RREADY && !RVALID`：接收端在等資料。先看有沒有足夠的在飛請求；若 `ARVALID && !ARREADY` 很多，查請求端被擋在哪裡。若地址已被接受，才往仲裁、記憶體排隊與回程查。光看 `RVALID=0` 不能斷言是 DRAM 慢。

#### 3. Arbitration（仲裁策略）與長 Burst 的等待成本（含本機 C++11 實跑）
多顆 Master 共享同一條 AXI Interconnect 或 DRAM port 時，**總吞吐量（Throughput）常常一模一樣，但不同 Master 的平均與 p99 延遲卻天差地遠**：
- **FCFS（First-Come First-Served，先進先出）**：不分輕重緩急，全進同一條隊。短而急的請求（CPU 查表／控制）會被卡在一長串背景 DMA 後面。
- **Round-Robin（RR，輪詢仲裁）**：有請求的 master 輪流各拿一次授權。優點是不會餓死（starvation-free）；但**隱藏大坑**是「**按交易筆數（per-transaction）輪詢**」在各 master burst 長度不同時**並不頻寬公平**——大 burst master 每一輪吃掉的匯流排時間遠大於短 burst master，反而可能把短 burst master 拖得比 FCFS 還慢（下方實驗 B 直接實測證明！要按頻寬公平得用 **Byte-weighted / Deficit Round-Robin, DRR**）。
- **Fixed / Strict Priority（SP，固定優先權）**：下一次仲裁先給高優先級。本例按整筆仲裁且不可搶佔，故仍要等正在傳的那筆結束（**剩餘服務時間**）；高優先級持續有工作時，低優先級還可能飢餓。注意 AXI4 **禁止提前終止**不等於整筆獨佔：不同 `RID` 的讀資料可以交錯；寫資料則不可交錯，須按對應寫位址的順序傳送。
- **AXI4 QoS（`ARQOS`/`AWQOS`）＋ Rate Limiter / Aging**：實務 interconnect（如 Arm NIC-400 / NI-700）常讓 latency-sensitive master 享高優先權，同時在入口加 **Token Bucket 限速器（Bandwidth Regulator）** 限制其長期佔比，或讓久等的低優先級請求隨時間升權（Aging），兼顧關鍵路徑低 p99 與背景 DMA 最低保證頻寬。

**實跑小範例（本機 macOS `/usr/bin/g++ -std=c++11 -O2 -Wall -Wextra` 實測，純標準 C++11 離散事件模擬，因本機無 SystemC 2.3.3）**：

```cpp
#include <algorithm>
#include <cstdio>
#include <functional>
#include <queue>
#include <random>
#include <vector>

// 實驗 A：Closed-loop AXI Master（16 B/ns bus、64 B burst = 4 ns、後端固定 196 ns → 空載 RTT = 200 ns）
void sim_outstanding(unsigned N) {
  const double bus_dur = 4.0, mem_lat = 196.0;
  std::priority_queue<double, std::vector<double>, std::greater<double>> ready;
  for (unsigned i = 0; i < N; ++i) ready.push(0.0);

  const unsigned warmup = 100 * N, measure = 1000 * N;
  double bus_free = 0.0, t_win_start = 0.0, rtt_sum = 0.0;
  for (unsigned i = 0; i < warmup + measure; ++i) {
    double t_req = ready.top();
    ready.pop();
    if (i == warmup) t_win_start = t_req;
    double start = std::max(t_req, bus_free);
    double bus_done = start + bus_dur;
    bus_free = bus_done;
    double t_resp = bus_done + mem_lat;
    if (i >= warmup) rtt_sum += (t_resp - t_req);
    ready.push(t_resp);
  }
  double dt = ready.top() - t_win_start;
  double bw = (measure * 64.0) / dt;
  double util = (measure * bus_dur) / dt * 100.0;
  std::printf("N=%2u  BW=%5.2f GB/s  util=%5.1f%%  avg_RTT=%5.1f ns\n",
              N, bw, util, rtt_sum / measure);
}

// 實驗 B：4 個 Master 共享 16 B/ns 非搶佔 bus（總負載 85% = Urgent 10% + 3 路 DMA 各 25%）
void sim_arbiter(const char* label, int mode, unsigned dma_bytes) {
  const double sim_end = 4000000.0, warmup_t = 100000.0;
  const double dur[4] = {4.0, dma_bytes / 16.0, dma_bytes / 16.0, dma_bytes / 16.0};
  const double rho[4] = {0.10, 0.25, 0.25, 0.25};

  std::mt19937 rng[4];
  std::exponential_distribution<double> dist[4];
  std::queue<double> q[4];
  double next_arr[4];
  for (int m = 0; m < 4; ++m) {
    rng[m].seed(100u + static_cast<unsigned>(m));
    dist[m] = std::exponential_distribution<double>(rho[m] / dur[m]);
    next_arr[m] = dist[m](rng[m]);
  }

  double bus_free = 0.0, busy_win = 0.0;
  int rr = 3, rr_dma = 2;
  std::vector<double> lat_urg, lat_dma;

  while (bus_free < sim_end) {
    for (int m = 0; m < 4; ++m) {
      while (next_arr[m] <= bus_free) {
        q[m].push(next_arr[m]);
        next_arr[m] += dist[m](rng[m]);
      }
    }
    if (q[0].empty() && q[1].empty() && q[2].empty() && q[3].empty()) {
      double nxt = std::min(std::min(next_arr[0], next_arr[1]),
                            std::min(next_arr[2], next_arr[3]));
      if (nxt >= sim_end) break;
      bus_free = nxt;
      continue;
    }
    int w = -1;
    if (mode == 0) {  // FCFS
      for (int m = 0; m < 4; ++m)
        if (!q[m].empty() && (w < 0 || q[m].front() < q[w].front())) w = m;
    } else if (mode == 1) {  // 4-Master Round-Robin
      for (int k = 1; k <= 4; ++k) {
        int c = (rr + k) % 4;
        if (!q[c].empty()) { w = c; rr = c; break; }
      }
    } else {  // Strict Priority (Urgent > 3 路 DMA 輪詢)
      if (!q[0].empty()) {
        w = 0;
      } else {
        for (int k = 1; k <= 3; ++k) {
          int c = 1 + (rr_dma + k) % 3;
          if (!q[c].empty()) { w = c; rr_dma = c - 1; break; }
        }
      }
    }
    double arr = q[w].front();
    q[w].pop();
    double t_start = bus_free;
    bus_free = t_start + dur[w];
    if (t_start >= warmup_t) {
      busy_win += dur[w];
      (w == 0 ? lat_urg : lat_dma).push_back(bus_free - arr);
    }
  }

  auto stats = [](std::vector<double>& v, double& avg, double& p99) {
    std::sort(v.begin(), v.end());
    double s = 0.0;
    for (double x : v) s += x;
    avg = s / v.size();
    p99 = v[static_cast<size_t>(v.size() * 0.99)];
  };
  double u_avg, u_p99, d_avg, d_p99;
  stats(lat_urg, u_avg, u_p99);
  stats(lat_dma, d_avg, d_p99);
  std::printf("%-28s  util=%5.1f%%  Urgent avg/p99=%5.1f/%5.1f ns  DMA avg/p99=%5.1f/%6.1f ns\n",
              label, busy_win / (bus_free - warmup_t) * 100.0, u_avg, u_p99, d_avg, d_p99);
}

int main() {
  std::printf("=== Experiment A: Closed-loop Outstanding vs RTT (16 GB/s, 64 B, RTT=200 ns) ===\n");
  for (unsigned n : {1u, 16u, 50u, 64u}) sim_outstanding(n);
  std::printf("\n=== Experiment B: Shared 16 GB/s Bus Arbitration (85%% total load) ===\n");
  sim_arbiter("FCFS (DMA=256B)",            0,  256);
  sim_arbiter("4-Master RR (DMA=256B)",     1,  256);
  sim_arbiter("Strict Priority (DMA=256B)", 2,  256);
  sim_arbiter("Strict Priority (DMA=1024B)",2, 1024);
  return 0;
}
```

實跑輸出（`/usr/bin/g++ -std=c++11 -O2 -Wall -Wextra` 零警告編譯執行）：

```
=== Experiment A: Closed-loop Outstanding vs RTT (16 GB/s, 64 B, RTT=200 ns) ===
N= 1  BW= 0.32 GB/s  util=  2.0%  avg_RTT=200.0 ns
N=16  BW= 5.12 GB/s  util= 32.0%  avg_RTT=200.0 ns
N=50  BW=16.00 GB/s  util=100.0%  avg_RTT=200.0 ns
N=64  BW=16.00 GB/s  util=100.0%  avg_RTT=256.0 ns

=== Experiment B: Shared 16 GB/s Bus Arbitration (85% total load) ===
FCFS (DMA=256B)               util= 84.8%  Urgent avg/p99= 45.3/220.4 ns  DMA avg/p99= 57.3/ 232.7 ns
4-Master RR (DMA=256B)        util= 84.8%  Urgent avg/p99= 66.5/536.7 ns  DMA avg/p99= 54.4/ 266.1 ns
Strict Priority (DMA=256B)    util= 84.8%  Urgent avg/p99= 10.8/ 20.3 ns  DMA avg/p99= 61.9/ 316.3 ns
Strict Priority (DMA=1024B)   util= 84.6%  Urgent avg/p99= 30.7/ 67.5 ns  DMA avg/p99=236.7/1177.1 ns
```

讀懂這張實跑表的四個重點：
1. **實驗 A — 從 Latency-bound 到 Bandwidth-bound 的轉折**：`N = 1` 與 `N = 16` 時頻寬線性受限於 `N × 64 B ÷ 200 ns`（`0.32`、`5.12 GB/s`），延遲維持在空載 `200.0 ns`；到達 `N = 50` 剛好跑滿 `16.00 GB/s`；繼續開大到 `N = 64` 頻寬不再成長，多出來的 14 筆全在 bus 前排隊，平均 RTT 直接拉高到 `64 × 4 = 256.0 ns`（完全吻合 Little's law `W = L / λ`）。
2. **實驗 B 亮點 — 為什麼 `4-Master RR (DMA=256B)` 對 Urgent 反而比 `FCFS` 更慢（`66.5 / 536.7 ns` vs `45.3 / 220.4 ns`）？**
   - 這是真實 AXI interconnect 常見的架構坑：**按交易筆數（per-transaction）輪詢在各 master burst 長度不同時，並不是頻寬公平**！塞車時一輪給 Urgent 1 筆 `64 B`（`4 ns`），卻給 3 路 DMA 各 1 筆 `256 B`（`3 × 16 = 48 ns`），導致 Urgent 在壅塞期間只分到 `4 / (4 + 48) ≈ 7.7%` 的匯流排時間，小於它原本 `10%` 的流量需求而暫態累積佇列（反觀 DMA 因為每輪多拿時間，平均延遲從 `57.3` 略降到 `54.4 ns`）。要按頻寬比例公平得改用 **Byte-weighted / Deficit Round-Robin（DRR）**。
3. **`Strict Priority (DMA=256B)`**：四組總利用率約 84.6–84.8%，但 Urgent 平均／p99 降到 **`10.8 / 20.3 ns`**。它要等正在傳的那筆結束，**還要等排在前面的 Urgent**。否則加上自己 4 ns，最多只會有 `16 + 4 = 20 ns`。背景 DMA 平均延遲從 57.3 升到 61.9 ns。
4. **不可搶佔的長 Burst（`Strict Priority, DMA=1024B`）**：背景 DMA 每筆的固定服務時間從 16 ns 變 64 ns，兩組內各自的服務時間變異數都是 0。即使保持 DMA 總負載不變，撞上長 burst 時要等的剩餘時間仍會拉長，Urgent 平均／p99 升到 **`30.7 / 67.5 ns`**，DMA p99 升到 `1177.1 ns`。這與共用佇列的隊首堵塞不同（P5 §3）。

---

### P7：CMOS 功耗基礎與硬體省電手段（`P = αCV²f + P_leak`、Power vs Energy、Gating、DVFS）

#### 1. CMOS 數位電路的兩大功耗來源（每個符號的白話直覺）
晶片裡的 CMOS 邏輯門（反相器、加法器、暫存器）消耗的總功率可以拆成「**動起來才花的動態功耗**」加上「**只要通電就會漏的靜態功耗**」：

```
P_total = P_dynamic + P_static ≈ α · C · V² · f + V · I_leak
```

> 註：電晶體在 `0 ↔ 1` 切換的那一瞬間，PMOS 與 NMOS 會極短暫地同時半導通，產生一筆 **短路功耗（Short-Circuit Power, `P_sc`）**；在正常設計下它通常只佔動態功耗的一小部分，架構級估算常把它併入動態項或略去。

把公式裡的五個零件逐一翻成白話：
- **`C`（等效負載電容，Switching Capacitance）**：電晶體閘極（gate）加上金屬走線的寄生電容，線越長、邏輯門扇出（fan-out）越多、`C` 越大。每次訊號從 `0` 拉到 `1`，就得把這個小電容充電到供電電壓 `V`。
- **`V`（供電電壓，`V_dd`）**：為什麼是**平方 `V²`**？把一個電容 `C` 充到電壓 `V`，電源必須送出電荷 `Q = C·V`，總共付出能量 `E = Q·V = C·V²`（充電時一半 `½CV²` 存在電容裡、另一半 `½CV²` 在 PMOS 導通電阻變成熱；下次從 `1` 放電到 `0` 時，存在電容裡的那 `½CV²` 又在 NMOS 變成熱）。也就是說，**每完成一次 `0 → 1 → 0` 完整充放電週期，總共消耗 `C·V²` 焦耳**。
  - **兩種計數方式**：`α` 若只計平均每週期的 `0→1` 次數，寫 `α · C · V² · f`。若 `α_trans` 把上升和下降都計入，長期平均上升、下降次數相同時，寫 `½ · α_trans · C · V² · f`。這是次數，不一定是機率；例如未閘控的 clock 每週期翻轉兩次，`α = 1`、`α_trans = 2`。
- **`f`（時脈頻率，Clock Frequency）**：每秒鐘打幾個 clock cycle（Hz）。每秒翻轉次數跟 `f` 成正比，所以動態功率線性正比於 `f`。
- **`α`（Activity Factor，活動因子／翻轉率）**：平均每個 clock cycle 有多少比例的節點真的在翻轉。**時脈樹（Clock Tree）**每個 cycle 一定從 `0→1→0` 完整翻一次（`α_clk = 1`），因此**光時脈網路就常吃掉整顆數位晶片動態功耗的 30–50%**；一般資料／控制邏輯不會每個 cycle 都變動，`α` 典型只有 `0.05–0.2`。
- **`P_leak = V · I_leak`（靜態漏電功耗，Static / Leakage Power）**：就算把 clock 完全停掉（`f = 0` 或 `α = 0`），只要這塊電路還接在電源 `V` 上，處於「關斷」狀態的電晶體還是會有微小漏電流流過（主要來自**次臨界漏電 Subthreshold Leakage** 與先進製程薄氧化層的**閘極穿隧漏電 Gate Leakage**）。
  - **兩個架構級致命特性**：
    1. **越追求高速（選用低臨界電壓 `LVT / ULVT` 電晶體）漏電越大**：臨界電壓 `V_th` 越低，電晶體開關越快，但關斷時漏電會呈**指數上升**；所以晶片只會在真正卡 timing 的關鍵路徑（critical path）放 `LVT`，其餘大部分電路用 `SVT` / `HVT` 省漏電。
    2. **溫度越高、漏電呈指數暴增 → Thermal Runaway（熱失控）**：晶片從室溫 `25°C` 燒到 `85–105°C` 時，靜態漏電可能暴增數倍！若散熱壓不住，就會掉進「溫度升 → `I_leak` 暴增 → 總功耗更大 → 溫度更高」的正回饋循環。

#### 2. 隨手算與面試第一大陷阱：`Power (W)` vs `Energy (J)`
先練熟 `phison/prep-soc-arch-8100.md` 點名的白板心算：
- **只降電壓 10%**（`V' = 0.9 V`，`f` 不變）：`0.9² = 0.81` → 動態功耗降 **19%**。
- **電壓與頻率同時降 10%**（`V' = 0.9 V`、`f' = 0.9 f`）：`0.9² × 0.9 = 0.729` → 動態功耗降 **27.1%**。
- **電壓與頻率同時降 20%**（`V' = 0.8 V`、`f' = 0.8 f`）：`0.8³ = 0.512` → 動態功耗近乎砍半（降 **48.8%**）。

接著分清面試最愛考的一對概念——**功耗 Power（瓦特 `W = J/s`）** 與 **能量 Energy（焦耳 `J`）**：
- **Power `P`（功率）** 管的是**散熱上限（晶片燙不燙、會不會過熱降速）**與**瞬間供電電流（PMIC 供電能力與 IR Drop 電壓瞬降）**。
- **Energy `E = P × T`（總能量）** 管的是**電池續航力（筆電／手機）**與**做完每單位工作的能效（`pJ/bit`、`µJ/IO`）**。

**經典陷阱：「只把頻率砍半、不降電壓」到底省不省電？**
假設把一筆 4 KB 資料做完 LDPC 解碼，硬體固定需要跑 `N` 個 clock cycles，執行時間 `T = N / f`：
- **執行期間的平均動態功率 `P_dyn = α·C·V²·f`**：固定 `α、C、V` 時，`f` 砍半，平均動態功率減半。每秒切換次數變少，不代表每次切換的瞬間峰值電流減半。見 [TI CMOS 功耗說明](https://www.ti.com/lit/an/scaa035b/scaa035b.pdf)。
- **做完這筆工作的動態能量**：
  ```
  E_dyn = P_dyn × T = (α · C · V² · f) × (N / f) = N · α · C · V²
  ```
  **`f` 直接在分子分母約分消掉了！** 只降頻不降壓，做完同一批工作花掉的動態能量**一毛錢都沒省**——只是把同樣的熱量拉長兩倍時間慢慢放。
- **如果還算進漏電 `E_leak = P_leak × (N / f)`**：把工作拉長兩倍時間才做完，電路保持通電漏電的時間就多一倍！在「無法降壓、但做完後可以立刻斷電睡覺（Power Gating）」的情境下，慢跑反而**更浪費總能量**——這就是為什麼這類模組會採用 **Race-to-Sleep（全速衝完、立刻關電）** 策略（下方 P8 實驗 A 直接用數字印證）。

#### 3. 三大硬體省電手段對照表與架構坑

| 省電手段 | 砍公式哪一項 | 省不省 Leakage | 狀態（FF/SRAM）保留？ | 喚醒延遲數量級 | 硬體配套與主要代價 |
|---|---|---|---|---|---|
| **Clock Gating**（時脈閘控） | `α`（關掉閒置區塊 clock） | **不省**（電源還在） | **完整保留** | `0–1` cycle（ns 級） | **ICG cell**；控制 enable 訊號扇出與面積極小 |
| **Power Gating**（電源閘控） | `V`（切斷整個區塊供電） | **大砍（>90–99%）** | **不保留**（除非加 Retention） | **數 µs ～ 數百 µs** | Power Switch（MTCMOS）、**Isolation Cell**、Retention FF/SRAM、分段上電防 Inrush |
| **DVFS**（動態調壓調頻） | 同步降 `f` 與 `V`（`V²f`） | **部分降低**（`V` 降則 `P_leak` 降） | **完整保留** | **數 µs ～ 數十/百 µs** | PMIC/LDO 獨立電源軌、PLL 切換、**Level Shifter**、跨時脈 CDC FIFO |

四個面試必問細節與架構坑：
1. **Clock gating 要防毛刺**：用 `AND` 直接切 clock，若 `enable` 在高電位期間改變，可能切出半截脈衝。正緣 ASIC 常用 **ICG（Integrated Clock Gating）cell**：latch 在低電位透明、高電位保持 `enable`，仍要滿足時序要求。FPGA 則可用[專用時脈緩衝器](https://docs.amd.com/r/en-US/ug949-vivado-design-methodology/Gating-the-Clock-Buffer)。
2. **Power Gating 的四件硬體配套與 Break-Even Time（損益兩平休眠時間）**：
   - **Power Switch（MTCMOS）**：在電源軌與該 power domain 之間串上高臨界電壓（`HVT`）的粗電晶體當總開關（接在 `V_dd` 叫 Header switch，接在 `GND` 叫 Footer switch）。
   - **Isolation Cell（隔離單元）**：區塊斷電後，它的輸出腳位會浮接（floating，電壓停在中間值）；若直接連到旁邊還在通電的模組，會讓對方輸入端的 PMOS 和 NMOS 同時導通產生巨大短路漏電（crowbar current）甚至邏輯誤判。所以跨 power domain 的訊號出口都必須插 Isolation Cell，斷電前先把輸出夾住（clamp）在固定的 `0` 或 `1`。
   - **State Retention（狀態保留）**：斷電區內的暫存器與 SRAM 內容會蒸發。要嘛換成內建微小常通電鎖存器的 **Retention Flip-Flop / Retention SRAM**（面積較大、留微安級 retention 漏電），要嘛在斷電前由硬體／韌體把關鍵狀態備份到 **Always-On（常通電）SRAM**，醒來再還原。
   - **Inrush Current（浪湧電流）與 Break-Even Time `T_be`**：整塊區域的電源開關不能同一奈秒全開，否則龐大充電電流會把共用電源網路的電壓拉垮（**IR Drop**），害旁邊正常跑的 CPU 當機，因此必須用菊花鏈（daisy-chain）分段開啟，造成 **數 µs ～ 數百 µs** 的喚醒延遲。而且「備份＋切電＋重上電充電＋還原」本身要多燒一筆額外轉換能量 `E_overhead`，只有當閒置時間超過**損益兩平時間**：
     ```
     T_be = E_overhead ÷ (P_idle_before − P_sleep_after)
     ```
     關電才真正划算；閒置比 `T_be` 短反而「越睡越耗電」！
   - （名詞補齊：晶片團隊描述哪些模組屬哪個 power domain、哪裡插 isolation / retention / level shifter 的業界標準格式叫 **UPF — Unified Power Format, IEEE 1801**，面試官提到 UPF 時知道它是描述電源架構的規格檔即可。）
3. **DVFS 的鐵律切換順序（面試高頻題）**：
   - SoC 會把驗證過的多組安全 `(f, V)` 組合定成幾檔 **OPP（Operating Performance Points）**。
   - **升頻時（低檔 → 高檔）**：必須**先升電壓 `V`、等板載 PMIC / LDO 電壓爬升穩定後，再升頻率 `f`**！原因：電晶體在低電壓下充放電較慢，若先把頻率拉高、電壓還沒上來，訊號來不及在縮短後的 clock 週期內跑完關鍵路徑，會直接發生 **Setup Time Violation** 算錯資料或當機。
   - **降頻時（高檔 → 低檔）**：反過來，必須**先降頻率 `f`，再降電壓 `V`**。
   - 分開檢查電壓和時脈：電位不相容時要做電位轉換；時脈沒有可保證的相位關係時要做跨時脈域同步（P12）。同電壓不同時脈不一定需要 Level Shifter，同時脈不同電壓也不一定需要 Async FIFO。
4. **DVFS 與 Thermal Throttling（溫控降速）**：
   - 當晶片上的溫度感測器（thermal sensor）量到溫度逼近上限（SSD controller 常見約 `70–85°C`），系統不能只等晶片燒掉，會透過降 OPP（DVFS）或限制每毫秒派發的 I/O 數（throttling）主動把功率壓回散熱牆以下，打破上面提到的「高溫 → 漏電暴增」熱失控循環。

---

### P8：SystemC 效能／功耗共同建模與 NVMe / PCIe / UFS 低功耗狀態

#### 1. 怎麼在 SystemC Perf Model 裡掛 Power？（不跑 per-cycle 的兩層事件驅動法）
面試官問「架構探索期還沒有 RTL，或者跑幾毫秒真實 SSD workload 用 gate-level 功耗工具（如 PrimeTime PX / PTPX）要跑好幾天，你怎麼在 SystemC 效能模型裡估功耗？」——標準架構拆法就兩層，而且**完全事件驅動、不必每個 clock cycle 喚醒**（跟你做 NAND controller timer 用時間差 lazy 結算的思路完全相通）：

1. **第一層 — Power State Machine（狀態功率積分：算靜態漏電＋背景基礎功耗）**
   - 每個 IP 或 Power Domain（CPU、AXI Interconnect、LDPC 引擎、DRAM、NAND Channels、PCIe PHY）維護目前狀態（例如 `ACTIVE`、`IDLE_CLK_GATED`、`RETENTION`、`POWER_OFF`）與上次狀態切換的時間戳 `last_ts`。
   - **只在狀態切換（或模擬結束）時結算一次能量**：
     ```
     E_bg += P_state[cur_state] × (now − last_ts);
     last_ts = now;
     ```
   - 若狀態進入或離開深眠，就在狀態轉換函式裡順手加上 **喚醒延遲 `T_wake`**（卡住該資源不能提早服務，直接影響 latency 統計！）與 **轉換能量開銷 `E_trans`**。這樣效能與功耗在同一個模型裡自然耦合，馬上抓得出「休眠 timeout 設太短造成的 thrashing」。
   - 溫度角（Corner）可準備 `25°C`（典型）與 `85°C`（高溫高漏電）兩套 `P_leak` 參數表分開跑。
2. **第二層 — Transaction / Event-based Energy Model（事件動態能量累加）**
   - 在 TLM `b_transport` / `nb_transport` 或 P1 那種 resource model 處理完一筆操作時，查表累加這一筆交易的動態能量（**Energy per Transaction** 或 **Energy per Bit**）：
     - AXI Interconnect：每搬一筆 64 B / 256 B burst 加 `E_axi_byte × bytes`
     - 片上 SRAM：每次 read / write access 加 `E_sram_rd` / `E_sram_wr`
     - 外掛 DRAM：目標 row 已開啟是 **row hit**；bank 已預充、沒有開啟的 row 時只需先 Activate；開著另一個 row 才是 **row conflict**，須先 Precharge 再 Activate。按命令計費，別把每次 miss 都多算一次 Precharge。參考 [gem5 `DRAMInterface`](https://github.com/gem5/gem5/blob/stable/src/mem/dram_interface.cc#L374-L391)。
     - LDPC ECC 引擎：硬解碼（Hard-decision）能量低；若老舊 NAND bit error 太多觸發多次軟解碼重試（Soft-decision read retry），單筆能耗與延遲會暴增好幾倍
     - 後端 NAND Flash：每次 Die 感測 `tR`、寫入 `tPROG`、擦除 `tBERS` 與 Channel IO 傳輸各自掛表列能量

**這些 `mW` 與 `pJ/bit` 參數從哪來？怎麼校正（Correlation）？**
- 初期沒有新晶片 RTL 時，係數來自三個一手來源：(1) **上一代量產晶片的實測或 post-layout PTPX 拆解**（依製程微縮與目標電壓頻率做 `C·V²·f` 縮放）；(2) **Memory Compiler 報表**（每塊 SRAM 的動態讀寫電流與漏電）；(3) **IP Vendor Datasheet**（Arm CPU、PCIe/DDR PHY、NAND 顆粒 datasheet 的 `I_CC` 讀寫電流與操作時間）。
- 等早期 RTL 出來後，用幾個最單純的 **micro-benchmark**（純 idle、100% 循序讀、100% 隨機寫）同時跑 RTL+PTPX 與 SystemC 模型做比對，把誤差收斂在架構級可接受範圍（常見目標 `±10–20%`；架構師最在乎的是「方案 A vs 方案 B 的相對增減方向正確」）。

#### 2. 架構決策看哪三個功耗輸出？（含 SSD 關鍵案例：NAND Peak Power Credit）
1. **Average Power（平均功耗，`Total_Energy ÷ Sim_Time`）與散熱牆（Thermal Envelope）**：
   - 消費級 M.2 2280 SSD 的插槽供電單軌 3.3V 常見額定電流上限約 `2.5–3.0 A`（約 `8.25–9.9 W`），但沒有厚重散熱片的筆電空間裡，持續功耗超過 **`~4–6 W`** 幾十秒晶片就會破 `75–85°C` 觸發 thermal throttling；手機 UFS 的持續功耗預算更是緊到 **`~1–2 W`** 級。
2. **Peak Power Trace（滑動視窗峰值功率 `P(t)`）與 SSD Multi-Die Power Credit 削峰**：
   - 平均功耗過關，**不代表峰值電流過關**！一顆 TLC NAND die 在 `tR` 感測或 `tPROG` 寫入的瞬間電流尖峰很大；當 8 channels × 多顆 die 同時在同一個微秒內齊發 `tPROG`，總瞬間電流可能直接撞破 M.2 插槽或板端 PMIC 上限，造成供電電壓驟降（IR drop）讓晶片重開機。
   - **SSD 架構標準解法 — Power Credit / Token Arbiter（功耗額度池）**：硬體或韌體維護一個總額度池（例如上限 100 credits），把不同 NAND 操作標上權重（如 `tPROG` 扣 20、`tR` 扣 10、`tBERS` 扣 15）。NAND channel controller 準備對某顆 die 下指令前，必須先向額度池借 credit，等該階段峰值結束再歸還；額度不夠就排隊**錯開幾 µs（staggering）**再發。用 SystemC perf+power 模型掃「不同 credit 上限對峰值功率、總吞吐與 p99 延遲的影響」，就是標準的架構分析工作。
3. **能效指標（`MB/s per Watt`、`IOPS per Watt`、`pJ/bit`）**與 **低功耗狀態切換 Thrashing 分析**（見下方實驗 B）。

#### 3. 儲存系統三層低功耗狀態（PCIe L1.2 / NVMe APST / UFS Hibern8）
群聯的兩大核心產品線是 **PCIe NVMe SSD** 與 **UFS（手機／車用）**。兩邊的低功耗設計都是「**鏈路層（Link）**＋**裝置控制器層（Device）**」上下搭配：

##### ① PCIe Link Power States（PCIe Base Specification：ASPM 與 L1 Substates）
**ASPM（Active State Power Management）** 讓 PCIe 鏈路在沒封包傳時由硬體自動降階省電：

| 狀態 | 收發器（Tx/Rx） | 內部 PLL 與 100 MHz `REFCLK` | 差動線 Common-Mode 共模偏壓 | 典型喚醒延遲數量級 | 備註 |
|---|---|---|---|---|---|
| **`L0`** | 開 | 開 | 正常運作 | `0` | 全速資料傳輸 |
| **`L0s`** | 單向關閉（僅關無資料那側） | 開 | 維持 | `< 1 µs` | 省電有限，現代系統多直接依賴 L1 |
| **`L1`（`L1.0`）** | 雙向關閉 | 常仍開啟 | 維持 | **數 µs** | 雙向皆空閒時進入 |
| **`L1.1`**（L1 Substate） | 閒置 | 可關閉，依實作與平台時脈管理 | **維持** | **十幾 ～ 數十 µs** | 不必重新建立共模偏壓 |
| **`L1.2`**（L1 Substate） | 閒置 | 可關閉，常以 `CLKREQ#` 協調 | **可不維持** | **數十 ～ >100 µs** | 可關閉更多類比電路，喚醒可能要恢復時脈、共模偏壓與 PLL 鎖定。見 [Synopsys L1 Substates](https://www.synopsys.com/articles/reduce-power-consumption.html) |

> **對照 P4**：只有 HMB 存取真的遇到休眠中的 link，才要計入喚醒延遲。若前面的命令已喚醒 link，不能每筆 HMB 查詢都再加一次。

##### ② NVMe Controller Power States（PS0–PS4）與 APST（NVMe Base Spec，Feature ID `0Ch`）
NVMe 規範最多支援 32 檔 Power State，消費級 SSD 典型定義 `PS0`～`PS4` 五檔，並透過描述符裡的 **`NOPS`（Non-Operational Power State）** bit 分成兩大類：
- **Operational States（運作態，`NOPS = 0`，典型 `PS0 / PS1 / PS2`）**：
  - 控制器**可以正常處理 I/O Submission Queue 指令**。
  - `PS0` 是全速檔（例如最大功率 `5–8 W`）；`PS1`、`PS2` 透過內部降頻（DVFS）或把上述 NAND Power Credit 上限壓低，將最大功耗限制在較低檔位（例如 `3.5 W`、`2.0 W`），Host 也常用這幾檔來做溫控與筆電電池模式限功。
- **Non-Operational States（非運作休眠態，`NOPS = 1`，典型 `PS3 / PS4`）**：
  - 控制器**不處理 I/O 命令**，內部可配合 Power Gating 等機制。NVMe 控制器狀態與 PCIe 鏈路狀態分開管理，`PS4` 不代表 link 一定進 `L1.2`。
  - **自動喚醒**：一旦 Host 寫入 I/O Submission Queue Tail Doorbell 丟新工作，SSD 會**自主、透明地退回上一個 Operational State（通常是 `PS0`）**再執行指令——代價是 `PS3` exit latency 常達數百 µs～數 ms，`PS4` 甚至可達 **數 ms ～ 數十 ms**。
- **APST（Autonomous Power State Transition，Feature ID `0Ch`）**：
  - Host 透過 `Set Features`（opcode `09h`，Feature ID `0Ch`）設定轉換表，例如在 `PS0` 連續閒置超過 50 ms → `PS3`，再於 `PS3` 閒置超過 500 ms → `PS4`。閒置指所有 I/O Submission Queue 都沒有 outstanding 命令。每個狀態的等待時間 `ITPT` 用**整數毫秒**表示，0 表示停用該狀態的自動轉換。見 [NVMe Base 2.0e §5.27.1.9、§8.15](https://nvmexpress.org/wp-content/uploads/NVM-Express-Base-Specification-2.0e-2024.07.29-Ratified.pdf)。

##### ③ UFS 雙層低功耗架構（JEDEC UFS `JESD220` ＋ MIPI UniPro / M-PHY）
UFS 的分層邏輯跟「NVMe PS ＋ PCIe L1」完全平行，只是底層實體層換成手機省電專用的 **MIPI M-PHY + UniPro**：
- **鏈路層（MIPI M-PHY / UniPro）**：
  - 高速傳輸在 **`HS-BURST`** 態；短暫沒資料先退到 `STALL`；閒置一段時間進入 **`Hibern8`（支援硬體自動進入 Auto-Hibern8, `AH8`）**——差動線進入高阻抗 **`DIF-Z`**、可關閉高速參考時脈 `REF_CLK`，把鏈路待機功耗降到極低（喚醒約數十～數百 µs 級）。
- **裝置層（JEDEC UFS Device Power Modes，通常由 Host 發 SCSI `START STOP UNIT` 指令切換）**：
  - `Active` 可處理讀寫，供電看元件規格（[KIOXIA 註 3](https://www.kioxia.com/content/dam/kioxia/shared/business/memory/ufs/asset/productbrief/KIOXIA_UFS_Product_Brief.pdf) 的雙電源配置不需 `VCCQ2`）。`Sleep` 可搭配 link `Hibern8`。`PowerDown` 與 `DeepSleep` 不同：[Linux UFS](https://github.com/torvalds/linux/blob/master/drivers/ufs/core/ufshcd.c#L237-L250) 的 PowerDown 可配 Hibern8 或 link off；[離開 DeepSleep 需要裝置硬體重置](https://github.com/torvalds/linux/blob/master/drivers/ufs/core/ufshcd.c#L10527-L10537)。

#### 4. 本機 C++11 實跑小範例：Power vs Energy 與自主休眠 Timeout 取捨
**實驗 B 是抽象休眠模型，不是可直接下給 NVMe 的 APST 設定**。5、300 µs 都小於 `ITPT` 最小非零值 1 ms。`gap` 從前一筆完成算到下一筆到達；喚醒的 100 µs 另加在總時間內，這段能量已包在轉換成本 80 µJ，沒有額外的排隊模型。

**實跑環境（本機 macOS `/usr/bin/g++ -std=c++11 -O2 -Wall -Wextra` 零警告編譯執行，因本機無 SystemC 2.3.3，改用純標準 C++11 實作事件結算；以下參數皆為展示物理比例與數量級的模型示意值）**：

```cpp
#include <algorithm>
#include <cassert>
#include <cmath>
#include <cstdio>
#include <random>
#include <vector>

// 實驗 A：Power (W) vs Energy (J) —— Clock Gating、Race-to-Sleep、只降頻、DVFS 對照
enum IdleMode { NO_GATE, CLK_GATE, PWR_GATE };

struct ExpAResult {
  double t_act_ms, p_act_mW, e_dyn_uJ, e_leak_ovh_uJ, e_tot_uJ, p_avg_mW;
};

ExpAResult sim_dvfs(const char* label, double f_GHz, double v_V, double p_leak_mW, IdleMode mode) {
  const double t_win_ms = 10.0, cycles = 4.0e6;
  const double c_act_nF = 0.50, c_nogate_nF = 0.15, c_cg_nF = 0.01;
  const double p_pg_mW = 4.0, e_pg_ovh_uJ = 15.0;

  // 單位換算：C(nF) * V^2 * f(GHz) = W，乘 1000 得 mW；mW * ms = uJ
  double t_act_ms = (cycles / (f_GHz * 1.0e9)) * 1.0e3;
  double t_idle_ms = t_win_ms - t_act_ms;
  assert(t_idle_ms >= 0.0);

  double p_dyn_act = c_act_nF * v_V * v_V * f_GHz * 1000.0;
  double p_act = p_dyn_act + p_leak_mW;
  double e_dyn_act = p_dyn_act * t_act_ms;

  double e_dyn_idle = 0.0, e_leak_ovh = p_leak_mW * t_act_ms;
  if (mode == NO_GATE) {
    e_dyn_idle = (c_nogate_nF * v_V * v_V * f_GHz * 1000.0) * t_idle_ms;
    e_leak_ovh += p_leak_mW * t_idle_ms;
  } else if (mode == CLK_GATE) {
    e_dyn_idle = (c_cg_nF * v_V * v_V * f_GHz * 1000.0) * t_idle_ms;
    e_leak_ovh += p_leak_mW * t_idle_ms;
  } else {
    e_leak_ovh += p_pg_mW * t_idle_ms + e_pg_ovh_uJ;
  }

  double e_dyn = e_dyn_act + e_dyn_idle;
  double e_tot = e_dyn + e_leak_ovh;
  double p_avg = e_tot / t_win_ms;
  std::printf("%-36s  Tact=%3.1fms  Pact=%5.1fmW  Edyn=%6.1fuJ  Eleak+ovh=%5.1fuJ  Etot=%6.1fuJ  Pavg=%5.1fmW\n",
              label, t_act_ms, p_act, e_dyn, e_leak_ovh, e_tot, p_avg);
  return ExpAResult{t_act_ms, p_act, e_dyn, e_leak_ovh, e_tot, p_avg};
}

// 實驗 B：事件驅動自主休眠（模擬 NVMe APST / PCIe L1.2 Idle Timeout 取捨）
void sim_sleep_timeout(const char* label, double timeout_us) {
  const int bursts = 1000, cmds_per_burst = 16;
  const double t_svc = 10.0, intra_gap = 15.0, inter_mean = 1500.0;
  const double p_act = 1.500, p_idle = 0.300, p_sleep = 0.015;  // W (W * us = uJ)
  const double t_wake = 100.0, e_trans = 80.0;                  // 喚醒 100 us、轉換能量 80 uJ

  std::mt19937 rng(42);
  std::exponential_distribution<double> inter_dist(1.0 / inter_mean);

  double sim_t = 0.0, e_uJ = 0.0;
  unsigned wakeups = 0;
  std::vector<double> lats;
  lats.reserve(bursts * cmds_per_burst);

  for (int b = 0; b < bursts; ++b) {
    for (int c = 0; c < cmds_per_burst; ++c) {
      double gap = (b == 0 && c == 0) ? 0.0 : (c == 0 ? inter_dist(rng) : intra_gap);
      double wake_pen = 0.0;
      if (timeout_us >= 0.0 && gap > timeout_us) {
        double t_sleep = gap - timeout_us;
        e_uJ += p_idle * timeout_us + p_sleep * t_sleep + e_trans;
        sim_t += gap + t_wake;
        wake_pen = t_wake;
        ++wakeups;
      } else {
        e_uJ += p_idle * gap;
        sim_t += gap;
      }
      e_uJ += p_act * t_svc;
      sim_t += t_svc;
      lats.push_back(wake_pen + t_svc);
    }
  }

  std::sort(lats.begin(), lats.end());
  double lat_sum = 0.0;
  for (double x : lats) lat_sum += x;
  double avg_lat = lat_sum / lats.size();
  double p99_lat = lats[static_cast<size_t>(lats.size() * 0.99)];
  double avg_p_mW = (e_uJ / sim_t) * 1000.0;
  std::printf("%-24s  wakeups=%5u  Etot=%6.1fmJ  Pavg=%5.1fmW  avg_lat=%5.1fus  p99_lat=%5.1fus\n",
              label, wakeups, e_uJ / 1000.0, avg_p_mW, avg_lat, p99_lat);
}

int main() {
  std::printf("=== Experiment A: Power vs Energy (4M cycles in 10 ms window, illustrative params) ===\n");
  ExpAResult r1 = sim_dvfs("1.0GHz 0.80V (No Gate)",               1.0, 0.80, 80.0, NO_GATE);
  ExpAResult r2 = sim_dvfs("1.0GHz 0.80V + Clock Gate",            1.0, 0.80, 80.0, CLK_GATE);
  ExpAResult r3 = sim_dvfs("1.0GHz 0.80V + Power Gate (Race)",     1.0, 0.80, 80.0, PWR_GATE);
  ExpAResult r4 = sim_dvfs("0.5GHz 0.80V + Power Gate (FreqOnly)", 0.5, 0.80, 80.0, PWR_GATE);
  ExpAResult r5 = sim_dvfs("0.5GHz 0.64V + Power Gate (DVFS)",     0.5, 0.64, 54.4, PWR_GATE);

  // 自檢物理公式關係：只降頻不省動態能、DVFS 按 V^2 縮放、FreqOnly 總能量反輸 Race-to-Sleep
  assert(r1.e_tot_uJ > r2.e_tot_uJ && r2.e_tot_uJ > r3.e_tot_uJ);
  assert(std::fabs(r3.e_dyn_uJ - r4.e_dyn_uJ) < 1e-6);
  assert(std::fabs(r5.e_dyn_uJ - r3.e_dyn_uJ * 0.64) < 1e-6);
  assert(r4.e_tot_uJ > r3.e_tot_uJ && r5.e_tot_uJ < r3.e_tot_uJ);

  std::printf("\n=== Experiment B: Autonomous Sleep Timeout Sweep (16,000 bursty 4KB IOs, Tbe=281us) ===\n");
  sim_sleep_timeout("Never Deep Sleep",  -1.0);
  sim_sleep_timeout("Timeout =    5 us",  5.0);
  sim_sleep_timeout("Timeout =  300 us", 300.0);
  sim_sleep_timeout("Timeout = 5000 us", 5000.0);
  return 0;
}
```

實跑輸出（`/usr/bin/g++ -std=c++11 -O2 -Wall -Wextra` 零警告編譯執行）：

```
=== Experiment A: Power vs Energy (4M cycles in 10 ms window, illustrative params) ===
1.0GHz 0.80V (No Gate)                Tact=4.0ms  Pact=400.0mW  Edyn=1856.0uJ  Eleak+ovh=800.0uJ  Etot=2656.0uJ  Pavg=265.6mW
1.0GHz 0.80V + Clock Gate             Tact=4.0ms  Pact=400.0mW  Edyn=1318.4uJ  Eleak+ovh=800.0uJ  Etot=2118.4uJ  Pavg=211.8mW
1.0GHz 0.80V + Power Gate (Race)      Tact=4.0ms  Pact=400.0mW  Edyn=1280.0uJ  Eleak+ovh=359.0uJ  Etot=1639.0uJ  Pavg=163.9mW
0.5GHz 0.80V + Power Gate (FreqOnly)  Tact=8.0ms  Pact=240.0mW  Edyn=1280.0uJ  Eleak+ovh=663.0uJ  Etot=1943.0uJ  Pavg=194.3mW
0.5GHz 0.64V + Power Gate (DVFS)      Tact=8.0ms  Pact=156.8mW  Edyn= 819.2uJ  Eleak+ovh=458.2uJ  Etot=1277.4uJ  Pavg=127.7mW

=== Experiment B: Autonomous Sleep Timeout Sweep (16,000 bursty 4KB IOs, Tbe=281us) ===
Never Deep Sleep          wakeups=    0  Etot= 760.0mJ  Pavg=401.4mW  avg_lat= 10.0us  p99_lat= 10.0us
Timeout =    5 us         wakeups=15994  Etot=1568.3mJ  Pavg=449.0mW  avg_lat=110.0us  p99_lat=110.0us
Timeout =  300 us         wakeups=  840  Etot= 475.4mJ  Pavg=240.4mW  avg_lat= 15.2us  p99_lat=110.0us
Timeout = 5000 us         wakeups=   42  Etot= 748.4mJ  Pavg=394.4mW  avg_lat= 10.3us  p99_lat= 10.0us
```

讀懂這張實跑表的四個重點：
1. **實驗 A — Clock Gating 救不了靜態漏電，只降頻不降壓更是「反效果」**：
   - 第 1 列 → 第 2 列：加上 Clock Gating 把閒置 clock tree 動態能砍掉 `537.6 µJ`，但高溫下的 `Eleak = 800.0 µJ` 一分沒動；第 3 列換成 Power Gating（損益兩平時間 `T_be = 15 µJ ÷ (86.4 − 4.0 mW) ≈ 182 µs`，遠小於 `6 ms` 閒置期），漏電＋開銷直接腰斬到 `359.0 µJ`。
   - 第 3 列（`Race-to-Sleep`）和第 4 列（`FreqOnly`）：頻率砍半，**活動期間平均功率** `Pact` 從 400 降到 240 mW，工作動態能 `Edyn` 同為 1280 µJ。活動時間從 4 拉長到 8 ms，漏電能量增加，總能量從 1639 升到 1943 µJ。這個模型沒有算瞬間電流峰值。
2. **實驗 A — DVFS 降低活動功率與總能量**：
   - 第 5 列電壓降 20%、頻率砍半，`Edyn` 按 `0.8² = 0.64` 降到 **819.2 µJ**，活動期間平均功率 **156.8 mW**，總能量 **1277.4 µJ**。代價是單批延遲從 4 增到 8 ms；選低壓檔前要確認仍能滿足期限。
3. **實驗 B — `Timeout = 5 µs` 的 Power-State Thrashing（越睡越耗電、延遲炸 11 倍）**：
   - 本例的深眠損益兩平點 `T_be = 80 µJ ÷ (0.300 − 0.015 W) ≈ 281 µs`。把自主休眠 timeout 設成 `5 µs`（小於 burst 內 `15 µs` 的正常命令間隔），控制器在每兩筆連續 I/O 之間都睡了 `10 µs` 就立刻被吵醒（總喚醒 `15,994` 次！）：結果總能量從 `760.0 mJ` **暴增超過兩倍到 `1568.3 mJ`**（連平均功耗都反超 `Never Sleep`：`449.0 vs 401.4 mW`），同時 `avg_lat` 與 `p99_lat` 全炸成 `110.0 µs`！
4. **實驗 B — `Timeout = 300 µs` 揭示「筆電 SSD vs 企業級 SSD」的 p99 決策分水嶺**：
   - **要比的是實際睡眠時間 `gap − timeout` 與 `T_be`**，不是 timeout 本身。例：空檔 400 µs、等 300 µs 才睡，只睡 100 µs，反而多花 `80 − (0.300 − 0.015) × 100 = 51.5 µJ`。
   - 整批看，300 µs 避開 burst 內的短空檔，總能量降 37.4%（760.0 → 475.4 mJ），平均功率降 40.1%（401.4 → 240.4 mW）。平均延遲 15.2 µs，但 840 / 16,000 = 5.25% 的命令要等喚醒，p99 仍是 110 µs。5000 µs 時只有 42 筆要等，p99 回到 10 µs。實際政策依平台與延遲目標選；例如 [Windows StorNVMe 的 Modern Standby](https://learn.microsoft.com/en-us/windows-hardware/design/component-guidelines/power-management-for-storage-hardware-devices-nvme) 不支援啟用 APST 的裝置。

---

> **P9–P12 的由來**：兩篇匿名面試心得已核對原帖，能確認作者提到的題型，不代表本次必考。
> 1. [2024 Dcard《2024 面試心得》](https://www.dcard.tw/f/tech_job/p/255671545)：作者明列群聯「SoC 架構設計工程師 8100」，回報 Virtual Memory／MMU 觀念題、Pipeline／Throughput 白板題與 PPT、AI、RTL 追問。→ P9、P10；本教材不是原題。
> 2. [2026 Dcard 夏季面試心得](https://www.dcard.tw/f/tech_job/p/261997909)：作者合述兩個 FW 和一個 Arch 部門，提到先筆試，再問依各元件 latency 估算並行資料量、情境除錯等；沒標明哪個部門問哪題。→ P6 的 in-flight 估算與 P10 的架構情境練習；不是「考過多元件衝突題」的證據。
> 3. 1111 另一個同代號 CPU／IP 微架構職缺提到客製 MMU 與 IP 中斷，只有搜尋摘要轉述，原 JD 尚未核對；不等於 Alan 這份 JD。→ P9 §7–§8 作為設計練習。
> 4. P11（C 筆試）與 P12（CDC／FIFO／時序）屬補強，沒有證據顯示是 8100 原題。

---

### P9：Virtual Memory、MMU、TLB、IOMMU 與 IP 中斷機制

#### 1. 為什麼要有「虛擬位址」

**兩個程式的指標數值一樣，會不會改到彼此的資料？** 在啟用分頁的 Linux 上，程式用的是虛擬位址（Virtual Address，VA）。只知道 VA 還不夠，還要知道它屬於哪個位址空間，才能知道對應的實體位址（Physical Address，PA）。

OS 把位址空間切成固定大小的區塊，叫做**頁（page）**。OS 用**頁表（page table）**記錄每個虛擬頁對應到哪個實體頁、允許哪些操作；CPU 的**記憶體管理單元（Memory Management Unit，MMU）**依目前的映射做轉換與權限檢查。

假設每頁 4 KiB，A、B 是各自有獨立位址空間的兩個行程（process）。下表是示意映射，每列列出一頁的起點：

| 行程 | VA | PA | 用途 |
|---|---|---|---|
| A | `0x00403000` | `0x12345000` | A 的 8 KiB buffer 前半 |
| A | `0x00404000` | `0x90000000` | A 的 8 KiB buffer 後半 |
| B | `0x00403000` | `0x56789000` | B 自己的資料 |

- **同一個 VA，不同資料**：A 寫入 `0x00403000`，不會改到 B 在同一個 VA 讀到的內容。把 A 的指標數值傳給 B，並不會建立共享記憶體。
- **連續的 VA，不連續的 PA**：A 的 buffer 從第 4096 個 byte 走到第 4097 個 byte，VA 從 `0x00403FFF` 加一到 `0x00404000`，PA 卻從 `0x12345FFF` 跳到 `0x90000000`。程式不用自己把兩段拼起來。
- **反過來也可以**：OS 可把不同 VA 映射到同一實體頁，例如讓兩個行程共用同一份唯讀程式碼。能否寫入由各自映射的權限決定。

參考 Linux 核心文件：[Virtual Memory Primer](https://docs.kernel.org/admin-guide/mm/concepts.html#virtual-memory-primer)、[Page Tables](https://docs.kernel.org/mm/page_tables.html)。

| 理由 | 白話 |
|---|---|
| 隔離與保護 | OS 可為不同行程建立獨立映射，限制讀、寫、執行或使用者模式存取。可分別控制哪些權限取決於架構與分頁模式，並非都有獨立的 R／W／X 位元 |
| 連續的假象 | 實體記憶體會碎片化，但 OS 可以把零散的實體頁，在虛擬位址上拼成一大塊連續區 |
| 按需配置 | 可以先保留虛擬位址範圍，等實際用到某頁才配置或載入該頁（demand paging）；不需要先把所有資料放進 RAM |
| 重新映射 | 同一份實體頁可以被映射到多個位置（共用函式庫）；裝置看到的位址也可以和 CPU 不同（見 §5 IOMMU） |

**MMU vs MPU**：MMU 做位址轉換與權限檢查；MPU（Memory Protection Unit）以區域設定權限與屬性，不做位址轉換。不要只看 Cortex 系列推斷：例如 [Cortex-R82 TRM](https://support.arm.com/documentation/102670/0301/Memory-management/About-the-memory-management) 列有 MPU 與選配的 MMU。Alan 做過的產品以平台規格為準。

#### 2. 位址轉換：切成「頁號」和「頁內位移」

接續 §1 的行程 A：整頁從 `VA 0x00403000` 映射到 `PA 0x12345000`。要讀這頁內距起點 `0xABC` bytes 的資料，兩邊都加上 `0xABC`。**MMU 要找的是實體頁的起點，頁內的位置不變。**

每頁 4 KiB = 4096 B = 2¹² B，頁內位置從 `0x000` 到 `0xFFF`，恰好用掉最低 12 bits（3 個十六進位數字）。這段叫 **offset（頁內位移）**。其餘高位是 **VPN（Virtual Page Number，虛擬頁號）**，用來查 **PFN（Physical Frame Number，實體頁框號）**。`PA = (PFN << 12) + offset`，左移 12 bits 是把頁框號乘上每頁的 4096 B，得到頁框起點。本節模擬輸出的 KB／MB 是 1024 進位（KiB／MiB）。

**跟 P3 的 offset 不同**：對 `0x00403ABC` 而言，4 KiB 頁內的位移是低 12 bits `0xABC`，64 B cache line 內的位移是低 6 bits `0x3C`。兩者都是 byte 位移，但起算點不同。

**為什麼要多層頁表？** 32-bit VA 扣掉 12 bits 的 offset，剩 20 bits 的 VPN。若用一張表涵蓋全部虛擬頁，每個 PTE（Page Table Entry，頁表項目）4 B，光表格就要 `2²⁰ × 4 B = 4 MiB`。改成兩層，第一層像目錄，只有用到的區段才需要配置第二層表。省的是稀疏位址空間的頁表記憶體，代價是完整查表時多讀一層。

**為什麼是 Page Size ÷ Entry Size？** 先把頁表想成一個陣列。通用算法是「**這張表本身有多少 bytes ÷ 每筆占多少 bytes**」。只有在一張表剛好占一整頁、整頁排滿等大的項目時，分子才等於 Page Size。

以傳統 x86 32-bit 非 PAE、4 KiB 頁為例，OS 拿一頁 4096 B 的記憶體放第二層表，每筆 PTE 占 4 B。只看表開頭的 16 B：

```text
Byte offset   0..3     4..7     8..11    12..15
            +--------+--------+--------+--------+
            | PTE[0] | PTE[1] | PTE[2] | PTE[3] |
            +--------+--------+--------+--------+
```

前 16 B 放 4 筆，整張表就放 `4096 B ÷ 4 B/筆 = 1024 筆`。反過來要找 `PTE[3]` 的位置，就跳過前 3 筆，從表起點加 `3 × 4 B = 12 B`。**4 B 存的是映射資訊，不是那筆映射的 4 KiB 資料本身**；頁表和資料頁是不同的記憶體。

**兩層範例**：目錄和第二層表各有 `1024 = 2¹⁰` 筆，所以每層用 10 bits 選一筆。`VA = 0x00403ABC` 拆成：
- 第一層 index（`VA[31:22]`）= `0x00403ABC >> 22` = **1**
- 第二層 index（`VA[21:12]`）= `(0x00403ABC >> 12) & 0x3FF` = `0x403 & 0x3FF` = **3**（`0x3FF` 只保留低 10 bits）
- offset（`VA[11:0]`）= **0xABC**

同一個 `VA = 0x00403ABC`，單層把整個 VPN 當索引，兩層把 VPN 拆開；低 12 bits 不參與查表：

```text
32-bit VA    | 31:22      | 21:12      | 11:0         |
             | 0000000001 | 0000000011 | 101010111100 |
Single level | VPN = 1027              | offset 0xABC |
Two levels   | dir[1]     | table[3]   | offset 0xABC |
```

把原本的大表每 1024 筆分一組，組號和組內索引都從 0 算。第 0 組管 VPN 0–1023，第 1 組管 VPN 1024–2047。`1027 ÷ 1024` 商 1、餘 3，所以要先讀 `PDE[1]` 找出**哪一張表**，再讀那張表的 `PTE[3]`。如果換成上一節 buffer 的下一頁 `VA 0x00404000`，VPN 是 1028，仍用同一張表，但改查 `PTE[4]`，不能假設實體頁也接在前一頁後面。

**兩層到底省在哪裡？** 一張第二層表有 1024 筆，每筆映射 4 KiB，所以能管一段對齊的 4 MiB **虛擬**位址範圍。假設只建立以下映射，不計資料頁、其他映射或 OS 管理開銷，每個用到的目錄項各配一張第二層表：

| 映射的兩個虛擬頁起點 | 第一層索引 | 所需頁表空間 |
|---|---|---|
| `0x00403000`、`0x00404000` | `[1]`、`[1]` | 一張目錄＋一張表 = 8 KiB |
| `0x00403000`、`0x00803000` | `[1]`、`[2]` | 一張目錄＋兩張表 = 12 KiB |

兩個例子都映射 8 KiB 資料，差別只在 VA 分布。若 1024 個目錄項都要各自的第二層表，兩層反而要 `4 MiB + 4 KiB`，比單層多一張目錄。

**實際走表（page walk）**：假設 CPU 的 CR3 暫存器給出第一層目錄的實體起點 `0x00100000`，兩層項目都有效且允許讀取。索引從 0 開始，每筆 4 B；表中只列出從項目取出的位址部分。

| 動作 | 到哪個 PA 讀 | 讀到什麼 |
|---|---|---|
| 讀目錄 `[1]` | `0x00100000 + 1 × 4 = 0x00100004` | 第二層表起點 `0x00200000` |
| 讀第二層表 `[3]` | `0x00200000 + 3 × 4 = 0x0020000C` | 資料頁起點 `0x12345000`（PFN = `0x12345`） |
| 讀目標 byte | `0x12345000 + 0xABC = 0x12345ABC` | 程式要的資料 |

**易混淆**：`PDE[1]` 指向第二層表的**起點** `0x00200000`，不是 `PTE[1]`。`1` 用來選表，`3` 才是表內索引。`0x0020000C` 是存放 `PTE[3]` 的位置，不是資料頁起點。前兩個索引要乘 4，最後的 offset 本身已經是 byte 數，不用再乘。

**核對實際欄位**：`VPN 0x00403 → PFN 0x12345` 是假設 OS 建立的映射，不是由 VPN 算出 PFN。例：若 OS 在 `0x0020000C` 寫入 `0x12345007`，高 20 bits 是 `0x12345`，取出頁起點要用 `0x12345007 & 0xFFFFF000 = 0x12345000`。低位的 `0x007` 是 Present、R/W、U/S 旗標，不是 offset。`Valid` 是簡化表格的用語；這個 x86 模式的 Present 只表示該表項存在，不保證存取獲准。傳統 32-bit 非 PAE 分頁沒有獨立的禁止執行位元（NX/XD）。

CPU 會用一小塊快取記住最近的位址轉換結果，叫 **TLB**（詳見 §4）。這次若查不到對應結果，也沒有可沿用的中間走表結果，**走表本身讀 2 個表項，加上讀資料才共 3 次邏輯讀取**（忽略硬體更新旗標等額外流量）。讀到目錄項後才知道第二層表在哪裡，讀到 PTE 後才知道資料的 PA。若硬體已快取中間結果，可能少查一層；若表項或資料命中 CPU cache，不必到 DRAM（[Intel SDM Vol. 3A §5.10](https://cdrdv2-public.intel.com/929359/253668-093-sdm-vol-3a.pdf)）。

來源：[Intel SDM Vol. 3A §5.1.3、§5.3 圖 5-2 與表 5-5、5-6](https://cdrdv2-public.intel.com/929359/253668-093-sdm-vol-3a.pdf#page=122)、[MIT xv6 `mmu.h`](https://github.com/mit-pdos/xv6-public/blob/master/mmu.h#L65-L101) 與 [`walkpgdir`](https://github.com/mit-pdos/xv6-public/blob/master/vm.c#L32-L56)、[Linux Page Tables](https://docs.kernel.org/mm/page_tables.html)。

**64-bit 對照（[AArch64](https://docs.kernel.org/arch/arm64/memory.html)、單階段、4 KiB granule、48-bit VA）**：`[47:39] / [38:30] / [29:21] / [20:12] / [11:0]`，即 `9+9+9+9+12`。每張表 `2⁹ × 8 B = 4 KiB`。走到 L3 的 4 KiB 頁要讀四個描述符再存取資料；L2 的 2 MiB block 在第三個描述符就可結束。單層表覆蓋全部 48-bit VA 則需 `2³⁶ × 8 B = 512 GiB`。

#### 3. PTE 裡有什麼、什麼叫 page fault

葉層 PTE 通常描述實體頁框、有效性、權限和記憶體屬性，也可能包含 accessed／dirty 資訊；欄位與更新方式依 ISA。Non-cacheable 是可透過記憶體屬性指定的類型（P3 §6）。

CPU 的 **page fault** 是存取觸發的**同步例外**，不是 IP 拉高的 IRQ；例如 AArch64 load/store 的轉換或權限 fault 是 [Data Abort](https://documentation-service.arm.com/static/67ac57fb091bfc3e0a9479cc)（§4.1）。
- 缺映射可能是合法的 demand paging，OS 可建映射後重試；非法 VA 不會因此放行。權限 fault 也可能是 copy-on-write，不一定是 bug。
- IP／SMMU 的 fault 另依規格，可記錄位址、發 IRQ，終止交易或暫停等待重試（§8）。

**白話補充（2026-12-13 帶讀）**：
- **x86 32-bit 非 PAE、4 KiB 頁的 PTE**（[Intel SDM Vol. 3A 表 5-6](https://cdrdv2-public.intel.com/929359/253668-093-sdm-vol-3a.pdf#page=125)）：bit 0 P、1 R/W、2 U/S、3 PWT、4 PCD、5 A、6 D、7 PAT（不支援時須為 0）、8 G、9–11 硬體忽略、12–31 PFN。使用者能否寫入還要看上層 PDE 的權限。
- **A、D 是這筆映射的紀錄，不是實體頁的完整歷史**。硬體走表用到表項時設 A（Accessed），寫入時設葉項的 D（Dirty）。以 §2 剛建好的 `0x12345007` 為例，假設沒有其他存取或軟體改動，第一次成功走表讀取後是 `0x12345027`（加上 A 的 `0x20`），再成功寫入是 `0x12345067`（再加 D 的 `0x40`）。OS 可以清位元，其他映射也可指向同一頁，所以只看到 `A = D = 0` **不能斷定這頁從未被存取**。見 [Intel §5.8](https://cdrdv2-public.intel.com/929359/253668-093-sdm-vol-3a.pdf#page=151)、[Linux 清 A 的實作](https://github.com/torvalds/linux/blob/master/arch/x86/mm/pgtable.c#L435-L446)。
- **x86 流程**：缺少有效轉換或權限不足都可能觸發 `#PF`（向量 14）。CR2 記出錯的線性位址，error code 描述原因與存取類型。這是當前指令引起的同步例外；若 OS 能修復，通常回到**同一條指令**重試。若使用者程式存取非法位址，Linux 通常送 `SIGSEGV`，預設動作是終止行程。這是 OS 的處理方式，不是 CPU 直接殺掉行程。外部裝置 IRQ 則是非同步通知。見 [Intel §5.7](https://cdrdv2-public.intel.com/929359/253668-093-sdm-vol-3a.pdf#page=149)、[Linux Page Tables](https://docs.kernel.org/mm/page_tables.html#mmu-tlb-and-page-faults)。
- **demand paging 實測**（本機 Apple M 系列 arm64，`clang`，`mmap` 64 MiB 後每頁寫 1 byte，兩輪）：`page=16384 pages=4096 first=4096 second=0`。本機頁大小 16 KiB，所以共 4096 頁。`getrusage` 的 `ru_minflt` 是[行程的 minor fault 累計數](https://github.com/apple-oss-distributions/xnu/blob/main/bsd/kern/kern_resource.c#L1775-L1777)；兩輪增量與首次觸頁、第二輪可直接存取相符，不保證每次都恰好一頁一次，也不是 TLB miss 次數。
- **效能建模觀點**：查不到快取的轉換結果（TLB miss）時，硬體可能走表成功，不必進 kernel。page fault 才需要例外處理；建立映射、複製頁面、從儲存裝置讀回和拒絕存取的成本不同，不能一律算成配頁或假設固定倍數。
- **問答：OS 修不好就是 signal 11？**（本機 macOS arm64 實測）NULL 寫入 → SIGSEGV 11；寫唯讀頁 → **SIGBUS 10**；讀 mmap 檔尾之後 → SIGBUS 10。Linux 依 [`sigaction(2)`](https://man7.org/linux/man-pages/man2/sigaction.2.html)：缺映射 `SEGV_MAPERR`、權限 `SEGV_ACCERR`，兩者都是 SIGSEGV；[`mmap(2)`](https://man7.org/linux/man-pages/man2/mmap.2.html) 檔尾之後是 SIGBUS（本機未驗證 Linux）。signal 編號依平台而定，講名稱比講數字穩。行程可以自己裝 handler 接住；合法但記憶體耗盡時，Linux 可能由 OOM killer 送 SIGKILL；kernel 自己的非法 fault 是 oops 或 panic。
- **問答：OS 處理 fault 很花時間嗎？** 致命的 fault 只發生一次，成本不重要；影響效能的是合法而且頻繁的 fault。判斷合法（查 VMA）不是主要成本，主要成本在後續處理：minor fault 要配頁框、清零、填 PTE；major fault 要等 storage I/O。本機 Apple M4 實測（mmap 256 MiB = 16384 頁 × 16 KiB，每頁寫 1 byte，跑 4 輪，跑 2 次）：第 1 輪每頁一次 fault，約 1.2–2 µs/頁；第 4 輪約 10 ns/頁。第 2、3 輪 fault 數為 0 卻仍慢（約 0.1–1 µs/頁），原因未查明，不當結論。這只是本機的單一情境，不是通用倍數。對策：pre-fault（Linux `MAP_POPULATE`）、大頁、`mlock`。

#### 4. TLB：把轉換結果快取起來

TLB（Translation Lookaside Buffer）快取轉換與權限。命中不用走表，不代表存取一定有權限；查詢延遲依硬體而異。

**平均轉換時間**（串行模型，類似 P3 的 AMAT）：`平均 = t_lookup + miss率 × 額外走表時間`。查詢每筆都付，走表只有 miss 才付。

玩具數字：TLB 每筆先查 1 ns；四層 walk 的描述符讀取都沒快取，每次固定 100 ns，額外成本 `4 × 100 = 400 ns`。

| TLB 命中率 | 平均轉換時間 |
|---|---|
| 99% | `1 + 0.01×400 = 5.0 ns` |
| 95% | `1 + 0.05×400 = 21.0 ns` |
| 80% | `1 + 0.20×400 = 81.0 ns` |

命中率從 99% 降到 95%，轉換成本變 `21/5 = 4.2×`。快取可能讓 walk 更快，排隊也可能讓它更慢；400 ns 不是硬體上限。

**TLB reach＝ entry 數 × 頁大小**（假設每個 entry 用相同頁大小）。64 × 4 KiB = **256 KiB**；64 × 2 MiB = **128 MiB**。超過 reach 的 miss rate 要看重用順序。以下模型是 64 entries、全相聯、LRU：

**同一批位址，換迴圈順序**：從空 TLB 開始，65 個 4 KiB 頁，每頁讀 offset `0, 64, …, 4032` 各一次。先讀完一頁再換頁，每頁只有第一筆 miss，命中率 `63/64 ≈ 98.44%`。反過來，固定 offset 掃完 65 頁再換 offset，每次重訪前都碰過另外 64 頁，舊轉換剛好被 LRU 淘汰，命中率 0%。兩者都讀 4,160 個位址；下方 `cyclic` 每輪每頁只查一次，不能直接拿它預測逐頁連續讀的命中率。

```cpp
// tlb.cpp：fully-associative LRU TLB，64 entries
#include <cstdint>
#include <cstdio>
#include <list>
#include <unordered_map>
#include <random>

struct Tlb {
    size_t cap;
    std::list<uint64_t> lru;  // front = MRU
    std::unordered_map<uint64_t, std::list<uint64_t>::iterator> map;
    uint64_t hit = 0, miss = 0;
    explicit Tlb(size_t c) : cap(c) {}
    void access(uint64_t vpn) {
        auto it = map.find(vpn);
        if (it != map.end()) {
            ++hit;
            lru.erase(it->second);
            lru.push_front(vpn);
            it->second = lru.begin();
            return;
        }
        ++miss;
        if (lru.size() == cap) {
            map.erase(lru.back());
            lru.pop_back();
        }
        lru.push_front(vpn);
        map[vpn] = lru.begin();
    }
    double hit_rate() const { return double(hit) / double(hit + miss); }
};

int main() {
    const size_t ENTRIES = 64;
    const uint64_t KB = 1024, MB = 1024 * KB;
    const uint64_t sizes[] = {128 * KB, 256 * KB, 512 * KB, 4 * MB, 64 * MB};
    std::mt19937_64 rng(1);
    std::printf("TLB entries=%zu, reach(4KB page)=%llu KB, reach(2MB page)=%llu MB\n", ENTRIES,
                (unsigned long long)(ENTRIES * 4), (unsigned long long)(ENTRIES * 2));
    std::printf("%-10s %-8s | %-12s %-14s | %-12s\n", "workset", "pages", "random 4KB", "cyclic 4KB", "random 2MB");
    for (uint64_t ws : sizes) {
        uint64_t pages4k = ws / (4 * KB);
        uint64_t pages2m = ws / (2 * MB);
        if (pages2m == 0) pages2m = 1;
        Tlb a(ENTRIES);   // 隨機挑頁，4 KB 頁
        std::uniform_int_distribution<uint64_t> d4(0, pages4k - 1);
        for (int i = 0; i < 2000000; ++i) a.access(d4(rng));
        Tlb b(ENTRIES);   // 依序掃過所有頁，重複 200 輪，4 KB 頁
        for (int r = 0; r < 200; ++r)
            for (uint64_t p = 0; p < pages4k; ++p) b.access(p);
        Tlb c(ENTRIES);   // 隨機挑頁，2 MB 頁
        std::uniform_int_distribution<uint64_t> d2(0, pages2m - 1);
        for (int i = 0; i < 2000000; ++i) c.access(d2(rng));
        std::printf("%-10llu %-8llu | %10.2f%%  %12.2f%%  | %10.2f%%\n", (unsigned long long)(ws / KB),
                    (unsigned long long)pages4k, a.hit_rate() * 100, b.hit_rate() * 100, c.hit_rate() * 100);
    }
    return 0;
}
```

實跑輸出（`clang++ -std=c++11 -O2`）：

```
TLB entries=64, reach(4KB page)=256 KB, reach(2MB page)=128 MB
workset    pages    | random 4KB   cyclic 4KB     | random 2MB
128        32       |     100.00%         99.50%  |     100.00%
256        64       |     100.00%         99.50%  |     100.00%
512        128      |      49.95%          0.00%  |     100.00%
4096       1024     |       6.27%          0.00%  |     100.00%
65536      16384    |       0.39%          0.00%  |     100.00%
```

四個重點：
1. **均勻獨立選頁**時，熱機後命中率是 `min(1, entry 數 ÷ 頁數)`；128 頁約 `64/128 = 50%`。表中的 100.00% 是四捨五入，不是沒有冷啟動 miss。
2. **循環掃描 + LRU**：64 頁掃 200 輪，第一輪全 miss，命中率 99.50%。若改 65 頁，每次重用前剛好碰了其餘 64 頁，必被淘汰，所以是 0%；這是全相聯也無法避免的 **capacity miss**，不是 set 衝突。
3. **大頁提高 reach**：假設大頁對齊且也有 64 entries，64 MiB 只需 32 個 2 MiB 頁。實機的大頁 TLB 容量、內部碎片與保護粒度需分開評估。
4. 固定同一個頁號序列，加大 data cache 不直接改變本模型的 TLB 命中率。

**TLB 一致性**：把現有映射改為唯讀，TLB 仍可能快取舊權限。OS 須照 ISA 執行適用的 invalidation 與排序，涵蓋其他可能使用舊轉換的核心（可由硬體廣播，不一定要逐核發 IPI）。ASID 標記非全域轉換，避免每次切換都清空；重用 ASID 時要處理舊 entry。參考 [Linux TLB flushing](https://docs.kernel.org/core-api/cachetlb.html)。

#### 5. IOMMU：裝置 DMA 也要有自己的「位址轉換」

IOMMU（Arm 稱 SMMU）放在裝置和記憶體之間，把裝置發出的位址（常稱 **IOVA**）轉成實體位址。用途：
- **保護**：壞掉或惡意的 DMA 只能存取被允許的區間，不能亂寫整個 DRAM。
- **聚合**：scatter-gather 的零散實體頁，在裝置看來是一段連續位址。
- **虛擬化**：把裝置直通給虛擬機。

**NVMe Read 例子**：SSD 把 8 KiB 資料寫進 host RAM。假設每頁 4 KiB，host 為 SSD 建立兩筆可寫映射：`IOVA 0x4000 → PA 0x9000`、`IOVA 0x5000 → PA 0xD000`。跨頁時 `0x4FFF → 0x9FFF`，下一個 byte `0x5000 → 0xD000`。裝置看到連續位址，實體頁仍分散，不用先搬資料。CPU 用自己的 VA 映射到同一批 PA；不是先把 CPU VA 交給 IOMMU。

代價：IOMMU 自己也有 TLB（IOTLB）；miss 時 page walk 的記憶體讀取**也是 bus 流量**，會和資料流量搶頻寬。

**前例為什麼假設四層？** 假設有效 IOVA 48 bits、映射 4 KiB 頁，每張表 4 KiB、每項 8 B。扣掉 12 bits 頁內位移，剩 36 bits 頁號；每張表有 `4096 / 8 = 512 = 2⁹` 項，一層用 9 bits 選一項，所以 `36 / 9 = 4` 層。前三層指向下一張表，第四層給實體頁框。這是模型設定，不是 NVMe 規定；§2 的兩層例是 `32 = 10 + 10 + 12`。四層也不保證每次 miss 都有四次 DRAM 讀取，還要看走表與記憶體快取。

**對照 NVMe SSD**：PRP／SGL 裡是裝置可見的 DMA 位址；對該裝置與映射啟用轉換時，才由 host IOMMU 把 IOVA 轉為實體位址。**位址轉換與 I/O coherency 是不同能力**；有 IOMMU 不代表能省掉 cache 維護。參考 [Linux DMA Mapping Guide](https://docs.kernel.org/core-api/dma-api-howto.html#cpu-and-dma-addresses)。

#### 6. 在 performance model 裡怎麼放 MMU／TLB

- **最簡單**：每筆都付 `t_lookup`，僅在 miss 時再加 `t_walk`。
- **更好**：用真實位址序列（trace）驅動一個像上面那樣的 TLB 模型，命中率就會隨工作集變化。
- **共享資源**：會到 bus／DRAM 的走表請求要進同一個資源模型；只加 latency 常數會漏掉這些請求的 contention。
  - **接 §5**：假設每筆 4 KiB DMA 查一次 IOTLB，命中率 95%，miss 額外花 400 ns 且讀四條 64 B cache line。每筆查詢 1 ns，平均轉換時間 `1 + 0.05 × 400 = 21 ns`；平均額外流量 `0.05 × 4 × 64 = 12.8 B/筆`。若改由共享 DRAM 模型算出走表耗時，就用它取代固定的 400 ns，別把同一段等待算兩次。
- **與 cache 合算**：串行模型是 `平均轉換成本 + 資料存取 AMAT`，例如 21 + 2.25 = **23.25 ns**，不是相乘。VIPT cache 可在轉換時先用虛擬 index 選 set，實機要另外建模重疊。

#### 7. 「Design a customized-MMU for specific application」怎麼答

以下是**我整理的設計空間**，是推論，不是任何面試心得的原文答案：

| 設計旋鈕 | 取捨 |
|---|---|
| 頁大小（4 KB／64 KB／2 MB…） | 大頁：表小、TLB reach 大；但內部碎片多、保護粒度粗 |
| 頁表層數 | 多層能略過未映射區段；映射很密集時不一定省空間，走到葉層可能需較多查表 |
| TLB 大小與相聯度 | 面積與時序換命中率；先用 trace 模擬再決定 |
| 誰走表 | 硬體走表（快、面積大）vs 軟體走表（彈性、miss 慢） |
| 屬性、權限與上下文 | 設定 valid、讀寫／執行與記憶體類型。StreamID 可選裝置串流配置，ASID 標記快取的位址空間，兩者不可互換 |
| fault 處理 | 記 fault address、拉中斷、能不能重試或必須終止 |
| walk 流量的優先權 | walk 讀取卡住，後面整串交易都卡，要不要給較高 QoS |

應用導向的例子：加速器若是串流處理大塊連續資料，可以考慮大頁或「range／segment」式轉換，讓少數幾筆 TLB 就涵蓋整個工作集；反過來，如果存取散亂、需要細粒度保護，才需要小頁加較大的 TLB。

**案例：SoC 內的 DMA 反覆讀 8 MiB buffer**。假設每 4 KiB 對齊讀一次，每筆查一次 IOTLB，初始為空、64 筆全相聯 LRU，沒有其他流量或失效。4 KiB 頁共 2,048 頁，循環掃每輪都 miss 2,048 次；若支援 2 MiB 映射且每段 IOVA、PA 都對齊、段內實體連續且權限一致，第一輪只 miss 4 次，之後為 0。四段 PA 不必彼此相鄰。若每段中有一個 4 KiB 頁必須禁止讀取，單靠大頁權限就不夠，需拆小頁或另做保護。用實際 trace 比較 miss、走表流量和 DMA 完成時間，不能把 miss 次數比直接當作加速比。

#### 8. 「Design an interrupt mechanism for specific IP」：通用模式

這是 Alan 做過 NAND controller register／interrupt 的領域，**以下是業界常見的暫存器模式，不是任何特定晶片的規格**：

| 暫存器（常見命名） | 作用 |
|---|---|
| `INT_STATUS`（raw） | 事件發生就鎖存一個 bit，不管有沒有被遮罩 |
| `INT_ENABLE` | 此例是 1 允許、0 禁止；若實際暫存器叫 `INT_MASK`，先確認 polarity，有些 IP 的 1 代表遮罩 |
| `INT_CLEAR` | 常見為 **W1C（write-1-to-clear）**：寫 1 的那些 bit 才被清掉 |
| 輸出 `irq` | `irq = OR_reduce(INT_STATUS & INT_ENABLE)` |

- **Level vs Edge**：此 active-high 範例中，任何已啟用且未清除的事件都會維持 level IRQ；來源沒清，可能再次送出。Edge 能否保留要看接收端的鎖存規格。
- **W1C 全清陷阱**：讀到 `0101` 後，若 bit 1 在清除前也被鎖存，全寫 1 會一起清掉它。依規格只確認已觀察且要服務的 bits，再重查 pending。這只保護**其他 bit**；已為 1 的位元可能合併第二次事件。要逐筆保留就用 queue／counter，並定義同拍 set／clear 的優先權。參考 [OpenTitan 中斷模式](https://opentitan.org/book/doc/contributing/hw/comportability#event-type-interrupt)。
- **Interrupt coalescing（合併）**：累積到 N 筆或等 T 微秒才拉一次中斷，用延遲換 CPU 負載（NVMe 也有這個機制）。perf model 的角色就是掃 N、T 看延遲與 CPU 使用率。
- **彙整與優先權**：多個 IP 的 irq 線進中斷控制器（Arm 的是 GIC），由它做優先權與遮罩，再送給 CPU。
- **perf model 觀點**：把「事件發生 → IRQ assertion → ISR 入口 → 處理完成」分段量。只從 IRQ assertion 起算會漏掉前面的 coalescing；加上 ISR 執行時間才得到對應起點到處理完成的時間。

**NAND completion 範例**：每筆完成先寫進 completion queue（完成佇列），IRQ 只通知 CPU 來取。假設第一筆啟動 10 µs 計時器，累積 4 筆或超時就通知，先到者為準。完成於 0、2、4、6 µs，則 6 µs 通知；若只來前兩筆，10 µs 也會通知。若第一批在 8 µs 進 ISR、11 µs 處理完，第一筆從完成到處理完是 `6 + 2 + 3 = 11 µs`，最後一筆是 `0 + 2 + 3 = 5 µs`。錯誤可獨立立即通知，不受一般完成事件的門檻限制。

#### 常見陷阱（P9）

1. 把 MMU 和 MPU 講成同一個東西；MPU 沒有位址轉換。
2. 說「TLB 越大越好」卻不提面積、時序與查詢延遲；要說得出 reach 與命中率的關係。
3. 說多層頁表一定更快或一定更慢。它能省下稀疏映射的頁表空間；完整走到葉層會多讀表項，但快取中間結果或使用大頁可少走幾層。
4. 收緊權限或改映射時忘了處理舊轉換。也不是每次寫 PTE 都得清空 TLB，例如 x86 原本不在場的項目由 `P=0` 改成 `P=1`，本身不需要失效操作（[Intel §5.10.4.3](https://cdrdv2-public.intel.com/929359/253668-093-sdm-vol-3a.pdf)）。
5. 以為 IOMMU 啟用位址轉換就自動提供 I/O coherency。
6. 中斷暫存器用「整個寫 1 清全部」。

---

### P10：Pipeline、Throughput 與多元件競爭（白板題）

#### 1. 三個名詞要分清楚

- **Latency**：單筆從進入到出來的時間。
- **Throughput**：單位時間完成幾筆。
- **II（Initiation Interval）**：無停頓時，相鄰兩筆開始所間隔的週期數。單通道每拍可開始一筆就是 `II = 1`；滿載、無停頓時的理想 throughput 為 `f_clk ÷ II`。

Pipeline 讓不同筆資料同時在不同 stage，提高 throughput。相較同一段未切分的邏輯，切級的暫存器開銷通常增加單筆 latency；重切已不平衡的 pipeline 則可能同時改善兩者。

**沿著同一筆看 latency，沿著入口看 II，沿著出口算 throughput**：假設 100 MHz、三級各一拍、單通道、每拍都能收一筆。A、B、C 在 0、10、20 ns 進入，在 30、40、50 ns 完成。每筆 latency 是 30 ns，II 是 1 拍，滿載穩態每 10 ns 完成一筆（每秒 1 億筆）。若整批只有這三筆，從空管線開始算是 `3 / 50 ns = 6,000 萬筆/s`；差別來自第一筆尚未到出口的填管時間。

#### 2. 切 stage 的算術

一段組合邏輯總延遲 10 ns，假設可均分、`II=1`、無停頓。每級暫存器的 `t_cq + t_su` 加最壞 skew 裕量假設為 0.5 ns，所以 `T_clk ≥ t_stage,max + 0.5 ns`。以下取最短可行週期：

| stage 數 | T_clk | 頻率 | 單筆 latency | throughput | 相對 1 級 |
|---|---|---|---|---|---|
| 1 | 10.50 ns | 95.2 MHz | 10.50 ns | 95.2 Mop/s | 1.00× |
| 2 | 5.50 ns | 181.8 MHz | 11.00 ns | 181.8 Mop/s | 1.91× |
| 4 | 3.00 ns | 333.3 MHz | 12.00 ns | 333.3 Mop/s | 3.50× |
| 5 | 2.50 ns | 400.0 MHz | 12.50 ns | 400.0 Mop/s | 4.20× |
| 10 | 1.50 ns | 666.7 MHz | 15.00 ns | 666.7 Mop/s | 7.00× |

讀法：
1. **throughput 提升不到 N 倍**：10 級只有 7×，因為每級的固定開銷 0.5 ns 吃掉了一部分，收益遞減。
2. **latency 反而變長**：1 級 10.5 ns → 10 級 15.0 ns。如果這條路徑是延遲敏感的（例如 cache hit 路徑、命令回應），切 pipeline 可能不划算。
3. **不平衡時頻率由最慢那級決定**：四級邏輯延遲 2／2／5／1 ns，`T = 5 + 0.5 = 5.5 ns` → 181.8 MHz，用「平均每級 2.5 ns」估成 333 MHz 是錯的。解法是重新切分，把慢的那級拆開。
4. 代價不只是 latency：暫存器變多，面積與時脈樹功耗增加（連到 P7 的 `αCV²f`）。

**接 §1 的短批次**：同樣 `II = 1`，從空管線開始，1 級完成 N 筆要 `10.5N ns`，均分 4 級要 `3(N + 3) ns`。只做一筆，4 級慢 1.5 ns；連做兩筆，4 級只需 15 ns，比 1 級的 21 ns 快。這是假設各自跑在最快可行時脈；若都固定 80 MHz，每拍都能收一筆，兩者穩態吞吐量相同。

#### 3. 停頓（Hazard）與 CPI

處理器 pipeline 不一定每個週期都能放行：
- **Data hazard**（例如 RAW，後一條指令要讀前一條的結果）：可以把結果直接轉送給下一級（forwarding）；若還沒算好，就得等到可用，不一定只停一拍。例：[Ibex 的 load 等待記憶體回應可停 1 到 N 拍](https://ibex-core.readthedocs.io/en/stable/03_reference/pipeline_details.html)。
- **Control hazard**（分支沒決定前不知道下一條是誰）：預測錯時丟棄分支之後走錯路徑的指令，不是清掉所有在途指令。
- **Structural hazard**（兩條指令搶同一個硬體資源，例如單埠記憶體）。

**五級管線的 load-use**：假設依序取指 IF、解碼讀暫存器 ID、執行 EX、存取記憶體 MEM、寫回 WB。`load r1, [r2]` 後接 `add r3, r1, r4`。第 4 拍末 load 才拿到資料，add 原本第 4 拍初就需要它；即使有 forwarding 也來不及。讓 add 在 ID 多等一拍，第 5 拍進 EX 直接用轉送的值。若前一條改為第 3 拍末就產生結果的加法，透過轉送就不用停。**相依是指令之間的關係，是否停頓取決於資料能否及時送達。**

`CPI = CPI_base + 每條退休指令平均未被重疊的額外週期`。理想單發射取 `CPI_base=1`：20% 分支、其中 10% 猜錯、每次罰 15 週期 → `1 + 0.20×0.10×15 = 1.30`；罰 3 週期 → `1.06`。罰時由分支解析、重導與重新取指決定，不直接和總級數成正比。比較效能要看 `CPI × T_clk`。

#### 4. 硬體 IP 的 pipeline：valid／ready 與背壓

IP 內部 stage 之間最常用的握手：

- 同一個時脈**上升緣**取樣到 `valid && ready`，才算傳輸成交。
- [AXI-Stream（Arm IHI 0051B §2.2、§2.8）](https://documentation-service.arm.com/static/64819f1516f0f201aa6b963c)：只有 receiver 可以等 `valid` 再拉 `ready`；正常運作時 transmitter 不得等 `ready` 才拉 `valid`，宣告有效後須維持 `valid`、有效資料與控制資訊到成交。
- **背壓**：下游不接受 transfer，上游可以繼續處理手上的工作；完成品送不出去且緩衝耗盡後才會逐級堵回去。
- **Bubble**：pipeline 裡一個沒有有效資料的空格。

**ECC → DMA 時序**：連續五個上升緣取樣到 `(valid, ready, data)` 為 `(1,1,A)、(1,0,B)、(1,0,B)、(1,1,B)、(0,1,–)`。DMA 只收 A、B 各一次。第 2、3 拍是 B 被擋住，不是 bubble；第 5 拍才是來源沒有有效資料。若中間加入 FIFO，ECC 送進 FIFO 與 DMA 從 FIFO 取出是兩次獨立握手，不能用同一個計數器代表兩端的進度。

stage 之間放一個**有限深度的 FIFO（elastic buffer）**，可以讓兩邊速度不同步。這是 perf model 最適合回答的問題：**這個 FIFO 要多深？** 實跑一個三級 pipeline，每級有 75% 機率 1 個週期完成、25% 機率要 3 個週期（平均 1.5 週期，理想上限 `1/1.5 = 0.667` 筆／週期）：

```cpp
// pipe.cpp 片段：3 級 pipeline，級間 FIFO 深度可調
struct Stage { bool has = false; int rem = 0; };

static double run_pipe(int depth, double p_fast, int slow, uint64_t seed, int cycles = 400000) {
    std::mt19937_64 rng(seed);
    std::uniform_real_distribution<double> u(0, 1);
    auto svc = [&]() { return u(rng) < p_fast ? 1 : slow; };
    Stage s[3];
    std::deque<int> q[2];  // A->B, B->C
    uint64_t done = 0;
    for (int t = 0; t < cycles; ++t) {
        for (int k = 2; k >= 0; --k) {          // 從最後一級往前處理
            if (s[k].has) {
                if (s[k].rem > 0) --s[k].rem;
                if (s[k].rem == 0) {
                    if (k == 2) { ++done; s[k].has = false; }
                    else if ((int)q[k].size() < depth) { q[k].push_back(1); s[k].has = false; }
                    // 否則 FIFO 滿：這一級被卡住（背壓）
                }
            }
            if (!s[k].has) {
                if (k == 0) { s[k].has = true; s[k].rem = svc(); }
                else if (!q[k - 1].empty()) { q[k - 1].pop_front(); s[k].has = true; s[k].rem = svc(); }
            }
        }
    }
    return double(done) / cycles;
}
```

實跑（每組 400,000 cycles、5 組亂數種子平均；末位會隨種子和標準函式庫而變）：

```
fifo depth=  1  throughput=0.512 items/cycle
fifo depth=  2  throughput=0.559 items/cycle
fifo depth=  4  throughput=0.604 items/cycle
fifo depth=  8  throughput=0.632 items/cycle
fifo depth= 32  throughput=0.657 items/cycle
fifo depth=128  throughput=0.664 items/cycle
all stages exactly 2 cycles, depth=1 -> 0.500
all stages exactly 2 cycles, depth=8 -> 0.500
```

重點：
1. **FIFO 加深只能把 throughput 推向瓶頸的上限（0.667），不能超過**；`all stages exactly 2 cycles` 時，不管深度 1 或 8，都固定 0.500。瓶頸在哪，上限就在哪。
2. **吸收服務時間變異**：本例深度 1→8 增加約 0.120 筆／週期，32 之後再加深幫助不大。
3. 代價：SRAM 面積與（資料要排隊時的）延遲；所以深度是「模擬掃出來的取捨」，不是越深越好。
4. 沒有 FIFO 或太淺時，**一級偶爾變慢，會把整條 pipeline 停住**（深度 1 比理想少了約 23%）。

#### 5. 「多個 component 互相配合或衝突時怎麼處理」答題框架

照這五步答，白板上每步畫一個東西：

1. **找出共用資源**：bus、DRAM bank／channel、NAND channel、SRAM 的埠、DMA 引擎。誰會同時要？
2. **判斷是哪一種壓力**：頻寬不夠（利用率 ρ 接近 1，見 P2）、延遲目標不夠、還是容量（buffer）不夠。
3. **仲裁策略**：RR、固定優先權、加權、QoS／age-based。評估 starvation；區分「等待已開始且不可搶占的長 burst」與「共用佇列隊首堵住，後面原本能走的請求也卡住」（head-of-line blocking）。
4. **緩衝與流控**：FIFO、credit（接收端先發可用空位點數，發送端送一筆扣一點、為 0 停發，消化後退點，防長路徑往返來不及拉背壓而溢位）、backpressure、outstanding 上限（Little's law，P6）。
5. **量測與驗證**：看 utilization、p99 延遲、queue 深度；用 perf model 掃參數；和 RTL／silicon 校正（P1）。

**衝突的三種型態**：
- *結構衝突*：同時要同一個埠 → 仲裁。
- *資料衝突*：存取重疊位址、至少一方寫入 → 順序與一致性（P3 §6）。
- *資源鎖死*：A 持有 X 等 Y、B 持有 Y 等 X → **deadlock（循環等待）**。都先取 X 再取 Y，或開始前一次保留兩者，可破壞此等待環。分 queue 或保留 credit 也必須切斷特定依賴才有用。

**SSD 例子（設計考量，屬推論）**：host I/O、垃圾回收（GC：NAND→DRAM→NAND）、韌體 metadata 存取會一起搶 DRAM 頻寬。如果 host 永遠優先，GC 長期拿不到頻寬，空閒區塊用完後寫入速度會突然崩（常說的 write cliff）；所以常給 GC 一個**最低保證頻寬（加權或 QoS）**，而不是純優先權。

**白板算例（假設值）**：DRAM 讀寫合計可持續 10 GB/s。Host 路徑要求 8 GB/s、GC 每秒搬 1.5 GB 有效資料（經 DRAM 寫入再讀出，合計 3 GB/s）、metadata 要 0.5 GB/s。需求共 11.5 GB/s，長期缺 1.5 GB/s。若保留 GC 和 metadata 所需份額，Host 路徑最多剩 6.5 GB/s 的 DRAM 頻寬，不等於 Host payload（若 Host 資料也經 DRAM 一寫一讀走兩趟，有效 payload 吞吐還要再折算）。若超額只持續 2 ms，理想模型的待服務量增量為 `1.5 GB/s × 2 ms = 3 MB`；這不是某一條 FIFO 必須配置 3 MB，還要看流控點和排隊位置（例如片上緩衝滿後透過背壓／PCIe-NVMe 流控把排隊留在 Host 端佇列，不必全塞進片上 SRAM）。

**面試時把 Alan 自己的事實填進第 3 步**：NAND controller 實際用什麼仲裁、有沒有遇過餓死，**只講真的做過的，沒做過就說是設計上的考量**。

**名詞釐清：Average Latency（平均延遲 `W`）≠ 平均服務時間（Average Service Time `S`）**：
- **平均服務時間 `S`**：請求**真正拿到共用資源後、佔用資源的時間**（不含排隊）。決定單一資源的需求負載 `ρ = λ × S` 與峰值吞吐上限 `1 / S`。
- **Average Latency `W`**：請求**從發出（進入觀測區間）到完成的平均總時間**，**包含排隊等待時間 `Wq` 與服務時間 `S`**，即 `W = Wq + S`（若看端到端往返 RTT，還包含回程與後端記憶體延遲）。
- **對照 P1／P2 的 `16 B/ns` 共用 bus（每筆 `64 B`）**：服務時間 `S = 64 B ÷ 16 B/ns = 4 ns` 固定不變；隨機到達 `λ = 0.2 筆/ns`（`ρ = 80%`）時，平均排隊 `Wq = 8 ns`，**Average Latency `W = 8 + 4 = 12 ns`**（P1 實測 `12.1 ns`），是服務時間的 3 倍；固定間隔兩路同時到達時 `W = (4 + 8) / 2 = 6 ns`，也大於 `S = 4 ns`。
- **多元件競爭（§5）的三個算術分界**：(1) 算忙碌比例用 `ρ = λ × S`，誤代 `W` 會算成系統內平均在途＋排隊筆數 `L = λ × W`；(2) 算競爭下的在途槽位（outstanding，`L = λ × W`）要用含排隊等待的 `W`，只代 `S` 會在塞車時低估槽位；(3) 換仲裁策略（如 FCFS 換優先權／QoS）通常不改每筆 `S` 與總 `ρ`，改的是各 master 的 `Wq`，所以反映在各路的 Average／p99 Latency。

#### 常見陷阱（P10）

1. 說「pipeline 讓每一筆變快」；它讓 throughput 變高，單筆 latency 通常反而變長。
2. 用平均 stage 延遲算頻率；要用最慢那級。
3. 說「FIFO 加深就能解決瓶頸」；不能超過瓶頸上限。
4. 回答 contention 只講「加優先權」，沒說會不會餓死與是否有最低保證。
5. 忘了 valid 不能依賴 ready。
6. 把 Average Latency（`W = Wq + S`，含排隊等待）當成平均服務時間（`S`）：算利用率 `ρ = λ × S` 要用 `S`；算在途筆數 `L = λ × W` 與比較仲裁好壞要看含等待的 `W`（及 p99）。

---

### P11：C 筆試防身（Bitwise、Macro、struct、指標、volatile、字節序）

> 這是 C 基礎補強，不是核實的 8100 原卷。C 語意以 [C11 草案 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) 為準，實測佈局以 Apple arm64 ABI 為準；polling 組語另用 C++11 編譯。

#### 1. Bit 操作四件套與多位元欄位

假設 `v` 是 `uint32_t`、`0 ≤ n < 32`，範例的 `unsigned int` 是 32 bit。

```c
v |=  (1u << n);     // set    第 n 個 bit 設 1
v &= ~(1u << n);     // clear  第 n 個 bit 清 0
v ^=  (1u << n);     // toggle 反轉
(v >> n) & 1u        // get    取值（0 或 1）
```

實跑：對 0 做 set bit 18 → `0x00040000`；toggle 回 `0x00000000`；`0xFFFFFFFF` 清 bit 18 → `0xFFFBFFFF`。

- C11、32-bit `int` 下，`1 << 31` 超出有號結果型別，為未定義行為；`1u << 31` 得 `0x80000000`。位移量為負或不小於提升後左運算元寬度也未定義（§6.5.7）。
- **負的有號數右移**在 C11 是實作定義。Apple clang arm64 的 `-8 >> 1` 得 `-4`，`(unsigned)-8 >> 1` 則為 `0x7FFFFFFC`。暫存器 bit 操作用無號固定寬度型別。
- **多位元欄位**（例如 bits[6:4]）：

```c
#include <stdint.h>

enum { FIELD_SHIFT = 4 };
#define FIELD_MASK (UINT32_C(0x7) << FIELD_SHIFT)

static inline uint32_t get_field(uint32_t v) {
    return (v & FIELD_MASK) >> FIELD_SHIFT;
}

static inline uint32_t set_field(uint32_t v, uint32_t x) {
    return (v & ~FIELD_MASK) | ((x & UINT32_C(0x7)) << FIELD_SHIFT);
}
```

實跑：`set_field(0xFFFFFFFF, 2)` → `0xFFFFFFAF`、取回 2；`set_field(0, 0xF)`（x 太寬）被遮成 `0x70`、取回 7。
- 對無號 `v`，`v & (v-1)` 清掉最低位的 1；`v && !(v & (v-1))` 可判斷是否為 2 的冪（排除 0）。

#### 2. Macro 展開陷阱（替換 preprocessing tokens）

前處理器先把原始碼切成詞元，再代入參數，不是把字元直接黏起來。例：`#define NEG(x) -x` 的 `NEG(-1)` 是 `- -1`，不會合成 `--1`（C11 §6.10.3.1、§6.10.3.3）。

```c
#define SQ_BAD(x) x * x
#define SQ_OK(x)  ((x) * (x))
#define MUX(a, b) a * b
int a = 3;
SQ_BAD(a + 1)        // 展開成 a + 1 * a + 1 = 7，不是 16
SQ_OK(a + 1)         // 16
MUX(10 + 5, 10 - 5)  // 展開成 10 + 5 * 10 - 5 = 55，不是 75
```

實跑：`SQ_BAD(a+1)=7  SQ_OK(a+1)=16  MUX(10+5,10-5)=55`。
參數和整個算式都加括號，但括號不會消除重複求值。`SQ_OK(i++)` 展開成 `((i++) * (i++))`，兩次修改未定序，行為未定義，不是保證加兩次（§6.5p2）。需要單次求值可改用 `static inline` 函式。

#### 3. struct 對齊與 `sizeof`

自然對齊取決於成員的**對齊需求**，不是 `sizeof`。在此 Apple arm64 ABI，成員擺在符合對齊的 offset，整個 struct 補到最大成員對齊的倍數。

| 定義 | `sizeof` | 說明 |
|---|---|---|
| `struct {char c; int i; short s;}` | **12** | `c`@0、補 3、`i`@4、`s`@8、尾端補 2 |
| `struct {int i; short s; char c;}` | **8** | 大的放前面，只在尾端補 1 |
| `struct {char c; double d; char e;}` | **24** | `d` 對齊 8，前後各補 7 |
| `struct __attribute__((packed)) {char c; int i; short s;}` | **7** | GNU/Clang 擴充；成員可能未對齊，尤其不宜把位址傳給要求自然對齊的程式 |

- 實跑 `offsetof`：第一個 struct 是 `c=0, i=4, s=8`。
- [i386 System V ABI](https://uclibc.org/docs/psABI-i386.pdf) 下第三個是 **16 B**：`double` 大小 8 B、對齊 4 B，offset 依序是 0／4／12，尾端補 3 B。這是按 ABI 推導，不是本機 i386 執行結果。
- Register map 可用固定寬度型別、`offsetof` 和 C11 `_Static_assert`（C++11 `static_assert`）核對佈局，不取代平台 MMIO accessor 或規定的存取寬度。

#### 4. 指標算術與 `const`

```c
int arr[5] = {10, 20, 30, 40, 50};
int *p = arr + 5;  // 從同一個 int 陣列形成 one-past
int second = *(arr + 1);  // 20
int last = *(p - 1);      // 50
```

- `arr + 1` 以一個 `int`（此處 4 B）為步長；`&arr` 是 `int (*)[5]`，`&arr + 1` 以整個陣列（此處 20 B）為步長。不要把整個陣列的 one-past 強轉成 `int*` 再做減法。`p = arr + 5` 才是從元素形成的 one-past：`*(p - 1)` 是 50，但不可解參考 `p`（§6.5.6p7–8）。
- 在 Apple arm64 上，這裡 `sizeof(&arr)` 是 8、`sizeof(arr)` 是 20。若函式參數宣告成 `int a[5]`，參數型別會調整成 `int*`，函式內 `sizeof(a)` 不再是陣列大小。
- `const int *p`：可以改 `p` 指向哪裡，但不能透過 `p` 改值。原物件若是普通 `int`，仍可用原變數修改。`int *const p` 則是指標本身不可改，可透過它改所指的可寫 `int`（C11 §6.7.6.1p3）。

#### 5. 字節序（Endianness）

```c
uint32_t val = 0x12345678;
unsigned char *c = (unsigned char *)&val;   // 用 char 指標看記憶體
```

實跑：記憶體內容是 `78 56 34 12` → **little-endian**（低位元組在低位址）。ARM 與 x86 通常是 little-endian；網路位元組序是 big-endian。
- 用 `unsigned char*` 或 `memcpy` 讀 object representation。C 的 union type punning 是重新解讀位元，可能遇到 trap representation；C++ 不能通用地假定讀 inactive member 合法。
- 位元組交換（`swap32`）是手寫題 H3。

#### 6. `volatile`：它保證什麼、不保證什麼

`volatile` 要求保留抽象機的 volatile access，不等於每次直達 DRAM。Bare-metal 依工具鏈規約可這樣輪詢 MMIO；Linux driver 則用 `readl()` 等 accessor。硬體 ISR 旗標必須依 target 規約同步；ISO C signal handler 可對 `volatile sig_atomic_t` 賦值，不是通用 ISR 或跨執行緒同步方案。

實驗（`-O2`，arm64 Apple clang 17，C++ 編譯）：

```cpp
int wait_plain(int* p)          { while (!*p) {} return 1; }
int wait_vol  (volatile int* p) { while (!*p) {} return 1; }
```

組語結果：
- 本次 `wait_plain` 的等待迴圈被刪掉。C++11 前進保證允許編譯器假定執行緒最終終止或有 I/O、volatile、atomic／同步等動作（[N3337 `[intro.multithread]` p24](https://timsong-cpp.github.io/cppwp/n3337/intro.multithread#24)）。
- `wait_vol` 保留讀取和迴圈；這不代表讀取穿過了 cache。

C11 對非常數條件、且沒有 I/O、volatile、atomic 或同步動作的迴圈也允許假定會終止（§6.8.5p6）；不要推論成 C 或 C++ 一定會產生某種組語。

**`volatile` 不保證的事**（面試追問重點）：
1. **不保證原子性**：`volatile int x; x++` 不會因此變成不可分割的操作，也無法修好執行緒的 data race。
2. **不保證記憶體順序**：不是 memory barrier，也不替一般記憶體存取排序。
3. **不處理 cache 一致性**：仍可能看見 D-cache 的舊值；DMA buffer 依 P3 §6 的映射與所有權流程同步。

#### 7. 其他快問快答

| 主題 | 要點 |
|---|---|
| `static` | 函式內：值跨呼叫保留；檔案層：內部連結（別的 `.c` 看不到） |
| 記憶體區段 | `.text`（程式碼）、`.rodata`（常數）、`.data`（有初值的全域）、`.bss`（零初值全域，不佔檔案空間）、stack、heap |
| 區域變數沒初始化 | 普通未初始化的 automatic `int` 不能當任意合法值讀；無顯式初值的 static 物件依型別初始化，例如整數為 0、指標為 null |
| `++i` / `i++` | `i++` 的運算式值是舊值；同一 scalar 的未定序修改＋修改或修改＋讀值是未定義行為，如 `i++ + i` |
| Trace code 例題 | 見下 |
| Binary search 的邊界 | `mid = lo + (hi - lo) / 2`，避免 `lo + hi` 溢位；注意閉／開區間一致 |
| Linked list 反轉 | 三個指標 `prev`／`cur`／`next`，每步先存 `next` 再改指向；處理空串列與單節點 |

Trace 練習（不是已核實的 8100 原題）：

```c
int i, x, y;
i = x = y = 0;
do {
    ++i;
    if (i % 2 != 0) { x = x + i++; }
    y = y + i++;
} while (i <= 7);
printf("%d %d\n", x, y);
```

實跑：`x=1 y=20`（結束時 `i=9`）。手算：第 1 圈 `i=1`（奇數）`x=0+1=1`，`i→2`，`y=0+2=2`，`i→3`；第 2 圈 `++i=4`、`y=2+4=6`、`i→5`；第 3 圈 `6`、`y=12`、`i→7`；`7<=7` 繼續，第 4 圈 `++i=8`、`y=20`、`i→9`，結束。

#### 常見陷阱（P11）

1. bit 操作忘了 `1u`，或對有號數右移。
2. macro 少括號。
3. 把 `&arr + 1` 當成 `arr + 1`。
4. 以為 `volatile` 可以取代 atomic、barrier 或 cache 維護。
5. `sizeof(struct)` 沒說平台假設就答。

---

### P12：CDC、Async FIFO、Setup／Hold 與 FIFO 深度

> 範圍說明：同 P11，是群聯數位 IC 職缺常見的硬體題，對架構職屬防禦性準備，但 FIFO 深度與 valid／ready 和 P6 的 Little's law 直接相關。

#### 1. Setup 與 Hold：兩條不等式

假設同時脈、同極性邊緣、單週期路徑，忽略時脈不確定性。`skew = t_capture − t_launch` 是同一個名目邊緣到兩個 flop 的時間差：

- **Setup**：`T_clk + skew ≥ t_cq,max + t_comb,max + t_su`。最晚到達的資料也要比**下一個捕捉邊緣**早 `t_su`。例：0.3 + 2.0 + 0.1 ns，skew 為 0 → 週期至少 **2.4 ns**，頻率約 **416.7 MHz**。
- **Hold**：`t_cq,min + t_comb,min ≥ t_hold + skew`。看的是**同一個捕捉邊緣**後最早會不會有新資料衝進來，因此使用最小延遲。

降頻可放寬上述 setup，不能救同邊緣的 hold；可在過短的資料路徑補 delay，再重檢 setup。

#### 2. 亞穩態（Metastability）與 2-FF 同步器

非同步資料**可能**在 setup／hold 取樣窗口內改變，讓第一級 flop 的輸出延後收斂。沒有保證的最長收斂時間；留越多時間，未收斂的機率越低。

**2-FF 同步器**：第一級取樣，第二級取第一級的結果。可用收斂時間比完整的目的週期短，須扣除資料路徑和捕捉裕量。級數按 MTBF（平均失效間隔）目標選擇；兩級降低風險，不消除亞穩態。

- 適合單 bit 位準。若每次變化都要看見，保持時間須涵蓋至少一個滿足 setup／hold 的目的邊緣；不要求目的時脈一定快於來源。
- 窄脈衝可能漏掉。需要可靠傳事件時用有速率限制的 toggle／pulse synchronizer，或 req／ack 交握。

#### 3. 為什麼多位元不能「每個 bit 各接一個 2-FF」

每個 bit 的走線延遲不一樣（skew），目的端可能在某一個瞬間取到**一部分是舊值、一部分是新值**的混合結果。計數值 7→8 時，二進位 `0111 → 1000` **四個 bit 同時變**，中間可能被取到 `1111` 或 `0000` 這種從沒出現過的值。

解法：
1. **Gray code**：反射 Gray 編碼 `gray = bin ^ (bin >> 1)`，來源逐步加 1（含回繞）只翻一 bit。`7→8` 的二進位 `0111→1000` 翻四 bit，Gray `0100→1100` 翻一 bit。較慢的目的端可以跳過中間合法值；任意多位元資料不具這項性質。
   Gray 0..15：`0000 0001 0011 0010 0110 0111 0101 0100 1100 1101 1111 1110 1010 1011 1001 1000`。
2. **Handshake（req／ack）**：來源先放穩資料再送 req；目的端收到同步後的 req，取走資料再回 ack。來源要**等同步回來的 ack 才能改資料**，同時要保證資料路徑在目的端取樣前已穩定（[Cummings CDC §5.6.3](https://paradigm-works.com/hubfs/49408364/technical-library/Sunburst/CummingsSNUG2008Boston_CDC_rev1_0.pdf)）。
3. **Async FIFO**：資料用雙埠 RAM 傳，只有**讀寫指標**跨域（用 Gray）。

Gray 不消除亞穩態。來源須先註冊 Gray 指標，跨域路徑以 skew／延遲約束避免相鄰兩次來源轉變在接收端重疊，再用各 bit 的目的端同步器。參考 [Cummings CDC §5.7](https://paradigm-works.com/hubfs/49408364/technical-library/Sunburst/CummingsSNUG2008Boston_CDC_rev1_0.pdf) 與 [AMD UG903 bus skew](https://docs.amd.com/r/en-US/ug903-vivado-using-constraints/About-Bus-Skew-Constraints)。

#### 4. Async FIFO 的結構與 full／empty 判斷

- 寫端時脈域有 `wptr`，讀端時脈域有 `rptr`；RAM 深度 `2ᴺ`。
- 指標寬度做成 **N+1 bit**，多出來的最高位是「繞圈位」，用來區分「滿」和「空」（兩者的低 N 位都相等）。
- 位址用二進位指標的低 N 位；**跨域傳遞的是它的 Gray 碼**，各自用 2-FF 同步到對方的時脈域。
- **Empty**（讀端、目前狀態）：`rgray == wgray_synced`
- **Full**（寫端、目前狀態）：`wgray == (rgray_synced XOR (3 << (N−1)))`，即反轉最高兩 bit，其餘不變（`N ≥ 1`）。

若旗標要註冊，須拿**本端下一個 Gray 指標**比較同步後的對端指標。本端只有接受操作才前進，接受與否由當前旗標控制。若把目前狀態的比較結果直接再打一拍，可能晚擋一筆。參考 [Cummings FIFO §§5.1–5.4](https://www.paradigm-works.com/hubfs/49408364/technical-library/Sunburst/CummingsSNUG2002SJ_FIFO1_rev1_3.pdf)。

C++ 模型窮舉驗證（深度 8，N=3，指標 4 bit，窮舉所有可達的 `(wptr, rptr)` 組合）：

```
checked 144 reachable (w,r) pairs, mismatches=0
```

- 在此設計中，對端指標尚未同步過來時，可能暫時維持 full 或 empty，少允許操作而不會多允許一筆。旗標解除的延遲取決於同步、相位和旗標實作。
- 此反射 Gray 比較法要求深度為 2 的冪。
- 窮舉查的是 Boolean 判斷式，不是 RTL、CDC 或時序驗證。

#### 5. FIFO 深度怎麼算：用尖峰累積量，不用平均占用

從空 FIFO 開始，寫端連續寫 B 筆、讀端同時以較慢速率服務，兩端每次一筆且不中斷。忽略離散相位的**理想重疊估算**為 `B × (1 − f_read ÷ f_write)` 筆，不是最壞情況。

事件例：第一筆在 0 ns 寫，第一次讀在一個讀週期後，同時到達先計寫入。寫 100 MHz、讀 80 MHz：

```
B= 80 words -> peak occupancy=17  formula B*(1-fr/fw)=16.0
B=160 words -> peak occupancy=33  formula B*(1-fr/fw)=32.0
B=320 words -> peak occupancy=65  formula B*(1-fr/fw)=64.0
```

同樣排程改讀 50 MHz、`B=200`，峰值是 101（理想估算 100）。讀端若整段停頓，則累積 B 筆。估不需寫端背壓的深度時，用**容量未受限的寫入需求**減去讀出量，而不是拿已被 FIFO 滿旗標截斷的寫入量回算：取 `max(初始占用 + 累計需求寫入 − 累計已釋放空間)`。Async FIFO 須等釋放空間對寫端可見才計入；納入最差相位和讀端停頓後，再向上取到支援的深度。平均寫速若長期高於讀速，有限 FIFO 不能取代流控。

#### 6. 其他常見硬體小題

- **Clock gating**（連 P7）：正緣時脈常用低電位透明的 latch 鎖住 enable，再和 clock 做 AND。Enable 須滿足 clock-gating timing checks；不能拿任意非同步 enable 直接保證無毛刺。
- **非同步 reset**：常見寫法是「**非同步 assert、同步 release**」，因為 reset 的釋放如果剛好落在時脈邊緣附近，會有 recovery／removal 時序問題（同樣的亞穩態道理）。
- **取捨**：雙埠儲存體、兩組同步器與旗標延遲，換取不需固定時脈比的資料交接；速率仍受較慢端限制。

#### 常見陷阱（P12）

1. 說「Gray 碼可以避免亞穩態」；它只限制相鄰的來源編碼變化，跨域仍需同步與路徑約束。
2. 把 Gray 用在任意多位元資料。
3. 以為 hold 違規可以靠降頻解掉。
4. Full／empty 用二進位指標直接比較（跨域時多 bit 不一致）。
5. 忘了 FIFO 深度要加同步延遲的餘量。

---

## 選擇題

**作答規則**：每題寫選項＋一句理由，交出前自己檢查理由推得出選擇。

**P-MC1〔複選〕** 下列哪些是 performance model 的典型特徵？
- A. transaction 可以只帶 size、address、timestamp，不搬真實資料
- B. 必須 cycle-accurate 才有用
- C. 主要輸出是 latency、throughput、utilization 等統計
- D. 必須能跑完整韌體開機才算完成

<details><summary>答案</summary>

**A、C。** 理由要點：perf model 關心的是時間和資源佔用，資料內容通常不影響時序（例外：壓縮、ECC 重試這類資料相依的行為）。B 錯：精度依要回答的問題選，transaction-level 加上校正過的參數很常見，cycle-accurate 太慢、掃不了參數。D 錯：那是 VDK／functional virtual platform 的目標。
</details>

**P-MC2〔單選〕** 範例中利用率 80% 時，固定間隔平均延遲 6 ns，隨機間隔 12.1 ns。主因是？
- A. 隨機產生器的實作有 bug
- B. 固定模式每批兩筆同時到，但下批來前已做完；隨機模式可能連續湧入多筆，等待會跨批累積
- C. 兩種模式的 bus 頻寬不同
- D. SystemC 對兩個 process 的排程順序不同

<details><summary>答案</summary>

**B。** 每 10 ns 同時來兩筆，8 ns 就傳完，一筆等 0 ns，另一筆等 4 ns。固定模式有等待但不累積；隨機模式即使平均流量相同，短時間也可能積壓更多工作。
</details>

**P-MC3〔單選〕** 隨機流量下，利用率從 80% 升到 90%，平均延遲從 12.1 ns 變成 21.9 ns。對架構規劃的含義是？
- A. bus 利用率應該規劃在接近 100%，才不浪費面積
- B. 接近飽和時延遲非線性暴增，規劃要留 headroom
- C. 延遲和利用率成正比，加 10% 流量就多 10% 延遲
- D. 只要平均頻寬需求小於 bus 頻寬，延遲就不用擔心

<details><summary>答案</summary>

**B。** 理由要點：M/D/1 的 Wq ∝ ρ/(1−ρ)，分母趨近 0 時爆增。C 錯：利用率多 12.5%（80→90），延遲多 81%。D 錯：那只保證不會無限排隊，不保證延遲達標。
</details>

**P-MC4〔複選〕** 把 LT + temporal decoupling（quantum）直接拿來做 bus 效能分析，風險是？
- A. 各 initiator 在自己的 local time 往前跑，看不到同一時段別人對 bus 的佔用
- B. 模擬會比 AT 慢
- C. contention 被低估，延遲結果偏樂觀
- D. 程式無法編譯

<details><summary>答案</summary>

**A、C。** 題目問的是風險。兩次同步之間，initiator 的 local time 可領先全域時間。若沒正確處理重疊交易，可能漏算競爭；若預約順序與到達順序相反，也可能高估等待。LT 不必然較慢，更不是編譯問題。
</details>

**P-MC5〔複選〕** 效能模型的校正（correlation）合理做法有哪些？
- A. 用同一份 workload 跑 RTL simulation 或 silicon，再和 model 比 latency、bandwidth
- B. 誤差大時，調參數或補上 model 漏掉的機制（如 DRAM refresh、arbitration 策略）
- C. model 跑得出數字就可以拿來做決策，不必校正
- D. 事先訂好誤差目標（例如 ±10%），並記錄 model 在哪些情境下可信

<details><summary>答案</summary>

**A、B、D。** 理由要點：沒校正的 model 只能看相對趨勢，不能拿絕對數字做 spec。早期沒有 RTL 時可以先對上一代晶片的 silicon 數據。
</details>

**P-MC6〔單選〕** 範例改成單一 closed-loop master，有 4 個 outstanding 槽位、需求充足、每收到回應就立刻補一筆。bus 每筆固定 4 ns，無其他延遲或競爭。穩態下會怎樣？
- A. 延遲一樣無上限增加
- B. master 被壓慢，throughput 卡在 bus 上限，延遲穩定在由 outstanding 數決定的值（Little's law）
- C. 和 open-loop 完全一樣
- D. 延遲變成 0

<details><summary>答案</summary>

**B。** 本例 4 個槽持續用滿，bus 也不停工，所以 `L = 4`、`λ = 1/4 筆/ns`，平均延遲 `W = L/λ = 16 ns`。只知道 `L ≤ 4` 和 `λ ≤ 0.25` 不能推出 `W ≤ 16`，因為分母的上限不是下限。這裡也沒算請求進入 master 前的等待。
</details>

---

### P9–P12 補充選擇題（2026-12-12 新增；尚未做過）

> 對應教材：P-MC7–P-MC13 對 P9、P-MC14–P-MC18 對 P10、P-MC19–P-MC23 對 P11、P-MC24–P-MC27 對 P12。所有數字都是本機實跑或手算驗證過的結果。**純讀書模式下不出題給 Alan**；切到測驗模式才使用。

**P-MC7〔單選〕** 32-bit VA、4 KB 頁、兩層頁表，切成 `VA[31:22] / VA[21:12] / VA[11:0]`（10／10／12）。`VA = 0x00403ABC` 的第一層 index、第二層 index、offset 各是？
- A. 第一層 `0x004`、第二層 `0x003`、offset `0xABC`
- B. 第一層 `0x001`、第二層 `0x003`、offset `0x3ABC`
- C. 第一層 `0x001`、第二層 `0x003`、offset `0xABC`
- D. 第一層 `0x001`、第二層 `0x403`、offset `0xABC`

<details><summary>答案</summary>

**C。** 理由要點：`0x00403ABC >> 22 = 1`；`(0x00403ABC >> 12) & 0x3FF = 0x403 & 0x3FF = 3`；offset 是低 12 bit `0xABC`。A 是位移量算成 20；B 的 offset 多取了兩個 bit；D 忘了把第二層 index 遮成 10 bit。若 `PTE[3]`（從 0 編號，表內第 4 筆）的 PFN 是 `0x12345`，`PA = 0x12345ABC`。
</details>

**P-MC8〔單選〕** 48-bit VA、4 KiB 頁、每筆 PTE 8 B。單層頁表完整覆蓋一個位址空間要多大？
- A. 4 MiB
- B. 512 GiB
- C. 512 MiB
- D. 4 TiB

<details><summary>答案</summary>

**B。** `2⁴⁸ / 2¹² = 2³⁶` 頁，乘 8 B 是 `2³⁹ B = 512 GiB`。A 是 32-bit VA、4 B PTE 的版本；C 少了 `2¹⁰` 倍，D 是正解的 8 倍。
</details>

**P-MC9〔單選〕** 每筆先做 1 ns TLB 查詢；miss 額外付 400 ns 走表代價。命中率 95% 時，平均轉換時間是？
- A. 6.0 ns
- B. 5.0 ns
- C. 400 ns
- D. 21.0 ns

<details><summary>答案</summary>

**D。** `1 + 0.05 × 400 = 21 ns`。A 只計一個 100 ns 描述符讀取；B 是命中率 99% 的結果；C 只算 walk、不含查詢也沒加權（全 miss 是 401 ns）。
</details>

**P-MC10〔複選〕** 64-entry 的全相聯 LRU TLB，下列哪些敘述正確？
- A. 頁大小 4 KiB 時，TLB reach 是 256 KiB
- B. 均勻獨立選頁、工作集 512 KiB（128 頁）時，熱機後命中率約 50%
- C. 依序循環掃過 65 個不同的頁，LRU 下命中率是 0%
- D. 加大 data cache 容量可以提高 TLB 命中率
- E. 改用 2 MiB 大頁且工作集對齊，64 MiB 的工作集可以接近 100% 命中

<details><summary>答案</summary>

**A、B、C、E。** A：`64 × 4 KiB = 256 KiB`。B：熱機後 `64/128 = 50%`。C：重用前碰了其他 64 頁，副本必被淘汰；實驗的 99.50% 是 64 頁、200 輪。D 錯：固定頁號序列下，本模型不受 data cache 大小影響。E：對齊的 64 MiB 只佔 32 個 2 MiB 頁。
</details>

**P-MC11〔單選〕** 軟體把某頁的 PTE 從可寫改成唯讀，但沒有做任何 TLB invalidate。會發生什麼？
- A. 若舊的可寫 TLB entry 仍在，命中它的寫入可能仍被允許
- B. 硬體會自動偵測 PTE 變更並更新 TLB
- C. 下一次存取一定會產生 page fault
- D. 整個 TLB 會自動清空

<details><summary>答案</summary>

**A。** 更新 PTE 不保證舊 TLB 自動更新或清空（B、D）。C 不一定，命中舊轉換時可能還能寫，合法讀取也不一定 fault。依 ISA 對相關核心做適當的 invalidation（P9 §4）。
</details>

**P-MC12〔複選〕** 裝置 DMA 經過啟用轉換、沒有 bypass 的 IOMMU。適當配置下，哪些是它的作用？
- A. 裝置送出 IOVA，由 IOMMU 轉成實體位址
- B. 限制錯誤或惡意 DMA 只能碰到被允許的記憶體區間
- C. 讓零散的實體頁，在裝置看來是一段連續位址
- D. 只要有 IOMMU，就不必處理 CPU cache 與 DMA 一致性

<details><summary>答案</summary>

**A、B、C。** IOMMU 可轉換 IOVA、限制 DMA 權限，也可把連續 IOVA 映射到分散的物理頁。D 錯：位址轉換本身不保證 I/O coherency（P3 §6）。
</details>

**P-MC13〔單選〕** 某 IP 以 `INT_STATUS` 讀 pending，寫 `INT_CLEAR` 的 1 清對應 bit（W1C）。ISR 讀到 `0101`，之後 bit 1 被鎖存，硬體才收到 `INT_CLEAR = 0xFFFFFFFF`。結果是？
- A. 沒影響，硬體會自動保留
- B. bit 1 的事件被一併清掉而遺失
- C. 中斷會重複進入兩次
- D. 寫入會被硬體忽略

<details><summary>答案</summary>

**B。** `0111 & ~1111 = 0000`。已鎖存的 bit 1 不會留下，也不保證多一個 IRQ。只確認已處理的 `0101` 才保留 `0010`；同一個 pending bit 仍不是事件計數器。
</details>

**P-MC14〔單選〕** 組合邏輯 10 ns、每級開銷 0.5 ns，切成平衡的 5 級。以最高時脈、`II=1`、無停頓運作。下列何者正確？
- A. latency 變成 2.5 ns
- B. latency 10.5 ns，throughput 400 Mop/s
- C. latency 12.5 ns，throughput 400 Mop/s
- D. throughput 是不切時的 5.0 倍

<details><summary>答案</summary>

**C。** 理由要點：`T = 10/5 + 0.5 = 2.5 ns`，throughput `= 1/2.5 ns = 400 Mop/s`，單筆 latency `= 5 × 2.5 = 12.5 ns`（比不切的 10.5 ns 更長）。D 錯：不切時 `T = 10.5 ns`，倍率是 `10.5 / 2.5 = 4.2`，不是 5。
</details>

**P-MC15〔單選〕** 四級 pipeline，各級組合邏輯延遲 2／2／5／1 ns，每級開銷 0.5 ns。最高時脈頻率約？
- A. 181.8 MHz
- B. 333.3 MHz
- C. 200 MHz
- D. 95.2 MHz

<details><summary>答案</summary>

**A。** 理由要點：週期由最慢那級決定，`5 + 0.5 = 5.5 ns` → 181.8 MHz。B 是用平均每級 2.5 ns 算；C 是忘了開銷（`1/5 ns`）；D 是完全不切 pipeline（`10 + 0.5`）的頻率。
</details>

**P-MC16〔複選〕** 以 P10 的三級 pipeline 模型為準：每級一次處理一筆、來源持續供料、終點一直可以收。下列哪些穩態敘述正確？
- A. FIFO 加深可以吸收各級服務時間的變異，讓平均 throughput 逼近瓶頸級的速率
- B. 如果所有級都固定 2 個週期完成，不管 FIFO 深度 1 或 8，throughput 都是 0.5 筆／週期
- C. FIFO 夠深就能讓 throughput 超過最慢一級的平均速率
- D. 下游 FIFO 當拍不能接收時，完成品須留在上游級，不能成交

<details><summary>答案</summary>

**A、B、D。** A：緩衝吸收服務時間變異。B：固定服務時間兩拍時，深度 1 和 8 都約 0.500 筆／週期。C 錯：長期速率不能高於瓶頸。D 擋的是 transfer；若同拍 pop 能騰出空間，原本滿的 FIFO 不必然擋 push。
</details>

**P-MC17〔單選〕** 關於 valid／ready 握手（AXI-Stream 規則），下列何者正確？
- A. source 可以等 `ready` 為 1 才拉高 `valid`
- B. 只要 `ready` 為 1，資料就算傳成功，不管 `valid`
- C. `valid` 拉高後，若 `ready` 一直是 0，source 可以收回 `valid` 並換資料
- D. `valid` 拉高後，必須維持到握手完成，且資料不能變

<details><summary>答案</summary>

**D。** 正常時同一 ACLK 上升緣取樣到 `valid && ready` 才成交。A 錯，只有接收端可等 `valid`；B 少了 `valid`；C 違反維持有效資料、控制資訊與 `valid` 直到成交的規則。
</details>

**P-MC18〔單選〕** DMA A 持有 buffer X 並等待 buffer Y，DMA B 持有 buffer Y 並等待 buffer X，兩邊都停住。這個現象叫？
- A. Starvation
- B. Deadlock
- C. Head-of-line blocking
- D. Thrashing

<details><summary>答案</summary>

**B。** A 是個別請求長期沒服務，C 是隊首堵到後方請求，D 是反覆替換；本題是循環等待。兩邊固定先取 X 再取 Y，可破壞這個等待環。
</details>

**P-MC19〔單選〕** 假設 `unsigned int` 是 32 bit。`uint32_t x = 0xFFFFFFFF; x &= ~(1u << 18);` 之後 `x` 是？
- A. `0x00040000`
- B. `0xFFFC0000`
- C. `0xFFFFFFFB`
- D. `0xFFFBFFFF`

<details><summary>答案</summary>

**D。** A 是 `1u << 18` 的遮罩本身；取反再與全 1 相與，只清 bit 18。B 清低位 bits[17:0]，C 清 bit 2。
</details>

**P-MC20〔單選〕** `#define MUX(a, b) a * b`，則 `MUX(10 + 5, 10 - 5)` 的值是？
- A. 55
- B. 75
- C. 25
- D. 15

<details><summary>答案</summary>

**A。** 理由要點：代入參數的詞元後是 `10 + 5 * 10 - 5`，乘法先算，結果 55。B 是想像中的 `(10+5)*(10-5)`。修法：`((a) * (b))`。
</details>

**P-MC21〔單選〕** Apple arm64 ABI 自然對齊下，`struct { char c; int i; short s; }` 的 `sizeof` 是？
- A. 7
- B. 8
- C. 12
- D. 16

<details><summary>答案</summary>

**C。** 理由要點：`c`@0、補 3 byte、`i`@4（4 B）、`s`@8（2 B）、尾端補 2 byte 湊成最大對齊 4 的倍數 = 12。A 是 packed；B 是把成員改成 `int, short, char` 的順序。實跑 12。
</details>

**P-MC22〔單選〕** `int a[5] = {10,20,30,40,50}; int *p = a + 5;`，則 `*(p - 1)` 是？
- A. 20
- B. 40
- C. 10
- D. 50

<details><summary>答案</summary>

**D。** `a + 5` 是 `int` 陣列的 one-past，減 1 回到 `a[4] = 50`。A、B、C 是 `a[1]`、`a[3]`、`a[0]`；不能解參考 `p` 本身。
</details>

**P-MC23〔複選〕** 關於 `volatile`，下列哪些正確？
- A. 在支援這種方式的 bare-metal target，透過 volatile-qualified lvalue 輪詢 MMIO 可保留每次 volatile 讀取
- B. 它讓 `x++` 變成原子操作
- C. ISO C signal handler 可對 `volatile sig_atomic_t` 賦值來設定簡單旗標
- D. 它能讓 DMA 寫進記憶體的資料和 CPU cache 保持一致

<details><summary>答案</summary>

**A、C。** A 依工具鏈的 MMIO 規約；C 是 ISO C 的特定 signal 用法，不等於通用 ISR 或執行緒同步。B 錯，不提供原子 RMW；D 錯，不提供 DMA cache 維護。
</details>

**P-MC24〔單選〕** Async FIFO 的指標跨時脈域時使用 Gray 碼，主要原因是？
- A. 比二進位省面積
- B. 讓讀寫兩端變成同一個時脈頻率
- C. 來源指標逐步加 1 時，鄰接的編碼只差一 bit，適當約束下利於跨域同步
- D. 完全消除亞穩態

<details><summary>答案</summary>

**C。** 每次來源前進一格只翻一 bit；相對地 binary `0111→1000` 翻四 bit。A/B 不是 Gray 的保證；D 錯，仍需來源註冊、路徑約束與同步器，且不能消除亞穩態。
</details>

**P-MC25〔單選〕** 空 FIFO：寫 100 MHz、連續 200 筆，讀端 50 MHz 同時服務，兩端每拍一筆。忽略相位、啟動和同步延遲，burst 期間**理想估計**累積幾筆？
- A. 50
- B. 100
- C. 150
- D. 200

<details><summary>答案</summary>

**B。** `200 × (1 − 50/100) = 100`；A/C 不是兩端速率差的結果，D 是完全沒讀出。離散事件例峰值 101，不代表深度 100 就保證寫端不停。
</details>

**P-MC26〔單選〕** 某條路徑 setup 違規。下列哪個做法是對症的？
- A. 降低時脈頻率，或把長路徑切成 pipeline
- B. 在最短路徑上加 delay buffer
- C. 只要降低頻率，hold 和 setup 都會一起解決
- D. 固定捕捉端時脈，讓發射端時脈更晚到

<details><summary>答案</summary>

**A。** 題設的單週期路徑可放寬週期或縮短組合邏輯。B 常用來修 hold；C 錯，降頻不改善同邊緣的 hold。D 使 `skew = t_capture − t_launch` 變小，setup 可用時間更短。反過來，延後捕捉端可改善這條路徑的 setup，但會壓縮 hold 裕量，也要重檢相鄰路徑（[AMD WP478 圖 2](https://docs.amd.com/api/khub/documents/gCM4rKErfHgH9SO3SbTv4w/content)）。
</details>

**P-MC27〔複選〕** 假設兩級的 MTBF 達標，哪些訊號可直接用 2-FF 位準同步、不需交握？
- A. 單 bit enable 每次改變後保持幾個目的時脈週期
- B. 8-bit 位址匯流排，每個 bit 各接一個 2-FF
- C. 比目的時脈週期還窄的單週期脈衝
- D. 目的時脈較快、且位準會保持多個目的週期的單 bit 訊號

<details><summary>答案</summary>

**A、D。** 夠長的單 bit 位準適用，目的時脈不必快於來源。B 每個 bit 獨立同步，不能保證同批取樣；C 可能完全錯過目的邊緣。
</details>

---

## 口述題（約 20%）

**P-O1〔口述〕** 主管問：「新一代 enterprise SSD 要跑滿 PCIe Gen5 x4，你會怎麼用 SystemC 決定 NAND channel 數和每 channel 的 die 數？」請講：要哪些輸入參數、model 哪些資源、跑哪些 workload、看哪些輸出、怎麼校正。

**P-O2〔口述〕** 把你的 NAND controller model 模擬加速（per-cycle `wait()` 等 timer 改成等固定時間；2026-12-10 Alan 更正：不是 msg IP）講成一個「抽象層級取捨」的架構故事：犧牲了什麼精度、換到多少速度、怎麼確認還能用來做效能分析。

**P-O3〔口述：依 8100 回報題型自編〕** 白板畫三級 pipeline（取資料→處理→寫回）：(1) 每級 2／2／5 ns、開銷 0.5 ns；在 `II=1`、無停頓下求最高時脈、穩態 throughput、單筆 latency，並說如何重切。(2) FIFO 深度怎麼估？會不會超過瓶頸速率？(3) Host DMA、GC、metadata 搶 bus 時照 P10 §5 分析。另用 P6 估算：若目標是 4 GB/s（十進位）、單筆 128 B、平均往返 200 ns，理想上至少需要幾筆 outstanding？只把真的做過的仲裁寫成經驗。

**P-O4〔口述〕** 30 秒講完 AArch64 load：VA 切 VPN／offset → TLB 查轉換與權限，miss 才走表 → 不合法是同步 Data Abort（不是 IRQ）→ cache 比對實體標籤（VIPT 可先並行選 set）。再追問：(1) TLB reach 超過後，均勻與循環存取有何差別？(2) 改 PTE 後怎麼處理舊轉換？(3) 串流加速器的頁大小、頁表層數、TLB 容量怎麼選？

**P-O5〔口述〕** 設計 IP 中斷：status／enable／clear、level vs edge、W1C 全清的 bug、同一位元的重複事件怎麼保留、是否需要 coalescing、如何匯入中斷控制器。接著講自己真的做過的 NAND controller interrupt。

**P-O6〔口述，PPT 深挖演練〕** 主管邊看你的專案投影片邊打斷：「這個 data path 長怎樣？瓶頸在哪？你怎麼量的？數字是多少？如果流量加倍，哪裡先爆？」用 NAND controller／messaging IP 各準備一頁架構圖與三個可以被打斷深挖的數字或事實（**不知道的數字不要編**，講「當時沒量到，我會用 X 方法量」）。

---

## 手寫題（C 筆試防身，約 10–15 分鐘一題）

> **規格＋骨架＋測試，沒有解答**；Alan 自己寫完貼來 review 之後才給參考解（參考解與測試的通過紀錄在 session 的 scratchpad，不進 repo）。測試與骨架已用本機 `clang++ -std=c++11` 驗證：骨架可編譯、stub 會在第一個 assert 失敗，參考解通過全部 assert。

| 題號 | 題目 | 提示（先自己想） |
|---|---|---|
| H1 | `reverse_bits32`：32-bit 左右顛倒 | 逐 bit 搬，或 mask＋位移分段交換；先想 `0x00000001` 該變成什麼 |
| H2 | `reverse_list`：反轉單向 linked list，不可配置新節點 | 三個指標，每步先存 `next` 再改指向；空串列、單節點是邊界 |
| H3 | `swap32`、`is_little_endian`（限 8-bit byte、純大端或純小端） | 位移加遮罩；端序要讀 object representation，不能在解題函式依賴編譯器巨集 |
| H4 | `popcount32`、`is_pow2`、反射 Gray 編碼 `bin2gray`／`gray2bin` | `v & (v-1)` 清掉最低位的 1；Gray 轉二進位可把 `g` 反覆右移後逐位 XOR |

```cpp
// hw_c.cpp — 手寫題骨架（C 筆試防身）。編譯：clang++ -std=c++11 -O0 hw_c.cpp -o hw_c && ./hw_c
#include <cassert>
#include <cstdint>
#include <cstdio>

// H1：把 32-bit 的 bit 順序左右顛倒（bit0 <-> bit31、bit1 <-> bit30 ...）
uint32_t reverse_bits32(uint32_t v) {
    // TODO
    return 0;
}

// H2：反轉單向 linked list，回傳新的 head；不可配置新節點
struct Node { int val; Node* next; };
Node* reverse_list(Node* head) {
    // TODO
    return nullptr;
}

// H3：位元組順序交換（0x12345678 -> 0x78563412），以及判斷本機是否為 little-endian
uint32_t swap32(uint32_t v) {
    // TODO
    return 0;
}
bool is_little_endian() {
    // TODO（不可用 #ifdef 或編譯器內建巨集）
    return false;
}

// H4：計算 1 的個數；判斷是否為 2 的冪；Gray 碼與二進位互轉
int popcount32(uint32_t v) { /* TODO */ return -1; }
bool is_pow2(uint32_t v) { /* TODO（0 不是 2 的冪） */ return false; }
uint32_t bin2gray(uint32_t b) { /* TODO */ return 0; }
uint32_t gray2bin(uint32_t g) { /* TODO */ return 0; }

int main() {
    assert(reverse_bits32(0x00000001u) == 0x80000000u);
    assert(reverse_bits32(0xF0000000u) == 0x0000000Fu);
    assert(reverse_bits32(0xE15DC543u) == 0xC2A3BA87u);

    Node c{3, nullptr}, b{2, &c}, a{1, &b};
    Node* h = reverse_list(&a);
    assert(h == &c && h->next == &b && b.next == &a && a.next == nullptr);
    assert(reverse_list(nullptr) == nullptr);   // 空串列
    Node solo{9, nullptr};
    assert(reverse_list(&solo) == &solo);       // 單節點

    assert(swap32(0x12345678u) == 0x78563412u);
    // 測試以 Clang 的目標端序為準；解題函式不可讀這些巨集。
    assert(is_little_endian() == (__BYTE_ORDER__ == __ORDER_LITTLE_ENDIAN__));

    assert(popcount32(0u) == 0 && popcount32(0xFFFFFFFFu) == 32 && popcount32(0xF0F0F0F0u) == 16);
    assert(is_pow2(64) && !is_pow2(0) && !is_pow2(96) && is_pow2(1));
    assert(bin2gray(0u) == 0u && gray2bin(0u) == 0u);
    assert(bin2gray(2u) == 3u && gray2bin(3u) == 2u);
    assert(bin2gray(0x80000000u) == 0xC0000000u && gray2bin(0xC0000000u) == 0x80000000u);
    assert(bin2gray(0xFFFFFFFFu) == 0x80000000u && gray2bin(0x80000000u) == 0xFFFFFFFFu);
    for (uint32_t i = 0; i < 100000; ++i) assert(gray2bin(bin2gray(i)) == i);
    for (uint32_t i = 0; i + 1 < 100000; ++i) {
        uint32_t d = bin2gray(i) ^ bin2gray(i + 1);
        assert(d && !(d & (d - 1)));            // 相鄰 Gray 碼只差 1 個 bit
    }
    std::printf("all passed\n");
    return 0;
}
```

---

## 練習紀錄

（每輪結果、弱點、下一輪題目記在這裡）

### 第 1 輪（2026-12-09）

- **P-MC1**：答 A、B、C（正解 A、C）→ **半對**。
  - A 對，理由對（統計效能不需要搬真實資料）。
  - C 對，但**沒寫理由**，提醒每個選項都要有理由。
  - B 錯。理由「LT 不行測量，會有較大誤差」**前半有道理**（LT＋temporal decoupling 確實會低估 contention，見 P-MC4），但跳到了「所以一定要 cycle-accurate」，漏了中間層：AT、transaction-level 加 resource reservation、用校正過的參數。反例就是教材範例：它不是 cycle-accurate，算出的延遲卻對得上 M/D/1 解析解。
  - **弱點**：把「LT 不夠準」當成「只剩 cycle-accurate」，抽象層級只想到兩端。
  - 追問：範例 bus 是 cycle-accurate 嗎？它怎麼量到 contention？
  - 追問結果：(1) 答「不是 cycle-accurate，是 AT model，用逼近的方式」→ 結論對；但**把它叫 AT 不精確**：TLM-2.0 的 AT coding style 是用非阻塞傳輸（`nb_transport_fw/bw`）表達一筆 transaction 的多個時序點，base protocol 定義 4 個 phase（BEGIN_REQ/END_REQ/BEGIN_RESP/END_RESP），但不必逐一顯式傳送：官方範例同時有 `at_1_phase`、`at_2_phase`、`at_4_phase`（<https://github.com/accellera-official/systemc/tree/main/examples/tlm>，2026-12-10 查），其餘 phase 可由 return path（`TLM_UPDATED`／`TLM_COMPLETED`）隱含。別把常見的四相流程教成 AT 的必要條件。這個範例沒用 socket，是 transaction-level 的 resource reservation model（廣義「approximately timed」）。「逼近」也太模糊，精確說法是「每筆 transaction 算一次時間，不逐 clock 推進」。(2) 答「看 bus 忙不忙，忙就排隊，不忙就做」→ **對**；補一句關鍵：`busy_until` 是兩個 master 共用、建立在全域模擬時間上的狀態，所以彼此看得到對方的佔用，這就是 LT + temporal decoupling 會漏掉的東西。
  - **新弱點**：TLM 術語混用（AT = 某種 coding style vs 泛指近似時序）。面試官有 TLM 背景，用詞要精確。
- **P-MC2**：答 B → **選對**；理由幾乎照抄選項文字，沒有自己的話，算勉強過。補充的細節：固定間隔模式其實**每個週期都會疊**（兩個 master 同時刻到，一個等 0、一個等 4 ns，平均 6 ns），只是 queue 在下一筆到達前就清空、不會累積。精確說法是「平均到達率相同，差在到達的變異度」。Alan 要求逐項詳解，已教 Kingman 近似式 Wq ≈ ρ/(1−ρ) · (Ca²+Cs²)/2 · S（固定到達 Ca=0、Poisson Ca=1、固定服務 Cs=0）。
  - 下次提醒：理由用自己的話寫，並說出「為什麼」，不要重述選項。
- **P-MC3**：答 B，理由「M/D/1 等待 ∝ ρ/(1−ρ)，0.8→0.9 這項 4→9，非線性暴增，所以留 headroom」→ **選項和理由都對**，數字正確。但 Alan 說 M/D/1、Kingman「其實都不知道」，是照著 P-MC2 詳解套用。**教學失誤（tutor 端）**：P1、P-MC2 詳解直接用了排隊理論公式，沒先教。已補 P2「排隊理論最小工具箱」並重新教過；用 P2 確認題檢查是否真的懂。
- **P2-MC1**（P2 確認題，S = 4 ns、λ = 0.15/ns、M/D/1，問平均等待）：答 B（3 ns），過程 ρ = 0.6 → ρ/(1−ρ) = 1.5 → 變異度 ½ → 3 ns，**全對**。本機模擬（`bus_perf 13.3333 rand`）平均總延遲 7.0 ns，扣 4 ns 傳輸 = 3.0 ns，吻合。P2 的 ρ、ρ/(1−ρ)、Kingman 算是會用了；Little's law 還沒考，排進下一輪。
- **P-MC4**：答 A、C，理由「各自用 local time 呼叫 `reserve()`，`busy_until` 比對的時間不一致，看不到對方」「看不到搶 bus 就少算排隊，延遲偏樂觀」→ **全對**，兩個理由都能推出選項，而且是用 P1 範例自己推的。P-MC1 時「LT 有誤差」只知其然，這次說得出機制，算補起來。延伸（L3，未考）：若 target 用 local time 做 reservation，呼叫順序會和時間順序不一致，晚呼叫但時間較早的 transaction 會被排在後面，誤差也可能**偏悲觀**；所以 decoupling 的誤差方向取決於實作，不是保證偏樂觀。
- **P-MC6**（教了 open-loop / closed-loop 後才考）：答 B，理由用 Little's law：L ≤ 4、λ 被 bus 卡在 1/S = 0.25 筆/ns、W = 4/0.25 = 16 ns → **全對**，Little's law 會用了。本機驗證（scratchpad `closed.cpp`：N 個 slot 各自「發出 → 等回應 → 再發」，bus 每筆 4 ns，跑 1 ms）：outstanding 1／4／8 → throughput 都是 0.250 筆/ns，平均延遲 4.0／16.0／32.0 ns，W = L/λ 完全吻合。注意：題目是單一 master 4 筆；若兩個 master 各 4 筆，L = 8、W = 32 ns。
  - 教學延伸：這個範例沒有固定往返延遲，所以 outstanding = 1 就已經塞滿 bus，多開只增加延遲。真實系統有往返延遲（DRAM 約百 ns 級），outstanding 不夠會填不滿頻寬，下一題（P-L1）考用 Little's law 反推 outstanding 數。
- **P-L1**（L3，Little's law 反推 outstanding；16 GB/s、64 B、往返 200 ns）：a 答 C（50 筆），b 答 5.12 GB/s（16 筆 ÷ 200 ns = 0.08 筆/ns × 64 B）→ **全對**，單位換算正確。補充：200 ns 是**無負載**延遲，接近滿載時排隊讓 W 變大，實際要的 outstanding 比 50 多（P2 的 1/(1−ρ) 效應），所以設計會留餘量。

**第 1 輪小結（2026-12-09）**
- 會了：perf vs functional model 的差別、resource reservation（`busy_until`）、burst 與變異度、ρ／ρ/(1−ρ)／Kingman、Little's law（正向與反推）、LT + decoupling 為何誤判 contention、open vs closed-loop。
- 弱點：(1) 抽象層級只想到 LT 與 cycle-accurate 兩端（P-MC1，已補）；(2) TLM 術語混用，把一般 transaction-level model 叫成 AT；(3) 理由偶爾照抄選項（P-MC2）。
- 下一輪：先複習 2–3 題（AT 的精確定義、Kingman 三項各自對應哪種架構手段、無負載 vs 有負載延遲對 outstanding 的影響），再做 P-MC5（correlation）與口述 P-O2（messaging IP 加速講成抽象層級取捨），然後進 12/11 的記憶體階層與 cache。

### 第 2 輪（2026-12-10）

- **複習 1（AT 的精確定義）**：答 B，理由「AT 用 nb_transport 表達時序點；A 太廣、C 是 LT、D 不用每個 clock 送 phase」→ **全對**，四個選項都有排除理由，弱點 (2) 這次沒犯。小缺點：B 的理由前半照抄選項；A 只說「太廣」，沒說出 A 描述的是建模抽象層級（P1 的 resource reservation model 就符合 A 但不是 AT）。題目 B 原本寫成「加四個 phase」，2026-12-10 已改成「四個 phase 不必逐一顯式傳送」（官方範例有 `at_1_phase`／`at_2_phase`／`at_4_phase`）。
- **複習 2（Kingman 三項對應架構手段，〔複選〕A 加寬 bus／B traffic shaper／C 拆兩通道／D 固定長度 burst／E 加深 outstanding，正解 A、B、D）**：答 A、B、D → **全對**，五個選項都有理由，C（拆通道主要降 ρ）、E（outstanding 變多排隊變長）排除方向正確。缺口：E 的理由只說結果，沒用 Little's law 說機制（bus 飽和時 λ 被卡在 1/S，L 變大 → W = L/λ 變大）；E 只在 bus 未飽和、受往返延遲限制時才提高 throughput（P-L1 情境）。B 的追問：shaper 只是把等待從 bus 移到 master 端。
- **複習 3（有負載延遲對 outstanding 的影響；16 GB/s、64 B、無負載 200 ns，目標 80% 頻寬、實測延遲 300 ns；選項 A 40／B 50／C 60／D 75，正解 C）**：答 C，理由「0.2 筆/ns × 300 ns = 60」→ **全對**，λ 用目標負載（不是滿頻寬 0.25）、W 用有負載延遲（不是 200 ns），兩個陷阱都避開。誘答對照：A＝用無負載延遲、B＝P-L1 原答案、D＝滿頻寬 λ 配有負載 W。
- **P-MC5**：答 A、B、D → **選對**；理由只寫了 C（且是照抄教學原句），A、B、D 沒理由，算半對。**弱點 (3) 再犯**：複選題要每個選項一句自己的理由。
- **P-MC5-f**（追問，〔單選〕：固定 DRAM 延遲 model，sequential read 低估 25% → 參數 +25% 對上；random read 又低估 30%，原因？A 無法 model／B 調參數蓋住漏掉的機制／C 再調大／D RTL bug，正解 B）：答 B，理由「sequential 多 row hit，random 常 row miss」→ **全對**，說出了機制。補一句結論：正解是 model row buffer 狀態（open page、bank），讓延遲隨 hit/miss 變，而不是再調常數；校正要用多種 workload，單一 workload 對上可能是 overfit。
- **事實更正**：P-O2 的加速案例是 **NAND controller model**（profiling 也在它上面做），不是 msg IP。原本 timer 每 cycle `wait()`，改成一次等固定時間。已同步改 P-O2 題目、`systemc-core-quiz.md` L4-1、`tasks/progress.md`；三份履歷第 90 行待 Alan 同意再改。
- **P-O2**：Alan 先請示範，已給四段骨架示範（用他的事實，未知處留空），他尚未自己口述 → 下一輪請他自己講一遍。
- **P-O2-a**（〔複選〕timer 改一次 `wait(剩餘時間)` 後哪些情況行為會變：A 中途讀 counter／B 中途取消或重設／C 正常到期發 interrupt／D 別的 process 查剩餘時間，正解 A、B、D）：答 A、B、D → **選對**；理由又只寫了 C，A、B、D 沒寫 → 半對。**弱點 (3) 連續第二題再犯**（複選題只寫沒選的那項理由）。也沒回答「當時實作有沒有遇到 A/B」，待追問。
- **P-O2-a 追問 2（當時實作）**：Alan 答「要寫 read callback，FW 來讀時算過去幾個單位時間，所以要記住 FW 上次設定的時間」→ 就是 lazy evaluation，觀念對。待確認：這是當時真的實作，還是「應該這樣做」；以及取消／重設（B）有沒有處理。追問 1（A、B、D 理由）跳過未答。
- **B 的處理**：Alan 答「FW 寫 register → write callback 得知取消 → 把 event cancel 掉」。即 `ev.notify(delay)` 排 timed notification、取消時 `ev.cancel()`（重設就 cancel 後重新 `notify(新時間)`），和示範的 `wait(period, cancel_ev)` 等價，都對。仍待確認是否當時真的實作（(a)/(b)）。A、B、D 理由第二次跳過。
- **確認**：read callback（lazy 算 counter）與 write callback cancel event **都是當時真的實作**（Alan 答 a）→ 可以第一人稱講進 P-O2「代價／處理」段。
- P-O2 自己口述：Alan 這輪跳過（懶得打字），已提醒一次面試現場口述會卡的風險。
- **第 2 輪小結**：複習 1–3 全對；P-MC5、P-O2-a 選對但複選題只寫沒選那項的理由（弱點 (3) 連三次）；P-MC5-f 全對（row hit/miss）。新事實：加速案例是 NAND controller。
- **下一輪**：(1) 開頭先要 P-MC5 或 P-O2-a 的 A、B、D 各一句理由；(2) P-O2 用講的（可對自己講、錄音或口頭打大綱即可），四個零件：profiling 找到 timer 每 cycle 喚醒 → 一次 notify 固定時間 → read callback 用時間差算 counter → write callback cancel event；(3) 進記憶體階層與 cache。

### 2026-12-12 補充教材（網路面試情報後新增，Alan 尚未讀、尚未做題）

- 新增教學導讀 **P9**（Virtual Memory／MMU／TLB／IOMMU／IP 中斷機制）、**P10**（Pipeline、Throughput、多元件競爭）、**P11**（C 筆試防身）、**P12**（CDC、Async FIFO、Setup／Hold、FIFO 深度）；選擇題 **P-MC7–P-MC27**；口述 **P-O3–P-O6**；手寫 **H1–H4**。
- 事實查核範圍：P9–P12、P-MC7–P-MC27、P-O3–P-O6、H1–H4。選擇題答案字母不變，修正前提與理由；H3 更新測試端序判準，H4 增加獨立的編碼向量。RTL、CDC 和實體時序未驗證。
- 來源：2024 與 2026 Dcard 原帖已核對（見 P9 前面）；1111 另一職缺未核對原 JD。自編題不作為原卷引用。
- 閱讀進度以 `tasks/handoff.md` 為準；修訂教材不算 Alan 已讀或作答。
