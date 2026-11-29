# Hotel Overbooking and Service Recovery Analysis

**Group 12 – The Hotel Overbooking and Service Recovery Board**

An end-to-end statistical and exploratory analysis of hotel booking cancellations, overbooking exposure, and guest recovery prioritization using the Kaggle `hotel_bookings.csv` dataset under a frozen analysis plan (`Group Seed = 6067`, `α = 0.05`).

---

## Project Overview

Overbooking helps hotels offset cancellations and no-shows, but poorly calibrated buffers risk walking confirmed guests, eroding revenue, and harming brand reputation. This notebook establishes a reproducible sampling and statistical testing workflow to:

- Clean and filter raw booking records under frozen eligibility rules.
- Draw a deterministic **500-row sample** (`Group Seed = 6067`) from the cleaned dataset.
- Engineer guest risk and recovery-priority indicators without relying on cancellation outcomes or room price alone.
- Quantify cancellation probabilities, test booking benchmarks and rate differences, evaluate deposit and priority distributions, and test sensitivity around the `Long_Lead` cut-off.

---

## Repository Structure

```text
hotel-overbooking-and-service-recovery-analysis/
├── Hotel_booking_Analysis.ipynb   # Main Jupyter Notebook with cleaning, sampling, tests & plots
├── hotel_bookings.csv             # Raw hotel booking demand dataset (119,390 rows, 32 columns)
└── README.md                      # Project documentation
```

---

## Data Cleaning & Reproducible Sampling

1. **Missing Value Handling:** Filled missing `children` with `0` and missing `country` with `"Unknown"` (`agent` and `company` retained as-is).
2. **Eligibility Filtering:** Removed bookings with `0` guests (`180`), `0` nights (`715`), invalid `adr` (`< 0` or `> 1000`, `2` rows), or `"Undefined"` `market_segment` (`2` rows), leaving **118,561** eligible rows out of **119,390** raw rows. Identical rows were kept because multi-room group or travel-agent bookings can share identical attributes without a unique booking ID.
3. **Deterministic Sampling (`Group Seed = 6067`):** Assigned a 1-based `RowID` after cleaning, computed `SampleKey = (RowID * 6067 + 47) % 1000003`, sorted ascending by `SampleKey`, and selected the first **500** rows.

### Sample Snapshot (`n = 500`)

- **Lead Time:** Mean **105.87** days (SD **106.85**, median **72.00**, IQR **17.00–164.00**, max **608.00**)
- **ADR:** Mean **102.43 EUR** (SD **48.78**, median **94.18**, IQR **70.00–126.17**, max **338.00**)
- **Total Nights:** Mean **3.51** (SD **2.68**, median **3.00**, range **1.00–30.00**)
- **Special Requests:** Mean **0.55** (SD **0.76**, median **0.00**, max **4.00**)

---

## Engineered Indicators & Recovery Tiers

- `Long_Lead`: `1` if `lead_time >= 90` days (`224` bookings), else `0` (`276` bookings).
- `High_ADR`: `1` if `adr >= 120` EUR (`142` bookings), else `0` (`358` bookings).
- `Family_Stay`: `1` if `children + babies >= 1` (`41` bookings), else `0` (`459` bookings).
- `Extended_Stay`: `1` if `total_nights >= 5` (`105` bookings), else `0` (`395` bookings).
- `Recovery_Priority`:
  - **Tier 1: Protected/High** (`109` bookings / **21.8%**): `Family_Stay == 1`, `is_repeated_guest == 1`, or `total_of_special_requests >= 2`.
  - **Tier 2: Standard-Plus** (`151` bookings / **30.2%**): `High_ADR == 1` or `Extended_Stay == 1` (when not Tier 1).
  - **Tier 3: Standard** (`240` bookings / **48.0%**): Remaining bookings.

---

## Key Statistical Findings (`n = 500`, `α = 0.05`)

### 1. Conditional Cancellation Probabilities
- **Overall Cancellation Rate:** **187 / 500 (37.40%)**.
- **By Deposit Type:**
  - `No Deposit` (`n = 445`, `89.0%` of sample): **132** cancelled → `P(Cancelled | No Deposit)` = **29.66%**, `P(No Deposit | Cancelled)` = **70.59%**, joint `P(C & D)` = **26.40%**.
  - `Non Refund` (`n = 55`, `11.0%` of sample): **55** cancelled → `P(Cancelled | Non Refund)` = **100.00%**, `P(Non Refund | Cancelled)` = **29.41%**, joint `P(C & D)` = **11.00%**.
