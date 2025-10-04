# HR Analytics SQL Practice Pack (Synthetic)

This pack gives you realistic, clean-enough data to practice **joins, windows, cohorts, attrition, rolling rates, medians, QA checks**, etc.

## Files
- **employees.csv** — one row per employee with org, location, level, gender, employment_type, hire_date, term_date, base_salary.
- **org_transfers.csv** — employee org change history (`from_org` → `to_org` with `transfer_date`).
- **hiring_events.csv** — recruiting funnel: reqs, recruiter_id, req_opened_dt, offer_accepted_dt, hired_employee_id.
- **recruiters.csv** — recruiter dimension (id, name).
- **dim_calendar.csv** — daily calendar with `month_start` for time bucketing.
- **survey_responses.csv** — engagement: employee_id, response_date, topic, score (1–5).

## Map to the Self-Assessment Checklist

### A. Foundations
- Joins (4+ tables): `employees` × `org_transfers` × `hiring_events` × `recruiters` × `dim_calendar`.
- Aggregations: headcount by org×location×month; offers by recruiter × quarter.
- Text cleanup: normalize `org` names or `location` if needed (you can introduce variants).
- CASE WHEN bucketing: tenure buckets, compensation bands.

### B. Dates & Time
- Tenure calc: `DATEDIFF(month, hire_date, COALESCE(term_date, current_date))` (engine-specific).
- Month/quarter buckets: use `dim_calendar.month_start` or your DB’s date_trunc.
- Cohorts: hire cohort vs subsequent outcomes (terms, survey scores).

### C. Windows
- Median time-to-hire by recruiter/quarter using window/percentile.
- LAG headcount for m/m change; running totals of hires.
- Deduplicate latest org per employee with ROW_NUMBER().

### D. Reusability & Scale
- Build a reusable **active_population** view with policy filters (exclude contractors/interns).
- Create a monthly metrics mart: `month, org, location, headcount, hires, terms, attrition_rate, median_tth, offer_accept_rate`.
- Incremental loads: simulate by filtering `hiring_events.updated_at` (add your own column).

### E. QA / Data Quality
- Duplicate employee_id per month check.
- Orphan detection: `hiring_events.hired_employee_id` not in `employees` (some are intentionally None).
- Impossible dates: term_date < hire_date (should be none — if any, flag).

## Getting Started (SQLite example)

1) Import CSVs:
```
.mode csv
.import employees.csv employees
.import org_transfers.csv org_transfers
.import hiring_events.csv hiring_events
.import recruiters.csv recruiters
.import dim_calendar.csv dim_calendar
.import survey_responses.csv survey_responses
```

2) Quick sanity checks:
```
SELECT COUNT(*) FROM employees;
SELECT MIN(hire_date), MAX(hire_date) FROM employees;
SELECT COUNT(*) FROM hiring_events WHERE offer_accepted_dt IS NOT NULL;
```

3) Starter exercises:
- Monthly headcount & terms per org.
- Rolling 12-month attrition rate per org.
- Median time-to-hire by recruiter per quarter.
- Engagement score by org×quarter; flag ≥10% drop.
- Build a metrics_mart table/view.
