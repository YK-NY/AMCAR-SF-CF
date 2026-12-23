# AMCAR 2023-1 cash flow model

## 1. What it is

A month-by-month cash flow model of one deal, AmeriCredit Automobile Receivables Trust 2023-1 (subprime auto loans). It projects the pool's cash, then runs it through the 22-step waterfall to pay fees, interest and principal to each note and the residual to the certificateholder. Closed March 15, 2023; pool cutoff February 5, 2023; $1,362,938,923 of loans; $1,284,620,000 of notes in eight classes (A-1, A-2-A, A-2-B, A-3, B, C, D, E). The model is a static pool projection: it projects the 12 rep lines at closing and does not process the monthly loan tapes, so it cannot see loan-level behavior after closing.

## 2. The question it answers

- How much loss can the deal absorb before a note is not paid in full, and which note goes first.
- What each note's weighted average life and payoff month are in the base case.
- Does the waterfall reproduce what the servicer actually paid in the first months.
- How WAL and loss change when prepayment speed, loss, recovery or recovery lag change. Yield is not built.
- What each note gets with and without the clean-up call, and how long the tail runs.
- What the deal documents do in unusual states: reserve draw, interest shortfall, parity, step-down, matured shortfall.

## 3. How to run

Python 3.12 in the project's `.venv`. Steps 1 and 2 run from the project folder; the rest run from inside `src`. Run the steps in order. Step 5 alone produces the base case.

| Step | Command | What it does |
|---|---|---|
| 1 | `.venv/bin/python src/deal.py` | loads and checks the deal config |
| 2 | `.venv/bin/python src/distribution_dates.py` | rebuilds `data/distribution_dates.csv` (only if the config dates change) |
| 3 | `cd src && ../.venv/bin/python pool.py` | loads and checks the starting pool and delinquency vector |
| 4 | `cd src && ../.venv/bin/python collateral.py` | base case collateral cash flows |
| 5 | `cd src && ../.venv/bin/python run.py` | collateral, then waterfall; saves payments, accounts, run summary and events tables to `outputs/` (CSV and formatted .xlsx) |

Other runs, all from inside `src`: `replay.py` (replay against the servicer reports), `stress.py grid|breakeven|call|recovery|lag` (add `--call-off` to grid, recovery or lag), `closing_characteristics.py` (pool tables at closing), and the test `../.venv/bin/python ../tests/test_a2_interest_shortfall.py`.

Do not run Python with `-O`: some checks use `assert`. If the config or a data file is wrong, the model stops and says what is wrong. It never fills a gap.

## 4. Inputs and sources

The Sale and Servicing Agreement governs the regular monthly waterfall. The Indenture governs the post-acceleration order (not built) and the Class E rate. The prospectus summarizes the deal; the model uses it only for what the legal documents do not give, such as the pool, the prior-pool history and the base case assumptions.

**Data files** (`data/`):

| File | What it is | Source |
|---|---|---|
| `starting_pool_rep_lines.csv` | the 12 rep lines: balance, APR, remaining term, seasoning | prospectus |
| `distribution_dates.csv` | collection periods and distribution dates | built from the 18th-or-next-business-day rule and the US federal holiday calendar |
| `delinquency_31plus_vector.csv`, `delinquency_61plus_vector.csv` | average delinquency of the 14 prior AMCAR pools by month since closing | prospectus Annex A |
| `prior_pools_abs_speed.csv`, `prior_pools_cumulative_net_loss.csv`, `prior_pools_pool_factor.csv` | history of the 14 prior pools | prospectus Annex A |
| `loss_timing_curve.csv` | monthly share of lifetime loss, months 1 to 48 | built in Excel from the sponsor's yearly shares and the prior-pool loss history |
| `servicer_reports.csv` | figures from the first three monthly reports, copied from the reports into the file | servicer 10-D reports |
| `pool_composition_at_closing.csv`, `pool_distributions_at_closing.csv` | FICO, LTV, make, state and so on at the cutoff | prospectus |

## 5. Assumptions

Nothing here was fitted to the servicer reports.

