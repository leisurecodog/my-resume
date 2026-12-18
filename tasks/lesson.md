# Lessons

<!-- One entry per lesson: what happened, why, what to do next time. -->

- 2026-12-13：查教材時，先用同一份教材的反例檢驗「一定」：P1 固定每 8 ns 同時來兩筆、每筆 4 ns，負載剛好 100% 卻不累積。再分清楚觀測對象：表項的 A/D 不是實體頁歷史、RFO 不是 DRAM 讀取次數、活動平均功率不是瞬時峰值。改導讀時同步核對題幹、干擾項和理由。

- 2026-12-12：Alan 的聊天畫面未顯示 SVG。位址欄位、記憶體配置改用短行純文字圖，欄位內用 ASCII，中文說明放在圖外，避免中英文字寬造成錯位。

- 2026-12-12：P9 §1 把讀／寫／執行的抽象權限當成每種頁表都有的獨立位元。講架構範例先指定分頁模式與頁大小，再查該模式的表項格式；傳統 x86 32-bit 非 PAE 沒有 NX/XD，不能套用其他模式的欄位。

- 2026-11-05: 平行派 3 個 subagent 各負責一份題庫檔（檔案不重疊、tasks/ 與 CLAUDE.md 由主 agent 統一更新）沒有衝突，各約 11–20 分鐘完成。要求 subagent 把「沒驗證的部分」寫進檔案並回報，才抓得到：ISO/IEEE 條文編號無原文可核、libstdc++ 與 SystemC 2.3.3 的實作行為不等於標準。subagent 重寫舊題時也順手抓到既有錯誤（cpp Q3、Q8、缺 `</details>`；tlm Q8 `reset()`），所以擴充時要讓它讀完整份舊檔再動手。

