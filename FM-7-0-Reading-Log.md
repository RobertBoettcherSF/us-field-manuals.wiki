# FM 7-0 Reading Log

Reading log for [[FM-7-0]], built from `Reading-Log-Template`. Reading finished 2026-12-11 (all 5 chapters, all 11 appendices, glossary, references and index).

- **Manual:** FM 7-0
- **Title:** Training
- **Edition / date:** 14 June 2021, basic edition, no changes (APD record checked 11 December 2026: active)
- **Distribution:** A (approved for public release; distribution is unlimited). PIN 085237
- **Source PDF:** [Army Publishing Directorate, PUB_ID 1022335](https://armypubs.army.mil/ProductMaps/PubForm/Details.aspx?PUB_ID=1022335); [PDF](https://armypubs.army.mil/epubs/DR_pubs/DR_a/ARN35076-FM_7-0-000-WEB-1.pdf) (116 pages). The EPUB edition is byte-identical to the APD EPUB and has the same text as the PDF
- **Supersedes:** FM 7-0, *Train to Win in a Complex World*, 5 October 2016. Parent ADP 7-0 was reissued 29 April 2024 (the manual's reference list says "date TBD")

## Scope

How Army units manage training: prioritizing tasks, commander's guidance, planning horizons, the 8-step training model, execution, evaluation and assessment, and appendices on guidance, task crosswalks, individual training, training and evaluation outlines, training meetings, exercises, lane training, external evaluation, live fire, training environments and after action reviews. Written for company to division; we keep what one person or a group of up to 15 can use, and drop Army-scale cycles, calendars, evaluator organizations, ranges and ammunition.

## Copyright

The text is a US Government work. Only the chapter 2 epigraph (Clarke, *Guidelines for the Leader and the Commander*, 1973) and the chapter 3 epigraph (*The Papers of Dwight David Eisenhower: The War Years*, 1970) are third-party material reproduced by permission; the guide paraphrases and cites them. The chapter 4 "proverb" and the chapter 5 McNair letter (1941) are not copyrighted. All research used to correct the manual is paraphrased and cited, never quoted.

## Appendix I

Live-fire training was read **for errors only** (13 rows). It gets no civilian guidance and no procedures, and the guide only notes that it was excluded. The same applies to the live-fire and weapons parts of chapter 4 and Appendices F and G. The range-safety row was updated in the back-matter pass to a stale-reference row, because AR 385-63 and DA Pam 385-63 have since merged.

## Chapter overview

Possible Errors rows are counted in [[Possible Errors]] by the part where they were found. Box notes: one file per part on the working box at `/workspace/field-manuals/FM-7-0/` (not in the repo). Each file holds the reading notes, civilian takeaways, scaling to one person and to groups of 15 or fewer, and the source-checked discrepancy table for that part.

| Part | Topic | What it contained | Guide value | Possible Errors rows | Box notes |
|---|---|---|---|---|---|
| Ch. 1 | Training Management | Principles of training, the T/P/U ratings, multiechelon training, overlearning, skill decay, stress | Principles in plain words; an observable rating scale instead of the circular definitions | 11 | `ch01-notes.md` |
| Ch. 2 | Prioritizing Training | Mission-essential and battle tasks, training priorities, the "no more than seven" table | 3–5 priorities scored on importance, frequency, difficulty, cost of error and decay; a task ladder | 4 | `ch02-notes.md` |
| Ch. 3 | Planning and Preparation | Planning horizons, locked schedules, crawl-walk-run, the 8-step training model | Three horizons, a 6-week lock with change rules, the textbook version of crawl-walk-run, an 8-step table for groups and for one person | 12 | `ch03-notes.md` |
| Ch. 4 | Execution | Leader presence, standards not time, drills, lanes, opportunity training, sergeants' time, AARs, records (and live fire) | Session rules, a gap-task list, sub-team lead time, a one-line note after each session | 13 | `ch04-notes.md` |
| Ch. 5 | Evaluation and Assessment | Evaluation vs assessment, evaluation plans, internal and external evaluation, the commander's assessment | Several raters and a fixed combination rule; task-focused feedback; a quarterly check of one result that matters | 8 | `ch05-notes.md` |
| App. A | Commander's Training Guidance | Guidance timelines, the P1–P4 week box | One-page guidance; week codes with the missing offline week (P4) defined | 8 | `appA-notes.md` |
| App. B | Task Crosswalk | Linking higher tasks to lower tasks in three steps | Task ladder with shared skills and a time and resource step added | 8 | `appB-notes.md` |
| App. C | Individual Training | Three domains, common and critical tasks, drills, opposing-force tasks | Individual skills nested to team tasks; drills as cue → response; role-players | 11 | `appC-notes.md` |
| App. D | Training and Evaluation Outlines | What a T&EO is and who uses it | The task sheet: GO/NO-GO, critical steps, the 90 % green line (adjustable), a 1–5 quality score, self-rating first | 7 | `appD-notes.md` |
| App. E | Training Meetings | Company and platoon meetings, the T-week calendar, the resource tracker | 45-min weekly agenda, sub-team and solo agendas, a 16-week countdown | 14 | `appE-notes.md` |
| App. F | Training Exercises | Exercise types from map exercises to field and warfighter exercises | Exercise menu with HSEEP terms noted once and suggested frequencies; exercise-planning sheet | 11 | `appF-notes.md` |
| App. G | Lane Training | Lanes, lane documents, OPFOR, competition | 25-min station circuit with a reset checklist; a solo circuit | 9 | `appG-notes.md` |
| App. H | External Evaluation | EXEVAL roles, planning, reporting | Outside review in 5 steps with an independence check; a solo version | 11 | `appH-notes.md` |
| App. I | Live-Fire Training | Live-fire stages and range safety | None (errors only) | 13 | `appI-notes.md` |
| App. J | Training Environments | Live, virtual, constructive, blended and integrated training | "Choosing how to practise": four modes and six steps, by functional fidelity | 12 | `appJ-notes.md` |
| App. K | After Action Reviews | AAR types, planning, conduct, reports | Three review templates (quick, formal, solo), eight ground rules, an improvement plan | 18 | `appK-notes.md` |
| – | Back matter (glossary, references, index) | Acronyms, terms, references, index | Current editions for the guide's references | 30 | `backmatter-notes.md` |
| | **Total** | | | **200** | |

## Decisions

Decisions by the project owner while reading, applied to the guide.

| Decision | What it means for the guide |
|---|---|
| **Textbook defaults** | Where the manual is wrong, unclear or disagrees with itself or the literature, the guide follows the textbook version and the row goes on [[Possible Errors]], citing sources |
| **Repo-only focus (from App. C onward)** | Notes and guide cover manual content, errors and a generic civilian angle for one person or a group of 15 or fewer; personal points dropped |
| **Appendix I** | Errors only; no guidance or procedures; the guide notes the exclusion |
| **Task-sheet rating** | Green = all critical steps GO and at least 90 % of steps GO; amber = critical steps GO but below 90 %; red = any critical step NO-GO. 90 % is an adjustable default; a 1–5 quality score is added, self-rating first |
| **Exercise menu** | Plain names; FEMA/HSEEP terms noted once; frequencies as suggestions (communications check quarterly, tabletop twice a year, dress rehearsal before major events) |
| **Station circuit** | 25-min station cycle (15–30 range); teams that miss the standard come back later (spaced); one circuit plan plus one page per station |
| **Outside review** | Reviewer from another team allowed if not a competitor, ties declared and a second rater added; one shared report format, plus a reviewer-independence section |
| **Practice modes** | Tabletop, simulated, live and blended, chosen by functional fidelity, with at least one live run before the real event |
| **Reviews** | Three templates (quick 10–15 min, formal 30–60 min, solo 10 min) appear as closing blocks of the session, exercise and circuit sections, not as a section of their own |
| **Scope and units** | Groups of 15 or fewer; metric units; times in minutes; generic examples only |

## Key takeaways

- **Ch. 1–2:** rate against an observable standard, keep skills with spaced refreshers, and train few priorities; count a task as high-payoff only if it shares concrete steps with what it should help.
- **Ch. 3–4:** lock the plan 6 weeks ahead, practise the whole task simplified from the start, raise difficulty when performance is stable, and end a session when the standard is met, not when the clock runs out.
- **Ch. 5, App. D, H:** the task sheet drives the rating; several raters and a fixed combination rule beat one person's judgement; outside reviewers need independence checks and their reports need recommendations and a response.
- **App. E–G, J:** short meetings with an agenda sent ahead, an exercise menu that runs from tabletop to full-scale, station circuits with resets, and the cheapest practice mode that gives the right cues.
- **App. K:** every review asks why, covers successes as well as failures, uses open questions, and opens by checking the last review's actions.

## Related manuals

- ADP 7-0, *Training* (29 April 2024; the parent publication)
- [[FM-6-22]], *Developing Leaders* (the repo's [Developing leaders](https://github.com/RobertBoettcherSF/us-field-manuals/blob/main/guides/developing-leaders.md) guide)
- ATP 5-19, *Risk Management* (9 November 2021; the manual cites 14 April 2014)
- TC 7-101, *Exercise Design* (26 November 2010)
- AR 350-1, *Army Training and Leader Development* (1 June 2025; the manual cites the 2017 edition)
- FEMA, *Homeland Security Exercise and Evaluation Program* (2020 revision; civilian exercise structure)

## Notes for the guide

All parts except Appendix I feed [Training management](https://github.com/RobertBoettcherSF/us-field-manuals/blob/guide/fm-7-0-training/guides/training-management.md), proposed in [PR #4](https://github.com/RobertBoettcherSF/us-field-manuals/pull/4) (open, not merged): sections 0–15 (principles, priorities, guidance, planning, countdown, practice modes, task sheets, sessions, meetings, exercises, station circuits, assessment, outside review, a worked example year, corrections) and appendices A–D with 13 templates. Where the manual disagrees with the textbook, the guide follows the textbook and the row is in [[Possible Errors]].
