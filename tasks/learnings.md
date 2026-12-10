# Learnings

## Patterns That Work

## Mistakes to Avoid
- [2026-12-10] 口述題 P-O2 是照 `tasks/progress.md` 記的經驗出題的（msg IP 把每個 cycle 的 `wait()` 改成較粗的 wait；這件事也寫進了 `base/`、`mediatek/`、`phison/` 三份履歷的 bullet），結果 Alan 回「我沒改過，你描述看看」。他當下說的話跟 repo 裡記的經驗、履歷寫的內容互相衝突。避免方法：(1) 要拿他的「個人經驗」出口述題之前，先用一句話跟他確認這件事是他親手做的、做到哪一步。(2) 他一否認，就停下來問清楚是哪種情況：根本沒發生、是同事做的、還是他記不清楚。同時明確告訴他這會影響哪些履歷 bullet（`base/resume.tex:90`、`mediatek/resume-mediatek-vdk.tex:90`、`phison/resume-phison-banqiao.tex:90`）。(3) 他說「你描述看看」時，不要替他編一段經驗讓他背。只能講通用的做法，並標明「這不是你的經驗」。履歷要不要改由他決定。後來追問才知道：是 IP 名稱記錯（見 Domain Knowledge），用三個具體問題（哪個 model、profiling 在哪做、原本等什麼／改成等什麼）一輪就問清楚了。

## Domain Knowledge
- [2026-12-10] Alan 確認：per-cycle `wait()` 改成較粗 wait 的模擬加速是他做的，對象是 **NAND controller model**，不是 msg IP；VDK top-down／Valgrind 的 profiling 也是在 NAND controller 上做的。原本 timer 每個 clock cycle `wait()` 一次，改成一次等固定時間（到期時間）。已同步改正 `tasks/progress.md`（2026-12-10 事實更正）、`study/soc-perf-model-quiz.md` P-O2、`study/systemc-core-quiz.md` L4-1。**還沒改**：三份履歷第 90 行仍寫 "Profiled the messaging IP model … replaced per-clock-cycle `wait()`"，要等 Alan 同意後才把 model 名稱換成 NAND controller，並重新編譯確認仍是 1 頁。群聯板橋版已經交出去了，面試被問到時要說是 NAND controller。`progress.md`「回答結論」裡舊的「Simulation speed 案例（msg IP）」條目以 2026-12-10 的更正為準。
- [2026-12-10] NAND controller timer 改粗後的兩個補法，Alan 確認**都是當時真的實作**（他答 (a)），可以第一人稱講進 P-O2 口述：(1) 中途讀 counter：寫 read callback，FW 來讀時用「現在時間 − FW 上次設定的時間」算出經過幾個單位時間，所以 model 要記住 FW 上次設定的時間（lazy evaluation）。(2) 中途取消／重設：FW 寫 register → write callback 得知取消 → 把 event cancel 掉（即 `ev.notify(delay)` 排 timed notification、取消時 `ev.cancel()`，重設則 cancel 後重新 `notify(新時間)`；與 `wait(period, cancel_ev)` 寫法等價）。P-O2 口述四個零件：profiling 找到 timer 每 cycle 喚醒 → 一次 notify 固定時間 → read callback 用時間差算 counter → write callback cancel event。加速倍數仍不記得，口述只說「明顯變快」。

## Open Questions
- [2026-12-10] 三份履歷第 90 行要不要把 "messaging IP model" 改成 "NAND controller model"？等 Alan 決定。另外待追問：(1) 加速倍數能不能找回來；(2) P-O2-a 的 A、B、D 理由他還沒補（複選題只寫沒選那項的理由，連三次，提醒後又跳過兩次），下一輪開頭先要；(3) P-O2 他還沒自己口述一遍（說懶得打字），下一輪要他講。

## Consolidated Principles