- 2026-10-21: 整理 C++11/14 考題時，初稿出現兩處標準細節失準：(1) 誤將普通函式回傳值推導 `auto func()` 當作 C++11 就有，實則與 `decltype(auto)` 皆為 C++14 引入（C++11 僅有尾置型別 `-> decltype(...)`）；(2) `std::move_if_noexcept` 判定條件為 `!is_nothrow_move && is_copy`，對 move-only 物件依然會 move 並通過編譯，代價是 `std::vector` 失去 Strong Exception Guarantee 降級為 Basic。撰寫核心觀念題庫時，應嚴格對照 ISO 標準標準庫規範與 cppreference，區分簡化口訣與真實編譯器行為。
- 2026-10-20: 憑記憶寫的 TLM 參考答案，對照本機 SystemC 2.3.3 原始碼（`~/cpp_practice/side_project/uArch/systemc-2.3.3`）後找到漏洞：streaming width 預設是 0 不是 data length、`is_response_error()` 對 INCOMPLETE 也成立、simple target socket 是雙向 b/nb 轉換。下次寫 TLM/SystemC 的參考答案時，寫完就直接 grep 這份原始碼核對，不要先交出去再補。
- 2026-10-20: 評分 JD 前要先確認 PDF 是否真的被截斷，並區分「條件區的資格」與「工作內容的職責」。初評把 Performance 驗證的 sign-off、cycle approximate model（只在職責）當成核心門檻，條件區其實只寫「Familiar with」，分數低估 12 分；也誤報了哪幾份被截斷。下次評分直接 `pdftotext` 讀全文並檢查「顯示全部」，不要憑記憶或舊註記。
- 2026-10-13: 備戰筆記裡「待確認」的項目，使用者回答後要同步回 `mediatek/prep-notes.md` 的缺口表，不要只留在 `tasks/progress.md`。否則兩處的說法會不一致（例如文件類先前寫「三種都寫過」，實際只有 msg IP）。
- 2026-10-21: 寫「預測輸出」題前先在本機實跑再寫答案。這次發現本機 SystemC library 用 C++11 編，直接用 c++14 會連結失敗；也發現 `sc_start(6,SC_NS)` 不跑 6 ns 當下的 process、wait(time, event) 參數順序是時間、單位、事件。這些憑記憶容易寫錯。給使用者的動手練習題，用私下寫的參考解驗證測試，但不放進檔案（見記憶：不給完整解）。
- 2026-10-21: 在本機跑 SystemC 實驗時，`sc_start()` 配上永遠重排 `next_trigger` 的 `SC_METHOD` 不會結束，背景輸出檔一度暴增到 2.7GB。以後跑沒把握會停的 SystemC 程式，一律用 `sc_start(時間)` 加 `timeout`，並把輸出接到 `head`。
- 2026-10-21: 寫 AT（nb_transport）示範程式時，initiator 的 thread 在交易還沒結束就離開，堆疊上的 payload 被銷毀，target 稍後存取就 segfault（沒有任何 SystemC 錯誤訊息）。非阻塞交易的 payload 與資料緩衝區必須活到交易結束；範例要等 `done` 事件才離開，真實專案用 memory manager 或 pool。另外 `tlm_quantumkeeper` 在第一次 `reset()` 之前 `need_sync()` 永遠是 true，且全域 quantum 預設為 0，兩者都不會報錯，只會讓 temporal decoupling 失效。
- 2026-10-21: 寫 AT 題時發現三個「不會報錯、只是悄悄出錯」的陷阱，題目與 `study/tlm-quiz.md` 已收錄：(1) `peq_with_get` 的 consumer 每次醒來只呼叫一次 `get_next_transaction()`，同時到期的第二筆之後再也不會被送出；(2) 對經 nb→b 轉換的 target 在 `BEGIN_RESP` 回 `TLM_ACCEPTED` 卻不送 `END_RESP`，下一筆回應永遠卡住；(3) `simple_target_socket` 對有註冊 `nb_transport_fw` 的 target 不檢查 phase 方向。寫範例前先在原始碼裡找這類「靜默失敗」的路徑，題目價值最高。
- 2026-11-03: 題庫的「慣例」「範例寫法」被寫成「事實」，是這次最常見的錯：bus 返回前還原位址、passthrough / multi socket 行為與 simple 相同、「SystemC 範例都設 streaming width」。passthrough 與 multi 只註冊 nb 時呼叫 `b_transport` 會 `SC_REPORT_ERROR`（預設 throw，exit 1），只有 simple 會自動轉換；`SC_MANY_WRITERS` 同一 delta 的衝突寫入仍報 E115。下次寫行為宣稱時，寫完立刻用最小程式實測三種變體並 grep 原始碼，標準沒規定的寫成慣例。
- 2026-11-03: 題目與答案要一起重跑：L2-3 答案多印了一個數，C2 的修法（join）與程式碼（detach）互相矛盾，題目數量（3 處 vs 4 項）也對不上。題目 main、輸出、答案敘述三者改任一，其餘兩者都要重驗。C++14 下 `cout << f() << f()` 的求值順序未定，題目一律拆成獨立語句；wall-clock 數字一律寫區間與相對比例。
- 2026-11-03: 派 subagent 平行修題庫時，一份檔案一個 subagent、只准改自己那份，tasks/ 由主 session 統一更新，這樣不會互相覆蓋，`git diff --stat` 也能一眼確認範圍。
- 2026-11-09: Alan 要求「全部改成選擇題」。我第一版計畫照字面全改，第二版又只改 L1–L2，兩版都沒先讀他最新的記憶（80/20 比例、一句理由、手寫只排 10 分鐘短題、風險已告知），結果被退回兩次。這類「改題型」的要求，先讀記憶裡的 quiz 偏好，用他已經同意的比例規劃，再動手。執行時也學到三件事：(1) 一次寫很多選擇題，正確答案很容易集中在 B，複選題也幾乎每題都含 A，寫完要統計字母分布，再用腳本交換選項（交換時，答案區裡的字母引用要一起換）；(2) 干擾選項直接用他練習紀錄裡的錯誤（null vs dangling、搬位址、SSO、`auto` 剝 const），比自己編的更有鑑別力；(3) 選項裡任何新的行為說法，例如 `simple_target_socket` bind 兩次、spawn 沒設 `dont_initialize`、`[std::move(p)]` 的錯誤，都要先實測再寫，不能從原答案推出來的就要另外驗證。
- 2026-11-10：派唯讀 agent 逐檔審查題庫很有效，三份都有抓到問題。最重要的一個是舊題就有的錯誤「`SC_CTHREAD` 在初始化時執行」：輸出 `@0 s` 剛好是對的，所以沒人懷疑理由；agent 把 clock 起始時間改成 5 ns 才把它揭穿。教訓：預測輸出題的「理由」也要驗證，做法是改一個參數（起始時間、順序、長度）看結論是否跟著變，不能只對輸出。另外兩點：(1) 用腳本打亂選項之後，檔內其他地方的選項字母引用（例如驗證紀錄）也要一起更新；(2) 數字門檻要量到邊界（SSO 是 15/16），不要只測一個很大的值就推論。

- 2026-12-09：教新主題時，不要在範例或詳解裡順手丟出 Alan 沒學過的公式或術語（這次是 M/D/1、Kingman）。他會照著套用、答對題目，但其實不懂，等他說出來才會發現。新公式先照「白話、例子、陷阱」教一遍，再拿來用。

- 2026-12-18：WSL 沒裝 LibreOffice（soffice）時，投影片目視檢查可改用 Windows PowerPoint COM 匯出 PDF：先把 pptx 複製到 Windows 路徑，`powershell.exe` 執行 `Presentations.Open(...).SaveAs(pdf, 32)`，再用 `pdftoppm` 轉圖。
