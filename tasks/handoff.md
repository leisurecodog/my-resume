# Handoff

## Current state
- 針對聯發科 SystemC/TLM Modeling Engineer (VDK) 備戰，學習順序見 `mediatek/prep-notes.md`。
- 複習進度：2026-10-21 起題庫分 L1–L4 難度（見 Next steps）；已整理 C++11/14 題庫於 `study/cpp11-14-quiz.md`（15 題觀念/陷阱題 + 2 題白板手寫題，附折疊答案）；下一步配合 `tasks/learning-plan.md`「第 1 項：C++11/14 最小練習」做 4 步動手練習；TLM-2.0 LT、Quantum、DMI 複習進行中。
- 使用者已回答缺口問題，結論在 `progress.md`，並已寫進 `mediatek/prep-notes.md` 第三部分（缺口表）與第四部分（學習方向與建議）。
- 已完成：四份履歷的 AMBA 措辭改為整合與 spec 閱讀層級（見 `progress.md`）；`prep-notes.md` 第三部分 CI/CD 說法已改為「個人專案自己架過 CI，工作上沒用過」。

- **2026-12-10 起的學習模式（Alan 要求修改）**：
  - `CLAUDE.md` Study mode 改為雙模式可切換，**預設為「純讀書模式（Reading mode）」**：直接講解主題與回答 Alan 的提問，**不做**開頭複習題、**不出**選擇／口述／手寫題、不卡提示階梯、不要求寫理由；問答釐清補回 `study/`。
  - 說「切到測驗模式／考我／出題」才切換到原本的**測驗模式（Quiz mode）**（沿用 2026-11-09 的 80/20 規則）；說「切回讀書模式／純讀書」隨時切回。
- **2026-11-09 起的題型（測驗模式用）**（Alan 自己選的，記在記憶 `quiz-multiple-choice.md`）：
  - 約 80% 是選擇題，可以複選，每題附一句理由，並由他自己檢查「理由推不推得出選擇」。
  - 約 20% 是口述和手寫。
  - 三份題庫已經照這個比例改好，題號沿用原本的，子題寫成 `Q11-a` 這種格式。

## Files touched
- 2026-12-10（學習模式雙模式＋P3/P4 教學導讀）：
  - `CLAUDE.md`：Study mode 改為 Reading mode（純讀書模式，預設）與 Quiz mode（測驗模式，切換啟用）雙模式。
  - `study/soc-perf-model-quiz.md`：更新檔頭學習模式說明，新增教學導讀 P3（記憶體階層與 Cache，含本機 `g++ -std=c++11` 實跑的 conflict miss 範例）與 P4（SSD 記憶體階層：SRAM / DRAM / NVMe HMB / UFS 3.1 HPB）。
  - `tasks/progress.md`、`tasks/handoff.md`。
- 2026-11-18（VDK 職缺減為一份）：
  - 刪除 `JD/SystemC_TLM Modeling Engineer (VDK Virtual Platform) - 2｜聯發科技｜新竹縣－104 人力銀行.pdf`（104 93a5b 已下架）。保留 `SystemC_TLM Modeling Engineer (VDK Virtual Platform)｜…pdf`（896h2，2 年以上、1–2 人）。
  - `JD/fit-ranking.md`：#2 標為已下架、編號不重排；檔頭加註、截斷註記、逐項說明 A 級、缺口表 CI/CD 次數、投遞順序、補強影響同步。
  - `tasks/learning-plan.md` 第 2、12 項的「VDK 兩份」改為單一 VDK。
  - `tasks/progress.md`、`tasks/handoff.md`。
  - **已改** `mediatek/resume-mediatek-vdk.tex`（同日稍後）：使用者確認「SystemVerilog 只讀過 DV testbench 程式碼」、「ACE 只知道是 coherence」，故兩者都不寫進履歷。改動見 `progress.md` 2026-11-18；PDF 重新編譯為 1 頁。
