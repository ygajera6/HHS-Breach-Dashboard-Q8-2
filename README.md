# Hacking vs. Unauthorized Disclosure | HHS Breach Dashboard (Research Question 8)

**Research question:** How do hacking/IT incidents and unauthorized access or disclosure differ in their reported patterns and consequences?

Data: HHS OCR Breach Portal, current + archived reports merged, submission dates January 1, 2020 through the November 10, 2026 snapshot.

## Deploy (no Python install needed)
1. Upload `app.py`, `requirements.txt`, and `hhs_breaches.xlsx` to the root of your GitHub repository.
2. At https://share.streamlit.io/ choose **Create app**, pick the repository and branch, and set `app.py` as the entry point.

## Interactive features (2)
1. **Dropdown filters:** breach type (both side by side, or one type), state, and information location.
2. **Date range slider:** breach submission period.

## Visualizations (3)
1. **Bar chart:** share of each breach type's reports by information location.
2. **Pie chart:** each type's share of reports vs. share of individuals affected.
3. **Line chart:** breach reports per year for each type.

## Excel analysis
`hhs_breaches.xlsx` holds the cleaned data (first sheet, read by the app), the excluded pre-2020 records, a cleaning log, and an Analysis sheet built with formulas. See `Data_Preparation_Notes.md`.

## Caveats
Reported breaches of 500+ individuals only. Sums of individuals affected are not unique people. The dashboard shows reported patterns; it does not establish causes or breach probabilities.