| Assumption | Base case | Source |
|---|---|---|
| Prepayment (ABS) | 1.5% every month. The ABS speed covers all principal reduction beyond the scheduled payment, charge-offs included; voluntary prepayments are what is left after charge-offs. A variant uses the prior pools' average ABS by month | prospectus Annex A definition |
| Cumulative net loss | 11% of the original pool | prospectus |
| Loss timing | 25 / 35 / 25 / 15% over years 1 to 4, split by month from the prior-pool loss history, smoothed, ending at month 48 | prospectus (yearly shares); Annex A (monthly shape) |
| Recovery | 40% of the charged-off balance, received 3 months later | prospectus |
| Non-paying share of the pool (interest not received) | prior-pool average 31+ day delinquency by month, plus 1.95% for extended loans | Annex A; the 1.95% is the average of the first three reports |
| SOFR | 4.55806% flat (A-2-B is the only floating note) | NY Fed 30-day average at closing |
| Clean-up call | exercised when the pool is 10% or less of the original | prospectus |

Pool, interest and fee rules:
- The pool is the prospectus's 12 rep lines, not a loan tape.
- Loan interest is simple, actual/365.
- Note interest is actual/360 for A-1 and A-2-B and 30/360 for the others.
- The servicing fee is 2.25% a year of the prior period's ending pool balance.
- The trustee and trust collateral agent ($425) and owner trustee ($250) are paid monthly, with annual caps. The reviewer fee is $0.

Readings of the documents:
- **Class E timing.** The 6.25% is first paid on the 25th distribution date. This is our reading of "from and after the twenty-fourth Distribution Date".
- **Matured principal shortfall.** Paid at its own step, net of principal already assigned, as the prospectus and agreement read. It has never paid anything in any run, and no report shows how the servicer does it.
- **Class A interest shortfall.** The documents give no rule for a shortfall; it is shared in proportion to interest due. No run has an interest shortfall; the test in section 7 exercises the split.

## 6. How the model works

**Collateral side.** Each month and for each rep line: level-payment interest and scheduled principal; total unscheduled reduction from the ABS speed; charge-offs from the loss curve, at full balance; voluntary prepayments as the difference; recoveries three months after the charge-off. Interest received is reduced by the non-paying share. Only interest is reduced, not the pool balance. The first period is 54 days (Feb 6 to Mar 31, 2023).

**Waterfall side.** Each distribution date takes the month's cash and pays in this order:

1. Servicing fee.
2. Trustee, collateral agent and owner trustee fees, within annual caps.
3. For each class A to E in turn: interest (A-1, A-2 and A-3 pari passu), then parity, then any matured principal shortfall (steps 3 to 17).
4. Step 18: principal distributable amount, reduced by the step-down.
5. Step 19: reserve deposit.
6. Step 20: accelerated principal, while overcollateralization is below its target.
7. Step 21: fees above the caps.
8. Step 22: residual to the certificateholder.

Principal collected at these steps is paid to the notes once, A-1 first.

**Mechanics worth knowing.**
- Overcollateralization is a target note balance, not a trigger: 14.75% of the pool less the reserve, but not below 0.5% of the original pool. The step-down holds back principal that would take the notes below that balance.
- The reserve is fixed at $27,258,778.46 (2.00% of the initial pool) and is drawn only if cash cannot pay steps 1 to 17.
- Class E pays 0% on interest through the 24th distribution date. A one-time test on that date, after its payments, decides whether it pays 6.25% from the 25th or 0% for the rest of the deal. In the base case it passes.
- Every month the model checks that cash in equals cash out and that balances reconcile. A failed check stops the run.
- Money is in dollars with two decimals; the four collateral flows are rounded to cents once, as they enter the waterfall.

## 7. Validation

**Replay of the first three reports** (`replay.py`). The waterfall is fed the servicer's own collections for March, April and May 2023, with nothing from the collateral projection. It pays the deal, and each amount it works out is compared with the same line in that month's report. There are 33 lines a month, 99 in all: fees, interest on each note, principal, accelerated principal, the reserve, ending note balances and overcollateralization. Each month starts from the report's balances for the month before.
- **Result:** 87 of the 99 comparisons agree within $1. Fees, interest, the principal distributable amount, the step-down and the reserve agree to the dollar. Cash in equals cash out every month.
- **The other 12** differ by $1.75 to $3.53. They are accelerated principal, the A-1 balance, the total notes balance and OC. The reports round each fee and interest line to whole dollars while the model keeps cents, and accelerated principal takes whatever cash is left, so the model's cents land there.
- **Reserve:** the reports show $27,258,778; the deal requires $27,258,778.46, so the model tops it up by 46 cents in months 2 and 3.

**Month 35 step-down check.** The February 2026 report (distribution 35) shows $2,569,991 of principal held back from the notes by the step-down. The model's step-down formula, applied to that report's own balances, gives the same amount. The formula is the report's required note balance ($388,336,659, the pool less the target OC) minus the notes if all of the month's principal were paid to them ($385,766,668). This is a check of the formula on one later month; the model's own month 35 is not compared, because its base case pays down faster than the real deal.

