# 📊 IBM Data Analyst Capstone Project
## Technology Trends for Developers: An End-to-End Data Analytics Case Study

**Transforming raw data into meaningful insights through Python, SQL, data exploration, statistical analysis and interactive dashboards.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![IBM Cognos](https://img.shields.io/badge/IBM_Cognos-052FAD?style=for-the-badge&logo=ibm&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

---

## 📌 Project Overview

This repository showcases my completed **IBM Data Analyst Capstone Project**, an end-to-end data analytics case study investigating technology trends, developer preferences, programming language demand, compensation patterns and emerging opportunities within the technology industry.

The project explores an important question:

**Which technologies are developers using today, and which technologies are they interested in working with in the future?**

To investigate this, I worked with multiple data sources, including job-posting information collected through APIs, programming language salary information extracted through web scraping, and the Stack Overflow Developer Survey.

Rather than simply analysing existing datasets, I followed a complete analytical workflow involving data acquisition, data preparation, exploratory data analysis, statistical investigation, visualisation and dashboard development.

The ultimate objective was to transform raw datasets into actionable insights that could help aspiring developers, hiring managers and technology training teams make more informed decisions about technology skills, workforce demand and future learning priorities.

## 🎯 Business Objectives

The project was designed to investigate the relationship between technology adoption, developer preferences and employment opportunities.

The key objectives were to:

- Identify programming languages and technologies appearing most frequently in job postings.
- Investigate average annual developer compensation across programming languages.
- Compare technologies developers currently use against those they want to use in the future.
- Identify emerging and declining technology preferences.
- Examine database, cloud platform and web framework trends.
- Explore developer demographics, professional experience and job satisfaction.
- Investigate relationships between compensation, experience and job satisfaction.
- Present findings through visualisations and an interactive IBM Cognos Analytics dashboard.

## 🛠️ Technical Skills & Tools

| Category | Technologies and Skills |
|---|---|
| Programming | Python |
| Data manipulation | Pandas, NumPy |
| Data collection | REST APIs, Python Requests |
| Web scraping | BeautifulSoup, HTML parsing |
| Database management | SQL, SQLite |
| Data cleaning | Missing-value treatment, duplicate removal, data transformation and normalisation |
| Exploratory analysis | Descriptive statistics, frequency distributions and cross-tabulations |
| Statistical analysis | Correlation analysis, IQR outlier detection and compensation analysis |
| Data visualisation | Matplotlib, Seaborn |
| Dashboard development | IBM Cognos Analytics |
| Reporting | Jupyter Notebook, Excel, CSV and PDF |

## 🔄 Analytical Workflow

The project follows a structured data analytics lifecycle.

### 1. Data Collection & Acquisition
Collected data from multiple sources using Python Requests, REST APIs and web scraping techniques.

- Retrieved job-posting information through API requests.
- Extracted programming language salary information from HTML tables.
- Acquired the Stack Overflow Developer Survey dataset.
- Stored collected information in structured formats for subsequent analysis.

### 2. Data Wrangling & Preparation
Prepared the datasets to improve their consistency, reliability and analytical usability.

- Identified and removed duplicate records.
- Investigated missing values and applied appropriate treatment.
- Standardised and transformed variables.
- Converted compensation information into annual values.
- Prepared datasets for exploratory and statistical analysis.

### 3. Exploratory Data Analysis (EDA)
Investigated the structure, distributions and characteristics of the datasets.

- Examined data types and descriptive statistics.
- Analysed developer experience and job satisfaction.
- Investigated technology preferences and employment patterns.
- Explored compensation distributions.
- Identified patterns and potential relationships within the data.

### 4. Statistical Analysis
Applied statistical techniques to investigate deeper relationships and unusual observations.

- Used the Interquartile Range (IQR) method to identify compensation outliers.
- Examined correlations between compensation, professional experience and job satisfaction.
- Investigated salary distributions and differences between mean and median compensation.
- Analysed relationships between developer characteristics and professional outcomes.

### 5. Data Visualisation
Created visual representations to communicate analytical findings.

- Bar charts and comparative visualisations.
- Histograms and distribution analysis.
- Compensation and outlier visualisations.
- Correlation analysis.
- Demographic and technology preference comparisons.

### 6. Dashboard Development
Developed a three-section dashboard in IBM Cognos Analytics to communicate the findings interactively.

The dashboard covers:

- Current Technology Usage.
- Future Technology Trends.
- Developer Demographics.

## 📈 Key Findings & Business Insights

The analysis revealed several interesting patterns in the developer technology landscape.

### Programming Language Trends

- JavaScript and SQL lead current developer technology usage.
- Python remains an important technology, ranking fifth in both current and future preferences.
- Go and Rust emerge among the top ten future technology preferences.
- PHP and PowerShell fall out of the top ten future preferences.

### Database Trends

- PostgreSQL leads both current usage and future developer interest.
- Redis demonstrates increasing future interest.
- MySQL and Microsoft SQL Server experience declining relative interest.
- Supabase enters the future database preference rankings.

### Job Market & Compensation

- C records the highest number of job postings in the analysed job-posting dataset, with 184 postings.
- Java follows with 92 postings.
- Swift records the highest average annual salary in the analysed programming language salary dataset, at $130,801.
- Python follows with an average annual salary of $114,383.

These findings demonstrate that technology popularity, job-posting demand and compensation do not necessarily move together.

### Compensation & Statistical Findings

The compensation analysis revealed:

- Average annual compensation of $86,155 before outlier removal.
- Median annual compensation of $65,000.
- 978 outliers identified using the IQR method.
- Average compensation of $71,347 after outlier removal.
- Median compensation of $63,694 after outlier removal.

The correlation analysis indicated a positive relationship between compensation and professional experience (r = 0.41), while job satisfaction showed very weak relationships with compensation (r = -0.06) and experience (r = -0.03).

### Developer Demographics

The survey analysis highlighted the following:

- 41.3% of respondents fall within the 25–34 age group.
- 27.3% fall within the 35–44 age group.
- Bachelor's and master's degrees are the most frequently represented educational qualifications.

**Important:** These findings describe the datasets and survey respondents analysed. They should not be interpreted as universal representations of the entire global technology workforce.

## 💡 Strategic Implications

The findings provide several practical considerations:

1. **For aspiring developers:** Build a strong foundation in Python, SQL and JavaScript/TypeScript while considering emerging technologies such as Go and Rust.
2. **For database specialisation:** Prioritise PostgreSQL and consider expanding into Redis and other growing database technologies.
3. **For career planning:** Evaluate job-market demand, compensation and future technology preferences together rather than relying on popularity alone.
4. **For training providers:** Align learning programmes with both established industry technologies and emerging developer interests.
5. **For hiring managers:** Consider the differences between technologies appearing in job advertisements and those attracting developer interest.

## 📊 Dashboard Preview

The IBM Cognos Analytics dashboard presents the findings across three analytical sections.

### 01. Current Technology Usage
Examines the programming languages, databases, cloud platforms and web frameworks developers currently work with.

### 02. Future Technology Trends
Compares future technology preferences and highlights technologies gaining developer interest.

### 03. Developer Demographics
Explores respondent age distributions, geographical representation and educational backgrounds.

**Dashboard documentation:** `StackOverflow Survey (Dashboards).pdf`


## 📚 Project Documentation

The repository includes Jupyter Notebooks documenting the technical workflow, from API fundamentals and data acquisition to statistical analysis and visualisation.

It also includes the final capstone presentation report and exported dashboard documentation.

Each notebook focuses on a specific analytical stage, providing a structured record of the methods, code and investigations performed.

## ⚠️ Limitations & Considerations

- Survey findings are based on respondents who participated in the Stack Overflow Developer Survey and may not represent every developer population.
- Job-posting results reflect the collected dataset and should not be interpreted as a complete representation of global hiring demand.
- Salary comparisons depend on the available salary records and the methodology used to calculate annual compensation.
- Correlation indicates association, not causation.
- Future technology preferences represent stated intentions rather than guaranteed adoption.

## 🎓 Certification

**IBM Data Analyst Capstone Project**

- Issuing organisation: IBM
- Learning platform: Coursera
- Completion date: 4 December 2026

The certificate is included in this repository as supporting evidence of course completion.

**Credential verification:** [Verify IBM Certificate on Coursera](https://coursera.org/verify/1Y0XUBJIO7SD)

## 👩‍💻 About This Project

This capstone represents my practical application of data analytics concepts and technical skills acquired through the IBM Data Analyst learning programme.

It demonstrates my ability to work with multiple data sources, use Python to collect and prepare data, perform exploratory and statistical analysis, develop visualisations and communicate findings through structured reports and dashboards.

My focus throughout this project was not only on performing technical analysis, but also on understanding the business questions behind the data and translating analytical findings into meaningful insights.

**Thank you for exploring my project!**

---

*Developed by Ntombifuthi Ngxongo | IBM Data Analyst Capstone Project | December 2026*
