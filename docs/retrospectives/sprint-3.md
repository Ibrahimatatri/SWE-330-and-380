# Sprint 3 Review and Retrospective

**Sprint:** 3 (October 29 – November 18, 2026) · **Issue:** #27 · **Facilitator:** Baiselaired
**Status:** Final, 2026-12-05. Prepared by Ibrahimatatri from the sprint's PRs, issues, and trial notes.

## Sprint 3 deliverable checklist (SWE 380)

| Required item | Status | Evidence |
|---|---|---|
| Final or near-final results | Done | `results/census/` (whole population), `results/sample/` |
| Robustness, sensitivity, subgroup comparisons | Done | `robustness.csv`, `subgroups.csv` (threshold, continuous reuse, without CMD, length quartiles, bundled scripts) |
| Error analysis and manually inspected examples | Done (second rater pending) | AI-assisted inspection of 102 findings and skyr-csc's manual review of 120 Skills (#41), scored in `results/validation/validation_scores.csv` |
| Final figures and tables from the pipeline | Done | `make pipeline`, `make census` |
| Complete cited report draft, findings separate from interpretation | Done | `report/final.md` |
| Threats: dataset bias, measurement error, confounding, missing data, reproducibility, generalizability | Done | `THREATS_TO_VALIDITY.md` |
| Tagged release | Done | Tag and GitHub release `v1.0.0` (2026-11-27, after #40 merged) |
| Demonstration plan and presentation materials | Done | `docs/presentation/` |
| Retrospective with the most important process improvement | Done | This file |
| Clean-setup trial by a non-author | Done, failed | Baiselaired on Windows 11 stopped at `make setup` (`docs/evaluation/trial-baiselaired-11_27.md`); make-free commands added to the README |
| Individual reflections | Done | `docs/reflections/` |
| Final presentation | Done | Presented by all four members; slides cover context, problem, solution, implementation, findings, conclusion |

## What happened this sprint (facts)
- ixmecrash completed four detector categories (#38) on the plugin design from #36.
- #36 was merged into `main` on top of #33. The merge resolution, plus later import edits, left `main` unable to install or run. The integration branch restores it, keeps one design (ADR-0010), and moves the study pipeline onto it.
- The final results moved from the 15,000-Skill sample to the whole population of 1,612,927 Skills (ADR-0011).
- Skyr-csc approved #36 and #39; Baiselaired merged #36 and #39 (elicitation log).

## Changes to question, method, scope, or interpretation
| Change | Reason |
|---|---|
| Final detector set is #36/#38's (18 rules); the Sprint 2 rules are retired | One design for every reported number (ADR-0010) |
| Primary results from the census, not the sample | Feasible on 8 cores in about 25 minutes; no sampling error |
| Robustness outcome `any_risky_without_CMD` added | The broadest rule (CMD-001) dominates the "any category" outcome |
| Validation sheet regenerated for the final detectors | The Sprint 2 sheet's predictions came from retired rules |

## What went well
- `main` was repaired and both detector designs were merged into one (#40), and GitHub Actions now runs the 188 tests on every PR.
- The study scaled from a 15,000-Skill sample to all 1,612,927 Skills on one laptop, with identical results across two runs.
- The manual review of 120 Skills (#41) gave real precision and recall numbers instead of a guess, and it changed how we talk about the results (rates are lower bounds).
- Everyone presented their own section of the final presentation.

## What did not go well
- Two implementations of the same issue were built and merged without agreeing on one design. The merge broke `main`, and no automated check caught it because the repository had no CI.
- The manual validation started late, so there was no time for a second rater (#19); kappa could not be computed.
- The human-timed PRIV experiment was never run, so Q1 has no human-effort numbers.
- The setup instructions assumed macOS or Linux. The only clean-setup trial (Windows) failed on `make`, and there was no time to repeat it.
- Several deliverables were finished close to the deadline.

## Most important process improvement
Agree on one owner and one design per issue before coding starts. Most of Sprint 3's lost time came from two designs for the same issue being built and merged separately. (A GitHub Actions workflow that runs the tests on every PR was added in the integration PR, so a broken `main` now shows up immediately.)
