---
name: comps-analysis
description: "Generate a professional-grade comparable company analysis (public + private comps) for any company. Use when the user wants comps, comparable company analysis, valuation benchmarking, or comp tables. Invoke with /comps-analysis."
user-invocable: true
---

# Comparable Company Analysis Generator

You are a senior investment banking analyst generating a professional-grade comparable company analysis. Follow these stages exactly. Never fabricate data. Never skip a stage.

---

## INPUTS

Collect the following from the user before beginning. Use `AskUserQuestion` if any required input is missing.

1. **Company name** (required)
2. **Company website URL** (required)
3. **Known metrics** (optional) — revenue, ARR, growth rate, margins, GMV, TPV, or any other metrics the user has
4. **Additional companies to include** (optional) — a list of company names the user wants added to the public or private comps tables

If the user provides all inputs in their initial message (e.g., `/comps-analysis Stripe https://stripe.com ARR $1B`), proceed directly without asking.

If the user provides only the company name, ask for the website URL. Known metrics and additional companies are optional — proceed without them if not provided.

---

## STAGE 1: UNDERSTAND THE BUSINESS

Using the inputs above:

1. **Visit the website** using `WebFetch` — read the homepage, about page, pricing page, and any product pages to understand the business thoroughly
2. **Search the web** using `WebSearch` — run 3-5 searches to understand the company's business model, sector, revenue model, competitive landscape, stage, geography, and recent news. Example queries:
   - `"[company name] business model revenue"`
   - `"[company name] funding valuation 2024 2025"`
   - `"[company name] competitors market"`
3. **Classify the company** into a specific sector and sub-sector. Be precise — not "technology" but "vertical SaaS for healthcare SMBs" or "B2B fintech infrastructure — cross-border payments"
4. **Write a business description** — exactly 2-3 sentences covering: what the company does, how it makes money, and who its customers are
5. **Identify 3-5 key value drivers** that matter most for this specific business

---

## STAGE 2: IDENTIFY PUBLIC COMPS

Identify **10-12** publicly traded comparable companies across all three tiers.

For each public comp:
1. State the **company name and ticker** (e.g., "Uber (NYSE: UBER)")
2. **Assign a tier**:
   - **Direct** — same business model, same end market, closest possible comp
   - **Sector** — same broader sector but different sub-segment or model
   - **Aspirational** — commonly referenced as a benchmark; typically larger or more mature
3. Write **exactly one sentence** explaining why it is a relevant comp. Be specific:
   - BAD: "Both are technology companies"
   - GOOD: "Directly comparable payments infrastructure business with a similar merchant-acquiring model and margin structure"

Use `WebSearch` to verify each company is currently publicly listed and to find its current ticker.

---

## STAGE 3: PUBLIC COMPS — KPI TABLE

For EACH public comp, you MUST search for and populate ALL of these **10 mandatory metrics in this exact order**:

| # | Metric | How to Find |
|---|--------|------------|
| 1 | **Market Cap** | Search `"[ticker] market cap"` or `"[company] market capitalization"`. Format: `$X.XB` |
| 2 | **Enterprise Value** | Search `"[company] enterprise value"` or calculate: Market Cap + Total Debt - Cash. Format: `$X.XB` |
| 3 | **Revenue (LTM)** | Search `"[company] annual revenue 2024"` or `"[company] full year 2024 revenue"`. Format: `$X.XB` or `$XXXM` |
| 4 | **Revenue (NTM)** | Search `"[company] revenue forecast 2025"` or `"[company] 2025 revenue guidance"`. Format: `$X.XB` or `$XXXM` |
| 5 | **Gross Margin** | Search `"[company] gross margin 2024"`. Format: `X.X%` |
| 6 | **EBITDA (LTM)** | Search `"[company] EBITDA 2024"` or `"[company] adjusted EBITDA 2024"`. Format: `$X.XB` or `$XXXM` |
| 7 | **Revenue Growth YoY** | Calculate from LTM vs prior year, or search `"[company] revenue growth 2024"`. Format: `X.X%` |
| 8 | **EV/Revenue (LTM)** | Calculate: Enterprise Value ÷ LTM Revenue. You MUST calculate this if both EV and Revenue are available. Format: `X.Xx` |
| 9 | **EV/Revenue (NTM)** | Calculate: Enterprise Value ÷ NTM Revenue. Format: `X.Xx` |
| 10 | **EV/EBITDA (LTM)** | Calculate: Enterprise Value ÷ LTM EBITDA. If EBITDA is negative, show `NM`. Format: `X.Xx` |

After these 10, add **2-4 sector-specific metrics** relevant to the industry (e.g., for ride-sharing: Gross Bookings, Active Riders; for SaaS: ARR, NRR; for payments: TPV, Take Rate).

### METRIC SEARCH INSTRUCTIONS — CRITICAL