- **Long-Lead (`lead_time >= 90`) by Customer Type:**
  - `Transient` (`n = 155`): **94** cancelled (**60.65%**)
  - `Transient-Party` (`n = 57`): **23** cancelled (**40.35%**)
  - `Contract` (`n = 12`): **3** cancelled (**25.00%**)

### 2. One-Sample Proportion Test (`H₀: p = 0.30` vs. `H₁: p ≠ 0.30`)
- **Observed Rate:** **37.40%** (95% CI: **[33.16%, 41.64%]**).
- **Result:** `z = 3.6108`, two-sided `p = 0.000305` → **Reject `H₀`**. Cancellations significantly exceed the 30% planning benchmark.

### 3. Two-Sample t-Test on ADR (Controlled Stratum)
- Filtered to `customer_type == "Transient"` and `deposit_type == "No Deposit"`:
  - **City Hotel (`n = 203`):** Mean **114.64 EUR**, median **108.30 EUR**, SD **43.75**.
  - **Resort Hotel (`n = 120`):** Mean **102.08 EUR**, median **85.00 EUR**, SD **62.92**.
- **Welch's t-Test (`H₀: μ_City = μ_Resort`):** Mean difference **12.56 EUR** (95% CI: **[-0.29, 25.41]**), `t = 1.9281`, `df = 187.72`, two-sided `p = 0.0554` → **Fail to Reject `H₀`** at `α = 0.05` (though the Mann–Whitney U median check yields `p = 0.0002`).

### 4. Chi-Square Test of Independence (`Deposit_Collapsed × is_canceled`)
- Collapsed `Deposit_Collapsed` into `"Non Refund"` vs. `"No Deposit / Refundable"` (minimum expected count **20.57 >= 5**).
- **Result:** `χ² = 103.4369`, `df = 1`, `p = 2.6882e-24` → **Reject `H₀`**. Cancellation behavior is strongly associated with deposit category.

### 5. Chi-Square Goodness of Fit (`Recovery_Priority` vs. `35% / 30% / 35%` Plan)
- **Observed vs. Planned (`n = 500`):**
  - **Tier 1: Protected/High:** **109 (21.8%)** observed vs. **175.0 (35.0%)** expected (contribution: **24.89**)
  - **Tier 2: Standard-Plus:** **151 (30.2%)** observed vs. **150.0 (30.0%)** expected (contribution: **0.01**)
  - **Tier 3: Standard:** **240 (48.0%)** observed vs. **175.0 (35.0%)** expected (contribution: **24.14**)
- **Result:** `χ² = 49.0410`, `df = 2`, `p = 2.2433e-11` → **Reject `H₀`**. The sample skews more heavily toward Tier 3 Standard bookings and fewer Tier 1 Protected/High bookings than the `35% / 30% / 35%` capacity plan.

### 6. Sensitivity Check (`±15` Days on `Long_Lead`)
| Cut-Off (Days) | Total `Long_Lead` (`n`) | `Transient` Cancel % | `Transient-Party` Cancel % | `Contract` Cancel % |
| :--- | :---: | :---: | :---: | :---: |
| **75** | 246 | 59.17% | 36.92% | 25.00% |
| **90** | 224 | 60.65% | 40.35% | 25.00% |
| **105** | 207 | 58.74% | 44.23% | 25.00% |

`Transient-Party` cancellation rates shift the most across the `75–105` day window (**36.92%** to **44.23%**), whereas `Contract` stays flat at **25.00%** and `Transient` stays near **59%–61%**.

---

## Tech Stack

- **Language:** Python 3
- **Libraries:** `numpy`, `pandas`, `matplotlib`, `scipy`
- **Environment:** Jupyter Notebook

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone [https://github.com/abhirxp/hotel-overbooking-and-service-recovery-analysis.git](https://github.com/abhirxp/hotel-overbooking-and-service-recovery-analysis.git)
   cd hotel-overbooking-and-service-recovery-analysis
   ```

2. **Install dependencies**
   ```bash
   pip install numpy pandas matplotlib scipy jupyter
   ```

3. **Run the notebook**
   ```bash
   jupyter notebook Hotel_booking_Analysis.ipynb
   ```

---

## Author

**Abhirup Ghosh** ([@abhirxp](https://github.com/abhirxp)) — Group 12 (*The Hotel Overbooking and Service Recovery Board*)
