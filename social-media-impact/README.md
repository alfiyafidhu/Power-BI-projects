# Social Media Impact on Student Life

**Tools:** Power BI, DAX, Power Query  
**Project type:** Completed data analytics dashboard

## Objective

Explore how social media use relates to reported academic impact, sleep duration, wellbeing and overall digital experience. Communicate descriptive findings through a two-page Power BI report with interactive filters.

## Dashboard previews

### Student overview and academic impact

![Original student overview dashboard](screenshots/student-overview.webp)

### Digital wellbeing

![Original digital wellbeing dashboard](screenshots/digital-wellbeing.webp)

## Dataset and validation

The author confirms that this is a fully synthetic training dataset, not records of real students, and has approved public sharing of the CSV and PBIX. The supplied dataset contains 1,705 records and 1,000 distinct student IDs. Of those IDs, 705 appear in two distinct records; no fully identical rows were found. No observation date is supplied, so these cannot be assumed to be longitudinal observations or independent individuals. The summaries below use the record as the unit of analysis, except where distinct IDs are explicitly counted.

## Verified aggregate findings

| Metric | Result |
| --- | ---: |
| Records | 1,705 |
| Distinct IDs | 1,000 |
| Average daily social media use | 5.10 hours |
| Average nightly sleep | 6.60 hours |
| Average reported mental health score | 6.22 (source score units) |
| Records reporting an academic impact | 59.30% |
| Records reporting a negative overall impact | 55.07% |

- Instagram was the most frequently listed platform (389 records), followed by TikTok (295) and Facebook (256).
- In independently defined usage bands, average nightly sleep fell from 8.00 hours in the under-three-hour group (200 records) to 5.26 hours in the seven-hours-or-more group (279 records).
- Higher usage bands also had lower average reported mental health scores and more frequent reports of academic or negative overall impact. These are descriptive associations, not evidence of causation or clinical assessment.

## Published evidence

| File | Contents |
| --- | --- |
| [Power BI report](report/social-media-impact.pbix) | Original editable two-page PBIX |
| [Synthetic source data](data/social-media-impact.csv) | Original CSV (fictional training records) |
| [KPI summary](aggregate/kpis.csv) | Record and distinct-ID counts; overall metrics |
| [Platform distribution](aggregate/platform-distribution.csv) | Counts and proportions by most-used platform |
| [Overall impact](aggregate/overall-impact.csv) | Negative, positive and neutral response counts |
| [Usage band summary](aggregate/usage-band-summary.csv) | Grouped usage, sleep, reported scores and impact percentages |

## Reproducibility and limitations

The aggregate tables were calculated independently from the supplied CSV; the dashboard screenshots are original report previews, not a newly refreshed Power BI rendering. Slight differences may reflect the original report's filters or calculation definitions. The underlying score scale and its clinical interpretation are not established in the supplied data. Because the data are fictional, the findings illustrate analytical methods and should not be generalized to real students.

Before republishing the interactive report, check that score and age-related chart aggregations use the intended averages or counts rather than sums. The original PBIX and fictional source CSV are included as supplied, with portfolio-friendly filenames. Open the PBIX in Power BI Desktop. To refresh against the CSV, update its Power Query source path to the downloaded file, if prompted. The report archive and file integrity were checked, but native Power BI Desktop refresh was not available for verification.

[Back to Power BI portfolio](../README.md)