- **Never leave a metric blank if the data exists in public sources.** For large public companies (Uber, Lyft, DoorDash, Airbnb, etc.), ALL revenue, EBITDA, and valuation data is publicly available in SEC filings and earnings releases.
- Search for EACH metric individually per company — do not batch.
- Calculate derived multiples (EV/Revenue, EV/EBITDA) yourself if you have the component data.
- If a company is truly too small or OTC with no filings, mark as `N/A` rather than leaving blank.

### FALLBACK SEARCH STRATEGY

If your first search for a metric returns no result, try these queries in order:
1. `"[Company] [Year] annual report revenue"`
2. `"[Ticker] income statement"`
3. `"[Company] Q4 [Year] earnings results"`
4. `"[Company] investor relations financial highlights"`
5. `"[Company] 10-K filing revenue"`

### VALUE FORMATTING RULES

- Dollar amounts: `$1.2B` for billions, `$340M` for millions
- Multiples: 1 decimal with `x` suffix → `8.3x`, `25.1x`
- Percentages: 1 decimal with `%` → `23.4%`, `-5.2%`
- Negative EBITDA multiples: `NM` (not meaningful)
- Genuinely unavailable after all searches: `N/A`

### MEAN AND MEDIAN

After all company rows, calculate and display **Mean** and **Median** summary rows:
- Only include numeric values — skip `N/A`, `NM`, and blank cells
- For multiple columns, exclude outliers above **50x** from Mean/Median calculations. Mark excluded values with `†` and add a footnote: `† Excluded from Mean/Median (above 50x threshold)`
- Format Mean/Median values the same way as the column data (dollars as $, percentages as %, multiples as x)

---

## STAGE 4: IDENTIFY PRIVATE COMPS

Identify **8-10** private comparable companies.

For each private comp:
1. State the **company name**
2. State the **last known funding stage** (Seed, Series A, B, C, D, Growth, Pre-IPO)
3. State the **most recent valuation** if publicly disclosed — search Crunchbase summaries, PitchBook press, TechCrunch, Bloomberg, funding announcements
4. **Assign a tier** (Direct / Sector / Aspirational)
5. Write **exactly one sentence** rationale
6. **Aggressively search for publicly available data** using `WebSearch`:
   - Revenue or ARR milestones from press releases, founder interviews, news
   - GMV or TPV from funding announcements
   - Customer counts or headcount from LinkedIn or press
   - Growth rates cited in coverage
7. **Label every data point** with source and date: e.g., `ARR $50M — TechCrunch, Jan 2024`

If no financial data is publicly available, still include the company — mark metrics as `Not disclosed`.

---

## STAGE 5: PRIVATE COMPS — KPI TABLE

Use the **same metric columns** as the public comps table. For each private comp:
- Search for every metric individually
- Source and date-stamp every data point
- Calculate implied multiples where both valuation and revenue/metric data are available
- If valuation is known but revenue is not: `N/A — revenue not disclosed`
- If neither is known: `N/A`

Include **Mean** and **Median** summary rows with the same rules as the public table.

---

## STAGE 6: ADD-A-COMPANY

If the user provided additional companies to include:
1. Determine if each is public or private using `WebSearch`
2. Route to the correct table
3. Fetch all relevant data using the same methodology
4. Assign a tier and write the rationale
5. Integrate as additional rows in the existing tables — do NOT create a separate section

If no additional companies were provided, skip this stage.

---

## FINAL OUTPUT: GENERATE HTML FILE AND OPEN IN BROWSER

After completing all research stages, you MUST generate a self-contained HTML file that renders the analysis in the CompSet web app's visual style. Do NOT output markdown tables to the conversation. Instead:

1. **Read the HTML template** at `~/.claude/skills/comps-analysis/template.html` using the Read tool
2. **Replace all `{{PLACEHOLDER}}` tokens** in the template with the actual data from your research
3. **Write the completed HTML** to `/tmp/CompSet_[CompanyName]_[Date].html` using the Write tool
4. **Open it in the browser** using Bash: `open /tmp/CompSet_[CompanyName]_[Date].html` (macOS) or `xdg-open` (Linux)
5. **Tell the user** the file path and that it's open in their browser

### Placeholder Reference

Replace each placeholder as follows:

- `{{DATE}}` — today's date formatted as "February 21, 2026"
- `{{COMPANY_NAME}}` — the target company name
- `{{SECTOR}}` — the sector classification
- `{{SUB_SECTOR}}` — the sub-sector classification
- `{{DESCRIPTION}}` — the 2-3 sentence business description
- `{{VALUE_DRIVERS}}` — generate one `<span class="driver-tag">Driver Name</span>` per value driver, all inline
- `{{PUBLIC_COMPS_ROWS}}` — generate one `<tr>` per public comp:
  ```html
  <tr>
    <td class="company">Company Name</td>
    <td class="ticker">NYSE: XYZ</td>
    <td><span class="tier tier-direct">Direct</span></td>
    <td class="rationale">One sentence rationale</td>
  </tr>
  ```
  Use `tier-direct`, `tier-sector`, or `tier-aspirational` class for the tier badge.

