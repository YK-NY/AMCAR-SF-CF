# Auto ABS Cash Flow Engine — Design Spec

**Scope:** the engine and its structure for AMCAR 2023-1, an auto ABS.

---

## 1. Purpose

A cash flow engine for a US auto ABS deal. Given a deal definition, a starting pool (rep lines) and assumptions, it computes month by month the cash the collateral generates and how the waterfall distributes it to fees, tranches and the residual holder.

**Phase 1:**
1. A deterministic base case runs from closing to the end of the deal.
2. A fixed set of stress cases runs on the same engine.
3. How much loss can the deal absorb before a note is not paid in full, and which note goes first.
4. A waterfall replay over the first 3 months of actual reports (month 1 included) reproduces the reported payments within $1 a line. Any line that differs by more is reported with the reason.

## 2. Principles

1. **Checked results.** Every month, cash in equals cash out. The model is checked against the servicer reports to a tolerance of $1 a line. The same inputs give the same output.
2. **Deal facts live in data, not code.** Tranches, fees, payment steps and triggers are in the deal's config file.
3. **Mechanics follow the legal documents.** The regular monthly waterfall is Section 5.7 of the Sale and Servicing Agreement. The Indenture holds the post-acceleration order and the Class E interest rate. The prospectus is a summary, used only where the legal documents are silent.
4. **One model per behavior.** % ABS prepayment, CNL-curve defaults, 40% recovery with a 3-month lag. The stress cases try variants.
5. **Outputs are saved as files.**
6. **A missing input stops the run.** The engine names the missing value. It never substitutes zero or a default silently.

## 3. System at a glance

```
 deal config   ─┐
 starting pool ─┼─►  run(deal, pool, assumptions)  ─►  results  ─►  summary + checks
 assumptions   ─┘
```

| Input | What it is | Changes |
|---|---|---|
| Deal config | tranches, fees, payment steps, triggers, accounts | once per deal |
| Starting pool | the prospectus's 12 assumed pools (rep lines): balance, APR, remaining term, seasoning | once per deal |
| Assumptions | per-month lists (default, prepayment, severity, SOFR, non-paying share, 61+ day delinquency rate) plus recovery lag. The base case is one set; each stress case is another | every run |

## 4. Components

| Component | Job |
|---|---|
| Deal definition | Reads the deal terms from the config file and checks them. The terms stay the same through a run. The waterfall steps set the order of payment. Principal set aside at the principal steps is then paid to the note classes in their stated order |
| Starting pool | Reads and validates the rep-line table (and, for checks, the loan tape) |
| Collateral cash flows | Cash the pool generates each month: interest, scheduled principal, prepayments, recoveries |
| Fees | Each fee due each month, from the fee terms and the pool balance |
| Waterfall | Distributes available cash through the payment steps |
| Accounts and triggers | Tracks OC and reserve; reports the delinquency trigger (no cash effect) |
| Run and grid | Runs one set of assumptions, or all, and collects results |
| Checks | Every month, cash in equals cash out and balances reconcile. A failed check stops the run, naming the month and amount. Also: a zero or negative balance stops the run; a fully paid pool ends it; a class with a zero balance accrues no interest; money is in cents |

The collateral cash flows are the asset model and the waterfall is the liability model. They meet at one handoff: the cash available each month.

## 5. What happens each month

The collateral cash flows for all months are computed first. The waterfall then runs month by month:

```
1. Cash in             →  interest, principal, recoveries (rounded to cents)
2. Amounts due         →  servicing fee, agent fees (within and over annual caps), interest per note;
                          reserve draw if cash cannot pay steps 1 to 17
3. Steps 1 to 2        →  servicer, agent fees within caps
4. Steps 3 to 17       →  for each class A to E: interest, parity, matured principal shortfall
5. Step 18             →  principal distributable amount, with the step-down
6. Steps 19 to 22      →  reserve deposit, accelerated principal, agent fees over caps, residual
7. Principal to notes  →  the principal pool is paid in order A-1, A-2, A-3, B, C, D, E
8. Class E test        →  once, on the 24th distribution date
9. Clean-up call       →  if the pool is 10% or less of the original, redeem the notes and stop
10. Checks             →  no payment above its due, no negative balance, principal pool empty
11. Records            →  payments and accounts rows for the month
```

