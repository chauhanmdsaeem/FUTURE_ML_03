# Task 3 — Resume / Candidate Screening System
### Future Interns Machine Learning Program 2026

---

## 📌 About This Project

Hiring teams receive hundreds of resumes for a single job role.
Manually reading each one is slow, inconsistent, and error-prone.

This project builds a **real ML-based Resume Screening System** that:
- Automatically scores and ranks candidates against a job description
- Extracts skills from job profiles using NLP
- Identifies skill gaps for every candidate
- Produces a ranked leaderboard a recruiter can act on immediately

This mirrors how real **ATS (Applicant Tracking Systems)** work in 
HR-tech companies and recruitment platforms.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3 | Core programming language |
| Jupyter Notebook | Development environment |
| Pandas & NumPy | Data loading and manipulation |
| NLTK | Text preprocessing & stopword removal |
| Scikit-learn | TF-IDF vectorization & cosine similarity |
| Matplotlib & Seaborn | Result visualizations |

---

## 📁 Dataset

**Job Description Dataset** — Kaggle  
🔗 https://www.kaggle.com/datasets/ravindrasinghrana/job-description-dataset

> ⚠️ The dataset CSV is not included in this repository due to file size.  
> Download it from Kaggle and place it inside the `data/` folder before running.

---

## 📂 Project Structure

```
Task-3-Resume-Screener/
│
├── data/                        ← Place your CSV here (not uploaded)
├── models/                      ← Saved TF-IDF vectorizer (not uploaded)
├── outputs/                     ← Generated charts & ranked CSV
│   ├── top_skills.png
│   ├── score_distribution.png
│   ├── top_candidates.png
│   ├── similarity_vs_skills.png
│   ├── skill_gap_top5.png
│   └── ranked_candidates.csv
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_skill_extraction.ipynb
│   ├── 04_scoring_ranking.ipynb
│   └── 05_results_insights.ipynb
│
├── requirements.txt
└── README.md
```

---

## 🚀 How to Run This Project

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd Task-3-Resume-Screener
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Download the Dataset
- Go to the Kaggle link above
- Download the CSV file
- Place it inside the `data/` folder

### 4. Run Notebooks in Order

| Step | Notebook | What It Does |
|------|----------|-------------|
| 1 | `01_data_exploration.ipynb` | Understand columns, roles, sample text |
| 2 | `02_preprocessing.ipynb` | Clean text, save processed dataset |
| 3 | `03_skill_extraction.ipynb` | Extract skills, plot top in-demand skills |
| 4 | `04_scoring_ranking.ipynb` | Score & rank all candidates (ATS engine) |
| 5 | `05_results_insights.ipynb` | HR-ready charts & summary report |

---

## ✨ Key Features

- ✅ Text cleaning — lowercasing, stopword removal, punctuation handling
- ✅ Skill extraction using a curated keyword library (40+ tech & soft skills)
- ✅ TF-IDF vectorization with bigram support
- ✅ Cosine similarity scoring against a target job description
- ✅ Skill gap analysis — matched vs missing skills per candidate
- ✅ Weighted final score — 70% text similarity + 30% skill match
- ✅ Full candidate ranking with match percentage
- ✅ Business-ready visualizations

---

## 📊 Sample Outputs

### 🏆 Top 15 Ranked Candidates
![Top Candidates](outputs/top_candidates.png)

### 📈 Score Distribution
![Score Distribution](outputs/score_distribution.png)

### 🔍 Skill Gap — Top 5 Candidates
![Skill Gap](outputs/skill_gap_top5.png)

### 💡 Top In-Demand Skills
![Top Skills](outputs/top_skills.png)

---

## 🧠 How the Scoring Works

Every candidate profile is scored in two ways:

1. **Text Similarity (70% weight)**  
   Uses TF-IDF + Cosine Similarity to measure how closely the  
   candidate's job description matches the target role's description.

2. **Skill Match (30% weight)**  
   Checks how many of the required skills from the job description  
   are present in the candidate's profile.

**Final Score = (0.70 × Text Similarity) + (0.30 × Skill Match)**

This combined score is used to rank all candidates from best to worst fit.

---

## 💼 Business Value

This system helps:
- **Recruiters** — shortlist candidates in seconds instead of hours
- **HR Managers** — make consistent, data-driven hiring decisions
- **HR-Tech Startups** — understand the core logic behind ATS systems

---

## 📦 Requirements

See `requirements.txt`:
```
pandas
numpy
scikit-learn
nltk
matplotlib
seaborn
joblib
```

---

## 👤 Author

**Chauhan Md Saeem**  
Future Interns ML Program — 2026  
🔗 [LinkedIn](https://www.linkedin.com/company/future-interns/)  
🔗 [GitHub](https://github.com/chauhanmdsaeem)

---

## 🏷️ Tags

`machine-learning` `nlp` `resume-screening` `text-classification`  
`tfidf` `cosine-similarity` `skill-extraction` `hr-tech` `python` `jupyter`
```

---
