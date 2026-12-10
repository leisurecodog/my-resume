# SoC 架構／效能建模題庫（群聯 SoC arch + Perf model 面試準備，2026-12-09 起）

依 study mode：預設為**純讀書模式**（讀教學導讀、隨時提問討論，問答釐清直接補回導讀）；切換到**測驗模式**時再做題（選擇題約 80%，每題寫一句理由並自己檢查理由推不推得出選擇；口述約 20%）。
程式碼用本機 SystemC 2.3.3、`-std=c++11` 實跑；輸出貼在範例下方。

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
1. **固定間隔的流量看不到排隊**：利用率 40% 到 100% 平均延遲都是 6 ns（兩個 master 同時到，一個等 0、一個等 4 ns）。真實流量是有 burst 的，synthetic traffic 太規律會讓 model 過度樂觀。
2. **隨機到達時延遲在飽和前就非線性上升**：80% → 12.1 ns、90% → 21.9 ns。這和排隊理論 M/D/1 的公式吻合：等待時間 Wq = ρ·S / (2(1−ρ))，S = 4 ns，ρ = 0.8 時 Wq = 8 ns，加上傳輸 4 ns 得 12 ns。架構含義：**利用率要留 headroom**，不要規劃在 100%。
3. **超過 100%（offered 133%）延遲無上限**：open-loop generator 不管回應一直發，queue 一直長。真實 master 有 outstanding 上限（closed-loop），會自己被壓慢，這時延遲由 Little's law 決定：outstanding = throughput × latency。

### P2：排隊理論最小工具箱（ρ、Little's law、1/(1−ρ)、Kingman）

面試不會要你推導，但要會**用**這四個東西估算。

**名詞**：一個 server（bus、DRAM channel、NAND die）＋前面一條 queue。
- λ（lambda）：平均到達率，每單位時間來幾筆。
- S：每筆的服務時間（佔用 server 多久）。
- **ρ = λ × S**：利用率，server 忙碌的時間比例。ρ ≥ 1 表示來得比做得快，queue 無限長。
- 記號 A/S/c：到達分佈／服務分佈／server 數。**M** = 隨機（Poisson，間隔是指數分佈），**D** = 固定。M/D/1 = 隨機到達、固定服務時間、一個 server。

**工具 1：Little's law　L = λ × W**
系統裡平均有幾筆（L）＝ 到達率（λ）× 每筆在系統裡待多久（W）。不管分佈都成立。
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

**算一次範例**：兩個 master 各每 10 ns 一筆 → λ = 0.2 筆/ns；S = 4 ns → ρ = 0.8。
Wq = 4 × ½ × 4 = 8 ns，總延遲 W = 8 + 4 = 12 ns（實跑 12.1）。Little's law：L = 0.2 × 12.1 ≈ 2.4 筆在系統裡。

