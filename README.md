# Pet tracker product report in Power BI

A three-page interactive report for a fictional company that sells activity trackers for dogs (LapDog) and is trying one for cats (LapCat).

Udacity Nanodegree project, 2023.

**Question:** Is the new cat tracker working as well as the dog tracker?

**Finding:** No. Owners rated LapCat 1.6 out of 5, against 4.7 for LapDog. Cats' daily steps also stayed flat from February to December 2020, so there is no sign that the tracker made them more active.

![LapDog and LapCat ratings and daily steps](images/lapcat-vs-lapdog.png)

| | LapDog | LapCat |
| --- | --- | --- |
| Average rating (1 to 5) | 4.69 | 1.64 |
| Devices | 10,161 | 1,000 |
| Average steps per pet per day, Feb 2020 | 13,999 | 2,792 |
| Average steps per pet per day, Dec 2020 | 14,981 | 2,756 |

## The report

- **Families:** who the customers are
- **Pets:** the animals that wear the trackers
- **Devices:** LapDog and LapCat side by side

Filters and page buttons let the reader move between the three pages.

## Data model

The course supplied the data and the model. The report design and the analysis are mine.

```mermaid
erDiagram
    PET_DATA ||--o{ TRACKER_DATA : "Pet_ID"
    FAMILY_DATA ||--o{ TRACKER_DATA : "Family_ID"
    RATING_DATA ||--o{ TRACKER_DATA : "Tracker_ID"
    DATE_TABLE ||--o{ TRACKER_DATA : "Activity_Date"
```

## Limits

Cats and dogs move differently, so their step counts shouldn't be compared directly. The rating and the trend over time are the fair comparisons.

## About the files

The dataset and `.pbix` file aren't included, because the data belongs to the course. I redrew the chart above from the report's data.
