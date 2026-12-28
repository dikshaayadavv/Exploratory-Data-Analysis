# Exploratory Data Analysis (EDA) -- Data Jobs

A Python-based exploratory data analysis project using job-posting data
to investigate data-career opportunities, requested skills, skill
trends, and salary distributions.

## Project Overview

This repository contains three Jupyter notebooks that explore different
aspects of the data-job market:

-   General exploration of job postings and job-market characteristics.
-   Salary distribution across common data-job titles in India.
-   Month-by-month trends in skills requested for Data Analyst roles in
    India.

The notebooks use the `lukebarousse/data_jobs` dataset from Hugging
Face.

## Repository Structure

``` text
.
├── _EDA_Intro.ipynb
├── _Salary_analysis (1).ipynb
├── _Trending_skills.ipynb
└── README.md
```

## Notebooks

### 1. `_EDA_Intro.ipynb` --- Exploratory Data Analysis

Introduces the job-posting dataset and explores its structure and
characteristics.

Main activities include: - Loading the dataset and converting
`job_posted_date` to datetime. - Parsing `job_skills` into Python
lists. - Exploring job-posting counts by job title. - Visualizing the
leading countries and companies by number of postings. - Examining
work-from-home, health-insurance, and degree-mention indicators. -
Filtering Data Analyst postings for India. - Expanding skills into
individual rows and counting frequently requested skills. - Visualizing
skill counts with charts.

### 2. `_Salary_analysis (1).ipynb` --- Salary Analysis

Analyzes annual salary distributions for data-related job titles in
India.

Main steps: 1. Loads the `lukebarousse/data_jobs` dataset using Hugging
Face `datasets`. 2. Converts `job_posted_date` to datetime and parses
the `job_skills` values. 3. Filters the data to records where
`job_country` is `India`. 4. Removes records without a value in
`salary_year_avg`. 5. Identifies the six most frequently represented
`job_title_short` categories in the filtered salary data. 6. Groups
those job titles and calculates median annual salary to determine their
median-salary ordering. 7. Uses a Seaborn box plot to visualize salary
distributions for the selected six job categories.

The chart is titled **"Top 6 Data jobs salary distribution"**, uses
`salary_year_avg` on the horizontal axis and `job_title_short` on the
vertical axis, and limits the displayed salary axis to 0--600,000.

**Important interpretation note:** The notebook calculates a
median-salary ordering (`job_order`), but the box-plot call does not
pass that ordering to Seaborn. Therefore, the chart should not be
described as explicitly sorted by median salary unless the plotting code
is updated. The notebook also does not print a numerical salary summary
or state a single highest-paying role as a final result.

### 3. `_Trending_skills.ipynb` --- Trending Skills

Studies how skill demand changes over time for Data Analyst job postings
in India.

Main steps: 1. Loads and cleans the job-posting dataset. 2. Converts
posting dates to datetime and parses the skills column. 3. Filters Data
Analyst postings using `job_location == 'India'`. 4. Extracts the
posting month. 5. Expands the skills list so each skill can be counted
separately. 6. Creates a month-by-skill pivot table. 7. Ranks skills by
their overall counts. 8. Visualizes the five most frequently counted
skills with a line chart.

## Dataset

-   **Dataset name:** `lukebarousse/data_jobs`
-   **Provider:** Hugging Face Datasets
-   **Split used:** `train`
-   **Loading method:** `load_dataset("lukebarousse/data_jobs")`

Fields used across the notebooks include: - `job_posted_date` -
`job_skills` - `job_title_short` - `job_title` - `job_country` -
`job_location` - `company_name` - `job_work_from_home` -
`job_health_insurance` - `job_no_degree_mention` - `salary_year_avg`

The dataset is downloaded by the notebooks, so a separate local dataset
file is not required.

## Tools and Technologies

-   **Python** --- analysis and data processing
-   **Jupyter Notebook** --- interactive development environment
-   **Pandas** --- data cleaning, filtering, grouping, and pivot tables
-   **NumPy** --- numerical operations
-   **Matplotlib** --- data visualization
-   **Seaborn** --- statistical plots, including box plots
-   **Hugging Face `datasets`** --- dataset loading
-   **`ast`** --- parsing skills values stored as strings

## Getting Started

### 1. Clone the repository

``` bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Create and activate a virtual environment (recommended)

``` bash
python -m venv .venv
```

On Windows:

``` bash
.venv\Scripts\activate
```

On macOS/Linux:

``` bash
source .venv/bin/activate
```

### 3. Install dependencies

``` bash
pip install pandas numpy matplotlib seaborn datasets jupyter
```

### 4. Start Jupyter Notebook

``` bash
jupyter notebook
```

Open the notebook you want to explore and run its cells in order. An
internet connection is required to download the dataset from Hugging
Face.

## Analysis Workflow

The notebooks broadly follow this workflow:

1.  **Load** the job-posting dataset.
2.  **Clean** date and skills columns.
3.  **Filter** postings by country, location, job title, or available
    salary.
4.  **Transform** list-valued skills using operations such as
    `explode()`.
5.  **Aggregate** data using `groupby()`, counts, medians, or
    `pivot_table()`.
6.  **Visualize** results using bar charts, pie charts, line charts, and
    box plots.

## Notes and Limitations

-   The notebooks retrieve the dataset remotely; results may change if
    the hosted dataset is updated.
-   The introductory notebook includes both US-oriented framing and
    India-specific filters. Check the filters in each section before
    interpreting a chart's geography.
-   The Trending Skills notebook filters using
    `job_location == 'India'`, while the introductory and Salary
    Analysis notebooks use `job_country == 'India'`. These fields may
    produce different subsets.
-   Salary analysis only includes Indian records with a non-null
    `salary_year_avg`; it does not represent every job posting.
-   The salary notebook's box plot is limited to the 0--600,000 range on
    its salary axis.
-   Numerical findings are not listed here because the notebooks do not
    provide a consolidated, verified results summary.

## Project Purpose

This project is a practical exercise in exploratory data analysis and
data storytelling. It demonstrates data cleaning, filtering,
aggregation, pivot tables, salary-distribution analysis, and
visualization using a real-world job-posting dataset.

## Author

**Your Name**

Add your GitHub and LinkedIn profile links here if you are using this
repository as a portfolio project.
