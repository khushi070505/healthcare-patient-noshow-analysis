# Healthcare Clinic Operations & Patient No-Show Analysis

## Project Overview
Analyzed 110,526 scheduled medical appointments to identify key drivers of patient no-shows across age groups, appointment lead times, SMS reminders, and clinic neighbourhoods.

- **Live Interactive Dashboard:** [View Looker Studio Report](https://datastudio.google.com/reporting/ecc61756-281c-4f41-8c38-3c3a65c21941)
- **Tools Used:** MS Excel, Google Looker Studio, SQL

## Data Cleaning (MS Excel)
- Standardized column names (`Hypertension`, `Handicap`, `No_show`).
- Extracted `Scheduled_Date` and `Appointment_Date` from ISO timestamps using `DATEVALUE(LEFT(...))`.
- Engineered `Lead_Time_Days`, `No_Show_Flag` (`1`/`0`), and `Age_Group` segments, and filtered out invalid negative records.

## Key Metrics & Insights
- **Total Appointments:** 110,526
- **Total No-Shows:** 22,319 (**20.19%** overall no-show rate)
- **Demographic Trend:** Teens (13–19) showed the highest no-show rate (~26%), while Seniors (56+) had the lowest (~16%).
