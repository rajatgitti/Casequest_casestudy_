# Casequest_casestudy_
It is a casestudy competition hosted by T. A. Pai Management Institute (TAPMI), Manipal under YUKTA 2026: Unleash Your Inner Business Titan
# Playwell Delivery Reliability: CaseQuest Entry

**Team:** Sherlock Benchers

A data-led diagnosis of Playwell's late-delivery problem, plus a simple rules-based tool (the **Delivery Promise Calibrator**) that helps Marketing, Operations, Finance and Technology make better decisions before the next campaign.

---

## 1. The challenge

Playwell is preparing for a major online campaign.
- Marketing wants to push products that attract attention.
- Operations worries about delivery delays.
- Finance wants to protect business performance.
- Technology must improve decisions without replacing existing systems.

**Key question:** How can Playwell use data and technology to improve delivery reliability and business performance without creating another operational headache?

**Required outputs:** the most important operational issue, a dashboard, a practical explainable solution, and a PPT covering how it works, the decisions it supports, the expected improvement and how to test it. A working prototype is optional.

## 2. Our answer in one paragraph

57% of orders arrive after the promised date. Geography, customer segment, payment type and product category barely matter; **shipping mode explains almost everything**, and the cause is the **delivery promise**, not carrier speed. First Class promises 1 day but always takes 2 (100% late). Second Class promises 2 days but delivers in 4 on average, the same as Standard Class (80% late). We propose a weekly, rules-based calibrator that sets the promised days per shipping mode, flags each mode RED, AMBER or GREEN, and sends one table to every team. Replaying history, late-versus-promise falls from 57% to about 16%. A 4 to 6 week A/B pilot tests the commercial risk (conversion and cancellations).

## 3. Deliverables

| File | What it is |
|---|---|
| `Sherlock Benchers Delivery Reliability.pptx` | The 18-slide presentation |
| Colab notebook (Python) | The analysis, dashboard charts and working prototype |
| `clean_items.csv` | Cleaned item-level data (saved by the notebook to Drive) |
| `orders_clean.csv` | Order-level table used for the analysis |
| `campaign_readiness_rules.csv` | Output of the calibrator: RED, AMBER, GREEN table with actions |
| `data_quality_log.csv` | Counts for each data-quality check |
| `dashboard_overview.png`, `monthly_trend.png` | Dashboard charts used in the deck |

## 4. Data used

| Source | Content | Used? |
|---|---|---|
| `DataCoSupplyChainDataset_Case_Competition.xlsx` | 180,519 order items, 65,752 orders | Yes |
| `DescriptionDataCoSupplyChain.xlsx` | Data dictionary | Yes (reference) |
| `tokenized_access_logs` | Product-page browsing logs | **Not analysed** (file was not available) |

### Data-quality findings

