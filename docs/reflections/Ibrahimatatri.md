# Reflection: Ibrahimatatri

**Role:** Product Owner and research lead (all three sprints)

## What I contributed
- Set up the repository, issues, milestones, and the living documents (README, research question, data dictionary, threats to validity) — evidence: #31, issues #1–#13
- Wrote the SWE 330 Phase 1 GQM proposal — evidence: #30
- Built the Sprint 1 baseline scanner with inert test fixtures and safety tests — evidence: #32
- Built the Sprint 2 dataset pipeline (index, deterministic sample, scan, analysis) and wrote the Sprint 2 architecture views, ADRs, and annotation guide — evidence: #33, #34, #37
- In Phase 3, repaired `main` after the #36 merge, consolidated the two #15 designs onto the plugin detectors, ran the whole-population census, the robustness checks, and the GQM evaluation, scored the manual validation, and drafted both final reports and the presentation template — evidence: #40

## How I contributed to analysis, design, implementation, evaluation, and communication
- **Analysis:** chose the length baseline as the main competing explanation and the adjusted models that showed reuse matters mainly for installs, network access, and credentials.
- **Design:** wrote ADR-0010 (one plugin interface) and ADR-0011 (population census) after the two parallel designs collided.
- **Implementation:** the baseline, the dataset adapter, the census, and the integration fixes in #40.
- **Evaluation:** measured extensibility from Zaid's real commits in #38, reproducibility from repeated runs, and accuracy from Skylar's review.
- **Communication:** the phase reports, the PR descriptions, and the slides for the solution and implementation sections.

## What I learned
- **"Flagged more" doesn't mean "riskier."** At first the census looked like a clear answer: widely reused Skills were flagged more often. Then we checked length, and most of the difference went away, because reused Skills are just longer files. Now I always ask what else could explain a result before I believe it. Only installs, network, and credentials stayed higher, and that turned out to be the real finding.
- **Precision and recall tell different stories.** Before Skylar's review I only knew that our flags looked reasonable. Her review showed that the flags were usually right but the tool missed a lot, especially file changes written in plain English. I learned that a rule-based tool can be very explainable and still undercount, so our census numbers are lower bounds, not exact rates.
- **One merge can break everything.** After #36 merged, `main` couldn't even install, and nothing warned us because we had no CI. Fixing it took a big part of Sprint 3. I learned that tests only help if they run on every PR, which is why I added GitHub Actions.
- **Architecture is something you can measure.** With GQM I could check the plugin design against Zaid's real detector commits instead of just saying it was "extensible." The answer was "mostly," not a clean yes, and I think that honest answer was more useful.
- **Teamwork.** Our two designs for #15 clashed because nobody agreed on one first. As the Product Owner I should have caught that earlier.

## What I would do differently
- Agree on one owner and one design for each issue before anyone starts coding, so two people don't build the same thing in different ways.
- Explain big changes to the team before I push them. My integration PR (#40) was very large, and it was hard for others to review and follow.
- Start the manual validation in Sprint 2 instead of Sprint 3. Then we would have had time for a second rater and a kappa score.
- Test the setup on Windows early. Seth's trial failed only because we assumed everyone had `make`.

## How I used AI tools
I used Claude Code throughout the project, and every use is in `ai-use-log.md`. It helped me write and fix code, run the census and the analysis, score the validation, and draft the reports, slides, and PR descriptions. I didn't accept its output blindly:
- I re-ran the tests after each change.
- I checked every number in the reports against the generated CSV files.
- I corrected claims that were wrong or went too far, for example changing Q1 from "Yes" to "Mostly" and fixing a wrong example in the error analysis.

I wrote and pushed all the commits myself. The part I trusted least was anything that sounded confident without a file behind it, so the rule I followed was: no number in a report unless it comes from a file.
