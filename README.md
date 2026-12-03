# 📊 Students Scores Analysis | Python & Advanced Statistics

<p align="center">
  <b>Mini Research Report · Theory + Practical · Practical Exam, Set A</b><br>
  Mathematics & Advanced Statistics
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/SciPy-Statistics-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white" alt="SciPy">
  <img src="https://img.shields.io/badge/Statsmodels-Statistical%20Models-3A6EA5?style=for-the-badge" alt="Statsmodels">
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Seaborn-Data%20Visualization-76B7B2?style=for-the-badge" alt="Seaborn">
</p>

---

## 📌 Project Overview

**Students Scores Analysis** is a Python-based mini research project that applies core concepts from Mathematics and Advanced Statistics to a dataset of 5,000 student records.

The project combines short theoretical explanations with practical analysis. It explores score distributions, measures of central tendency and dispersion, probability, conditional probability, statistical dependence, normality, linear algebra, and correlation.

The objective is to demonstrate how statistical methods and visualizations can turn raw student records into interpretable findings.

## 🎯 Project Objectives

- Understand mean, median, mode, variance, and standard deviation.
- Explore probability and conditional probability using student outcomes.
- Compare pass rates for students studying more than 5 hours and those studying 5 hours or less.
- Use a chi-square test to examine the relationship between study time and passing.
- Analyze score distributions using histograms, normal curves, skewness, kurtosis, and Q-Q plots.
- Apply linear algebra concepts such as dot product, vector norms, and angle between vectors.
- Explore relationships among age, subject scores, study hours, and pass/fail outcomes using a correlation matrix.
- Connect eigenvalues and eigenvectors to principal component analysis (PCA).

## 📂 Repository Structure

```text
Students-Scores-Analysis/
│
├── Students_Scores_Analysis.ipynb
├── students_scores.csv
├── Students_Scores_Report.pdf
├── README.md
│
└── images/
    ├── 01_central_tendency_dispersion.png
    ├── 02_probability_contingency.png
    ├── 03_math_histogram_normal_curve.png
    ├── 04_science_skew_kurtosis.png
    ├── 05_qqplot_english.png
    ├── 06_vectors_dot_angle.png
    └── 07_correlation_heatmap.png
```

> The notebook saves its visualizations in an `images/` directory. Run the notebook to generate these files before committing them, if you want the charts available as separate repository assets.

## 🧰 Technology Stack

| Tool / Library | Purpose |
|---|---|
| Python | Core programming language |
| NumPy | Numerical operations and vector calculations |
| Pandas | Data loading, cleaning, summaries, and contingency tables |
| SciPy | Statistical distributions, descriptive statistics, and chi-square test |
| Statsmodels | Q-Q plot and statistical visualization support |
| Matplotlib | Charts and plots |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Interactive analysis and documentation |

## 🗃️ Dataset Description

The project uses `students_scores.csv`, an AI-generated synthetic dataset containing **5,000 records and 7 columns**.

| Column | Description |
|---|---|
| `Student_ID` | Unique student identifier |
| `Age` | Student age |
| `Math_Score` | Mathematics score |
| `Science_Score` | Science score |
| `English_Score` | English score |
| `Hours_Studied` | Hours spent studying |
| `Pass_Fail` | Exam outcome: `1` = Pass, `0` = Fail |

### Data Quality

- Total records: **5,000**
- Total columns: **7**
- Missing values: **0**
- Duplicate `Student_ID` values: **0**
- Pass outcomes: **3,403**
- Fail outcomes: **1,597**

### Dataset Summary

| Metric | Mean | Std. Dev. | Minimum | Maximum |
|---|---:|---:|---:|---:|
| Age | 18.47 | 2.29 | 15 | 22 |
| Math Score | 65.90 | 11.91 | 26 | 100 |
| Science Score | 62.05 | 11.60 | 26 | 100 |
| English Score | 67.81 | 10.71 | 30 | 100 |
| Hours Studied | 5.51 | 2.69 | 0 | 12 |
| Pass_Fail | 0.68 | 0.47 | 0 | 1 |

## 🔬 Project Workflow & Analysis

### Part A — Theory

The report explains these mathematics and statistics topics:

1. Mean, median, and mode
2. Variance and standard deviation
3. Normal distribution
4. Skewness and kurtosis
5. Probability: empirical vs. theoretical
6. Independent vs. dependent events
7. Bayes' theorem
8. Eigenvalues and eigenvectors

### Part B — Practical Python Analysis

**1. Central tendency and dispersion**

- Calculates mean, median, and mode for `Math_Score`.
- Calculates range, sample variance, and sample standard deviation for `Science_Score`.
- Visualizes the Math score distribution and Science score spread.

**2. Probability basics**