**Not covered by any report:** the reserve draw, parity, the matured shortfall, the shared interest shortfall, the Class E test (month 24) and the call.

**Tests.** One test file, `tests/test_a2_interest_shortfall.py`, with two tests.
- **Interest shortfall split.** When cash cannot pay Class A interest in full, the shortfall is shared in proportion to what each note is owed. No real run has a shortfall, so the test reruns month 1 with 50 made-up cash amounts, from $8.0M to $10.5M, and checks that no note is paid more than it is owed and that A-2-A and A-2-B together get their proportionate share of what Class A received.
- **Base case safety check.** It reruns the base case and confirms the payments table matches the one saved from the last accepted run. It does not test that the numbers are right; it only flags if a later code change moves the base case results.

## 8. Results

**Base case.** Every note is paid in full with no interest shortfall. The clean-up call is reached at month 45 and the deal ends. The certificateholder receives $53.1M in total.

| Note | WAL (years) | Principal window (months) | Paid off |
|---|---|---|---|
| A-1 | 0.21 | 1 to 5 | 5 |
| A-2-A / A-2-B | 1.05 | 5 to 21 | 21 |
| A-3 | 2.22 | 21 to 32 | 32 |
| B | 2.90 | 32 to 37 | 37 |
| C | 3.38 | 37 to 44 | 44 |
| D | 3.76 | 44 to 45 | 45 |
| E | 3.76 | 45 | 45 |

**Stress cases.** Run from inside `src` as `../.venv/bin/python stress.py <case>`. Tables are written to `outputs/`. SOFR is not stressed, because only A-2-B floats.

| Case | What changes | Command | Output file |
|---|---|---|---|
| 1. Loss and speed grid | Loss at 1.0x, 1.25x, 1.5x and 2.0x of the base 11%, against ABS of 1.0%, 1.5% and the prior-pool curve (12 runs) | `stress.py grid` | `stress_grid.csv`, `stress_grid_views.csv` |
| 2. Breakeven | The loss multiple is raised until a note ends the run unpaid | `stress.py breakeven` | `stress_breakeven.csv` |
| 3. Clean-up call | The base case with the call exercised and not exercised | `stress.py call` | `stress_call.csv` |
| 4. Lower recovery | Recovery of 30% and 20% instead of 40%, with defaults held at the base amount | `stress.py recovery` | `stress_recovery.csv` |
| 5. Longer recovery lag | Recoveries arrive after 6 months instead of 3 | `stress.py lag` | `stress_lag.csv` |

With the call on, no note can take a loss, because the call redeems all notes in full when the pool falls to 10%. So breakeven always runs with the call off, and cases 1, 4 and 5 take `--call-off` (for example `stress.py grid --call-off`), which adds `_call_off` to the file names. The results below are with the call off.

**Notes unpaid at the end, call off** (`stress_grid_call_off.csv`)

| Loss multiple | ABS 1.0% | ABS 1.5% | ABS curve |
|---|---|---|---|
| 1.0x | paid | paid | paid |
| 1.25x | paid | paid | paid |
| 1.5x | not run | paid; reserve drawn $23.0M of $27.3M | not run |
| 2.0x | not run | $75.0M unpaid (D $36.1M, E $38.9M); OC down to -$80.4M | not run |

**Why four cases do not run.** "Not run" means the model stopped before the waterfall. In some month the charge-offs are larger than the total unscheduled reduction (the ABS speed applied to the balance), so voluntary prepayments would be negative, and nothing is reported. This follows from the prospectus's ABS definition, which counts charge-offs inside the reduction. It is not a bug, but it limits how far the loss can be raised at slower speeds.

**Breakeven** is the lowest loss multiple at which a note ends the run unpaid. With ABS 1.5% it is 1.578x the base loss (a CNL of 17.4%), and Class E is hit first. The other two ABS settings fail the check before any note is hit:

| ABS | Fails at | Reason |
|---|---|---|
| 1.0% | 1.5x | month 14: defaults above the ABS reduction |
| 1.5% | no failure; a Class E loss at 1.578x | |
| Prior-pool curve | 1.5x | month 47: defaults above the ABS reduction |

"Fails" means two different things. For ABS 1.0% and the curve the model stops: in the month shown, charge-offs are larger than the total unscheduled reduction, so voluntary prepayments would be negative and no results are produced at that loss multiple. For ABS 1.5% the model runs at every multiple tried, and "fails" means a note ends the run unpaid (Class E at 1.578x).

