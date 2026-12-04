# When, Why, and Where Washington, DC Writes Parking Citations

**Rebecca Abera** | Intro to Data Science 

## Overview

This project looks at parking tickets issued in Washington, DC in September 2026. It covers when tickets were issued, which violations were most common, which agencies issued them, and whether they were paid.

Parking enforcement is one of the most common ways residents and visitors deal with city government. Knowing which rules are enforced most, and at what hours, shows when and where drivers are most likely to get a ticket.

## Research Questions

**Main question:** Which violation categories or times have the highest citation counts in September 2026?

1. Which violation categories (and specific violation types) received the most citations?
2. Which hours of the day and time-of-day windows have the highest citation counts?
3. Which days of the week (and which dates) have the highest citation counts?
4. Do the top categories peak at different times?

## Dataset

- **Source:** Parking Violations Issued in September 2026, Open Data DC
- **Link:** [Paste the link to the specific dataset page]
- **Accessed:** November 30th, 2026 (last modified in the source system October 16, 2026)
- **Coverage:** Tickets issued September 1–30, 2026
- **Cleaned dataset:** 89,053 rows and 30 columns (no sampling, so this is every September citation)

Note: ticket locations may be street-segment centroids, not exact addresses.

### Cleaning and preparation

- Standardized column names to lowercase with underscores
- Checked for duplicate ticket numbers and duplicate rows; none were found, so no rows were removed
- Dropped `VEHICLE_TYPE` (100% empty) and `PLATE_STATE` (about 99.5% empty)
- Removed 25 rows labeled `NO VIOL`, since they aren't citations
- Labeled 1,580 tickets with no violation description as "Unspecified" instead of dropping them
- Filled missing dispositions with "PENDING / NONE", since most tickets hadn't been decided yet
- Kept the 735 tickets with no coordinates, leaving them out of the map only
- Cleaned up text entries (extra spaces, trailing periods, capitalization)
- Parsed issue dates and times, and added `issue_hour`, `issue_minute` and `issue_datetime`
- Added `day_of_week`, `is_weekend`, `is_holiday` (Labor Day, Sept 7) and `time_window`
- Grouped 119 violation codes into 14 categories (`violation_category`)
- Added `zero_fine` and `is_paid` flags

## Repository Contents

| File | Description |
|---|---|
| `Abera_Rebecca_FinalProject.ipynb` | Jupyter notebook with the full analysis |
| `Abera_Rebecca_FinalProject.html` | Rendered version of the notebook |
| `rebecca_abera_final_project_clean.csv` | Cleaned dataset created by the notebook |
| `Parking_Violations_Issued_in_September_2026.csv` | Raw dataset the notebook loads |
| `Abera_Rebecca_Final_Project.pdf` | Final project report |
| `Rebecca_Abera_FinalPresentation.pdf` | Presentation slides |


## Key Findings

- **Three categories account for 59% of tickets:** Meter & Time Limits (20.7%), No Parking/No Standing Signs (20.5%) and Tags/Registration (18.1%). The single most common violation is failing to display a multispace meter receipt (13,760 tickets).
- **The 10 AM hour is the peak** (10,049 tickets), and 10:00–13:59 holds 36.8% of all tickets. There's a second spike at 4 PM from rush-hour zones.
- **Mid-week is busiest.** Wednesday and Thursday at 10 AM average about 524 tickets per hour. Sundays average only 444 tickets per day, and Labor Day had just 119.
- **Each category has its own schedule.** Street cleaning peaks at 10 AM and never happens on weekends, rush-hour zones peak at 7–9 AM and 4–6 PM, and about 21% of tag tickets are written overnight.
- **The most common ticket isn't the most costly.** Tag/registration tickets brought in the most money ($1.27M) because of their $100 fine. Of $5.09M in total fines, only 32.5% had been paid.
- **DPW wrote 94.5% of all tickets,** so the time patterns largely reflect DPW's work schedule.

## Limitations

- The data covers only one month, so it can't show seasonal patterns.
- Citations show violations that were caught, not all violations, so counts reflect where officers are as much as driver behavior.
- The 14 violation categories are my own grouping; a different grouping could change the close ranking of the top two.
- Code P076 (1,579 tickets) has no description and a $0 fine, and its meaning isn't documented.
- About 97% of tickets had no outcome yet, so payment and dismissal rates will change.
- Locations are free text and may be approximate (street-segment centroids); 0.8% of tickets have no coordinates.

## Acknowledgments

Claude was used for figuring out some file-path errors. I also received guidance from a classmate regarding which graphs to use for my data findings, Oluwatodimu Odedele. 
