# Resume Screening System using NLP

## Project Overview

This project is an NLP-based Resume Screening System that compares resumes with a job description, calculates similarity scores, ranks candidates, and identifies missing skills.

## Features

- Resume text preprocessing
- NLP text cleaning
- TF-IDF Vectorization
- Cosine Similarity Scoring
- Candidate Ranking
- Skill Matching
- Missing Skill Detection

## Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Jupyter Notebook

## Workflow

Resume Dataset
↓
Text Cleaning
↓
TF-IDF Vectorization
↓
Job Description Processing
↓
Cosine Similarity
↓
Candidate Ranking
↓
Skill Gap Analysis

## Project Structure

```
resume-screening-system/
│
├── data/
│   └── Resume.csv
├── Notebook.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Results

- Successfully processed 2484 resumes
- Ranked resumes based on job relevance
- Identified matched and missing skills
- Generated candidate similarity scores

## Future Improvements

- PDF Resume Upload
- Resume Parsing
- Streamlit Web App
- AI Skill Recommendations