- 2026-11-17（群聯板橋客製履歷）：
  - 新增 `phison/resume-phison-banqiao.tex` 與編譯好的 PDF（1 頁）。從 `base/resume.tex` 複製後只改 Summary、Chief Engineer 第一條、Skills；經歷其餘 bullet 未動。第二輪潤稿把 Summary 與全部 bullet 順過一次，Skills 移除 Waveform Parsing、Simulation Speed Tuning。
  - `CLAUDE.md` Layout 的 per-employer 清單加入 `phison/`。
  - `tasks/progress.md`、`tasks/handoff.md`。
  - 台南 FW 還沒做版本；若要做，`credo/resume-credo-fw.tex` 比 `base` 更適合當起點（C/C++、HW/FW boundary、virtual platform bring-up），但要先確認群聯台南韌體 JD 的條件。
- 2026-11-09（題型改成 80% 選擇題）：
  - `study/tlm-quiz.md`、`study/systemc-core-quiz.md`、`study/cpp11-14-quiz.md`：深入題改成選擇題子題，加了「作答規則」，標上〔口述〕／〔手寫〕／〔選做〕，C1 加 10 分鐘版骨架與測試，Q20 改成手寫 `my_make_unique`，每份檔尾加「選擇題化驗證紀錄（2026-11-09）」。
  - `CLAUDE.md`：Study mode 第 2、4 條，Layout 的 `study/` 一行。
  - `tasks/progress.md`、`tasks/handoff.md`、`tasks/learning-plan.md`、`tasks/lesson.md`。
  - 還沒 commit。
- **下次 session 的流程**：
  1. 先做複習輪，複習題直接用新的選擇題子題：C++ L1-1-d（`auto` 與 const）、L1-3-d（SSO）、L1-4-b（null vs dangling）。請他每題寫一句理由，自己先對一次。
  2. 接著做手寫輪替第 1 題 L2-4：請他貼稿，review 時問頂部四個 `static_assert` 為什麼不用寫就會過。
  3. 再做 MC35、MC37、MC39、Q16（現在是選擇題 Q16-a～c）、Q17（口述）。
