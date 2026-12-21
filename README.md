<h1 align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/mayaramyy/mayaramyy/main/portfolio-editor.jpg">
    <img src="https://raw.githubusercontent.com/mayaramyy/mayaramyy/main/portfolio-editor.gif" width="1200" alt="Maya Ramy Mohamed. A light TypeScript editor cycles through SkillSwap, Tripelle, and GIU Nexus.">
  </picture>
</h1>
<p align="center"><strong>Data science &amp; full-stack development</strong> · Cairo, Egypt</p>
<p align="center">
  <a href="https://tripelle.vercel.app/">Try Tripelle ↗</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/maya-ramy-532917356">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:mayaelaraby2@gmail.com">Email me</a>
</p>

I study Data Science at the German International University, with a minor in Software Engineering. I like problems where a small design choice changes the outcome. In a booking system, that might be the index that keeps two guests from getting the same room. In a city dataset, it might be choosing the right key before joining two tables.

## Explore my work

| If you’re interested in… | Start here |
| --- | --- |
| Building web products | [Tripelle](#tripelle) · [SkillSwap](#skillswap) |
| Working with messy data | [NYC housing and transportation](#nyc-housing-and-transportation) · [BEL Group internship](#experience) |
| Machine learning and databases | [GIU Nexus](#giu-nexus) · [PostgreSQL query tuning](#postgresql-query-tuning) |

### Tripelle

**Hotel booking and reviews** · NestJS, Next.js, TypeScript, MongoDB Atlas

On a team of eight, I built the hotel booking and review flow, from room selection and hold countdowns to cancellation refunds and moderator views. My part covered **10+ REST endpoints** and the Next.js screens that use them.

<details>
<summary><strong>Two guests try to reserve the last room. Who gets it?</strong></summary>

The first successful hold gets the room for **10 minutes**. A unique index on room and date prevents a second reservation from claiming the same night. If a guest selects several rooms, one MongoDB transaction reserves them together. If any room is unavailable, the whole hold rolls back.

On the frontend, the guest can see how much time is left to confirm. On the backend, confirmation and cancellation use conditional updates so a repeated request cannot confirm or refund the same reservation twice.

</details>

[Try the app ↗](https://tripelle.vercel.app/) · [Source code](https://github.com/Mari121177/travel-platform) · [Backend API](https://travel-platform-api-3kpq.onrender.com/)

### SkillSwap

**Accounting for a course marketplace** · Angular, Laravel, MySQL, Chart.js

On a team of four, I built the accountant’s workspace on both sides of the API. It covers payroll, department budgets, instructor payouts and refund approvals. I wrote **14 PHPUnit feature tests** for the API and tested the Angular services with Jasmine and Karma.

<details>
<summary><strong>An accountant clicks “Approve refund” twice. What gets recorded?</strong></summary>

One refund. The Laravel API takes a row lock and performs three changes in a single database transaction. It creates the budget entry, marks the invoice as refunded and updates the instructor payout. A second approval cannot apply those changes again.

Instructors receive a **70% revenue share**. I calculate it on the server in integer cents so the payout report and the accounting entries use the same amounts.

</details>

[Source code](https://github.com/malakelsadek/skill-swap)

### NYC housing and transportation

**From two city datasets to one analysis** · Python, pandas

I integrated NYC housing filings with traffic-crash records, cleaned the joined data and developed two research questions and visualizations for our team’s interactive site.

<details>
<summary><strong>How do you join a housing filing to a traffic crash?</strong></summary>

My unit of analysis was a **community district in a particular month**. I aggregated each source to that level before joining. This avoids counting the same filing several times when a district has several crashes.

The resulting table has **59 districts × 54 months = 3,186 rows**. Each row puts housing filings and new units alongside crashes, injuries and fatalities for the same place and month. I also produced a borough-level table so crashes without a district assignment can still contribute to borough totals.

</details>

[Source code and analysis](https://github.com/SalmaAhmed101/nyc-housing-transportation-analysis)

### GIU Nexus

**A career platform for students and recruiters** · React, Express, MongoDB Atlas, Hugging Face

I built the student profile page and job-detail features, connected them to Express APIs and MongoDB, and worked on the models behind skill extraction and job recommendations.

<details>
<summary><strong>How does a student bio become a job recommendation?</strong></summary>

I used named entity recognition to extract skills from profile text. Embeddings support matching profiles to relevant opportunities, while zero-shot classification assigns job categories. The profile and job-detail screens bring those features into the student’s workflow.

</details>

[Source code](https://github.com/renad006/renad006-giu-nexus-milestone3)

### PostgreSQL query tuning

**669 ms → 276 ms** on my benchmark query · PostgreSQL, pg_stat_statements, pgbench

<details>
<summary><strong>Which change cut query time by about 59%?</strong></summary>

I added an index on <code>grades.student_id</code> and compared execution plans. The indexed run used a merge join. On this query, the measured difference was **393 ms**.

| Baseline | With the index | Reduction |
| ---: | ---: | ---: |
| 669 ms | 276 ms | 58.7% |

</details>

## More projects

| Project | What I worked on |
| --- | --- |
| [MiniBank](https://github.com/mayaramyy/MiniBank) | Customer and admin banking workflows, transfers, transaction history and EGP/USD conversion in ASP.NET Core MVC and SQL Server. |
| Rush Hour | Hourly bike-demand prediction in Python. I explored polynomial regression, bias and variance, and regularization. |
| HRMS | Employee records, payroll and role-based access with ASP.NET Core MVC, Entity Framework Core and SQL Server. |
| [GIU Yearbook](https://github.com/mayaramyy/giu-yearbook) | An Angular and TypeScript application using NgRx for state management. |
| Jackaroo | A JavaFX board game with card-based movement, computer players and safe-zone rules. |

## Experience

**Data Analysis Intern · BEL Group**  
July 2026 · Consolidated and validated 2018–2026 sales data from **seven distributors**. I built SKU-level reports in Power BI and Excel and automated a Google Drive to SharePoint reporting migration with Google Apps Script.

**Technology & Applications Intern · National Bank of Egypt**  
August–September 2026 · Spent four weeks with the Payments, Archiving & Inquiries team, working with banking records and learning how payment requests move through ASP.NET and SQL Server applications.

[Back to project guide ↑](#explore-my-work)