## 6. Outputs

Three monthly tables, a run summary and an events log per run:

| Output | Grain | Holds |
|---|---|---|
| Collateral cash flows | one row per month | interest, scheduled principal, prepayments, defaults (charge-offs at full balance), recoveries, pool balance and factor, WAC, WAM, weighted seasoning, 61+ day delinquency rate, cumulative defaults and net loss as % of the starting pool |
| Payments | one row per recipient per month | recipient type, amount due, amount paid, shortfall, ending balance; for tranches, the note factor |
| Accounts | one row per month | OC amount and ratio, reserve balance, trigger status, credit enhancement as % of the pool (hard: subordination, OC, reserve; soft: excess spread) |
| Run summary | one row per recipient | tranches: WAL, total interest, loss, first-loss month, payoff month, principal window. Fees: total paid, any unpaid |
| Events | one row per event | reserve drawn, step-down active, parity paid as principal, unpaid amounts, the Class E test, the call, with month and amount |

Fees are recipients in the Payments table; unpaid fees carry forward as a shortfall. The stress grid is the run summaries side by side, one column group per case.

## 7. Terms

A stress case changes one or a few assumptions directly (for example, defaults doubled).

**Glossary.** One meaning per term.

| Term | Meaning | Name in the code |
|---|---|---|
| Charge-off / default / gross default | Balance of loans written off in a month, at full balance. Brings in no cash | `charge_offs` (calculations); `gross_defaults` (collateral output) |
| Recovery | Cash received later on charged-off loans (recovery rate × charge-offs, after the lag). Does not change the pool balance | `recoveries` |
| Net loss | Charge-offs less recoveries | `cum_net_loss_pct` |
| CNL | Cumulative net loss over the life of the pool, as a share of the original pool. Base case 11% | `cnl` |
| Voluntary prepayments | The ABS reduction less charge-offs | `voluntary_prepayments` |
| Principal collected | Scheduled principal plus voluntary prepayments, as cash. Recoveries are separate | `principal_collected` |
| Pool balance | Balance of the loans still in the pool | `opening_balance`, `ending_balance`, `pool_balance` |
| Notes outstanding | Unpaid principal on all notes | `notes_outstanding` |
| OC | Pool balance less notes outstanding. Negative after heavy charge-offs | `oc_amount` |
| Target OC | 14.75% of the pool less the reserve, but not below 0.5% of the original pool | `target_oc_pct`, `target_oc` |
| Parity | Amount by which the notes through a class exceed the pool, after principal already assigned at earlier steps | `parity` |
| Principal distributable amount | The month's principal the notes are due: the pool's fall, less any amount held back to keep OC at its target (the step-down). Paid at step 18 | `principal_distributable` |
| Accelerated principal | Cash left after step 19, paid to the notes (step 20) while OC is below its target | `accelerated_principal` |

## 8. Code layout

Files and functions are listed in Appendix A.

## 9. Model rules

