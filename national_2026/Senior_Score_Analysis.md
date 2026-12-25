# BDOAA 2026 National Senior Round | Problem difficulty and score analysis

**18 April 2026 · 150 minutes · 80 marks**  
Prepared for the BDOAA Academic Team · 26 December 2026

**Q1 was the hardest to score on. Q2 was the main source of credit.** Q4 and Q3 were close enough that a small change in the cohort could reverse their order. The average scored script earned **3.42/80 (4.27%)**. Even the highest total reached only 25% of the available marks.

## Scope and checks

The analysis uses the original [Senior question paper](https://olimpicos.net/files/bdoaa/BDOAA_2026_Q1-4.pdf) and the Senior tab of *BDOAA-2026 National Result*, cross-checked against its CSV. Problem numbers follow the examination. The public report includes aggregate statistics only.

- Of 151 roster entries, **116 had numeric marks for all four questions**, including 32 with four explicit zeroes. These 116 form the primary cohort. There were no partially populated score rows.
- The other 35 had four blank question cells and a displayed raw total of zero. Attendance and marking status cannot be inferred from this. One pair of matching name, school and grade fields had one blank and one scored entry. Only the scored entry enters the main analysis.
- The live sheet and CSV agreed on the number of scored rows and the four column sums. Each scored row summed to its raw total and every mark was within the printed bounds. The analysis assumes the columns use the original paper's mark scale.
- Use the **raw marks** to measure question difficulty. The sheet's grade adjustments apply to totals. A zero does not distinguish an omitted answer from an unsuccessful attempt. There are no subpart scores or time records.

## Difficulty compared with the advance forecast

Facility is the mean score divided by the marks available. Lower facility means greater observed difficulty. The forecast was made before the results were supplied.

| Hardest first | Problem | Marks | Forecast stars | Forecast facility | Mean marks | Observed facility | Observed stars |
|---|---|---:|---:|---:|---:|---:|---|
| 1 | Q1 · Occultations and the Rohini Cycle | 17 | 4.5 | 18–28% | 0.220 | **1.29%** | ★★★★★ |
| 2 | Q4 · The Lost Years Written in the Stars | 30 | 5 | 12–20% | 0.823 | **2.74%** | ★★★★★ |
| 3 | Q3 · Tonmay’s Stellar Imaging | 19 | 4 | 25–35% | 0.563 | **2.96%** | ★★★★★ |
| 4 | Q2 · Olbers’ Paradox | 14 | 3 | 38–50% | 1.810 | **12.93%** | ★★★★☆ |

The observed scale is an editorial convention for this review. Five stars means below 10% facility, four means 10% to below 25%, three means 25% to below 45%, two means 45% to below 70%, and one means 70% or higher. The percentages retain differences that stars hide.

The forecast placed Q4 ahead of Q1 in difficulty. It correctly identified Q2 as the most accessible, but **every question fell below its forecast range**. The four forecast midpoints imply 20.57/80, about six times the observed mean.

Q3 exceeded Q4 by only **0.22 percentage points**. A paired bootstrap gave a 95% interval of **−0.96 to +1.32 points** for Q3 minus Q4. Treat these questions as comparably difficult. This is a sensitivity check using 20,000 resamples of 116 whole score rows with replacement, NumPy default random generator seed 2026 and percentile endpoints. It does not establish how another year's participants would perform.

## How students earned marks

| Problem | Positive marks | Zero marks | Mean when positive | Highest mark | At least half marks | Share of marks awarded |
|---|---:|---:|---:|---:|---:|---:|
| Q1 | 7 (6.0%) | 109 (94.0%) | 3.64 | 8/17 | 0 | 6.4% |
| Q2 | 77 (66.4%) | 39 (33.6%) | 2.73 | 10/14 | 1 | 53.0% |
| Q3 | 43 (37.1%) | 73 (62.9%) | 1.52 | 4.5/19 | 0 | 16.5% |
| Q4 | 37 (31.9%) | 79 (68.1%) | 2.58 | 10.5/30 | 0 | 24.1% |

No one earned full marks on any question. The four columns contributed 25.50, 210.00, 65.25 and 95.50 marks, respectively, summing to **396.25**.

- **Q1** had the steepest entry barrier. Its seven positive scores averaged more marks than positive scores on any other question. The first task asks students to combine lunar parallax and angular radius, then reuse the result. Review whether a correct diagram or a valid later method could earn independent credit.
- **Q2** supplied 53.0% of earned marks despite carrying just 17.5% of the paper. For 25 scripts it was the only source of credit. The early solar solid-angle and flux calculations offer clear starting points. The data cannot tell us how many students reached the shell argument.
- **Q3** offered some access but little progress in marks. Its highest score was below the seven marks available for the first two parts combined. Check the marking of coordinate plots, pixel scale and angular area before attributing low scores to the later binary-orbit ambiguity.
- **Q4** earned a positive score on fewer scripts than Q3, yet contributed more marks overall. It had the strongest association with performance on the other three problems. Check the printed chart resolution and separate the marks for identifying objects, measuring positions and inferring the date. The totals alone cannot establish whether time pressure caused the low scores.

## Overall distribution

| Measure | Advance estimate | Observed |
|---|---:|---:|
| Mean | 19–24 | 3.42 |
| Median | 15–20 | 2.00 |
| Maximum | 55–68 | 20.00 |
| Top 10% threshold | 35–42 | 8.50 (lowest of the top 12) |
| Above 40/80 | 5–12% | 0% |

The interpolated 90th percentile was 8.25. The population standard deviation was 4.36 marks. The middle half of scores lay between 0 and 4.125.

| Raw marks | Scripts | Share |
|---|---:|---:|
| 0 | 32 | 27.6% |
| Above 0 through 2 | 29 | 25.0% |
| Above 2 through 5 | 32 | 27.6% |
| Above 5 through 10 | 12 | 10.3% |
| Above 10 through 15 | 7 | 6.0% |
| Above 15 through 20 | 4 | 3.4% |

**93 of 116 scripts (80.2%) earned at most five marks.** Only three earned something on all four questions. This concentration near zero limits how well the paper can distinguish participants at the lower end. It also makes small changes to partial credit consequential.

## Which questions separated stronger performances?

| Problem | Upper vs lower 27% gap by raw total | Gap by other three questions | Corrected item–total correlation |
|---|---:|---:|---:|
| Q1 | 4.08 pp | 3.72 pp | 0.233 |
| Q2 | 31.05 pp | 13.36 pp | 0.442 |
| Q3 | 7.30 pp | 5.09 pp | 0.429 |
| Q4 | 8.71 pp | 6.90 pp | 0.529 |

For each gap, subtract the lower group's mean facility from the upper group's mean facility. Each group contains the equivalent of 31 scripts, splitting ties fractionally at the boundary. The second grouping ranks by the other three questions to remove the question's own contribution. The correlation is Pearson's correlation between a question's score and the sum of the other three.

The lowest 31 by raw total all scored zero. The first gap therefore measures only how much the upper group earned. **Q2 had the largest gap even after exclusion, while Q4 had the highest corrected correlation.** These measures describe different aspects of separation. Neither establishes selection validity without an independent measure of later performance.

## Grade and missing-data sensitivity

| Grade | Roster rows | All four blank | Scored rows | Explicit zero totals | Scored mean | Scored median | Roster mean including blanks as zero |
|---|---:|---:|---:|---:|---:|---:|---:|
| 10 | 46 | 12 | 34 | 9 | 2.31 | 1.00 | 1.71 |
| 11 | 70 | 12 | 58 | 18 | 3.57 | 2.00 | 2.96 |
| 12 | 35 | 11 | 24 | 5 | 4.61 | 3.75 | 3.16 |
| All | 151 | 35 | 116 | 32 | 3.42 | 2.00 | 2.62 |

Including the 35 blank records as zero reproduces the sheet's displayed grade averages. Under this convention the question facilities are 0.99%, 9.93%, 2.27% and 2.11% in paper order. The ranking is unchanged, although Q2 crosses the five-star boundary. Blank rates differ across grades, so the choice of denominator affects grade comparisons.

The displayed correction factors for Grades 10 and 11 are approximately 1.458 and 0.207. The observed differences between normalised and raw totals are +1.60 for 45 of 46 Grade 10 entries, zero for the remaining entry, +0.25 for Grade 11 and zero for Grade 12. Confirm the intended rounding and exception before using the adjustments in any retrospective comparison. No scores were changed.

## Recommendations for the Academic Team

1. **Verify the score scale and roster status first.** Confirm the four columns contain final raw marks out of 17, 14, 19 and 30. Reconcile blank rows with attendance, check the repeated roster fields and document grade adjustments.
2. **Review partial credit before changing topic coverage.** Sample scripts across the score range, especially Q1 geometry and Q3 plotting. Record whether later work received follow-through credit after an early mistake.
3. **Pilot the full paper under the 150-minute limit.** Keep challenging final parts, but give each problem an independently scorable opening. Test the physical charts at examination print size.
4. **Record subpart marks and attempt status separately next year.** Distinguish absence, blank response, attempted zero and partial credit. This would let the team test whether the bottleneck was entry, later reasoning, time or marking.