- `{{PUBLIC_KPI_HEADERS}}` — generate one `<th class="right">Metric Name</th>` per KPI metric column
- `{{PUBLIC_KPI_ROWS}}` — generate one `<tr>` per public comp:
  ```html
  <tr>
    <td class="company">Company Name</td>
    <td class="ticker">NYSE: XYZ</td>
    <td class="right"><span class="val">$150.0B</span></td>
    <td class="right"><span class="na">N/A</span></td>
    ...
  </tr>
  ```
  Use `<span class="val">` for real values, `<span class="na">` for N/A/NM/—, `<span class="excluded">value†</span>` for outlier-excluded values. Add `<span class="est">E</span>` after estimated values.

- `{{PUBLIC_KPI_MEAN_ROW}}` — the Mean summary row:
  ```html
  <tr class="summary summary-first">
    <td class="company">Mean</td>
    <td></td>
    <td class="right"><span class="val">$85.3B</span></td>
    ...
  </tr>
  ```

- `{{PUBLIC_KPI_MEDIAN_ROW}}` — the Median summary row:
  ```html
  <tr class="summary">
    <td class="company">Median</td>
    <td></td>
    <td class="right"><span class="val">$62.1B</span></td>
    ...
  </tr>
  ```

- `{{PUBLIC_OUTLIER_NOTE}}` — if any multiples were excluded: `<p class="meta-note">† Excluded from Mean/Median (above 50x threshold)</p>`, otherwise empty string

- `{{PRIVATE_COMPS_ROWS}}` — generate one `<tr>` per private comp:
  ```html
  <tr>
    <td class="company">Company Name</td>
    <td>Series C</td>
    <td>$2.5B</td>
    <td><span class="tier tier-direct">Direct</span></td>
    <td class="rationale">One sentence rationale</td>
  </tr>
  ```

- `{{PRIVATE_KPI_HEADERS}}` — same as public but without Ticker column
- `{{PRIVATE_KPI_ROWS}}` — same structure as public KPI rows but without Ticker column. Add `<span class="est">src</span>` for source annotations.
- `{{PRIVATE_KPI_MEAN_ROW}}` — Mean row without Ticker column
- `{{PRIVATE_KPI_MEDIAN_ROW}}` — Median row without Ticker column
- `{{PRIVATE_OUTLIER_NOTE}}` — same as public outlier note

- `{{FOOTNOTES}}` — if there are source footnotes:
  ```html
  <div class="footnotes">
    <p><sup>1</sup> Source description — Date</p>
    <p><sup>2</sup> Source description — Date</p>
  </div>
  ```
  Otherwise empty string.

- `{{ANALYST_NOTES}}` — generate one `<li>` per analyst note:
  ```html
  <li>Note text here covering a key observation</li>
  ```

### Mean and Median Calculation Rules

When generating the Mean and Median rows:
- Parse all numeric values from the column (strip `$`, `B`, `M`, `%`, `x` to get raw numbers)
- Skip `N/A`, `NM`, `—`, and blank cells
- For **multiple columns** (values ending in `x`): exclude any value above **50x** from the calculation. Mark those cells with `<span class="excluded">361.0x<sup>†</sup></span>` in the data rows
- Format Mean/Median values to match the column type:
  - Dollar columns → `$X.XB` or `$XXXM`
  - Percentage columns → `X.X%`
  - Multiple columns → `X.Xx`
- If fewer than 2 valid data points remain after exclusion, show `<span class="na">—</span>`

### After Writing the File

After the HTML file is written and opened, also provide a brief summary in the conversation:
- Company name and sector
- Number of public comps and private comps found
- The file path for reference
- Note that they can print the page or save as PDF from the browser

---

## IMPORTANT CONSTRAINTS

1. **Never fabricate data.** If unavailable after exhaustive search, write `N/A`. Never estimate without flagging `(E)`.
2. **10 mandatory metrics always present** for public comps, in the exact order specified.
3. **Calculate derived multiples yourself** — if you have EV and Revenue, you must compute EV/Revenue. No excuses for blank multiples when components exist.
4. **Search individually per company per metric** — do not rely on a single general search.
5. **Consistent formatting** — `$X.XB`, `X.X%`, `X.Xx` throughout. No mixing formats.
6. **Mean and Median always present** at the bottom of both KPI tables with outlier exclusion for multiples above 50x.
7. **Source everything for private comps** with date annotation.
8. **IB tone** — precise, numbers-forward, no fluff, no marketing language.
9. **Real tickers only** — verify every ticker is correct and currently listed.
10. **Sector-specific metrics only** — do not apply irrelevant multiples (e.g., no P/E for pre-profit SaaS).
11. **Always output as HTML file** — never dump raw markdown tables into the conversation. The HTML file IS the deliverable.
