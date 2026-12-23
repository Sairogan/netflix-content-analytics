# Netflix Content Analytics

An end-to-end descriptive analytics project using **MySQL** and **Microsoft Power BI** to explore a Netflix-style content catalogue.

> **Dataset note:** This is a Netflix-style learning dataset, not official Netflix data. It contains 50,000 records and 24 columns, mixing verified title identities (with partial metadata) and synthetic supplemental records. Synthetic records do not confirm that a title is available on Netflix.

---

## Table of contents

- [Project overview](#project-overview)
- [Business problem and objectives](#business-problem-and-objectives)
- [Dataset](#dataset)
- [Tools and technologies](#tools-and-technologies)
- [Project workflow](#project-workflow)
- [Power BI dashboard](#power-bi-dashboard)
- [DAX measures](#dax-measures)
- [Key insights and limitations](#key-insights-and-limitations)
- [Repository structure](#repository-structure)
- [How to use](#how-to-use)
- [Future improvements](#future-improvements)

---

## Project overview

The project explores catalogue composition, release-year trends, content themes, categories, and data quality through an interactive four-page Power BI report.

![Project title slide](screenshots/project-title.png)

### Project at a glance

| Item | Details |
|---|---|
| Project | Netflix Content Analytics |
| Dataset size | 50,000 records |
| Dataset width | 24 columns |
| Dashboard pages | 4 |
| Main database | MySQL |
| BI / visualisation | Microsoft Power BI |
| Main Power BI table | `netflix_clean` |

![Dataset at a glance](screenshots/dataset-at-a-glance.png)

## Business problem and objectives

A growing content catalogue can be difficult to analyse across content mix, trends, categories, and data quality in a single view.

The report is designed to:

1. Compare **Movies** and **TV Shows** across the dataset.
2. Explore release-year trends, content themes, and listed categories.
3. Interact with the records using slicers and filters.
4. Separate verified title identities from synthetic supplemental records where the data-status field allows it.

## Dataset

The dataset contains **50,000 rows** and **24 columns**.

Important fields include:

- `type`
- `title`
- `release_year`
- `rating`
- `duration`
- `country`
- `listed_in`
- `content_theme`
- `content_status`

### Data provenance

This is a Netflix-style learning dataset and should not be represented as an official Netflix catalogue. It combines verified title identities with partial metadata and synthetic supplemental records. Interpret results within these limits.

## Tools and technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Initial inspection and basic data checks |
| MySQL | Database storage and structured data handling |
| Microsoft Power BI | Data modelling, DAX measures, and interactive dashboards |
| ChatGPT | Project planning, explanations, documentation, and troubleshooting |

## Project workflow

1. Define the business questions.
2. Inspect the CSV structure, column types, and missing values.
3. Prepare and organise the data.
4. Load the prepared dataset into Power BI as `netflix_clean`.
5. Create DAX measures.
6. Build four dashboard pages with slicers.
7. Review the report and interpret results within the dataset's limitations.

## Power BI dashboard

The report is organised into four pages.

![Dashboard pages overview from the project presentation](screenshots/dashboard-pages-overview.png)

### 1. Executive Overview

**Purpose:** Provide a high-level summary of the catalogue.

**Planned visuals and interactions:**
- KPI cards
- Content type split (Movies vs TV Shows)
- Release-year trends
- Slicers for type, year, country, and theme

**Screenshot:** Add a direct screenshot from the Power BI report here when available.

```text
screenshots/01-executive-overview.png
```

### 2. Global Content Analysis

**Purpose:** Explore content themes and data-status distribution across release years.

**Planned visuals and interactions:**
- Content themes
- Data-status distribution
- Movies vs TV Shows by release year

**Screenshot:** Add a direct screenshot from the Power BI report here when available.

```text
screenshots/02-global-content-analysis.png
```

### 3. Content Performance

**Purpose:** Review release patterns, content type by year, content age, and popular listed categories.

**Planned visuals and interactions:**
- Release trends
- Content type by year
- Content age
- Top categories

**Screenshot:** Add a direct screenshot from the Power BI report here when available.

```text
screenshots/03-content-performance.png
```

### 4. Details and Data Quality

**Purpose:** Inspect individual records and understand data completeness.

**Planned visuals and interactions:**
- Record-level table
- Type and year summaries
- Theme and status slicers

**Screenshot:** Add a direct screenshot from the Power BI report here when available.

```text
screenshots/04-details-data-quality.png
```

> **Screenshot accuracy note:** The supplied project presentation contains a summary of the four dashboard pages, but it does not contain actual captures of the Power BI report pages. The overview image above is a genuine slide from that presentation; the four page-specific screenshots should be added from Power BI rather than replaced with mock or invented dashboard images.

## DAX measures

The following measures are documented in the project presentation.

### Total Content

```dax
Total Content =
COUNTROWS('netflix_clean')
```

### Total Movies

```dax
Total Movies =
CALCULATE(
    COUNTROWS('netflix_clean'),
    'netflix_clean'[type] = "Movie"
)
```

### Total TV Shows

```dax
Total TV Shows =
CALCULATE(
    COUNTROWS('netflix_clean'),
    'netflix_clean'[type] = "TV Show"
)
```

### Total Content Themes

```dax
Total Content Themes =
CALCULATE(
    DISTINCTCOUNT('netflix_clean'[content_theme]),
    NOT(ISBLANK('netflix_clean'[content_theme]))
)
```

## Key insights and limitations

### What the report enables

- Compare Movies and TV Shows.
- Review year-wise variation.
- Explore content themes and listed categories.
- Inspect individual title records.

### Data limitations

- Some fields contain blanks, including country, language, cast, director, rating, and duration.
- Scores, budgets, and revenues are unverified and should not be treated as official performance metrics.
- Synthetic records do not establish real-world Netflix availability.
- Results depend on populated fields and the slicer selections applied by the report user.

![Outcomes and limitations slide](screenshots/outcomes-and-limitations.png)

## Repository structure

Suggested structure for the complete project repository:

```text
Netflix-Content-Analytics/
│
├── README.md
├── data/
│   └── netflix_clean.csv
│
├── mysql/
│   └── netflix_schema_and_queries.sql
│
├── powerbi/
│   └── Netflix_Content_Analytics.pbix
│
└── screenshots/
    ├── project-title.png
    ├── dataset-at-a-glance.png
    ├── dashboard-pages-overview.png
    ├── outcomes-and-limitations.png
    ├── 01-executive-overview.png
    ├── 02-global-content-analysis.png
    ├── 03-content-performance.png
    └── 04-details-data-quality.png
```

The data, SQL script, and `.pbix` file names above are suggested repository locations; include the files only if they are part of your project repository.

## How to use

1. Clone or download this repository.
2. Open the SQL script in MySQL Workbench and configure the database/table as required by your setup.
3. Open the `.pbix` report in Power BI Desktop.
4. If prompted, update the data source path or connection settings.
5. Use the page tabs and slicers to explore the report.

> The actual CSV, SQL script, and Power BI report file were not included with the presentation used to prepare this README. Add your project files and adjust connection details before publishing the repository.

## Future improvements

- Use a regularly updated, documented data source.
- Strengthen validation for country, language, genre, and duration.
- Add drill-through pages and more detailed filters.
- Expand time-based analysis when reliable date fields are available.

---

## Author

**Sai**

*Netflix Content Analytics — MySQL | Power BI*
