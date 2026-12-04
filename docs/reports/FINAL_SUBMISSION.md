# SkillGuard: Final Submission (SWE 330 Phase 3 and SWE 380 Sprint 3 / Finalization)

**Team:** Ibrahimatatri (Product Owner, research lead), Baiselaired (Scrum Master, architecture lead), ixmecrash (data pipeline and detector lead), skyr-csc (validation and communication lead)
**Repository:** https://github.com/Ibrahimatatri/SWE-330-and-380 · **Release:** `v1.0.0` · **Date:** December 5, 2026

This page is the entry point for grading. It summarizes the project and links each required item to its evidence. The full reports are:
- **SWE 330:** [`docs/reports/SWE330_Final_Report.md`](SWE330_Final_Report.md), the architecture, GQM evaluation, trade-offs, and contributions.
- **SWE 380:** [`report/final.md`](../../report/final.md), the research question, data, method, results, validation, threats, and related work.

## Summary

**Problem.** AI-agent Skills (`SKILL.md` files) tell an agent what to do with the user's permissions, and half of all Skill files on GitHub are copies of another file. Nobody checks what a copied Skill asks the agent to do.

**What we built.** SkillGuard is a static scanner that reads each Skill as plain text and never runs it. It flags six capability categories: commands, network, file changes, credentials, installs, and scripts. It uses 18 rules, and each flag gives the line and the reason. The tool is a modular monolith with a ports-and-adapters core and one plugin interface for detectors.

**Research question (SWE 380).** Are widely reused Skills more likely to carry risky capabilities? We scanned all 1,612,927 valid Skills in GitSkills v1.0.0.
- Skills found in 5 or more repositories were flagged more often than Skills found in only one: 52.0% vs 46.2%, odds ratio 1.26.
- Once Skill length is accounted for, the difference almost disappears (adjusted odds ratio 1.02).
- Three categories stay higher even after adjusting for length:
  - installs (1.53);
  - network (1.34);
  - credentials (1.29).

**Accuracy.** A manual review of 120 Skills found:
- precision of 0.71–1.00 by category, so flags are usually right;
- recall of 0.23–0.71, so many capabilities are missed, most of all file changes and network access.

The census rates are therefore lower bounds.

**Architecture evaluation (SWE 330 GQM).**

| Question | Answer | Evidence |
|---|---|---|
| Q1 Extensibility | Mostly | After the first category, each new one took 2 files and 0 core changes. Changes were not fewer lines than in the single-file baseline. |
| Q2 Isolation | Yes | 100% of tests passed after every addition; 0 dependency violations. |
| Q3 Reproducibility | Yes on macOS; not shown elsewhere | Two full runs were identical. The one non-author trial, on Windows, failed because the setup used `make`. |
| Q4 Performance | Yes | 1.46× the baseline's runtime with the same rules, within the 2× limit; 24.5 minutes for all 1.6M Skills on 8 cores. |
| Q5 Explainability | Yes | 100% of findings have a rule, a line, and a reason; 188 tests; coverage 99% for detectors and parsing, 94% for the core. |

## SWE 330 Phase 3: where each item is

| Item | Evidence |
|---|---|
| Problem, stakeholders, requirements | SWE 330 report §2–3; `docs/User Persona.md` |
| GQM goal, questions, metrics | SWE 330 report §4; `docs/proposal/SWE330_Phase1_GQM_Proposal.md` |
| Architecture views and key decisions | `docs/architecture/README.md`, `docs/architecture/changes-since-phase2.md`, ADRs 0001–0011 in `docs/decisions/` |
| Implementation | `src/skillguard/`; 188 tests in `tests/`; CI in `.github/workflows/tests.yml` |
| Evaluation results and analysis | SWE 330 report §8–9; `results/evaluation/` (`gqm_final.csv`, `extensibility.csv`, `benchmark.csv`, `reproducibility.csv`) |
| Trade-offs, limitations, lessons, future work | SWE 330 report §10–12 |
| Demo and presentation | `docs/presentation/` (demo Skill, demo plan, slide outline); final slides presented by all four members |
| Individual contributions | SWE 330 report §13; `docs/reflections/` |
| AI use | `ai-use-log.md` |

## SWE 380 Sprint 3 and finalization: where each item is

| Item | Status | Evidence |
|---|---|---|
| Final results | Done | `results/census/` (whole population), `results/sample/`, `figures/prevalence_by_reuse_census.png` |
| Robustness, sensitivity, and subgroup checks | Done | `results/census/robustness.csv`, `subgroups.csv`, `length_baseline.csv` |
| Error analysis with inspected examples | Done | `docs/validation/error-analysis.md` |
| Manual validation | Done, one rater | `data/annotations/SkillGuard_validation.csv` (#41), `results/validation/validation_scores.csv`, `docs/validation/ANNOTATION_GUIDE.md` |
| Cited final report, findings separate from interpretation | Done | `report/final.md`, `report/references.bib` |
| Threats to validity | Done | `THREATS_TO_VALIDITY.md`; report §8 |
| Tagged release | Done | `v1.0.0` |
| Reproduction instructions | Done | README "Setup and execution", including commands without `make`; `data/README.md` for the dataset |
| Clean-setup trial by a non-author | Done, failed | `docs/evaluation/trial-baiselaired-11_27.md`: Windows 11 stopped at `make setup`. The README now gives make-free commands. |
| Sprint 3 review and retrospective, with the most important improvement | Done | `docs/retrospectives/sprint-3.md` |
| Individual reflections | See below | `docs/reflections/` |
| Responsible AI log | Done | `ai-use-log.md` |
| License and data terms | Done | `LICENSE` (MIT); GitSkills is CC-BY-4.0 and not redistributed |

## What is not done (stated, not hidden)

- **Second rater (#19).** Only one person reviewed the 120 Skills, and the review was not blind, so there is no kappa. The reports state this.
- **Human-timed PRIV experiment.** Not run, so Q1 has no data on human implementation time.
- **Clean-setup trial rerun.** The Windows trial failed and was not repeated after the README fix.
- **Reflections.** Reflections from ixmecrash and the remaining sections of Ibrahimatatri's are to be added by each member in their own words.

## How to run it

```bash
python -m venv .venv
source .venv/bin/activate                    # Windows: .venv\Scripts\activate
python -m pip install -e ".[dev,analysis]"
python -m pytest -q
python -m skillguard scan-file docs/presentation/demo/SKILL.md --text
```

The research pipeline needs the GitSkills release (44 GB, Zenodo record 21875637). See the README for the full steps.