- 2026-11-09（第二次複習輪）：`study/cpp11-14-quiz.md`（新增「第二次複習輪（2026-11-09）」）、`tasks/progress.md`、`tasks/handoff.md`。**下次仍從 L2-4 開始**：先抽問兩題（`const int* const p; auto q = p;`、`auto b = cr`；短字串 SSO move 位址不同），再請他貼 L2-4 稿，review 時問頂部四個 `static_assert` 為什麼不用寫就會過；之後考 MC35、MC37、MC39、Q16、Q17。他的結論與理由常互相矛盾，請他寫完理由後自己對一次。
- 2026-11-05（複習輪）：`study/cpp11-14-quiz.md`（「口頭練習紀錄」新增「複習輪（2026-11-05）」）、`tasks/progress.md`、`tasks/handoff.md`。下一個 session 開頭再抽問：頂層 vs 底層 const、`auto` 剝 `&`、SSO move 位址、null vs dangling；G1、G2、G3 已教並口頭考過一輪（細節在題庫「複習輪」段）。**下次從 L2-4 開始**（`study/cpp11-14-quiz.md` 約第 1814 行）：先複習 G1–G3 弱點（`this` 捕獲的 const 語意、`weak_ptr::lock()` 設計理由、宣告 move ctor 後 move assignment 不再生成），再問他 L2-4 做到哪、有沒有卡住；他貼稿後 review，不先給解，並問頂部四個 `static_assert` 為什麼不用寫就會通過。之後考 MC35、MC37、MC39、Q16、Q17。每題請他多寫一句理由。
- 2026-11-05（題庫擴充 + 教學導讀）：`study/cpp11-14-quiz.md`、`study/systemc-core-quiz.md`、`study/tlm-quiz.md`（細節見 `progress.md` Done 2026-11-05）、`CLAUDE.md`（study/ 一行）、`tasks/progress.md`、`tasks/handoff.md`、`tasks/lesson.md`。未 commit。
- 2026-11-05（study mode 規則）：`CLAUDE.md`「Study mode」段改為：每次開始先複習上次內容（回顧＋2–3 題弱點複習題）；預設 Alan 不會，先教再考，他說會才直接考。`tasks/progress.md`、`tasks/handoff.md`。
- 2026-11-03（題庫事實修正）：`study/cpp11-14-quiz.md`、`study/tlm-quiz.md`、`study/systemc-core-quiz.md`（修正內容與實測在各檔尾「事實修正（2026-11-03）」）、`tasks/progress.md`、`tasks/handoff.md`、`tasks/lesson.md`。
- 2026-11-03（口頭演練）：`study/cpp11-14-quiz.md`（新增「口頭練習紀錄」段，在 MC 驗證紀錄之後）、`tasks/progress.md`、`tasks/handoff.md`。
- 2026-10-21（AT 選擇題）：`study/tlm-quiz.md`（新增 MC23–MC36、更新驗證紀錄與「下一輪可以加考」）、`tasks/progress.md`、`tasks/handoff.md`、`tasks/lesson.md`。
- 2026-10-21（TLM 選擇題）：`study/tlm-quiz.md`（新增 MC1–MC22，放在 Q1 之前）、`CLAUDE.md`（study/ 一行）、`tasks/progress.md`、`tasks/handoff.md`、`tasks/lesson.md`。
- 2026-10-21（SystemC 選擇題）：`study/systemc-core-quiz.md`（新增 MC1–MC23）、`CLAUDE.md`（study/ 一行）、`tasks/progress.md`、`tasks/handoff.md`、`tasks/lesson.md`。
- 2026-10-21（選擇題）：`study/cpp11-14-quiz.md`（新增 MC1–MC25，放在問答題之前）、`tasks/progress.md`、`tasks/handoff.md`、`tasks/task.md`。
- 2026-10-21（難度分級題庫）：`study/cpp11-14-quiz.md`（新增第零模組 L1–L2、舊題補級別標籤、難度分級說明、驗證紀錄）；新增 `study/systemc-core-quiz.md`；`CLAUDE.md`（study/ 一行）、`tasks/task.md`、`tasks/progress.md`、`tasks/handoff.md`、`tasks/lesson.md`。
- 2026-10-21：新增 `study/cpp11-14-quiz.md`（C++11/C++14 核心考題與參考答案）；派發 3 位 subagent 審查並依 ISO C++11/14 標準條文修正 2 處事實失準與多處觀念細節；更新 `tasks/task.md`、`tasks/progress.md`、`tasks/handoff.md`、`tasks/lesson.md`、`CLAUDE.md`。
- 2026-10-20：`tasks/progress.md`、`tasks/handoff.md`（記錄 TLM-2.0 LT/quantum/DMI 口試結果）；新增 `study/tlm-quiz.md`（新資料夾 `study/` 放跨公司的複習材料）（5 題題目、可展開參考答案、上次弱點、下一輪加考題）；`CLAUDE.md` Layout 加一行。之後對照 SystemC 2.3.3 原始碼核對 Q4、Q6–Q8 並修正（`study/tlm-quiz.md` 文末有核對紀錄），`tasks/lesson.md` 加一條。
- 2026-10-20：`tasks/learning-plan.md`（第 1 項表格欄位更新，新增「第 1 項：C++11/14 最小練習」小節）、`tasks/progress.md`、`tasks/handoff.md`。
- 2026-10-20：`JD/fit-ranking.md`（全面重評、重新編號、截斷註記更正）、`mediatek/prep-notes.md`（定位段分數）、`tasks/learning-plan.md`（新增第 13 項 computer architecture 與 ACE/CHI）、`tasks/progress.md`、`tasks/lesson.md`。
- `tasks/learning-plan.md`（新增第 10–12 項）、`tasks/progress.md`（新增待辦：向 HR 確認技術面形式）
- `tasks/learning-plan.md`（新增）、`mediatek/prep-notes.md`（第 7–9 項移出）、`CLAUDE.md`（Layout 兩處）
- `mediatek/prep-notes.md` 第四部分學習優先順序（新增 AI/NPU、記憶體系統、RTL 三項與缺口統計）
- `JD/fit-ranking.md`（新增：15 份 JD 評分、投遞順序、補強影響）、`mediatek/prep-notes.md` 定位段、`CLAUDE.md` JD 說明一行
- `credo/resume-credo.tex`、`credo/resume-credo-fw.tex`（只改 AMBA 措辭，未加 simulation speed bullet）
- `mediatek/prep-notes.md`（缺口表更新、新增第四部分）
- `tasks/lesson.md`
- `CLAUDE.md`（Build / Layout 路徑改為 `base/`、`misc/`）
- `tasks/progress.md`、`tasks/handoff.md`
- `base/resume.tex`（加同一條 bullet）與重新編譯的 `base/resume.pdf`
- `mediatek/resume-mediatek-vdk.tex`（加一條 bullet）與重新編譯的 `mediatek/resume-mediatek-vdk.pdf`

