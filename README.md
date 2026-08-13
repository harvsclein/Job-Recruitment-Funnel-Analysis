# Job Recruitment Funnel Analysis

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