- Calculates the overall probability of passing.
- Groups students by study time: `Hours_Studied > 5` and `Hours_Studied <= 5`.
- Builds a contingency table for study-time group and pass/fail outcome.
- Calculates joint and conditional probabilities.
- Uses a chi-square test of independence to examine whether study-time group and passing are associated.

**3. Distribution and visualization**

- Plots a histogram of Math scores with a fitted normal curve.
- Calculates skewness and excess kurtosis for Science scores.
- Uses a Q-Q plot and distribution plot to assess the shape of English scores.

**4. Linear algebra mini task**

- Creates Math and Science score vectors from the first five students.
- Calculates the dot product.
- Calculates L1 and L2 norms.
- Calculates the cosine similarity and angle between the vectors.
- Visualizes the subject-score vectors and their 2D projection.

**5. Bonus — Correlation overview**

- Creates a correlation matrix for age, subject scores, study hours, and pass/fail.
- Visualizes correlations using a heatmap.
- Performs eigen-decomposition of the subject-score covariance matrix and calculates the variance explained by the first principal component.

## 📈 Key Findings

<badge color="success">68.06% overall pass rate</badge>

| Analysis | Result |
|---|---:|
| Overall pass rate | 68.06% |
| Pass rate for students studying more than 5 hours | 85.72% |
| Pass rate for students studying 5 hours or less | 49.49% |
| Math score mean | 65.90 |
| Math score median | 66 |
| Math score mode | 66 |
| Science score standard deviation | 11.60 |
| Science score skewness | 0.190 |
| Science score excess kurtosis | 0.053 |
| Math–Science vector angle (first 5 students) | 5.39° |

### Interpretation

- The overall pass rate is approximately 68.1%, or about two out of three students.
- Students studying more than 5 hours have a higher observed pass rate (85.7%) than students studying 5 hours or less (49.5%).
- The chi-square test reports a p-value below 0.001, indicating an association between the study-time group and pass/fail outcome in this dataset.
- Math mean, median, and mode are close, suggesting a nearly symmetric score distribution.
- Science scores are slightly right-skewed, with excess kurtosis close to zero.
- English scores follow the normal Q-Q reference line closely, with small deviations near the extremes.
- The first five students' Math and Science vectors form a small angle, indicating similar directions for these two five-dimensional score vectors.

## 📊 Visualizations

The notebook generates seven figures:

| Figure | Visualization |
|---|---|
| 01 | Math mean/median/mode and Science score dispersion |
| 02 | Pass probability by study time and contingency table |
| 03 | Math score histogram with fitted normal curve |
| 04 | Science score distribution with skewness and kurtosis |
| 05 | English score Q-Q plot and distribution |
| 06 | Math vs. Science vectors, dot product, and angle |
| 07 | Correlation matrix heatmap |

## 🚀 Getting Started

### Prerequisites

- Python 3.x
- Jupyter Notebook or JupyterLab

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Students-Scores-Analysis.git
cd Students-Scores-Analysis
```

### 2. Install dependencies

```bash
pip install numpy pandas scipy statsmodels matplotlib seaborn jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the analysis

Open `Students_Scores_Analysis.ipynb` and execute the notebook cells from top to bottom.

The notebook reads the CSV using a relative path:

```python
df = pd.read_csv("students_scores.csv")
```

It creates an `images/` folder and saves the generated charts there.

## 💡 Business & Analytical Value

Although this is an academic project, the workflow reflects practical analytics tasks:

- Summarizing performance indicators.
- Comparing outcomes across groups.
- Identifying statistical relationships.
- Communicating findings through visualizations.
- Translating numerical results into understandable insights.

The analysis can serve as a foundation for more advanced student-performance analytics, reporting, and predictive-modeling projects.

## ⚠️ Limitations & Responsible Interpretation

- The dataset is AI-generated synthetic data, not a verified sample of real students.
- The results describe this dataset and should not be generalized to a real student population.
- The observed relationship between study hours and passing does not prove that additional study time alone causes a student to pass.
- A statistically significant chi-square result indicates evidence of association, not causation.
- The angle between the first five students' score vectors is a small-sample mathematical demonstration, not a population-level measure of subject correlation.
- The normality assessment uses visual and descriptive methods; normality should be checked in context before applying methods that require it.

## 🔮 Future Improvements

- Add an interactive student-performance dashboard.
- Explore score patterns across study-hour ranges.
- Add confidence intervals for pass-rate comparisons.
- Include effect-size measures alongside statistical significance.
- Extend the analysis with regression and classification models.
- Add automated data validation and reusable analysis functions.

## 👤 Author

**Harshit Dara**  
Data Analytics | Python | Statistics | Data Visualization

- GitHub: [Add your GitHub profile URL]
- LinkedIn: [Add your LinkedIn profile URL]

## 📄 License

No license is currently specified. Add an appropriate `LICENSE` file if you intend to allow others to reuse, modify, or distribute this project.

---

<p align="center">
  <i>Turning student performance data into meaningful statistical insights.</i>
</p>