## Next steps
- **2026-12-10 晚（純讀書模式進行中）**：已於 `study/soc-perf-model-quiz.md` 補上 **P3（記憶體階層與 Cache）** 與 **P4（SSD 記憶體階層：DRAM、DRAM-less HMB、UFS HPB）** 教學導讀並輸出給 Alan。目前在**純讀書模式**，等他針對 P3／P4 提問（問答釐清直接補回導讀）；若他說「繼續」且無問題，進下一主題 **12/12 Bus traffic、頻寬估算、Little's law 與 AXI outstanding**。第 2 輪留下的測驗待補項（P-MC5 / P-O2-a 複選理由、P-O2 口述）先擱置，等他主動切回測驗模式時再做。
- **2026-12-10 perf model 第 2 輪已做完**（紀錄在 `study/soc-perf-model-quiz.md`「第 2 輪」）。下一輪見該段「下一輪」。三份履歷（`base/`、`mediatek/`、`phison/`）第 90 行已改成 "Profiled the NAND Flash Controller model"（Alan 同意，2026-12-10），**但 PDF 尚未重編**：本機目前找不到 pdflatex／latexmk（TeX Live 似乎不在了），PDF 仍是舊文字。裝回 TeX 後重編並確認 1 頁；`phison/` 的 PDF 檔名是 `resume-phison.pdf`（與 .tex 不同名）。弱點：複選題只寫沒選那項的理由；口述題被跳過一次（已提醒風險一次）。
- **群聯 SoC 架構 8100 面試**（2026-12-09 收到邀約）：見 `phison/prep-soc-arch-8100.md`。竹南實體 2 小時，團隊是 SoC arch + Perf model；已回 HR 12/18、12/28、12/29，等確認；9 天計畫寫在 prep 檔尾。12/9 已做 C++ 暖身複習（R1–R3 全對，記在 cpp 題庫）並開始 `study/soc-perf-model-quiz.md` P1 教學；第 1 輪已做完 P1、P2、P-MC1–4、P-MC6、P-L1（結果與下一輪計畫在該檔「第 1 輪小結」）。下一步：複習 2–3 題 → P-MC5 → 口述 P-O2 → 12/11 記憶體階層與 cache。Alan 同時要自己寫投影片大綱。依檔內順序：專案投影片 → SystemC 效能建模 → cache/記憶體階層 → bus traffic 估算 → 功耗建模 → SSD 架構 → 筆試補強。新主題照 study mode 先教再考。
- 朋友內推 MTK：履歷用 `mediatek/resume-mediatek-vdk.tex` 編出的 PDF，職缺只報 #1（896h2，2 年以上）、#4（8dfg1）、#5（91k46），#8（8gwrv）可選。#10、#12 不要用同一份投。注意 104 頁面寫「公司網站與 104 擇一投遞，勿重複傳送」，先問朋友是走內部推薦系統（本人還要上 careers.mediatek.com 補登）還是直接轉給 hiring manager，避免重複投遞拖慢審閱。
- 履歷已於 2026-11-18 微調完（`mediatek/resume-mediatek-vdk.tex`，1 頁）。**不要**再加：SystemVerilog（只讀過 DV testbench 程式碼）、ACE（只知道是 coherence）、AT、cycle-accurate、工作上的 CI/CD、AI/NPU。**CHI 保留**：使用者讀的是 Arm CI-700 的 spec（CHI-based interconnect），屬「有點讀過」，口頭可以講交易流程但沒實作過 interconnect model；刻意不把 `CI-700` 寫進履歷（空間不足，且含糊的「熟悉」反而被抓）。被問時的標準答法：讀過 CI-700 spec、抓得到 CHI 交易流程，但沒有實作 interconnect model。目前同一份可投 #1／#4／#5；#8 偏弱（只有碩論的 PyTorch/CNN 可講）；#10、#12 不要用同一份投。下一步：等朋友回覆內推管道，必要時把履歷轉成 PDF 檔名 `Feng-An_Hsieh_Resume_MediaTek_ESL.pdf`。
- 群聯板橋版履歷已完成（`phison/resume-phison-banqiao.tex`）。竹南是同一份 JD，可直接沿用；板橋通勤扣分（竹北→板橋）。台南 FW 若要投，從 `credo/resume-credo-fw.tex` 起另做一份，先確認「韌體工程師03(台南)」的完整條件。
- 題型照 80/20 執行。這個比例指的是**練習時間**，不是題數：選擇題約 290 題，口述加手寫只有 13 題，但每題要 5 到 10 分鐘，所以每次 session 要排一段口述或手寫，不要整節都做選擇題。
- 口述／手寫連續被跳過時，提醒他一次白板題會卡住的風險，不要默默把它拿掉。
- 若 HR 確認技術面試有手寫題，就提高手寫比例，把 E1／E2／EX-1／EX-2 排回輪替，並告訴他。
- 之後新增題目時，L1–L3 預設寫成選擇題，用同一套子題格式（〔單選〕／〔複選〕、理由行、理由要點）。面試情境題寫成〔口述〕。
- 2026-11-05 新增內容尚未被使用者做過。依 study mode 先複習上次弱點，再從各檔「教學導讀」教起：C++ G1–G12、SystemC T1–T11、TLM T1–T11。手寫題（cpp E1/E2、SystemC EX-1/EX-2、TLM E1/E2）使用者自己寫完貼來 review 才給參考解；參考解在 scratchpad（可能已消失，需要時重寫）。各檔「下一輪可以加考」已更新。
- 題庫擴充清單（2026-11-03 四份缺口審查，尚未動手，等使用者決定順序與格式：折疊答案或只給題目骨架）。建議順序：新增 `study/c-bitops-quiz.md`（struct padding / endianness / mask 操作 / 手寫，約 30 題，g++ 可全驗證）→ SystemC 核心補 `sc_port`/`sc_export`、自訂 primitive channel、elaboration 回呼、`sc_clock`/`SC_CTHREAD`、process control、`sc_fifo` nb 介面、`sc_report`，並補 L3 找 bug 與 L4 設計取捨 → TLM 補 interrupt+register 整合、byte enable / streaming width、memory manager、`b_transport` 內 `wait`、AT 口述、L4 MC，Q1–Q8 補層級標籤 → C++ 補 variadic/SFINAE/CRTP、vtable/slicing、容器迭代器失效、並行（C++11）、placement new、手寫題對應學習計畫第 1 項步驟 3、4。之後依序：`vdk-debug-scenario`（本機沒裝 gdb / valgrind）、`bus-perf-quiz`、`arch-memory-quiz`、`cosim-fixedpoint-quiz`、`ai-npu-workload-quiz`、`rtl-verilog-quiz`（要先裝 iverilog）。CI、效能 sign-off、simulation speed 案例、CModel vs RTL 經驗只能口述，不做題庫。
- 2026-11-03 接續：C++ 口頭演練停在 lambda 之後。下一輪從 lambda `[=]`/`this`、`shared_ptr` 循環參考（L2-3）、L2-4 Rule of Zero 開始；弱點見 `study/cpp11-14-quiz.md`「口頭練習紀錄」。使用者答題傾向只給結果，請他一句話寫理由。
- 新題庫：先做 `study/cpp11-14-quiz.md` 選擇題 MC1–MC25（可自己手打程式碼驗證），再做第零模組 L1→L2，L2-4（Rule of Zero）自己寫完貼來 review，不要先給解。接著 `study/systemc-core-quiz.md` 先做選擇題 MC1–MC23，再由問答題 L1 往 L4。使用者做完後再補 TLM-2.0 的 L1–L2（入門與 AT 細節），並把口試結果記回各檔的「上次的弱點」。
- `study/tlm-quiz.md` 先做選擇題 MC1–MC36（MC23 起是 AT 專題）（可自己手打程式碼驗證），再做口述題 Q1–Q8。
- TLM-2.0 口試已做一輪（結果在 `progress.md` Done 2026-10-20）。下次複習要練「元件、事件、軟體看到的現象」三段式具體情境（例如 DMA+CPU contention、boot remap、debugger watchpoint、DMA 完成 interrupt 延遲），以及 30 秒講完 `b_transport` 完整路徑。`study/tlm-quiz.md` 已補 Q6–Q8（`transport_dbg`、socket binding、payload 進階），尚未口試。Q7 第 4 小題要使用者用自己 msg IP 接 bus 的實際細節回答，不要替使用者編。可以再口試一輪，重點放 Q6–Q8 與 AT 細節（`tlm_sync_enum`、fw/bw 各走哪些 phase）。
- C++：利用 `study/cpp11-14-quiz.md` 口頭與白板自測，並依 `tasks/learning-plan.md`「第 1 項：C++11/14 最小練習」做 4 步練習（Buffer rule of five → unique_ptr → lambda → 小 TLM initiator/target），第 4 步可與 TLM-2.0 複習合併。
- 新排名（`JD/fit-ranking.md`，編號已重排）：#1 VDK 92（原 #2「VDK - 2」已於 2026-11-18 下架，編號保留為空號）、#3 耐能 Co-Sim 71、#4 Performance 70、#5 Designer 68、#6 耐能 C-Model 67、#7 群聯竹南 66、#8 AI 處理器 62。使用者對 Performance 與 AI 處理器有興趣，建議跟 VDK 一起投；尚未做這兩份的客製履歷（可放 `mediatek/`），使用者要求才動。
- 被截斷、投遞前須到 104 看完整條件的 JD：6G/5G、群聯兩份、耐能三份、晶心、Designer、記憶體系統。其餘六份條件區完整。
- `tasks/learning-plan.md` 的職缺名稱對照仍有效（用名稱而非編號），不需改。
- 學習順序以 `tasks/learning-plan.md` 為準；第 1–6 項的細項仍在 `mediatek/prep-notes.md`，改動時兩邊對照。
- `JD/fit-ranking.md` 缺口表的「補法」是準備方向，不是履歷可寫的經驗；做完小專案後再回頭改分數與缺口。
- 評分只依 PDF 可見文字；多份 JD 在「顯示全部」處被截斷（01、06、07、09、10、11、14、15），投遞前到 104 看完整條件再校正分數。
- 若使用者有個人專案的 CI，可考慮在履歷補一行（先確認專案名稱與工具）。
- Bullet 已加入 MediaTek 版（無數字）。若找回加速倍數再補。
- 面試準備：為何變快（context switch / scheduler 事件變少）、精度取捨、如何確認功能一致。
- 文件只限 msg IP，履歷不要寫成平台層文件。

