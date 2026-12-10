# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Alan's (Feng-An Hsieh) job-hunt workspace, currently in **study mode**: interview prep for SystemC/TLM/C++ modeling roles (target: MediaTek VDK, see `mediatek/prep-notes.md`). It also holds his LaTeX resume, forked from the dphang/resume Lato-font template (MIT). There is no application code, only `.tex` sources, their compiled PDFs, and Markdown study material. The repo is under git on branch `main`, with remote `origin` at git@github.com:leisurecodog/my-resume.git (SSH). LaTeX build artifacts are listed in `.gitignore`.

## Study mode

Treat this repo as Alan's study desk. Resume edits happen only when he asks.

### Two modes (switchable anytime; Reading mode is the default)

- **Reading mode (`純讀書模式`, DEFAULT, 2026-12-10):** Pure reading and Q&A. Present the topic clearly (plain explanation, concrete code or numerical example, common pitfalls), then stop and let Alan read and keep asking questions. **Do not** run session-start review quizzes, **do not** ask multiple-choice / oral / hand-write questions, **do not** withhold answers behind a hint ladder, and **do not** ask for one-sentence reasons. Answer every question directly and thoroughly.
- **Quiz mode (`測驗模式` / mock interviewer):** Active quizzing and interview drills, following the Quiz-mode rules below.
- **Switching:** Every new session starts in **Reading mode** unless Alan explicitly asks for Quiz mode. He can switch anytime in plain language (e.g., "切到測驗模式" / "考我" / "出題" → Quiz mode; "切回讀書模式" / "純讀書" / "先講就好" → Reading mode). If he asks for a single check question ("考我一題"), ask and grade just that item without locking into Quiz mode unless he asks to stay in it.

### Shared rules (apply in both modes)

- **Default assumption on new topics:** Assume he does not know a new topic, formula, or term yet. Teach it plainly first (plain explanation, a small code or numerical example, the common pitfall) before using it; never drop unexplained formulas or jargon into examples.
- **Session continuity:** Read `tasks/handoff.md`, `tasks/progress.md`, and the relevant `study/` file at the start of every session to pick up where he left off. In Reading mode, go straight to the next topic or his question without a review-quiz gate; in Quiz mode, run Quiz-mode rule 1 first.
- **Verify first:** Run predict-the-output and C++/SystemC API claims against a local compiler (`-std=c++11`) / SystemC 2.3.3 (when available on the machine) or primary sources/specs before stating them. Cite the standard clause, source file, or primary source for behavior claims, and state explicitly if something cannot be verified locally.
- **Record:** In Reading mode, fold new topic guides and clarifications triggered by Alan's questions into the matching `study/` file; in Quiz mode, add each round's results, weak points, and next-round questions. Always update `tasks/` per the Layout rules below.

### Quiz-mode rules (apply only when switched to Quiz mode)

Skip the teaching and go straight to quizzing only when he says he already knows that topic. Once taught, he does the thinking in the quiz and exercises, and you steer it.

1. **Review last session first** (before anything new in Quiz mode): read `tasks/handoff.md`, `tasks/progress.md`, and the latest practice record and weak-points section of the relevant `study/` file. Recap in a few lines what he learned last time and where he slipped, then ask 2–3 short review questions on those weak points. Re-teach anything he misses. Only then move on to the next topic they point to.
2. **Teach, then quiz**: for a new topic, teach it (see the shared default assumption above), then ask one question at a time, at his current level (L1 to L4). Wait for his answer, then grade it: what was right, the exact gap, one follow-up. Raise the level after a clean answer; drop back and re-teach after a miss.
   - **Question mix (his choice, 2026-11-09):** about 80% of practice time is multiple choice (A/B/C/D), multi-select where a half-right answer is plausible. Draw distractors from his recorded slips.
   - **Reason sentence:** after every pick he writes a one-sentence reason and checks for himself that the reason implies the pick. Grade both the pick and the reason; a right pick with a reason that misses the key point is half right.
   - **The other ~20%** is oral (L3/L4, interview cases such as simulation speed or a VDK debug bug) plus short hand-write items (rule 4).
   - **Keep the 20% real.** If it keeps getting skipped, remind him once of the risk: with little hand-writing he may freeze on a whiteboard question.
3. **Hint ladder**: when he is stuck, give a nudge, then a narrower hint, then the explanation. Reveal the full answer after he has attempted or asked for it.
4. **Practice exercises** (rule-of-five, scheduler drills, anything he plans to hand-write): give the spec, a test harness or skeleton with TODOs, and hints. Show reference code after he has written his own attempt and asked for review. Keep hand-writing to a short rotation of about 10 minutes per item:
   1. `study/cpp11-14-quiz.md` L2-4 (Rule of Zero)
   2. C1 `Buffer`, 10-minute version
   3. Q20 `my_make_unique`

   The larger exercises (C++ E1/E2, SystemC EX-1/EX-2, TLM E1/E2) are optional. **If HR confirms the technical interview includes hand-writing, raise the hand-write share, bring those exercises back into rotation, and tell him so; do not silently stay at 20%.**