**陷阱**
- 公式給的是**平均**，p99 會大很多（範例 90% 時平均 22 ns、max 158 ns）。
- 只在 ρ < 1 的穩態成立；ρ 要用**瓶頸**那個 server 的 S 算。
- 真實流量常比 Poisson 還 burst（Ca > 1），實際延遲比 M/D/1 估的更差。
- 經驗法則：延遲敏感的資源常規劃在 ρ ≈ 0.7–0.8 以下。**這不是任何標準或規範定的**，是排隊曲線的「膝蓋」加上工程習慣；實際門檻要由延遲目標反推（2026-12-09 Alan 問「八成誰規定的」後補）：
  - 例：S = 4 ns、M/D/1，要求平均總延遲 ≤ 12 ns → Wq ≤ 8 → 2ρ/(1−ρ) ≤ 8 → **ρ ≤ 0.8**；要求 ≤ 8 ns → Wq ≤ 4 → **ρ ≤ 0.67**。延遲目標越嚴、流量越 burst（Ca 越大）、看 p99 而不是平均，允許的 ρ 就越低。
  - 另一個常被混在一起的「八成」：DRAM、PCIe 的**可達效率**本來就到不了峰值（DRAM refresh、row miss、讀寫切換；PCIe 的封包標頭與流量控制）。這是硬體開銷，和排隊 headroom 是兩回事，估算時兩個要分開乘。
  - 網路查證（2026-12-09）：Kingman 式出自 Kingman 1961（[Wikipedia](https://en.wikipedia.org/wiki/Kingman%27s_formula)）；「70–80% 是膝蓋」只見於部落格／wiki 類二手資料（[John D. Cook](https://www.johndcook.com/blog/?p=1395)、[grokdevops](https://grokdatum.github.io/grokdevops-wiki/library/mental-models/system-behavior/queueing-theory)），沒有一手規範。PCIe TLP 效率：Intel AN 855 以 256 B payload、20 B 開銷算出約 92%（[Intel](https://www.intel.com/content/www/us/en/docs/programmable/683504/current/throughput-for-posted-writes.html)），Microchip 表列 128 B 約 86%、256 B 約 92%（[Microchip](https://onlinedocs.microchip.com/oxy/GUID-E54C85EF-C33B-4E1E-A006-276B04B0FF9B-en-US-12/GUID-F670E97B-3E86-4B54-9A66-270D8BB424BB.html)）。DRAM 沒找到一個公認的效率百分比，只有分項：refresh 約 1%（專利背景段）、讀寫切換約 22 ns（[HPCA 2026](https://fast.cc.gatech.edu/papers/HPCA_2026_3.pdf)）、row hit rate 依 workload 8–95%（[ISCA 99](https://pages.cs.wisc.edu/~markhill/restricted/isca99_dram.pdf)）；效率定義也因來源而異（[MOBS 2009](https://people.ece.ubc.ca/aamodt/papers/gyuan.mobs2009.pdf)：非閒置時間中資料腳位在傳輸的比例）。

### 常見陷阱
- **只看平均**：架構規格常看 p99 或 max latency（例如 QoS、即時性要求）。
- **沒有 warm-up**：開頭 queue 是空的，統計要扣掉暖機期。
- **LT + temporal decoupling 低估 contention**：每個 initiator 在自己的 quantum 裡往前跑，看不到別人在同一時段也在用 bus，結果偏樂觀。效能模型常用 AT，或像範例這樣用 resource reservation（`busy_until`）在全域時間上排隊。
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
| **Write Hit** | **Write-Through（寫穿）** | 同時寫入 cache 與下一層記憶體 | 實作簡單、無 dirty bit、下一層永遠最新；但每次寫都吃 bus/DRAM 頻寬（常加 write buffer 吸收短突發） |
| **Write Hit** | **Write-Back（回寫）** | 只寫 cache 並標 `Dirty = 1`，等這條 line 被替換（evict）或 flush 時才整條寫回 | 同條 line 反覆改寫只消耗一次下一層寫頻寬；但需要 dirty bit，且多 master／DMA 要處理一致性 |
| **Write Miss** | **Write-Allocate（寫配置）** | 先從下一層把整條 64 B line 讀進 cache（稱 **RFO, Read-For-Ownership**），再改寫其中 bytes | 常配 **Write-Back**，適合寫完很快又會再讀寫同條 line 的場景 |
| **Write Miss** | **No-Write-Allocate（寫不配置）** | 直接寫往下一層，不把該 line 拉進 cache | 常配 **Write-Through**，避免只寫一次的資料把 cache 裡熱門資料擠掉 |

**常見頻寬陷阱（RFO 白讀）**：如果程式要**整條覆寫**大塊記憶體（例如 `memset`、streaming write buffer），Write-Back + Write-Allocate 仍會先發一次 64 B 的 DRAM 讀（RFO）把舊內容載進來、接著馬上整條蓋掉，**平白浪費一半 DRAM 頻寬**。架構解法：write-combining buffer（湊滿整條 64 B 直接寫出）、non-temporal store（bypass cache），或整條 cache line 清零指令（如 Arm `DC ZVA`）。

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
1. **TX（CPU 寫好資料／descriptor → 通知 DMA 搬走）**：CPU 寫完的資料可能還停在 CPU D-cache 的 dirty line，DRAM 裡還是舊值 → 啟動 DMA 前，FW 必須對該記憶體區間做 **Cache Clean（Flush）** 把 dirty line 逼回 DRAM（或者乾脆把 descriptor 放在 non-cacheable 區域／TCM 緊耦合 SRAM）。
2. **RX（DMA 搬完資料到 DRAM → 發中斷叫 CPU 讀）**：CPU D-cache 裡可能還留著同一位址的舊資料（甚至 DMA 進行中因 CPU speculative prefetch 被拉進 cache）→ FW 收到完成中斷後、讀 buffer 之前必須做 **Cache Invalidate**。
   - **隱藏坑（Cache line alignment）**：Invalidate 是整條 64 B line 一起作廢。如果 DMA buffer 的頭尾沒有對齊 64 B，跟旁邊別的變數共用同一條 cache line，Invalidate 會把旁邊變數尚未寫回 DRAM 的 dirty 修改一起洗掉，變成極難抓的隨機資料損毀。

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
     - 1 TB（2⁴⁰ B）÷ 4 KB 映射粒度（2¹² B）= **2²⁸ ≈ 2.68 億（256M）個 mapping entries**。
     - 每個 entry 存實體位址約需 **4 B**（2³² 個 4 KB page 足以定址 16 TB）。
     - `256M × 4 B = 1 GB`。容量翻倍（2 TB、4 TB），完整 L2P 表就跟著翻倍。
2. **當 Write Buffer（資料快取）與 PLP（Power Loss Protection）**：
   - Host 寫進來的資料先收進 DRAM，可以：(a) 湊滿整個 NAND page / 跨多 channel 與 plane 的 superpage 再一次平行寫入；(b) 吸收對同一個 LBA 的短時間重複覆寫，減少真正寫進 NAND 的量（降低 Write Amplification, WAF）。
   - **Enterprise vs Consumer 差別**：企業級 SSD 在 PCB 上裝有大電容做 **PLP（斷電保護）**，突然拔電時殘餘電力夠把 DRAM 裡「已回覆 Host 完成（committed）、但尚未落盤」的 dirty data 與 L2P 更新刷進 NAND；消費級 SSD 沒有 PLP 電容，必須靠 Flush / FUA（Force Unit Access）指令與 FTL journal 控制斷電後的一致性，不能無限制把未落盤資料堆在揮發性 RAM 裡。

#### 3. DRAM-less SSD 為什麼痛：「Double NAND Read」問題
省掉外掛 DRAM 可以壓低 BOM 成本、縮小板面積（例如 M.2 2230）、降低待機功耗；但代價是 1 GB 的完整 L2P 表放不下片上 SRAM，只能存在 **NAND Flash** 裡，片上 SRAM 只放得下幾 MB 的熱區 L2P cache。

當 Host 發起大範圍 **4 KB 隨機讀**、在 SRAM 查不到 L2P（cache miss）時：
1. Controller 必須先發**第 1 次 NAND 讀取**，把該 LBA 所屬的 L2P 映射頁從 NAND 讀出來；
2. 查出真正的 PBA 後，再發**第 2 次 NAND 讀取**，才拿到真正的用戶資料。

這就是 **Double Read（雙重讀取）** 問題（出處：LearnedFTL, <https://arxiv.org/pdf/2303.13226>）：一次隨機讀變成兩次 NAND 讀取，讀取延遲幾乎翻倍、隨機讀 IOPS 腰斬。

#### 4. NVMe HMB（Host Memory Buffer）機制與 AMAT 估算
**規格機制**（NVMe Base Specification rev 1.2 引入，Feature Identifier `0Dh`）：
1. **宣告需求**：初始化時 Host 發 `Identify Controller`，讀出 SSD 支援的建議容量 `HMPRE`（Preferred Size）與最小容量 `HMMIN`（Minimum Size）。
2. **分配與描述清單**：Host OS 從主機系統 RAM 撥出多塊（不必實體連續的）記憶體頁，填成一張 **Host Memory Descriptor List**（記每塊的實體基底位址與長度）。Linux NVMe driver（`drivers/nvme/host/pci.c`）的模組參數 `max_host_mem_size_mb` 預設上限為 **128 MiB**，市面消費級 SSD 常見實際配置 16–64 MB。
3. **啟用與運作**：Host 下 `Set Features`（opcode `09h`，Feature ID `0Dh`），帶入總大小 `HSIZE` 與清單位址 `HMDLLA`/`HMDLUA`。啟用後，SSD Controller 直接用 **PCIe Bus Master DMA** 去讀寫這塊主機 RAM，每筆 L2P 查詢都不用 Host CPU 介入；在 Host 正式發指令停用前，Host 保證不去動這塊記憶體。

**用 P3 的 AMAT 算一次：隔著 PCIe 借 RAM 為什麼還是划算？**
以下用數量級示意參數估算「查 L2P 表」這一步的平均耗時（**註：以下為展示階層數量級的模型假設參數**，實際數值依 PCIe 代數/省電態、NAND 世代與 workload 而異）：
- 假設 `T_SRAM = 0.01 µs`（10 ns）、`T_HMB = 1 µs`（PCIe DMA 往返主機 RAM）、`T_NAND = 50 µs`（單次 NAND 讀取），且大範圍隨機讀使片上 SRAM miss rate = `80%`。
- **沒有 HMB**：查表平均耗時 = `0.01 + 0.80 × 50 ≈ 40.0 µs`；加上最後必做的一次讀資料 `50 µs`，總讀取約 **90.0 µs**。
- **有 64 MB HMB**（可放 `64 MB ÷ 4 B = 16M` 筆 entry，覆蓋約 **64 GB** 邏輯範圍；假設 SRAM miss 的 80% 裡有 90% 落在 HMB 熱區，即 `MR_HMB_local = 10%`）：
  - HMB 層平均耗時 = `1 + 0.10 × 50 = 6.0 µs`
  - 查表平均耗時 = `0.01 + 0.80 × 6.0 = 4.81 µs`；加上讀資料 `50 µs`，總讀取降到約 **54.8 µs**。

**核心直覺**：走 PCIe 讀主機 RAM（~1 µs）雖然比板載 DRAM（~0.05–0.1 µs）慢了十幾倍，但比去 NAND 讀表（~50 µs）快了幾十倍，拿來擋在 SRAM 與 NAND 中間當 L2 L2P cache 依然非常划算。

#### 5. HMB 的三個架構陷阱 ＋ UFS 3.1 HPB 對照
1. **為什麼 HMB 主要放 L2P read cache，通常不拿來當 uncommitted user write buffer？**
   - 因為 HMB 住在**主機** DRAM 裡：一旦主機斷電、OS kernel panic 或 PCIe reset，主機 RAM 內容立刻歸零，SSD 端就算有電容也保不住主機記憶體；另外 Host 記憶體吃緊時也可發 `Set Features` 要求收回 HMB。
   - 若放「已回 Host 寫完但還沒寫進 NAND 的用戶資料」，出事就直接丟資料；若放 **L2P read cache**，NAND 裡原本就有持久化的 L2P 底本與 journal，HMB 內容丟了也不傷資料完整性，頂多退回從 NAND 重載。
2. **PCIe 小封包開銷與低功耗喚醒**：
   - 查一筆或一小段 L2P 只搬幾十 bytes，封包標頭（TLP header）佔比遠高於 4 KB 資料傳輸（回呼 P2 的 PCIe TLP 效率），高 IOPS 下會額外佔用 PCIe 頻寬與 controller DMA outstanding slots。
   - 若筆電平台開啟 PCIe L1 / L1.2 低功耗省電狀態，喚醒 link 的時間會讓原本 ~1 µs 的 HMB 查詢暴增到數十 µs 級。
3. **Working set 超過 HMB 容量時的 thrashing**：
   - 1 TB 全盤需要 1 GB L2P，64 MB HMB 只能涵蓋 64 GB（6.25%）。若 workload 是全盤均勻隨機讀，HMB hit rate 掉到只剩個位數，不但擋不住 double read，還白白多跑一趟 PCIe DMA 查 miss 與寫回替換（cache thrashing）。這也是企業級 SSD 與高隨機負載仍堅持放足量板載 DRAM 的主因。
4. **順手對照 UFS 3.1 HPB（Host Performance Booster，JESD220-3A）**：
   - 手機／嵌入式常用的 UFS 一樣多為 DRAM-less，同樣靠借主機 RAM 快取 L2P 解 double read，但因為介面不同，**主控權剛好相反**：
     - **NVMe HMB（Device-driven）**：Host 只借出一塊 DMA 區域，由 **SSD controller 自己透過 PCIe Bus Master DMA** 維護與查詢 L2P cache，Host 讀資料仍發普通 NVMe Read。
     - **UFS 3.1 HPB（Host-assisted）**：UFS 介面不讓裝置自由 DMA 去掃主機 RAM，改由 **Host driver 先在手機 RAM 查好該 LBA 的實體位址提示（physical hint）**，塞進專用的 **`HPB READ`** 指令裡一起送給 UFS controller，讓 controller 直接跳過查表去讀 NAND（映射表失效／更新則透過 `HPB READ/WRITE BUFFER` 同步）。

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
- B. 固定間隔的到達不會疊在一起，queue 長不起來；隨機到達會出現 burst，未飽和也會排隊
- C. 兩種模式的 bus 頻寬不同
- D. SystemC 對兩個 process 的排程順序不同

<details><summary>答案</summary>

**B。** 理由要點：平均流量相同，差的是到達的變異度（burstiness）。排隊延遲由變異度和利用率一起決定。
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

**A、C。** 理由要點：temporal decoupling 讓 initiator 不同步到全域時間，所以「同時」搶 bus 的事件不會被看見。B 錯：LT 通常比 AT 快，這正是它的用途。
</details>

**P-MC5〔複選〕** 效能模型的校正（correlation）合理做法有哪些？
- A. 用同一份 workload 跑 RTL simulation 或 silicon，再和 model 比 latency、bandwidth
- B. 誤差大時，調參數或補上 model 漏掉的機制（如 DRAM refresh、arbitration 策略）
- C. model 跑得出數字就可以拿來做決策，不必校正
- D. 事先訂好誤差目標（例如 ±10%），並記錄 model 在哪些情境下可信

<details><summary>答案</summary>

**A、B、D。** 理由要點：沒校正的 model 只能看相對趨勢，不能拿絕對數字做 spec。早期沒有 RTL 時可以先對上一代晶片的 silicon 數據。
</details>

**P-MC6〔單選〕** 範例的 generator 是 open-loop（不等回應就發）。如果換成最多 4 筆 outstanding 的 closed-loop master，在 offered load 超過 bus 頻寬時會怎樣？
- A. 延遲一樣無上限增加
- B. master 被壓慢，throughput 卡在 bus 上限，延遲穩定在由 outstanding 數決定的值（Little's law）
- C. 和 open-loop 完全一樣
- D. 延遲變成 0

<details><summary>答案</summary>

**B。** 理由要點：Little's law L = λ·W。L 最多 4（outstanding 上限），λ 被 bus 限在最大 throughput，所以 W = L/λ 有上限。這也是為什麼要 model master 的 outstanding 能力：open-loop 會誇大延遲，closed-loop 才反映真實系統被 back-pressure 壓慢。
</details>

---

## 口述題（約 20%）

**P-O1〔口述〕** 主管問：「新一代 enterprise SSD 要跑滿 PCIe Gen5 x4，你會怎麼用 SystemC 決定 NAND channel 數和每 channel 的 die 數？」請講：要哪些輸入參數、model 哪些資源、跑哪些 workload、看哪些輸出、怎麼校正。

**P-O2〔口述〕** 把你的 NAND controller model 模擬加速（per-cycle `wait()` 等 timer 改成等固定時間；2026-12-10 Alan 更正：不是 msg IP）講成一個「抽象層級取捨」的架構故事：犧牲了什麼精度、換到多少速度、怎麼確認還能用來做效能分析。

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
