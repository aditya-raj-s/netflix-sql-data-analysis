# netflix-sql-data-analysis
Netflix Data Analysis using PostgreSQL – Exploratory Data Analysis


# Netflix Data Analysis Using PostgreSQL

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Netflix Movies and TV Shows dataset using **PostgreSQL**.

The primary objective is to analyze Netflix's content catalogue, identify patterns in content distribution, understand geographical trends, examine content ratings and genres, and evaluate how Netflix's catalogue has evolved over time.

The project consists of 27 SQL-based analytical questions, progressing from fundamental data exploration to advanced business-oriented analysis and strategic recommendations.

Rather than focusing only on retrieving data, this project demonstrates how SQL can be used to extract meaningful insights and support data-driven business decisions.

## Project Objectives

- Understand the overall composition of Netflix's content library.
- Analyze the distribution of Movies and TV Shows.
- Identify countries contributing the most content.
- Examine directors, genres, and content ratings.
- Analyze trends in content releases and catalogue additions.
- Compare content preferences across geographical regions.
- Identify opportunities for catalogue expansion.
- Translate analytical findings into actionable business recommendations.

## Dataset Description

**Dataset:** Netflix Movies and TV Shows

The dataset contains information about movies and television shows available on Netflix.

Key attributes include:

| Column | Description |
|---|---|
| show_id | Unique identifier for each title |
| type | Content type: Movie or TV Show |
| title | Name of the movie or TV show |
| director | Director of the content |
| cast | Actors and performers |
| country | Country or countries associated with the title |
| date_added | Date the title was added to Netflix |
| release_year | Original release year |
| rating | Content maturity rating |
| duration | Movie runtime or number of TV seasons |
| listed_in | Genres and content categories |
| description | Short description of the title |

## Tools and Technologies

- **PostgreSQL:** Database management and SQL analysis.
- **pgAdmin 4:** SQL query execution and database management.
- **SQL:** Data exploration, aggregation, filtering, transformation, and analytical queries.
- **GitHub:** Version control and project documentation.

## Analytical Approach

The project follows a structured analytical workflow:

1. Dataset exploration and understanding.
2. Examination of missing and inconsistent values.
3. Data aggregation and distribution analysis.
4. Genre, country, director, and rating analysis.
5. Time-based trend analysis.
6. Comparative analysis across content types and countries.
7. Business interpretation and strategic recommendations.

## SQL Analysis – 27 Business Questions

The project is divided into four analytical levels based on increasing complexity.

### Level 1 – Basic Data Exploration

**Objective:** Understand the structure, size, and fundamental characteristics of the Netflix catalogue.

1. How many total titles are available in the Netflix dataset?
2. How many Movies and TV Shows are available?
3. What is the percentage distribution of Movies versus TV Shows?
4. What are the earliest and latest release years?
5. How many unique countries are represented in the dataset? Consider titles associated with multiple countries.
6. How many titles were added to Netflix each year?
7. Which 10 years had the highest number of content releases?

**SQL concepts used:**
- COUNT()
- DISTINCT
- GROUP BY
- ORDER BY
- LIMIT
- Aggregate functions
- Percentage calculations

### Level 2 – Intermediate Content Analysis

**Objective:** Identify the major contributors and characteristics of Netflix's content library.

8. Which are the top 10 countries contributing the highest number of titles?
9. Which directors have the highest number of titles on Netflix?
10. What are the top 10 most frequently occurring genres?
11. Which content rating category has the highest number of titles?
12. What is the average duration of movies available on Netflix?
13. In which release year were the highest number of movies released?
14. In which release year were the highest number of TV Shows released?
15. How many TV Shows available on Netflix have only one season?

**SQL concepts used:**
- GROUP BY and HAVING
- AVG(), COUNT()
- Common Table Expressions (CTEs)
- String functions
- STRING_TO_ARRAY()
- UNNEST()
- Filtering and sorting
- Conditional aggregation

### Level 3 – Advanced Exploratory Data Analysis

**Objective:** Examine historical patterns, geographical differences, and relationships between different attributes.

16. How has the distribution of Movies and TV Shows changed over the years?
17. Which countries have a higher proportion of TV Shows compared to Movies?
18. Which directors have worked on both Movies and TV Shows available on Netflix?
19. Is there a relationship between a title's release year and the year it was added to Netflix?
20. Which genres are more commonly associated with Movies, and which are more commonly associated with TV Shows?
21. How much of Netflix's catalogue was added during the last five years represented in the dataset?
22. How do content ratings vary across different countries?

**SQL concepts used:**
- Subqueries
- CTEs
- Multiple filtering conditions
- Self Joins
- Window functions
- PARTITION BY
- Date and string manipulation
- Multi-value column transformation
- Comparative aggregation

### Level 4 – Business Insights and Strategic Analysis

**Objective:** Translate SQL findings into potential business opportunities and strategic recommendations.

23. Which countries could be potential targets for expanding Netflix's TV Show catalogue?

24. Which content categories or genres show signs of declining representation?

25. Based on the available data, should Netflix prioritize newer content or older content when expanding its catalogue?

26. During which years did Netflix experience the largest catalogue expansion?

27. Which content ratings and genres could be prioritized to strengthen Netflix's family-oriented content catalogue?

**Analytical focus:**
- Geographical expansion opportunities.
- Content portfolio optimization.
- Historical catalogue growth.
- Content acquisition priorities.
- Audience segmentation.
- Strategic decision-making.