**Sensitivity** (call off; WAL in years). Speed is the main driver of WAL. Loss barely moves WAL but uses up the reserve. Class E has no WAL at 2.0x, because it receives no principal at all.

| Case | Class D WAL | Class E WAL | Reserve drawn | Notes unpaid at end |
|---|---|---|---|---|
| Base (1.0x, ABS 1.5%) | 4.04 | 4.67 | $0.4M | none |
| ABS 1.0% | 4.82 | 5.45 | $0 | none |
| ABS curve | 4.49 | 5.27 | $0 | none |
| Loss 1.25x | 4.05 | 4.66 | $3.8M | none |
| Loss 1.5x | 4.05 | 4.63 | $23.0M | none |
| Loss 2.0x | 4.54 | none | $27.3M (all) | $75.0M (D and E) |
| Recovery 30% | 4.05 | 4.68 | $2.7M | none |
| Recovery 20% | 4.05 | 4.69 | $7.1M | none |
| Recovery lag 6 months | 4.03 | 4.60 | $0 | none |

**Call and extension risk.** The call affects only the two junior notes. A-1 through C have the same cash flows with or without it. With the call off in the base case, the deal runs to month 59 instead of ending at month 45; Class D's WAL goes from 3.76 to 4.04 years and Class E's from 3.76 to 4.67. The residual rises from $53.1M to $54.0M, and $0.4M of the reserve is drawn in the last months. Slower prepayment stretches the tail: with the call off, the deal runs to month 68 at ABS 1.0% and month 67 on the prior-pool curve.

**Unusual states the runs reach.** From the events log of the base case:
- Months 1 to 16: the deal pays extra principal (step 20) to build overcollateralization up to its target, but cash runs out before the target is reached. From month 17 the target is met.
- Months 16 to 42 (27 months): overcollateralization is at its target, so the notes are paid down only to the balance that leaves it there (the pool less the target). The step-down stops any principal beyond that, and the rest of the cash moves on to the later steps.
- Month 24: Class E's one-time test passes. Overcollateralization after that month's payments ($56,106,305.85) equals its target, so Class E pays 6.25% from month 25.
- Parity is paid as principal in months 35 to 45, and the principal distributable amount is short in months 4 to 8, 12 to 17, 36 and 39 to 45.
- The reserve is drawn only in stress runs (and in the last months with the call off). No run has an interest shortfall, and the matured shortfall has never paid anything.

## 9. Known simplifications and open items

**Left out on purpose**
- **Purchased receivables, extension fees, investment earnings.** They cannot be modeled from the pool alone. In the first three reports they reached the notes at $936,531, $482,228 and $474,228 (about 1.1% of available funds). The model's cash is that much lower, so overcollateralization builds slightly slower.
- **Loan tape.** The pool is 12 rep lines. Weighted APR and term in the output are close to, not equal to, the reports'.
- **Characteristics after closing.** FICO, LTV, make and state are from the cutoff date only.
- **Delinquency.** The non-paying share uses prior-pool history, not scaled to this deal's reports.
- **Call proceeds.** The model assumes the purchaser pays exactly the redemption price. In reality the purchaser would pay for the loans (about $129.6M at month 45), and the extra would go to the certificateholder, so the call-month residual is understated. The notes are not affected.
- **SOFR** is flat.
- **Pricing, yield and credit enhancement tables.** Not built. The model gives note cash flows, WAL and loss; no price, yield or spread.

**Open items**
- **Reserve cap and release.** Not modeled. The agreement caps the reserve at the notes outstanding and releases any excess. The cap is circular with the step-down. In the base case it does not bind before the call. In call-off stress runs the notes fall below the reserve in the last four or five months, so the residual in those months is understated; notes are not affected.
- **Parity and step 18.** Both are paid in full in the same month, as the agreement is read. In months 36 and 39 to 45 cash cannot cover both and the principal distributable amount is short. No report has a parity payment, so this is unconfirmed.

## 10. Layout

| Folder | Contents |
|---|---|
| `config/` | the deal definition: dates, notes, fees, reserve, waterfall steps |
| `data/` | starting pool, distribution dates, delinquency and prior-pool history, loss curve, servicer reports, closing characteristics |
| `docs/` | design spec, project schedule, waterfall extract, servicer reports |
| `Deals/` | deal documents: prospectus, Sale and Servicing Agreement, Indenture |
| `src/` | the code |
| `tests/` | the test |
| `outputs/` | tables written by runs (collateral, payments, accounts, run summary, events, stress, replay) |