- 7,932 items removed (cancelled, suspected fraud, or invalid status), leaving 172,587 items and 62,860 orders.
- 18% of items have a ship date earlier than the order date, and the date columns disagree with the supplied delivery days in half the rows. **We used the supplied delivery days and not date arithmetic.**
- Late flag verified: `Late_delivery_risk` matches `Delivery Status` for every non-cancelled order (3 blank flags were filled from the status).
- Messy labels repaired: four spellings of Standard Class, corrupted category names (for example `Cl3ats!!` for Cleats), junk department names (refilled from each item's category), segment and payment-type typos.
- 7 personal fields (email, password, names, street, zipcodes) were still in the file and were dropped.
- Three added fields (`Delivery_Risk_Probability`, `Product_Market_Fit_Index`, `Customer_Lifetime_Value_Predicted`) have about zero correlation with lateness and were excluded.
- Item-level profit varies within orders, so profit is summed by item and never double-counted.

## 5. Method

1. **Load and rename** columns to short names.
2. **Clean and validate**, writing a data-quality log.
3. **Define "late"** as Delivery Status = "Late delivery", on non-cancelled orders only.
4. **Order-level metrics** (late rate, delay), with sales summed from items.
5. **Slice** late rate by shipping mode, market, region, segment, payment type, category.
6. **Find the driver** by comparing promised and actual days per shipping mode.
7. **Quantify the stake**: sales and profit on late orders, by mode.
8. **Calibrate the promise**: for each mode, find the shortest promised days that keep the late rate at or below a target.
9. **Backtest**: learn the rule on 2015 to 2016, apply to 2017.
10. **Size a pilot** with a two-proportion power calculation.

## 6. Key results

| Shipping mode | Orders | Promised | Actual (avg) | Late rate | New promise | Late after |
|---|---|---|---|---|---|---|
| First Class | 9,595 | 1 day | 2.0 | 100% | 2 days | 0% |
| Second Class | 12,240 | 2 days | 4.0 | 80% | 5 days | about 20% |
| Same Day | 3,404 | 0 days | 0.5 | 48% | 1 day | 0% |
| Standard Class | 37,621 | 4 days | 4.0 | 40% | 5 days | about 20% |

- Overall: 57.3% late; $18.5M of $32.4M sales and $2.1M of profit sit on late orders.
- First and Second Class are 35% of orders but about 54% of late orders and late sales.
- Late rates are stable month by month from 2015 to 2017, so the problem is structural, not seasonal.
- Second Class delivers at the same speed as Standard Class.
- Replaying history with the new promises: late-versus-promise **57% to about 16%**, and sales on broken promises from $18.5M to about $5M (estimate).

## 7. The solution: Delivery Promise Calibrator

A weekly, rules-based workflow that runs on the order export Playwell already has.

1. **Pull** the latest 12 weeks of orders (CSV).
2. **Measure** the actual delivery days per shipping mode.
3. **Decide:** promised days = the shortest days with at most 25% late. Flag RED at 60% late or more, AMBER 30 to 60%, GREEN below 30%, GREY if under 500 orders.
4. **Publish** one table to Marketing, Operations, Finance and Technology. A named owner approves or overrides.

The prototype is the `readiness()` function in the notebook. The late-rate target is a setting (25% gives 5 days for Second and Standard Class; 0% gives 6).

**Why it is not another headache:** no new systems, four rows (not fifty), plain rules anyone can check, about 15 minutes a week, easy to undo because the promise is a setting.

## 8. How to test it

A 4 to 6 week A/B pilot on First and Second Class customers (50/50 split).
- **Goal metric:** share of orders delivered within the displayed promise.
- **Guardrails:** checkout conversion, cancellations, "where is my order" contacts, profit per order, shift to other modes.
- **Proposed rule:** scale if the goal is met and conversion falls by no more than 10% (relative); stop if cancellations rise materially.

## 9. How to reproduce

1. Put the data files in a Drive folder named `casequest` (inside `Colab Notebooks`).
2. Open Google Colab and mount Drive.
3. Run the notebook cells in this order:
   1. Setup, load and find files
   2. Rename columns; drop personal fields
   3. Cleaning and data-quality log
   4. Diagnose the late definition
   5. Final clean dataset
   6. Order-level baseline and slices
   7. Driver analysis (promised vs actual)
   8. Label standardisation (shipping mode, segment, payment, category, department)
   9. Promise calibration table and money-at-stake table
   10. `readiness()` rules, backtest and pilot sizing
   11. Dashboard figures and CSV exports
4. Re-run on any new export to refresh the table.

Requires Python 3 with pandas, numpy, matplotlib, seaborn, statsmodels and openpyxl (all available in Colab).

## 10. Limitations and assumptions

- **No conversion or repeat-purchase data**, so we cannot yet prove that late deliveries cost revenue. The pilot measures it.
- **Access logs not analysed.** They also cannot be linked to purchases, so no conversion claims would be possible. Category moves late rate by only about 4 points, which suggests product choice is safe if the promise is calibrated.
- **Replay figures assume actual delivery days do not change.** The $5M and $13M figures also assume late orders carry average order value.
- **Pilot sizing** (about 48,000 sessions per arm) assumes a 3.0% conversion baseline; replace it with Playwell's real rate. The 10% conversion-drop limit and the 95% and 80% on-time targets are proposals to agree with Finance.
- **2018 holds only 2,018 orders**, so its month-to-month swings are noise.
- Delivery times look unusually regular (an even 2 to 6 day spread), so real data will differ. The weekly rule adapts.
- One category sits under two departments; department refills used each category's most common department.

## 11. Team

**Sherlock Benchers** · CaseQuest 2026
