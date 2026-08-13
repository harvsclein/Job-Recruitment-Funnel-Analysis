# Job Recruitment Funnel Analysis
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=matplotlib&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-3B7A57?style=for-the-badge&logo=seaborn&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)

## Project Overview

This project analyzes the job recruitment funnel to understand how applicants progress from submitting applications to accepting job offers. The analysis focuses on conversion rates, drop-offs, funnel bottlenecks, platform performance, the impact of prior internship experience, and time to offer.

The recruitment funnel analyzed in this project is:

**Applications Submitted → First-Round Interviews → Second-Round Interviews → Offers Received → Accepted Offers**

The project was completed using Python for data preparation, funnel analysis, and visualization.

---

## Objectives

- Measure applicant progression through each recruitment stage
- Identify the largest drop-off in the funnel
- Compare funnel conversion across job-search platforms
- Examine the relationship between prior internship experience and funnel conversion
- Analyze the time required to receive an offer

---

## Key Findings

- The funnel begins with **5,372,762 applications** and ends with **27,445 accepted offers**.
- The largest drop-off occurs between **Applications Submitted and First-Round Interviews**, with a **95.97% drop-off rate**.
- **Handshake** has the highest application-to-acceptance conversion rate at **0.92%**, followed by **LinkedIn at 0.56%** and **Indeed at 0.24%**.
- Application-to-acceptance conversion increases with prior internship experience, rising from **0.35%** for applicants with no internships to **1.03%** for applicants with five internships.
- Applicants who received an offer waited an average of approximately **46 days**, with a median of **43 days**.

---

## Tools & Technologies

- **Python**
- **Pandas**
- **Matplotlib**
- **Seaborn**
- **Jupyter Notebook**

---

## Analysis Workflow

```text
Load Dataset
      ↓
Initial Data Inspection
      ↓
Data Cleaning
      │
      ├── Checked missing values
      ├── Checked duplicate records
      ├── Checked funnel consistency
      └── Verified post-offer missing values
      ↓
Funnel Analysis
      │
      ├── Recruitment Funnel Performance
      │     └── Applications → First Round → Second Round → Offers → Accepted
      │
      ├── Conversion & Drop-Off
      │     └── Stage conversion and drop-off rates
      │
      ├── Recruitment Platform Performance
      │     └── Application-to-Acceptance conversion by platform
      │
      ├── Candidate Characteristics
      │     └── Application-to-Acceptance conversion by prior internships
      │
      └── Recruitment Timing
            └── Time to receive an offer
      ↓
Export Cleaned Dataset
      ↓
Conclusion
```

---

## Visualizations

The project uses funnel-focused visualizations, including:

- Recruitment Funnel
- Stage-to-Stage Drop-Off
- Application-to-Acceptance Conversion by Platform
- Application-to-Acceptance Conversion by Prior Internships
- Time-to-Offer Distribution

---

## Files Included

| File | Description |
|---|---|
| `job_recruitment_funnel_analysis.ipynb` | Jupyter Notebook containing the complete funnel analysis |
| `job_recruitment_funnel_cleaned.csv` | Cleaned dataset used for the analysis |
| `README.md` | Project documentation |

---

## Dataset

**Source:** [Kaggle](https://www.kaggle.com/datasets/likithagedipudi/job-board-effectiveness-for-college-students)

**Dataset:** [Job Board Effectiveness for College Students](https://www.kaggle.com/datasets/likithagedipudi/job-board-effectiveness-for-college-students)

The dataset contains **100,000 student job-search records** with information about applications, interview progression, offers, applicant characteristics, and recruitment platforms.

---

## Project Focus

This project was intentionally kept focused on **funnel analysis** rather than general exploratory data analysis or dashboard development. The goal is to demonstrate the ability to measure **conversion, drop-off, progression, and bottlenecks within a multi-stage process**.