| Rule | Detail | Source |
|---|---|---|
| Prepayment | % ABS, base 1.5%. The speed covers all principal reduction beyond scheduled payments, charge-offs included; voluntary prepayments are the remainder. Variant: average ABS of the 14 prior pools by month (`data/prior_pools_abs_speed.csv`, months with at least 4 pools) | prospectus Annex A |
| Starting pool | The 12 assumed pools (rep lines). The table gives assumed cutoff dates of 2/1/2023 for six lines (84.8% of the balance) and 3/1/2023 for six (15.2%); the engine takes all lines as of the actual cutoff date, Feb 5, 2023 | prospectus |
| Base case | 11% CNL; loss timing 25 / 35 / 25 / 15% over years 1 to 4; recovery 40%, 3-month lag | prospectus |
| Default | Liquidated Receivable: 120+ days delinquent, or 90 days after repossession. Net Liquidation Proceeds enter Available Funds in the month collected | Sale and Servicing Agreement |
| SOFR | 4.55806% flat: the 30-day average for 2023-03-15 (NY Fed Markets API, `sofrai`, field `average30day`). A-2-B all-in 5.28806% (+0.73%). The prospectus assumed the forward curve as of 2023-02-23 but gives no figure | NY Fed |
| Day count | Actual/360 for A-1 and A-2-B; 30/360 for all others | Sale and Servicing Agreement |
| Distribution date | 18th of each month, or the next business day. First: 2023-04-18. First collection period: 2023-02-06 to 2023-03-31 (54 days) | prospectus |
| Business day | Not a Saturday, Sunday, or a day banks in Wilmington DE, Fort Worth TX or New York NY may or must close. Dates are saved in `data/distribution_dates.csv` | Sale and Servicing Agreement |
| First period | Scheduled principal = monthly payment × 1.775 less interest; unscheduled reduction = balance after scheduled principal × (1 − (1 − SMM)^1.775) | Sale and Servicing Agreement; servicer report |
| Servicing fee | 2.25% a year of the prior period's ending pool balance, ×1/12 (first period: days / 360) | prospectus |
| Other fees | Trustee and trust collateral agent $425, owner trustee $250 a month; reviewer $0; review fee up to $250 per contract tested, only when a review is run (not modeled). The trust pays only what the servicer has not | prospectus; servicer reports |
| Fee caps | Per calendar year: owner trustee $100,000; trust collateral agent and trustee $100,000; reviewer $200,000. Excess is paid at step 21 | Sale and Servicing Agreement 5.7(a)(ii) |
| Reserve | Fixed at 2.00% of the initial pool, $27,258,778.46 | Sale and Servicing Agreement |
| OC target | Initial 5.75% of the cutoff pool. Target = 14.75% of the pool at the end of the collection period less the reserve, not below 0.5% of the original pool | prospectus |
| Parity timing | Note balances immediately before the distribution date against the pool at the end of the collection period | Sale and Servicing Agreement |
| Final date | From a class's final scheduled date, what it is still owed (less principal already assigned that month) is paid at its matured principal shortfall step | Sale and Servicing Agreement |
| Interest on unpaid interest | Carries forward and accrues at the class rate | prospectus (PDF p.130) |
| A-2-A / A-2-B | One class. Each accrues at its own rate; principal is shared pro rata | prospectus p.11 |
| Interest shortfall | Class A shares in proportion to interest due. Within A-2, pro rata by principal, capped at each note's interest due, any excess to the other note | modeling choice |
| Delinquency trigger | Reported only. Over-60-day balance / pool at the start of the period, against 5.30% (periods 1-12), 6.90% (13-24), 7.20% (25-36), 7.60% (37+). Delinquent means the obligor failed to pay at least 90% of a scheduled payment, loan not liquidated. A breach lets noteholders vote on an asset representations review. Input: 61-90 plus 91-120 day delinquency of the 14 prior pools, average by month since closing over months with at least 4 pools (1-47, then held), in `data/delinquency_61plus_vector.csv` | prospectus |
| Items skipped | Purchased receivables; investment earnings (only if the servicer invests); supplemental servicing fees (late fees, payoff excess); extensions (they delay principal). Held in a separate monthly input (purchased amounts, investment earnings, extension fees, supplemental servicing fees): zero in projections, filled with the reported amounts for the replay | prospectus; servicer reports |
| Clean-up call | Exercised when the pool is 10% or less of the original: notes redeemed with accrued interest, leftover cash to the residual, run stops. The run also stops when all notes are paid | prospectus pp.68, 78 |
| Rounding | Collateral flows, amounts due and payments in cents; cash in equals cash out exactly | modeling choice |
| Base-case guard | The base run stops on any shortfall except: the principal distributable amount (carries forward), and accelerated principal while OC is below target | modeling choice |
| Applying principal | Principal steps add to one running total; it is applied to the notes once, after the last step, A-1 first. Parity, matured shortfall and the step 18 and 20 caps allow for amounts already in the total | Sale and Servicing Agreement 5.7(b); modeling choice |

