# Portfolio

---

## Recent Work

### LatentProt – Biomedical Research Database

Built a license-checked catalogue of open biomedical data: a **52 PB** research database spanning 176 sources and
82 commercial-use licences, with a **54 ms** website response time. Covers antibodies, nanobodies, RNA, enzymes, and
protein-protein interactions (40,522 antibody-antigen matches).

Stack: Python ETL, Parquet, SQLite, Apache Airflow, ESM-2 embeddings.

[latentprot.com](https://latentprot.com) · [GitHub](https://github.com/datatalking)

---

### MADD-BUTLER – Custom Hospitality LLM

Built and privately hosted a GPU system running a custom-tuned multistate LLM for hospitality clients (Four Seasons,
Hilton, Marriott) with a **30-second guaranteed response** at **300 Butler calls per hour**. Architected on-prem
microservices deployed across 3 states. Purpose: reduce employee turnover and improve margin.

**Incident Response – Nov 2026:** Decoded and contained a React2Shell (CVE-2025-55182) attack on a client's
Next.js 15.2.4 frontend on IBM Code Engine — took the app private, patched to Next.js 15.2.9, patched a second
frontend, and migrated Redis to a new instance rotating 31 credential keys. Payment keys held in backend secrets
were not exposed.

---

### WA State County Road Adjustment Board – GIS Migration

Leading architectural design and implementation of a unified GIS database migration, consolidating **47 APIs** across
three legacy state government systems into a modern, scalable architecture.

---

### SURF Incubator – Business Intelligence

Developed three tiers of revenue for GTM strategy, performance monitoring, market analysis, and operations analytics.
Recruited a council of 4 startup founders reporting to the CEO on scalability and automation. Supported $70,000+
monthly revenue infrastructure across 1,000 corporate offsites and private events.

---

## Natural Language Processing

### BERT-ERNIE: Emotional Recognition NLP Engine

An Emotional Recognition Natural Language Intelligence Engine (ERNIE) built on BERT (Bidirectional Encoder
Representations from Transformers). Goal: understand emotional intent and causality from conversational logs, with
applications in hospitality, healthcare, and customer service.

[GitHub](https://github.com/datatalking) · [Semantic Scholar Reference](https://www.semanticscholar.org/paper/A-Smart-Chatbot-Architecture-based-NLP-and-Machine-Ayanouz-Abdelhakim/15cbcf124c3b385b605005c37b0da384ba1d1e02)

<img src="images/BERT-classification.png"/>
<img src="images/finetuning-bert.png"/>

---

### Recruiterless.ai – Automated Resume Processing

BERT NLP pipeline automating **27.8 hours/month** (62%) of the recruiting process with **91.8% resume data
accuracy**. Optimized AWS pipeline with potential to save **$146,000**. Led a team of five with weekly virtual
standups.

[GitHub](https://github.com/datatalking/Rankup)

---

### Twitter Sentiment Analysis: KimBot

**First Prize – Most Entertaining and Useful Social Media Engagement** at the ISB Seattle hackathon.

Trained a Markov chain model on Silicon Valley episodes and startup tweets to generate automated, engaging social
media content — transforming mundane traffic reports into shareable posts. Hosted on AWS EC2 for ~$12/month.

The model's output inspired a [2018 academic paper](https://www.researchgate.net/publication/317977462_Predicting_TV_programme_audience_by_using_twitter_based_metrics)
on predicting TV audience engagement from Twitter metrics.

[GitHub – KimBot](https://github.com/datatalking/Kimbot)

<img src="images/v2/Twitter_Kimbot/A7673217-E6FC-47BD-A1FF-56DB8BC7A22F_1_105_c.jpeg"/>

---

## Data Engineering

### Morningstar API + SQL Database Integration

Enhanced the deprecated Morningstar.com and NASDAQ API codebase, automating SQL database setup and expanding
financial data source compatibility to include Tiingo, IEX, Alpha Vantage, FRED (St. Louis FED), Yahoo Finance,
and 10+ additional providers via Pandas Datareader.

[GitHub – mstables contributor](https://github.com/caiobran/mstables)

---

### Green Drop Garage – ETL Migration

Engineered a full ETL funnel pipeline connecting multi-office data to a central database across a multi-cloud
architecture. Migrated years of CRM, marketing, sales, scheduling, billing, and tax data into a unified system.
Wrote initial AWS Glacier backup pipeline integrated with Google Analytics, GCP BigQuery, and Zoho CRM.

---

## Statistics & Analysis

### MATH341: Statistical t-test Implementation

Complete implementation of assignments and projects in
[MATH341: Applied Statistical Methods I](https://catalog.bellevuecollege.edu/preview_course_nopop.php?catoid=5&coid=17895)
at Bellevue College (Winter 2021) — including hypothesis testing frameworks, t-test implementations, and statistical
analysis pipelines in Python.

[GitHub](https://github.com/datatalking/CS224n-NLP-Assignments/tree/master/assignments/a3)

---

### Automated K-Means Computation

Open-source implementation of automated K-means clustering for unbiased data exploration and automated reporting,
developed as part of MATH340: Applied Statistical Methods.

---

## Open Source Contributions

### Python Constants – Multi-Environment Bug Fix (Python 3.7)

Identified and resolved a Python 3.7 multi-environment computation bug blocking the migration of **11 TB of data**.
Contributed a PR to the [constants](https://github.com/3kwa/constants) repository updating `tox.ini` to restore
Python 3.3–3.7 compatibility, unblocking the production pipeline.

[Python Constants Contributor](https://github.com/3kwa/constants)