## Key Analytical Areas

The  questions cover the following analytical dimensions:

| Analytical Area | Business Purpose |
|---|---|
| Content Distribution | Understand the balance between Movies and TV Shows. |
| Geographical Analysis | Identify major content-producing countries. |
| Genre Analysis | Understand the composition of Netflix's content categories. |
| Director Analysis | Identify directors with significant representation. |
| Rating Analysis | Understand content maturity classifications. |
| Time-Series Analysis | Examine release patterns and catalogue growth. |
| Content Duration | Understand movie runtimes and TV Show seasons. |
| Strategic Analysis | Identify potential opportunities for content expansion. |

## Business Insights and Interpretation

The following are the key business questions this analysis is designed to answer. Actual conclusions should be based on the query results rather than assumptions.

**1. Content Portfolio Distribution**

Evaluate whether Netflix's catalogue is more heavily concentrated in Movies or TV Shows.

Business relevance: Understanding the distribution helps assess content portfolio balance and identify opportunities for diversification.

**2. Geographical Content Contribution**

Identify countries that contribute the largest number of titles and compare the proportion of Movies and TV Shows across different markets.

Business relevance: This can help Netflix understand geographical content concentration and identify markets worth investigating for further content acquisition.

**3. Genre and Audience Preferences**

Analyze the most frequently occurring genres and compare their representation across Movies and TV Shows.

Business relevance: Genre distribution can help identify content categories with significant catalogue representation and areas that may deserve further audience research.

**4. Content Acquisition and Catalogue Growth**

Examine the relationship between original release years and Netflix addition dates.

Business relevance: Understanding the age of acquired content and the timing of catalogue additions can provide context for content acquisition strategies.

**5. Content Rating Analysis**

Evaluate the distribution of maturity ratings and identify differences between countries.

Business relevance: Rating analysis can help understand the maturity profile of the catalogue and support audience segmentation.

**6. Family-Oriented Content Opportunities**

Investigate the representation of family-oriented ratings and genres.

Business relevance: This can help identify potential gaps in family-oriented content and inform future catalogue planning.

**7. Historical Catalogue Expansion**

Identify the years with the largest increases in Netflix's content additions.

Business relevance: Historical growth patterns can provide useful context when evaluating catalogue expansion strategies.

## Business Recommendations

Based on the findings generated through the SQL analysis, the following recommendations can be evaluated:

- **Catalogue Diversification:** Review the balance between Movies and TV Shows to identify opportunities for a more diversified content portfolio.
- **Geographical Expansion:** Investigate countries with comparatively lower TV Show representation as potential opportunities for content acquisition.
- **Genre Optimization:** Evaluate genre representation to identify categories that may benefit from additional content.
- **Audience Segmentation:** Use content ratings and genres to understand the maturity profile of the catalogue and identify family-oriented content opportunities.
- **Content Acquisition Strategy:** Compare older and newer releases to understand how catalogue age relates to content availability.
- **Growth Analysis:** Use historical addition trends to understand periods of significant catalogue expansion.

*These are analytical recommendations to investigate, not claims that a particular strategy will necessarily increase subscriptions or revenue. The dataset does not contain customer engagement, viewing, subscription, or financial performance data.*

## Key SQL Skills Demonstrated

Through this project, I practiced and applied:

- Data retrieval using SELECT.
- Data filtering using WHERE.
- Grouping and aggregation.
- Sorting and limiting query results.
- Handling NULL values.
- Text cleaning using TRIM().
- Splitting multi-value columns using STRING_TO_ARRAY().
- Expanding arrays using UNNEST().
- Conditional logic using CASE WHEN.
- Joining tables and comparing records.
- Subqueries and Common Table Expressions.
- Window functions and PARTITION BY.
- Date-based analysis.
- Business-oriented analytical thinking.

## Repository Structure

```text
Netflix-SQL-Data-Analysis/
│
├── README.md
│
├── SQL/
│   └── netflix_analysis.sql
│
└── Dataset/
    └── netflix_titles.csv
```

## How to Run This Project

1. Install PostgreSQL and pgAdmin 4.
2. Download the Netflix Movies and TV Shows dataset.
3. Create a PostgreSQL database.
4. Import the CSV file into PostgreSQL.
5. Verify the table structure and imported records.
6. Open the SQL script in pgAdmin.
7. Execute the queries in sequential order.
8. Review the query outputs and interpret the findings.

## Project Outcome

This project demonstrates the practical application of PostgreSQL for exploratory data analysis and business-oriented problem-solving.

By completing analytical questions across four difficulty levels, the project covers fundamental SQL operations, intermediate data manipulation, advanced querying techniques, and strategic interpretation of analytical results.

The overall goal is to demonstrate how raw data can be transformed into structured information that supports better business understanding and informed decision-making.

## Conclusion

The Netflix SQL Data Analysis project represents a practical application of SQL in a real-world business context.

It demonstrates my ability to explore datasets, write analytical queries, identify patterns, compare business metrics, and interpret results from a Data Analyst's perspective.

This project is part of my continuous learning journey in Data Analytics, with a focus on developing strong SQL skills and practical analytical problem-solving abilities.

---

**Author:** Aditya Raj

**Role:** Aspiring Data Analyst

**Technology:** PostgreSQL | SQL | pgAdmin 4