**Parity and step 18.** Both are owed in full in the same month; neither the prospectus (pp.85 to 87, 130) nor the agreement reduces step 18 for parity paid. The model follows the text, caps the total at the cash and what the notes owe, and carries the unpaid part forward. Not confirmed against a servicer report.

**Class E rate** (Indenture, "Class E Interest Rate"). 0% on interest paid up to and including the 24th distribution date. On that date a one-time test asks whether overcollateralization is at its target: the pool balance at the end of the collection period against the notes outstanding after that date's payments. If met, Class E pays 6.25%, first paid on the 25th distribution date; if not, 0% for the rest of the deal. The Indenture says: "prior to the twenty-fourth Distribution Date, 0.00%. From and after the twenty-fourth Distribution Date, (i) if on the twenty-fourth Distribution Date the excess of the Pool Balance over the Outstanding Amount of the Notes is equal to or greater than the greater of (1) the Pool Balance times 14.75% minus the Specified Reserve Balance and (2) the Original Pool Balance times 0.50%, 6.25% per annum" (and 0.00% if less). Our reading: the rate applies to interest accruing from the 24th date, so interest paid on that date, which accrued before it, is at 0%. The result is stored and not tested again. The Indenture does not say whether the balances are before or after the payments; "after" follows its definition of "Outstanding", which excludes notes whose payment money has been deposited with the Trustee

## 10. Documents

Indenture; prospectus; Sale and Servicing Agreement; monthly servicer reports (first three); NY Fed 30-day average SOFR.

## 11. Validation against actual reports

- **Method:** waterfall replay. Feed the actual collections from the 10-D reports into the waterfall and check that the engine reproduces the reported note payments, tranche balances and OC. This tests the mechanics separately from the assumptions.
- **Window:** the first 3 months (March, April and May periods).
- **Not exercised in 3 months:** reserve draw, parity, matured shortfall, the shared interest shortfall, the late-life step-down, the Class E test and the call. The step-down is also checked against the month 35 report.
- **Tolerance:** $1 a line.
- **Result (built, `replay.py`):** 87 of 99 lines match within $1. The 99 are 33 lines from the servicer report, compared in each of the 3 months. The twelve that differ ($1.75 to $3.53) are accelerated principal, the A-1 balance, the total notes balance and OC, because the reports round each fee and interest line to whole dollars.
- **Pending check (not done):** run the engine on the prospectus's own assumptions (no defaults, its ABS speeds, call exercised) and compare each class's WAL with the prospectus's published weighted average life table. The stress cases show how WAL moves with the inputs; they do not compare it with the prospectus.

## 12. Prepayment, default and recovery rules

Loss timing. The yearly shares are the sponsor's own (prospectus, valuation assumptions): 25% / 35% / 25% / 15% of the lifetime loss in months 1-12, 13-24, 25-36 and 37-48. All losses end at month 48. The split by month inside each year comes from the loss history of the 14 prior pools in Annex A (data/prior_pools_cumulative_net_loss.csv):

1. For each pool, the loss in a month = its cumulative net loss that month minus its cumulative net loss the month before.
2. For each month, average those losses over the pools that have data for that month, using months with at least 4 pools (months 1-47).
3. Within each year, divide each month's average by the year's sum and multiply by the sponsor's share for that year. Month 48 repeats the month 47 weight.
4. Smooth with a 3-month average: each month is the average of the month before, itself and the month after (the first and last months use the two available). Then scale so the total equals the lifetime loss. The yearly totals may then differ from the sponsor's shares by up to about 2%; this is accepted.

