# Student Performance Data Analysis

## 1. Project Overview

Student Performance Data Analysis is a Python-based data analysis project that studies students' academic performance across different subjects, cities, attendance levels, and study hours.

The project uses data analysis, statistical methods, and data visualization techniques to identify academic performance patterns, compare subject-wise and city-wise results, and understand the relationship between study hours, attendance, and academic performance.

The project was completed as part of the **InternsElite Python Training Program – November 2026 Batch**.

## 2. Problem Statement

Understanding student academic performance is important for identifying learning patterns and areas that require improvement.

However, analyzing student marks, attendance, and study hours manually can be time-consuming. This project uses Python libraries to organize, clean, analyze, and visualize student data to generate meaningful insights.

## 3. Project Objectives

- Analyze students' academic performance across Mathematics, Science, and English.
- Clean missing values and remove duplicate records.
- Calculate total marks and average marks.
- Compare academic performance across different cities.
- Identify the top-performing students.
- Perform statistical analysis using mean, median, mode, range, and standard deviation.
- Study correlations between study hours, attendance, and average marks.
- Create visualizations to present important findings.
- Identify students who may require academic support based on the project's screening criteria.

## 4. Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |

## 5. Dataset Description

The project uses a student performance dataset containing **100 student records**.

The dataset includes the following original columns:

| Column | Description |
|---|---|
| Name | Student name |
| Age | Student age |
| City | Student's city |
| Mathematics | Mathematics marks |
| Science | Science marks |
| English | English marks |
| Attendance | Attendance percentage |
| Study Hours | Daily study hours |

The dataset contains students from five cities:

- Mumbai
- Pune
- Bengaluru
- Delhi
- Hyderabad

Additional columns such as Total Marks and Average Marks were created during analysis.

The dataset was prepared for this project and includes intentionally introduced missing values and a duplicate record to demonstrate data-cleaning techniques.

## 6. Project Structure

```text
Student_Performance_Data_Analysis/
│
├── dataset/
│   ├── student_performance.csv
│   ├── cleaned_student_performance.csv
│   └── final_student_performance.csv
│
├── notebooks/
│   └── Student_Performance_Analysis.ipynb
│
├── visualizations/
│   ├── bar_chart.png
│   ├── line_chart.png
│   ├── pie_chart.png
│   ├── histogram_5_bins.png
│   ├── histogram_10_bins.png
│   ├── histogram_15_bins.png
│   ├── scatter_plot.png
│   ├── box_plot.png
│   ├── count_plot.png
│   └── correlation_heatmap.png
│
├── reports/
│   └── Student_Performance_Data_Analysis_Final_Report.pdf
│
├── src/
│
├── README.md
└── requirements.txt
```

## 7. Installation and Execution Instructions

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### Step 2: Navigate to the Project Folder

```bash
cd Student_Performance_Data_Analysis
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Open the Notebook

Open the notebook using Jupyter Notebook:

```bash
jupyter notebook
```

Alternatively, upload `Student_Performance_Analysis.ipynb` to Google Colab.

### Step 5: Execute the Analysis

Run the notebook cells sequentially to perform:

1. Dataset loading and exploration.
2. Data cleaning and preprocessing.
3. Data manipulation and filtering.
4. Statistical analysis.
5. Data visualization.
6. Correlation analysis.
7. Findings and conclusions.

## 8. Data Cleaning and Preprocessing

The following data-cleaning operations were performed:

- Identified missing numerical values.
- Filled missing values using median values.
- Detected and removed duplicate records.
- Corrected numerical data types.
- Verified the cleaned dataset.

After cleaning, the dataset contained:

- 100 student records.
- 8 original columns.
- 0 missing values.
- 0 duplicate records.

## 9. Data Analysis and Visualization

The project includes the following visualizations:

### Matplotlib Visualizations

1. Bar Chart – Subject-wise performance comparison.
2. Line Chart – Comparison of subject averages.
3. Pie Chart – Distribution of student performance.
4. Histogram with 5 Bins – Marks distribution.
5. Histogram with 10 Bins – Marks distribution.
6. Histogram with 15 Bins – Marks distribution.

### Seaborn Visualizations

7. Scatter Plot – Study hours versus average marks.
8. Box Plot – Distribution of student marks.
9. Count Plot – Student distribution across categories.
10. Correlation Heatmap – Relationships between numerical variables.

All generated charts are available in the `visualizations/` folder.

## 10. Statistical Analysis

The project uses the following statistical measures:

- Mean
- Median
- Mode
- Range
- Standard Deviation

These measures help understand the distribution, central tendency, and variation in students' academic performance.

## 11. Correlation Analysis

The following correlations were observed:

| Variables | Correlation | Interpretation |
|---|---:|---|
| Study Hours vs Average Marks | +0.759 | Strong positive correlation |
| Attendance vs Average Marks | +0.376 | Moderate positive correlation |
| Study Hours vs Attendance | -0.046 | Very weak negative correlation |

The analysis indicates that students who study for more hours tend to have higher average marks in this dataset.

Correlation indicates association and does not establish causation.

## 12. Key Findings

1. The overall average marks of students are approximately **74.32**.
2. Pune has the highest city-wise average marks at approximately **76.24**.
3. English is the best-performing subject, with an average of approximately **74.50**.
4. Mathematics has the lowest subject average at approximately **74.20**.
5. Study hours and average marks show a strong positive correlation of **0.759**.
6. Attendance and average marks show a moderate positive correlation of **0.376**.
7. A total of **59 students** were flagged for academic support because their attendance was below 75%.

The academic support flag is a project-defined screening criterion, not an official academic standard.

## 13. Conclusion

This project demonstrates how Python can be used to analyze student academic performance through data cleaning, manipulation, statistical analysis, and visualization.

The analysis identifies differences in subject-wise and city-wise performance and highlights relationships between study hours, attendance, and average marks.

The results provide useful insights into the dataset and demonstrate the importance of data analysis in understanding academic performance.

## 14. Project Deliverables

- Student performance dataset in CSV format.
- Jupyter Notebook containing the complete analysis.
- Ten generated visualizations.
- Statistical analysis results.
- Final project report in PDF format.
- Project documentation.

---

**Project:** Student Performance Data Analysis  
**Training Organization:** InternsElite  
**Training Batch:** November 2026  
**Student:** Mahammadkaif Mulla  
**Program Roll Number:** AIML-A6/NOV-12442  
**Branch:** Artificial Intelligence Engineering  
**Semester:** 5th Semester  
**College:** KLE Technological University's Dr. M. S. Sheshagiri Campus, Belagavi, Karnataka.