## Gotchas
- 檢查題庫 `<details>` 平衡時要先去掉行內程式碼與 code fence（cpp 與 systemc 的第 5 行用行內 `<details>` 說明用法，直接 grep 會差 1）。比較大檔 diff 用 `git diff --patience`，預設 Myers 會把 tlm-quiz.md 顯示成大量刪除。
- 題庫裡 libstdc++ 專屬行為（`std::function` SBO、constructor 內 `shared_from_this`）與 SystemC 2.3.3 實作行為（`end_of_simulation` 只在 `sc_stop()` 後）不是標準保證，面試回答時要講明。
- 本機 SystemC library 是用 C++11 編的，編譯 SystemC 程式要 `-std=c++11`（用 c++14 會報 `undefined reference to sc_api_version_..._cxx201103L`），入口要寫 `sc_main`。`sc_start(t)` 不會執行終點 `t` 那個時間點上的 process。
- 本機有 SystemC 2.3.3 原始碼與範例：`~/cpp_practice/side_project/uArch/systemc-2.3.3`（TLM 在 `src/tlm_core`、`src/tlm_utils`，範例在 `examples/tlm`）。寫或改 TLM 參考答案時用它核對；沒有 IEEE 1666 原文，標準獨有的語意要註明未核對。`study/tlm-quiz.md` 的 Q2（phase 方向、`tlm_sync_enum`）還沒核對。
- 已加到 MediaTek 版與 `base/resume.tex`；`credo/` 尚未加，使用者要求才動。
- `resume.tex` 已搬到 `base/`，CLAUDE.md 的 Build / Layout 已於 2026-10-13 更新（含 `misc/`）。
- 該 bullet 放在 Chief Engineer（2026/7 起）底下，因 messaging IP 出現在該職稱；實際優化發生的時期若不同需調整。
