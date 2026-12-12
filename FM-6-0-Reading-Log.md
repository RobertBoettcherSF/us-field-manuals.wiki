# FM 6-0 Reading Log

Reading log for [[FM-6-0]], built from `Reading-Log-Template`. Reading finished 2026-12-12 (all 9 chapters, all 6 appendices, glossary, references and index).

- **Manual:** FM 6-0
- **Title:** Commander and Staff Organization and Operations
- **Edition / date:** 16 May 2022, basic edition, no changes (APD record checked 11 and 12 December 2026: active)
- **Distribution:** A (approved for public release; distribution is unlimited). PIN 104216
- **Source PDF:** [Army Publishing Directorate, PUB_ID 1024909](https://armypubs.army.mil/ProductMaps/PubForm/Details.aspx?PUB_ID=1024909); [PDF](https://armypubs.army.mil/epubs/DR_pubs/DR_a/ARN35404-FM_6-0-000-WEB-1.pdf) (224 pages). The EPUB edition is byte-identical to the APD EPUB and has the same wording as the PDF in all 789 numbered paragraphs
- **Supersedes:** FM 6-0, dated 5 May 2014. Planning and orders production moved to FM 5-0, reissued 4 November 2024; the parent ADP 6-0 was reissued 7 July 2026 and retitled *Command and Control*

## Scope

How a command post and staff run: command and control, staff roles, liaison, meeting rhythm, knowledge and information management, communications, command-post layout and operation, plus appendices on staff studies and decision papers, briefings, rehearsals, foreign disclosure, command-post battle drills and after action reports. Written for battalion to corps; we keep what one person or a group of up to 15 can use (meetings, briefings, decision memos, information handling, handover, backup communications, rehearsals, drills, reviews) and drop Army-scale staff structures, networks, systems and doctrine.

## Copyright

No third-party text found: no epigraphs, no acknowledgements, no © notice. All 24 figures and 29 tables are Army-authored. The text is a US Government work. The research used to correct the manual (meeting science, sleep and shift work, handover, rehearsals, checklists, knowledge management) is paraphrased and cited, never quoted.

## Appendix D

Foreign disclosure was read **for errors only** (19 rows). It gets no guidance beyond one generic line on agreeing what may be shared outside the group, and the guide does not cover classified or disclosure procedures. The same applies to the fires, targeting, intelligence, deception and weapons content in chapters 4, 6 and 8 and Appendices C and E.

## Chapter overview

Possible Errors rows are counted in [[Possible Errors]] by the part where they were found. Box notes: one file per part on the working box at `/workspace/field-manuals/FM-6-0/` (not in the repo), plus `overview.md`. Each file holds the reading notes, civilian takeaways, scaling to one person and to groups of 15 or fewer, draft guide material and the source-checked discrepancy table for that part. Commits are on the wiki's master branch.

| Part | Topic | What it contained | Guide value | Possible Errors rows | Commit |
|---|---|---|---|---|---|
| Ch. 1 | Command and Control Overview | C2, command vs control, feedback, mission command, the C2 system | Intent card, delegation levels, span of control, weekly control loop | 20 | `8032132` |
| Ch. 2 | Staff Organization and Roles | Staff roles, running estimates, information routing, decision papers | Area owners, running-estimate sheet, dissent rule, risk check | 21 | `e32a423` |
| Ch. 3 | Liaison | Liaison roles, packets, checklists, reports | Liaison role card, packet, host checklist, report | 13 | `d2d5ebd` |
| Ch. 4 | Battle Rhythm and Meetings | Battle rhythm, meeting tables, deconfliction | Weekly rhythm, meeting charter and budget, meeting types, handover briefing, meeting audit | 24 | `18daa98` |
| Ch. 5 | Knowledge and Information Management | Knowledge hierarchy, KM tasks, running estimates, status board, protection | Lessons log, continuity file, key questions, shared status board, file plan and retention | 16 | `0f96109` |
| Ch. 6 | Networks and Command Post Communications | Army networks, systems, PACE planning, bandwidth | PACE card with an independence check, message levels, check-in schedule, shared-tool hygiene | 20 | `b9b6b89` |
| Ch. 7 | Command Posts | CP functions, types, layout, displacement, continuity, survivability | Seven jobs of a base, site choice, opening and closing, relocation, continuity | 17 | `54375d3` |
| Ch. 8 | Command Post Organization | Cells, working groups, boards, the chief of staff, SOPs | Standing groups and task teams, the coordinator, two-boss rule, base SOP contents | 14 | `2b8aea0` |
| Ch. 9 | Command Post Operations | Duty officer, journals, shifts, fatigue, daily routine | House rules, duty lead and log, "tell the lead if" list, shift method, staying alert | 13 | `105b958` |
| App. A | Staff Studies and Decision Papers | Formats, completed staff work, coordination | Decision memo (T1), options study (T2), criteria and weights, dissent handling | 11 | `3dbc319` |
| App. B | Military Briefings | Four briefing types, delivery, questions | Pre-read plus short talk, task briefing, plan card, information and decision briefing templates (T3, T4) | 10 | `610bc72` |
| App. C | Rehearsals | Rehearsal types and techniques, roles, steps | Seven-rung rehearsal ladder, rehearsal plan card and script (T5, T6), pass criteria | 13 | `8bce46e` |
| App. D | Foreign Disclosure | Army disclosure and CUI rules | One generic line on sharing outside the group (errors only) | 19 | `9a03544` |
| App. E | Command Post Battle Drills | Drill concept, samples, formats | Drill card (T7), how to write and refresh a drill, generic fire and medical drills (general guidance) | 15 | `e7356fb` |
| App. F | After Action Reports | After action report, sample brigade format | Review report in the FM 7-0 guide's shared format with event fields (T8) | 14 | `73bd527` |
| – | Back matter (glossary, references, index) | 49 terms, 81 acronyms, 127 references, 884 index entries | Plain-word glossary; "Sources and further reading" | 21 | `9a469b7` |
| | **Total** | | | **261** | |

The total was checked against [[Possible Errors]] on 2026-12-12: the FM 6-0 section holds 261 rows, and the 16 commits above add 261 rows net (ch. 8 added 15 and changed 1).

## Rows by type

Counted from the error notes of each part, with similar types merged.

| Type | Rows | Examples |
|---|---|---|
| Inconsistency (internal, cross-reference, terminology, proponent label) | 85 | Table 4-1 vs 4-4; 6-10 vs 6-29; Table 6-2 breaks its own PACE rule; Fig A-1 enclosure 3 vs 4 |
| Textbook correction or gap | 52 | Control components; "most efficient" briefings; no timing or standard for rehearsals; shift limits and sleep |
| Stale or out of date (including after publication) | 49 | ADP 6-0 (2026) control and CP functions; FM 5-0 (2024); JP 3-0, JP 2-0 definitions; CPOF and WIN-T |
| Wrong fact, reference, link or date | 18 | ARs cited by effective date; ATP-3.2.2 title; Title 32; MCCoE link 404 |
| Typo, grammar, garbled sentence, figure editorial | 37 | "Responsibly" ×17 in Chapter 4 tables; "there of"; "NPD-1" |
| Duplication | 12 | 1-33 ≈ 2-1 (0.97); 2-37–2-40 ≈ 8-6–8-9; E-1 ≈ 9-38 |
| Index | 7 | Wrong paragraph pointers; missing topics; whole-appendix ranges |
| Pointer row (back matter) | 1 | Rows already logged |
| **Total** | **261** | |

## Decisions

Decisions by the project owner while reading, applied to the guide.

| Decision | What it means for the guide |
|---|---|
| **Textbook defaults** | Where the manual is wrong or disagrees with itself or the literature, the guide follows the textbook version and the row goes on [[Possible Errors]] |
| **Repo-only focus** | Notes and guide cover manual content, errors and a generic civilian angle for one person or a group of 15 or fewer; no personal examples |
| **Ch. 1** | Uses the ADP 6-0 (7 Jul 2026) terms and notes that FM 6-0 (2022) predates them; the span-of-control and delegation tables live in the team-coordination guide |
| **Ch. 2** | Stays civilian; Army staff sections get one footnote line; running-estimate sheet and decision memo go in the guide now |
| **Ch. 3** | Liaison is one section of the guide, split out only if the guide passes about 25 pages; contact-data rule stays generic |
| **Ch. 4** | "Meeting charter" with the seven-minute drill in a footnote; meeting-budget numbers stay as adjustable defaults |
| **Ch. 5** | Retention schedule stays generic ("as local law requires, commonly 6–10 years"); lessons log, continuity file and handover stay in the guide |
| **Ch. 6** | Four message levels (times adjustable); a 10-item shared-tool checklist linking to NIST, CISA and BSI basics |
| **Ch. 7** | Site numbers are adjustable defaults citing EN 12464-1; continuity is a "Base and continuity" section, split out only under the page rule |
| **Ch. 8** | "Standing group" (recurring) and "task team" (one problem, 5 or fewer, 4 meetings or fewer); the role is "coordinator" |
| **Ch. 9** | Fatigue and sleep rules in a box beside the shift table, as adjustable defaults with local working-time law first; one trigger list |
| **App. A** | No reply by the deadline is recorded as "no reply by [date]" and the decision proceeds; silence is not agreement; the worked example stays |
| **App. B** | Default for groups of 15 or fewer is a pre-read plus a talk without slides; slides only for pictures, maps and charts |
| **App. C** | A rehearsal may change the plan: fix at once if 2 min or less, otherwise park; stop and re-plan if the goal fails or 3 or more critical events fail |
| **App. D** | One generic line on agreeing before work starts what can be shared outside the group; changes after publication stay as ordinary rows marked "out of date (after publication)" |
| **App. E** | Drills merge into one section; fire and medical drills give generic steps only, plus "follow local rules"; 2 or more members take a certified first-aid course |
| **App. F** | Reuses the [[FM-7-0]] guide's shared report format and adds event fields only; quick review straight after, formal group review within 1 day, report within 1 week |
| **Back matter** | The 9 effective-date AR citations get one summary row; "Sources and further reading" sits at the end of the team-coordination guide; assistca.dla.mil and atiam.train.army.mil stay marked "fetch failed (DoD site)", with no browser check |

## Key findings

- **Edition and text:** FM 6-0 is the current edition (active on APD) but is no longer a planning manual: planning moved to FM 5-0 (4 Nov 2024), and ADP 6-0 was reissued 7 Jul 2026. All 789 paragraphs (612 in chapters, 177 in appendices) are identical in the EPUB and the PDF; the 29 tables and 24 figures are images in the EPUB.
- **Back matter:** of 127 references, 59 have a newer edition or changed and 9 are superseded or inactive. Of the 71 ADP, ATP and FM titles, 33 are newer (46%) and 8 are gone; 5 of the 6 required references have moved on; 9 of 24 ARs are cited by effective date, one month after publication.
- **Glossary and acronyms:** all 49 terms are used and defined; 8 changed after publication (CCIR, PIR and others), 3 have a proponent or label conflict (battle rhythm, board, liaison); 81 acronyms, none unused, 4 missing (MDMP, METT-TC, NIPRNET, SIPRNET).
- **Links:** of 11 unique web addresses, 7 work, 1 is a 404 and 3 failed to load from outside the Army network.
- **Index:** a random sample of 60 entries had 4 wrong pointers (6.7%, 95% interval 2.6–15.9%); 6 of 145 entries checked were wrong. Commander's intent (51 paragraphs) and the military decision-making process (10) have no entry.
- **Meetings (Ch. 4):** the manual gives no meeting-load limits, only a sample division rhythm of 11 events between 0600 and 2000; the guide adds weekly budgets (member 3 h, owner 4 h, lead 8 h) as adjustable defaults, with the meeting-load research cited for direction only. 24 rows, the most of any part.
- **Communications (Ch. 6):** the PACE example breaks its own rule that an alternate must not depend on the primary; redundancy only helps where failures are independent, so the guide adds an independence check.
- **Shifts and fatigue (Ch. 7, 9):** "same intensity for extended periods" conflicts with the sleep research (for example 6 h a night for 14 days has an effect like 1–2 nights without sleep); the guide uses planned rest and light and heavy shifts.
- **Decisions and briefings (App. A, B):** the manual has no confirmation round in briefings and no risk step in decision papers; the guide adds both. Silent reading is faster than listening (about 238 vs 183 words per minute), so the guide prefers a pre-read plus a short talk.
- **Rehearsals, drills, reports (App. C, E, F):** the manual gives no time, standard or refresh interval for rehearsals and drills; Figure F-1 is a deployment-cycle format and has no owner or status column for actions. The guide adds standards, refresh every 3–6 months and an action table.
- **Repeats:** 12 duplication rows; the closest repeats are 1-33 and 2-1 (similarity 0.97).

## Related manuals

- ADP 6-0, *Command and Control* (7 July 2026; the parent publication, retitled from *Mission Command: Command and Control of Army Forces*)
- FM 5-0, *Planning and Orders Production* (4 November 2024, with Change 1 of 11 August 2025; the manual cites 16 May 2022)
- FM 6-02, *Signal Support to Operations* (13 September 2019; source of the PACE material)
- ADP 3-0, *Operations* (21 March 2025; warfighting functions changed)
- [[FM-7-0]], *Training* (the repo's [Training management](https://github.com/RobertBoettcherSF/us-field-manuals/blob/guide/fm-7-0-training/guides/training-management.md) guide; the review report format is shared)
- AR 11-33, *Army Lessons Learned Program* (28 July 2022) and CALL Handbook 11-33 (June 2011; the source of Appendix F)
- ISO 22301:2019 (business continuity), HSEEP (2020 revision; exercises and rehearsals)

## Notes for the guide

Parts used: Chapters 1–9 and Appendices A–C, E and F. Appendix D is errors only.

**Split decision (2026-12-12):** the draft material came to about 26,000 words (about 52 A4 pages), so it is split into three guides under the ~25-page rule, each under 12,500 words (counted without table marks).

Guides on branch [`guide/fm-6-0-team-coordination`](https://github.com/RobertBoettcherSF/us-field-manuals/tree/guide/fm-6-0-team-coordination/guides), proposed in [PR #5](https://github.com/RobertBoettcherSF/us-field-manuals/pull/5) (open, not merged):

- [`guides/team-coordination.md`](https://github.com/RobertBoettcherSF/us-field-manuals/blob/guide/fm-6-0-team-coordination/guides/team-coordination.md): hub, about 9,800 words; intent and delegation, areas and estimates, weekly rhythm and meetings, decision papers, briefings, corrections; templates T1–T4; the plain-word glossary; sources and further reading.
- [`guides/base-and-information.md`](https://github.com/RobertBoettcherSF/us-field-manuals/blob/guide/fm-6-0-team-coordination/guides/base-and-information.md): about 8,100 words; organising a base, continuity, duty lead and shifts, records and handover, backup communications, liaison.
- [`guides/rehearsals-reviews-and-drills.md`](https://github.com/RobertBoettcherSF/us-field-manuals/blob/guide/fm-6-0-team-coordination/guides/rehearsals-reviews-and-drills.md): about 6,000 words; rehearsals, drills, review reports; templates T5–T8.

The guides link to the [[FM-7-0]] training guide ([PR #4](https://github.com/RobertBoettcherSF/us-field-manuals/pull/4)) by path and share its review terms and report format. PR #5 sets FM 6-0 to distribution A in `data/manuals.csv`, adds three README rows and regenerates `INDEX.md`; it will conflict slightly with PR #4 on the README and INDEX lines. Where the manual disagrees with the textbook, the guides follow the textbook and the row is in [[Possible Errors]].
