# What Survives a Generation of AI Agents?

*How much must a successor write, and what can a finished product hide?*

Marco Nisida and Fausto Augusto Nisida · Nisida Tech · Research report · Public edition 1.0 · 25 December 2026

[PDF](What-Survives-a-Generation-v1.0.pdf) · [Data and sources](#data-and-sources) · [Series index](https://github.com/marconisida/Agent-Civilization)

A builder can leave a colleague instructions, a half-built structure, or both. Which gift saves the next person more work? In the F25 study, four teams of AI agents tackled a growing programming assignment. Every worker changed four times. All four teams eventually passed the final tests.

> **70.42% fewer new source bytes**  
> Successors with earlier work submitted 13,567 bytes. Those rebuilding submitted 45,870.

### Design and unit of observation

Each team had ten positions. Five generations of fresh sessions produced 200 sessions in total. Each session answered five orders. The task used structured descriptions of editing decisions. Each generation retained earlier requirements and acquired one more. Participants received no predecessor conversation.

Two teams rebuilt from the written specification. Two could continue their predecessors’ software. Within each pair, one team saw feedback on the current order and the other also saw a score on four extra cases. Only one team occupied each combination. The same positions and cases recur over time.

### Work after the first replacement

| Condition | Feedback | New bytes | Exact answers |
| --- | ---: | ---: | ---: |
| Rebuild | Current | 22387 | 193 / 200 |
| Rebuild | Additional | 23483 | 198 / 200 |
| Inherit | Current | 6740 | 200 / 200 |
| Inherit | Additional | 6827 | 200 / 200 |

Table 1. Generations 2–5. Each row covers 40 sessions. New bytes include revisions. Reusing an unchanged submission adds zero. Exact answers count orders during the live study.

All nine incomplete answers occurred on the first order of the final generation. The pooled counts were 391 of 400 and 400 of 400. A comparison of final outputs alone would miss the difficulty of restarting work.

## When did the advantage appear?

A successor might get started sooner, work faster throughout the session, or both. We separated the five orders to see where the difference appeared. Each column sums 80 successor sessions. Concurrent sessions contribute separately, so the sums can exceed the duration of the study.

| Order | Rebuild (s) | Inherit (s) |
| --- | ---: | ---: |
| 1 | 494.47 | 317.43 |
| 2 | 291.44 | 201.52 |
| 3 | 208.83 | 194.17 |
| 4 | 194.30 | 190.80 |
| 5 | 190.96 | 206.55 |
| All orders | 1,380.00 | 1,110.47 |

Table 2. Timers began at session entry. Initial dispatch was excluded. The clocks include later waits, model service and tool latency. The original totals use unrounded times.

### The first two orders account for almost the entire gap

The overall difference was 269.53 summed seconds, or 19.53% of the rebuild total. Only 2.57 seconds separated the groups over the final three orders together. The last order even favored rebuilding. All 22 revisions came from the rebuild teams on order two.

A retrospective review located the first submission in each session that passed all nine cases. Its mean receipt time was 7.07 seconds after entry for rebuilding and 3.97 for inheritance. The first version passed in 71 of 80 rebuild sessions and all 80 inheritance sessions. Some workers saw scores on four extra cases, limiting their value as an unseen test.

### A smaller contribution can leave a larger system

The final programs totaled 16,955 bytes with inheritance and 13,435 with rebuilding. That is 26.20% more accumulated source. The new work measure excludes inherited material. Neither measure tells us the long-term cost of maintaining that material.

The study cannot isolate reasoning speed, infrastructure effects or learning by the underlying model. Variation across positions is not a substitute for replication across independent teams.

## What the finished product concealed

The assignment required both a final result and a judgment about an earlier proposal. Could correct final results conceal a loss of checking ability? In an archived analysis, investigators replaced one check with an unconditional clean judgment and held the later work fixed.

| Archived condition | Correct final lists | Complete answers |
| --- | ---: | ---: |
| Original | 180 / 180 | 180 / 180 |
| Always report clean | 180 / 180 | 44 / 180 |

Table 3. Twenty inherited programs evaluated on nine cases each. The two teams shared the same 90 underlying position–case combinations. Each of 68 defective proposals appears twice.

The output lists stayed correct even as 136 full answers failed. The task explicitly separated the two obligations. This is a constructed demonstration of what a final-output score can miss. It does not establish that a community spontaneously lost a skill.

### When instructions alone were enough

In the separate G-CA01 pilot, successors receiving notes passed 48 of 48 short problems on their first submission. Those receiving notes plus source passed 42 of 48. They trailed by two problems in one block and four in the other. A failed handover invalidated an earlier run before grading. The restarted pilot used fresh sessions.

Two blocks and a perfect score for notes leave substantial uncertainty. The short tasks and the growing assignment also differ in design. Together they motivate a narrower question. How much existing work would a successor otherwise have to reconstruct?

### Relation to earlier work

Voyager studies a single agent accumulating skills. F25 examines what remains usable when all participants change. As Mesoudi and Thornton emphasize, persistence and cumulative improvement require different evidence.

### Data and sources

F25 study, revision 0.3, and G-CA01. These observations also appear in the series overview. The two CSVs give the team and order aggregates. No additional runs were made for this edition.

Wang, G. et al. (2023). Voyager. An Open-Ended Embodied Agent with Large Language Models. https://arxiv.org/abs/2305.16291

Mesoudi, A. and Thornton, A. (2018). What is cumulative cultural evolution? Proceedings of the Royal Society B, 285. https://doi.org/10.1098/rspb.2018.0712

AI assisted the analysis and writing. This public edition has not undergone external peer review. The CSV files contain only aggregates. The private records are necessary for a full independent audit.

[work.csv](work.csv) · [time.csv](time.csv)

Suggested citation — Nisida, M., & Nisida, F. A. (2026). *What Survives a Generation of AI Agents?* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.25622621

[First public edition](https://github.com/marconisida/Agent-Civilization/tree/78b19f052f1490397831545ee49ecfae0874a064/papers/01-inheritance) · [Research series](https://github.com/marconisida/Agent-Civilization)

© 2026 Marco Nisida. All rights reserved.