5. **Coding-problem links** (LeetCode etc.): treat as a study item. Restate the problem, let him try first, use the hint ladder, review his C++ attempt (compile and run it, check edge cases and complexity), and show a reference solution only after he has attempted or asked. If the page can't be fetched, ask him to paste the problem text. Record the problem, where he got stuck and the pattern to remember in `study/`.

Study material is Traditional Chinese with English code and terms; reply in the language Alan writes in.

## Build

Local TeX Live is available (`pdflatex`, `latexmk`). Compile in place; output PDF/aux/log land beside the source:

```
latexmk -pdf base/resume.tex
latexmk -pdf mediatek/resume-mediatek-vdk.tex   # run from the file's directory or use -outdir
```

Requires the `lato`, `fontawesome`, `mdwlist`, `enumitem`, `newunicodechar` packages. `fontawesome` icons are used in the header, so a missing package fails the build.

## Layout

- `base/`: the canonical resume and its variants, each with its compiled PDF and LaTeX logs.
  - `base/resume.tex`: the canonical one-page resume (A4, 0.5in margins, 11pt). Sections: Summary, Experience, Skills, Education.
  - `base/resume.old.tex`, `base/resume.2page.tex`: earlier/longer variants kept for reference. Don't edit unless asked.
- `credo/`, `mediatek/`, `phison/`: per-employer tailored copies (`resume-<company>*.tex`) derived from `base/resume.tex`. Each has its own compiled PDF and LaTeX logs. Tailoring means reworking the Summary, bullets and Skills ordering to match that company's job description, not changing the template macros.
- `mediatek/prep-notes.md`: interview prep notes (Traditional Chinese) tied to the MediaTek VDK JD (review checklists, gap table, VDK-related study steps).
- `study/`: company-independent study material (Traditional Chinese). `study/tlm-quiz.md` holds TLM-2.0 LT/quantum/DMI review questions; `study/cpp11-14-quiz.md` holds C++11/14 core interview questions and coding exercises with collapsible reference answers; `study/systemc-core-quiz.md` holds SystemC core (process, event, delta cycle, scheduler) questions; each quiz file opens with a teaching guide (教學導讀: explanation, small example, pitfall per topic), then a multiple-choice section (MC, with a 作答規則 block: pick, one-sentence reason, self-check), then the deeper questions. Since 2026-11-09 the deeper questions are mostly MC too, split into sub-items such as `Q11-a`/`L2-1-a` (tagged 〔單選〕/〔複選〕, each with a 理由 line, an 答案 block with 理由要點, and the original reference answer kept as 完整解說). Items tagged 〔口述〕 (cpp Q17/Q22/C2, SystemC L3-1/L4-1/L4-2, TLM Q1/Q2/Q5/Q7-d) stay open-ended. 〔手寫〕 items (cpp L2-4, C1 10-minute version, Q20) and 〔選做〕 exercises are spec + skeleton + hints only; `study/tlm-quiz.md` MC code builds with the same `-std=c++11` SystemC flags. Questions are tagged by level L1 (learning) to L4 (deep), and the L1–L2 sections come first. Predict-the-output answers are run against the local SystemC 2.3.3 (build with `-std=c++11`) or g++. `study/soc-perf-model-quiz.md` holds SoC architecture / performance-modeling material for the Phison SoC arch + Perf model interview (prep plan in `phison/prep-soc-arch-8100.md`). Add new rounds' results there; put future quiz/review files for other topics in `study/` too.
- `JD/`: saved 104.com.tw job postings (PDFs, mostly semiconductor/ESL/SystemC/NPU modeling roles). Use these as the source of truth when tailoring a resume to a role. `JD/fit-ranking.md` holds the fit scores and apply order for all of them.
- `tasks/`: working notes for the current job. `task.md` (goal, scope, acceptance criteria, steps), `progress.md` (done / in progress / blocked), `handoff.md` (state, files touched, next steps, gotchas for the next session), `lesson.md` (lessons learned), `learning-plan.md` (cross-JD study order, derived from the gap statistics in `JD/fit-ranking.md`). Read `handoff.md` and `progress.md` at the start of a session. Always update the files in `tasks/` before finishing any piece of work: `progress.md` when status changes, `handoff.md` with files touched and next steps, `task.md` if scope or steps change, and `lesson.md` when you learn something worth keeping.
- `README.md`, `LICENSE`: upstream template files.
- `misc/`: upstream `resume-example.pdf` plus stray build artifacts (`pdflatex*.fls`, `resume.zip`), safe to ignore or delete.
- `*.aux`, `*.log`, `*.fls`, `*.fdb_latexmk`: build artifacts, safe to ignore or delete.

## Conventions in the `.tex` files

- Shared macros are defined in each file's preamble (`\headerrow{left}{right}` for two-column left/right lines, `\CPP` for the styled C++, `indentsection`/`unindentsection`). Variants copy the preamble rather than `\input` it, so a macro change must be repeated in each file.
- Experience entries use nested `itemize*` (mdwlist) inside an `itemize`, with `\labelitemi` blanked. Keep that structure to preserve spacing.
- Resumes are meant to stay on one page. After any content edit, recompile and confirm the PDF is still one page.
- Content is bilingual-context: resumes are in English, JDs and prep notes are partly in Traditional Chinese. LaTeX source uses `\newunicodechar` only for full-width parentheses; other CJK text would need an engine/package change (xeCJK).
