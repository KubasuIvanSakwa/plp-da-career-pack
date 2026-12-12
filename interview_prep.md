# Data Analyst Interview Preparation — Kubasu Sakwa

---

## Part 1: Five Technical Questions & Answers

### 1. Explain the difference between an `INNER JOIN` and a `LEFT JOIN`, and give a practical example.
- **Core Difference:** An `INNER JOIN` returns only rows where the join key matches in **both** tables. A `LEFT JOIN` returns **all** rows from the left table and the matching rows from the right table; if a row in the left table has no match on the right, its right-table columns return `NULL`.
- **Practical Example:** When analyzing a merchant catalog (`sellers` on the left, `products` on the right), an `INNER JOIN` shows only merchants who currently have active product listings. A `LEFT JOIN` keeps every onboarded merchant in the result—making it easy to filter `WHERE p.product_id IS NULL` to identify inactive merchants with zero listed SKUs.

### 2. How do you handle missing data during data cleaning?
- **Structured Approach:** I never drop or impute blindly; I first inspect the missingness rate and mechanism (whether data is missing structurally or due to an ingestion error):
  1. **Critical Identifiers & Core Metrics:** Rows missing primary keys or essential analytical measures (such as `selling_price` or `mrp` in my retail capstone) are dropped and logged in an audit trail so downstream aggregates remain accurate.
  2. **Structural / Non-Applicable Nulls:** When a field is missing because it does not apply to that record (e.g., missing product descriptions or apparel sizes on non-apparel items), I impute an explicit label such as `"No description provided"` or `"Not Applicable"` and create a binary flag (`has_description`) to preserve the valid row.
  3. **Skewed Numeric Attributes:** For non-critical numeric fields (such as partial product ratings), I impute using the **group median** (e.g., category median) rather than the mean so extreme values do not distort the distribution.

### 3. When should you use the median instead of the mean?
- **Core Principle:** Use the **median** whenever the distribution is **skewed** or contains **outliers**, because the mean pulls toward extreme values while the median represents the true 50th percentile (typical observation). Use the **mean** when data is roughly symmetric or when total volume matters (since $\text{Mean} \times N = \text{Total Sum}$).
- **Example from Capstone:** Retail selling prices are heavily right-skewed—budget apparel items sell around ₹500–₹900 while Electronics average ₹6,912 and reach tens of thousands of rupees. Reporting the median price alongside the mean prevents high-ticket electronics from exaggerating what a typical item costs.

### 4. What does a p-value mean in plain business language?
- **Definition:** A p-value is the probability of observing a difference at least as large as the one in our sample **assuming the null hypothesis is true** (i.e., assuming there is actually no real difference or effect).
- **Decision Rule & Caveat:** If the p-value is below our significance threshold (typically $\alpha = 0.05$), we reject the null hypothesis and conclude the pattern is unlikely to be random noise. However, statistical significance does not automatically equal business importance—with large datasets (10,000+ rows), tiny differences can yield $p < 0.05$, so I always pair the p-value with practical effect sizes (such as median gaps or margin impact per unit).

### 5. How would you investigate a sudden 20% drop in daily sales?
1. **Verify Data Pipeline & Tracking Integrity First:** Check whether ETL jobs failed, currency/date formats broke, or logging dropped for a specific platform before assuming a real business decline.
2. **Isolate Timing & Granularity:** Plot hourly/daily orders to pinpoint the exact timestamp the drop started and whether it was a sharp cliff (technical outage or pricing/promo bug) or a gradual slide.
3. **Segment Across Dimensions:** Break sales down by **category, region/city, channel (web vs. app), merchant, and discount tier** to see if the drop is isolated to one segment or across the board.
4. **Decompose the Metric Formula:** Split $\text{Sales} = \text{Traffic} \times \text{Conversion Rate} \times \text{Average Order Value}$ to identify whether fewer users visited, checkout conversion fell, or basket sizes shrank.
5. **Check Internal & External Context:** Cross-check recent site releases, expired promotional campaigns, stock-outs on top SKUs, payment gateway errors, or competitor promotions, then summarize findings and root-cause actions for stakeholders.

---

## Part 2: Two Behavioural Stories (STAR Method)

### Story 1: Resolving Messy Raw Data & Schema Mismatches Under a Tight Deadline
- **Situation:** During my PLP Track A Capstone project, I had to build a reproducible SQLite analytics pipeline from a 12,041-row retail catalog dataset within a strict Week 6 deadline. Initial inspection revealed that prices were stored as formatted currency text (`₹1,615`), categories had trailing whitespace (`'Cricket '`), and duplicate merchant-product listings inflated SKU counts.
- **Task:** My objective was to audit the dataset across all six data-quality dimensions, clean and normalize it into relational tables without silent data loss, and ensure another analyst could clone and re-run every notebook end-to-end.
- **Action:** I built a modular Python cleaning module (`src/cleaning.py`) with regex currency parsing, whitespace trimming, primary-key deduplication, range validation, and an automated audit log recording row counts and business justifications at every step. I then normalized the output into `products` (10,563 rows) and `sellers` (3,268 rows) inside SQLite and validated reproducibility via batch `nbconvert` execution.
- **Result:** The pipeline passed all six quality checks with zero unlogged row drops, eliminated 1,478 duplicate or invalid records, and enabled clean multi-table SQL queries and a live Looker Studio dashboard delivered on schedule.

### Story 2: Translating Complex Statistical Findings into Clear Business Action
- **Situation:** While analyzing pricing and customer satisfaction across Flipkart retail categories, stakeholders intuitively assumed that offering deeper discounts (>50% off) directly drove higher product ratings and customer satisfaction.
- **Task:** I needed to test whether heavy discounting actually improved product ratings and communicate the results clearly to non-technical merchandising stakeholders.
- **Action:** I segmented the 10,563 clean SKUs into Low (0–20%), Medium (21–50%), and High (>50%) discount tiers, ran a two-sided Mann-Whitney U hypothesis test in Python, and cross-checked category benchmarks in SQL. I then synthesized the numbers into a one-page Executive Summary and an interactive Looker Studio dashboard featuring KPI scorecards and category filters.
- **Result:** The analysis demonstrated that Women's Wear carried the heaviest average discount (60.95%) yet trailed lower-discounted Electronics in average rating (4.05 vs. 4.14), supporting a concrete recommendation to cap blanket apparel markdowns at 45%–50% and recover an estimated ₹37–₹60 per unit in gross margin.