The monthly loss shares are built in Excel and saved to a data file in data/, which the code reads.

Worked example, year 1, months 1 and 2 (losses are cumulative net loss as a share of each pool's original balance):

- Month 1: the 14 pools' losses are 0.00, 0.01, 0.01, 0.01, 0.01, 0.00, 0.01, 0.00, 0.00, 0.00, 0.00, 0.00, 0.00, 0.00 (%). Average: 0.00357%.
- Month 2: cumulative 0.02, 0.06, 0.06, 0.07, 0.08, 0.04, 0.03, 0.02, 0.02, 0.02, 0.01, 0.01, 0.01, 0.01 (%), less month 1, gives 0.02, 0.05, 0.05, 0.06, 0.07, 0.04, 0.02, 0.02, 0.02, 0.02, 0.01, 0.01, 0.01, 0.01 (%). Average: 0.02929%.
- The averages for months 1 to 12 add up to 1.45168%. Weight of month 1 = 0.00357 / 1.45168 = 0.2460%. Weight of month 2 = 0.02929 / 1.45168 = 2.0174%.
- Total gross charge-offs = $1,362,938,923 x 11% / (1 - 40%) = $249,872,136. Year 1 share = 25%. Month 1 = 0.2460% x 25% x $249,872,136 = $153,685. Month 2 = 2.0174% x 25% x $249,872,136 = $1,260,213.
- Smoothing: before smoothing, months 11, 12 and 13 are $6.12M, $6.13M and $8.79M. Smoothed month 12 = (6.12 + 6.13 + 8.79) / 3 = $7.01M.

The code uses the computed loss curve as it is: data/loss_timing_curve.csv (months 1 to 48, month 48 included, shares adding up to 1), built in Excel from the steps above. The description of month 48 repeating month 47 in step 3 is how the curve was designed; the file is the source.

An extension past month 48 (the monthly loss falling by a fixed percentage each month, factor 0.946 from the three 2018 pools, to month 84) is a variant for phase 2, not the base case.

Loss timing variants looked at (phase 2, not decided). Each keeps the 11% total ($249,872,136 of gross charge-offs). Share of the total by year:

| Variant | Year 1 | Year 2 | Year 3 | Months 37-48 | After month 48 |
|---|---|---|---|---|---|
| Base: sponsor's yearly shares | 25.0% | 35.0% | 25.0% | 15.0% | 0% |
| Front-loaded: shape of the four oldest prior pools (2018-1 to 2019-1) | 40.0% | 40.2% | 13.2% | 6.7% | 0% |
| Front-loaded: average of each pool's own monthly loss, all 14 pools | 37.7% | 35.1% | 16.6% | 10.5% | 0% |
| Back-loaded: real prior-pool loss levels to month 47, the rest of the 11% after month 47 | 13.2% | 12.3% | 5.8% | 3.7% | 65.0% |
| Extension: base shares scaled down, about 6% after month 48 (declining 0.946 a month) | 23.5% | 32.9% | 23.5% | 14.1% | 6.0% |

Example, year 1 gross charge-offs: base 25.0% = $62.5M; front-loaded (four oldest pools) 40.0% = $100.0M; back-loaded 13.2% = $33.0M. The back-loaded variant puts 65% of losses after month 47, which the prior pools do not support (they show about 12-15% after month 47); it is kept for reference only.

**Each month, for each rep line:**
1. **Scheduled principal and interest** from balance, APR and remaining term (level payment). Interest = balance × APR × actual days ÷ 365 (simple interest; 54 days in the first period). Interest received is that amount reduced by the non-paying share of the pool: loans 31 or more days delinquent or extended, as a percent of the pool. Non-paying share (month m) = A(m) + E:
   - A(m) = average 31+ day delinquency of the 14 prior pools in Annex A for month m since closing (31-60, 61-90 and 91-120 day rates added per pool, averaged across pools with at least 4 pools in months 1-47; later months hold month 47). File: `data/delinquency_31plus_vector.csv`. Not scaled to this deal's reports.
   - E = 1.95% for extended loans, flat: the average of 1.60%, 1.92% and 2.33% in the first three servicer reports (the prospectus has no history).
   - Example: month 1 = 3.11% + 1.95% = 5.06%; month 47 = 12.66% + 1.95% = 14.61%. The first three reports show 4.15%, 5.25% and 6.55%. Only interest is reduced, not the pool balance or principal. In the replay, the reported interest is used.
2. **Total unscheduled reduction.** SMM = ABS / (1 − ABS × (seasoning − 1)), where seasoning = the line's seasoning at the cutoff plus the months elapsed at the end of the collection period (1.775 for period 1, 2.775 for period 2, and so on). Reduction = SMM × the balance after scheduled principal. It includes voluntary prepayments, payments from third parties, repurchases and charge-offs. This is Annex A's definition (Prepayment (ABS) Speed), which is how the historical speeds and servicer reports measure it; the SMM formula is the Bond Market Association conversion given there. The prospectus's life tables assume no defaults, so everything leaving early is prepayment. Here the ABS speed covers both: defaults come from the loss curve and the rest is prepayment.
3. **Gross defaults (charge-offs)** = initial pool balance × CNL × the month's timing share ÷ (1 − recovery rate), allocated to rep lines in proportion to balance, at full balance. Severity = 1 − recovery rate.
4. **Voluntary prepayments** = total unscheduled reduction − gross defaults. If negative, the run stops and names the month.
5. **Recoveries** = recovery rate × gross defaults from 3 months earlier, received as cash (Net Liquidation Proceeds) in the month received.

**First-period scheduled principal.** Simple (chosen): monthly payment × 1.775 − interest, treating the balance as unchanged while 1.775 installments are paid; $24.81M. Exact: lowers the balance after the first installment, but compounds the rate monthly (APR / 12), unlike the actual/365 interest used everywhere else; $24.91M. The difference is 0.4%. The data does not show on which days in the period borrowers paid, so the simple form is kept.

## 13. Stress testing

Built in `src/stress.py`. Each stress case is the base case with some inputs changed.

**End-of-run defaults check.** Runs on every scenario, in the stress script and not in the base case, with that scenario's own parameters. Three deal-level totals must tie within tolerance, or the run raises an error:
- Net loss = the scenario's CNL × the original pool.
- Gross defaults = net loss ÷ (1 − recovery rate).
- Recoveries = recovery rate × gross defaults.

They differ only if the model could not play out the full loss curve, for example because the pool ran out early. The check applies to cases 1, 2, 4 and 5 (they change the collateral inputs). It adds nothing for case 3, where the collateral run is identical.

**Case 1: two-axis grid, CNL against ABS.**
- Axes: CNL multiple (1x, 1.25x, 1.5x, 2x) against ABS speed (1.0%, 1.5%, prior-pool curve).
- Each scenario goes through the collateral, the waterfall and the defaults check. A failed run is marked and does not stop the grid.
- Master table, one row per scenario: CNL multiple and ABS setting; principal loss per note ($ and %); first interest shortfall month per note; WAL per note; call month; the month OC first falls below its target; the month the delinquency trigger is first breached; reserve draw; residual; excess spread (interest collected less note interest).
- Views: one table per measure, CNL multiples as rows and ABS settings as columns.

**Case 2: breakeven.** Its own runs, not the grid's. Breakeven is the lowest loss multiple at which a note ends the run with unpaid principal. It runs with the call off, because with the call on all notes are redeemed in full and none can show a loss. Unpaid principal part-way through the run is not a loss; later excess spread can repay it. For each ABS setting the result is the multiple at which the first note is hit, and which note. The search starts at 1.0x and steps up 0.5x (to at most 5.0x) until a note is left unpaid or the run fails; the interval is then bisected to 0.01x and the upper end is reported. The first interest shortfall (first month a note is paid less than its interest due) is reported beside it as a separate, earlier marker, not part of the definition.

**Case 3: clean-up call on and off.** Two runs of the base case. Shows the size of the tail and what the residual is worth. A waterfall switch only; the collateral is unchanged.

**Case 4: lower recovery.** Gross defaults are held at the base amount, 11% / (1 − 40%) = 18.33% of the original pool, and the recovery rate is cut, so net loss rises. Holding CNL at 11% instead would only change timing.

| Recovery | Net loss (CNL) |
|---|---|
| 40% (base) | 11.0% |
| 30% | 12.8% |
| 20% | 14.7% |

The 30% and 20% levels are stress choices, not prospectus figures. Each scenario sets CNL = 18.33% × (1 − recovery).

**Case 5: longer recovery lag.** 3 months to 6. Net loss is the same, but cash arrives later. Kept separate from case 4 so each effect shows on its own.

**Runs with the call off.** With the call on, the notes are redeemed in full, so no note can show a loss and the grid, recovery and lag runs say nothing about whether the notes are paid. `stress.py grid|recovery|lag --call-off` replaces the base case with one that has `exercise_clean_up_call=False` and adds `_call_off` to the output file names (for example `stress_grid_call_off.csv`). The call-on files do not change. The "base" row in a call-off file is the call-off base case. Case 3 and breakeven do not take the argument. Example: `cd src && ../.venv/bin/python stress.py grid --call-off`.

**Not built.** A recovery-by-lag grid (recovery 40%, 30%, 20% against lag 3, 6, 9 months; nine runs); front- and back-loaded loss timing; losses past month 48; SOFR +100 bp.

## 14. Reserve cap and release (not built)

**Rule.** Specified Reserve Balance = 2.00% of the initial pool, never more than the notes outstanding after steps 1 to 18 (Sale and Servicing Agreement, definition of Specified Reserve Balance). Any excess is released into Available Funds (Section 5.8(c)).

**Built now.** The reserve target is the fixed $27,258,778.46; step 19 tops up to it; nothing is released.

**Base case.** Not needed: the clean-up call ends the deal before the notes fall below the reserve. Stress runs with the call off can reach that point late in the deal and may need the cap and release.

**Circularity.** The cap needs the notes after step 18. Those depend on the step-down paid at step 18. The step-down depends on the required pro forma note balance = pool − (14.75% × pool − Specified Reserve Balance), which uses the capped reserve. So the reserve needs step 18, and step 18 needs the reserve. The same figure is used in the target OC, accelerated principal (step 20) and the Class E test.

**To build.** Fix one ordering before coding and check it on a month where the notes are below the reserve. Candidates: (a) use the capped reserve from the notes at the start of the date less principal assigned before step 18, with no iteration; (b) iterate step 18 and the reserve until they agree. Then add the release to Available Funds, with tests.

## Appendix A — Functions as built

The waterfall is deliberately few functions: one flat function for a distribution date.

| Where | Function | Job |
|---|---|---|
| deal.py | `load_deal` | Reads the deal config, validates it, returns the deal object |
| pool.py | `load_rep_lines`, `load_delinquency_vector` | Read the starting pool (12 rep lines) and the delinquency vector |
| distribution_dates.py | `load_distribution_dates` | Reads the collection periods and distribution dates |
| scenarios.py | `base_case` | Builds the base case assumptions |
| collateral.py | `project_collateral` | Collateral cash flows month by month from the rep lines |
| collateral.py | `save_collateral_table`, `save_collateral_workbook` | Save the collateral table (CSV and xlsx) |
| collections_input.py | `collections_from_collateral` | Turns the collateral table into one `Collections` record per period |
| waterfall.py | `initial_state` | The deal at closing: note balances, reserve, nothing carried |
| waterfall.py | `run_waterfall` | Runs the dates in order; stops at the call or when the notes are paid |
| waterfall.py | `pay_distribution_date` | One distribution date, from cash in to records |
| waterfall.py | `split_pro_rata` | Splits cash in proportion to claims, in cents; raises if there is cash and no claims |
| waterfall.py | `build_payment_groups` | Groups the notes paid as one (each alone; A-2-A and A-2-B together), from the config |
| waterfall.py | `pay_notes_in_order` | Pays principal to the groups in order, split by balance within a group |
| waterfall.py | `matured_shortfall` | Balance of a class past its final scheduled date that the principal assigned so far does not pay |
| waterfall.py | `round_cents` | Rounds to cents |
| waterfall_outputs.py | `save_waterfall_tables` | Builds and saves the payments, accounts, run summary and events tables |
| run.py | `main`, `check_base_case` | Runs the base case; stops on an unexpected shortfall |
| replay.py | `collections_from_report` | Turns one servicer report row into a `Collections` record |
| replay.py | `check_input_cash` | Stops if the cash fed in plus pass-through late and repo fees is not the report's total available funds |
| replay.py | `state_from_report` | The state at the start of a month, rebuilt from the report's previous month (month 1: closing) |
| replay.py | `run_replay` | Runs the months through `pay_distribution_date`, reset to the report each month or chained |
| replay.py | `compare` | Every report line against the model: report, model, difference, flag |
| replay.py | `carried_fields`, `chain_check` | What a state carries to the next month; the chained run against the reset run |
| replay.py | `format_for_reading`, `main` | Writes the two replay tables; runs the reset and chained replays |
| stress.py | `grid_scenarios`, `call_scenarios`, `recovery_scenarios`, `lag_scenarios` | The scenarios of cases 1, 3, 4 and 5 |
| stress.py | `check_defaults` | End-of-run defaults check |
| stress.py | `scenario_metrics` | Notes' loss, WAL and first shortfall, call month, OC months, trigger month, reserve draw, residual, excess spread |
| stress.py | `run_scenario`, `run_all` | Collateral, defaults check and waterfall for one scenario; all scenarios, with a failed one marked |
| stress.py | `breakeven` | Case 2: steps up the CNL multiple (call off) until a note has unpaid principal or the run fails; bisects; reports the cushion left |
| stress.py | `grid_views`, `main` | Case 1 tables by measure; runs the case named on the command line |

## Appendix B — Post-acceleration order (not built)

Not implemented in phase 1; the base case never reaches it. Recorded so it can be built, probably as a stress case.

**When it applies** (Indenture): after the notes are accelerated, or after an Event of Default of these kinds:
- Interest on the Controlling Class (Class A until paid) unpaid for 5 days.
- Principal of any note unpaid on its final scheduled distribution date.
- An insolvency event of the issuer.
- The issuer becoming taxable as a corporation.

A default on a covenant or representation alone does not change the order.

**The order.** One pool: Available Funds plus the whole reserve account balance.
1. Fees to the servicer, reviewer, owner trustee, trustee and trust collateral agent, with no annual caps.
2. Class A interest, split by the amounts due.
3. Class A principal: A-1 until zero, then A-2 and A-3 together, split by balance.
4. Class B interest, then Class B principal until zero.
5. The same for Class C, Class D and Class E.
6. Whatever is left goes to the certificateholder.

There is no parity step, step-down, reserve deposit or accelerated principal. The main difference from the regular order is that A-3 is paid together with A-2, not after it.

**To build:** test for an Event of Default every month; once one has occurred, pay the following months with this order (reserve added to the funds); report the month it started.
