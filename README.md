# 📊 Netflix Data Analysis Project | Tariq Ahmed

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-Netflix-red)
![License](https://img.shields.io/badge/License-MIT-green)

[![GitDiagram](https://img.shields.io/badge/GitDiagram-Architecture%20View-blueviolet?logo=github)](https://gitdiagram.com/tariq190106-maker/Netflix-Data-Analysis-Project-by-Tariq-Ahmed)
[![Gitingest](https://img.shields.io/badge/Gitingest-AI%20Code%20Context-orange)](https://gitingest.com/tariq190106-maker/Netflix-Data-Analysis-Project-by-Tariq-Ahmed)
[![DeepWiki](https://img.shields.io/badge/DeepWiki-Documentation-blue)](https://deepwiki.com/tariq190106-maker/Netflix-Data-Analysis-Project-by-Tariq-Ahmed)

An exploratory **Netflix Movies and TV Shows Data Analysis** project using Python, Pandas, and Matplotlib. This project explores Netflix's content catalogue through data cleaning, exploratory data analysis (EDA), and visualisation to identify patterns in content distribution, ratings, movie durations, release trends, and country-wise contributions.

## 📌 Overview

This project analyses the Netflix Movies and TV Shows dataset containing information about titles available on the platform up to 2021.

Using Pandas for data manipulation and Matplotlib for visualisation, the analysis examines different aspects of Netflix's catalogue and presents the findings through meaningful charts and statistical summaries.

## 📂 Dataset

- **Dataset:** Netflix Movies and TV Shows
- **File:** `netflix_titles.csv`
- **Source:** [Kaggle – Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Dataset Author:** Shivam Bansal
- **Original Records:** 8,807
- **Columns:** 12
- **Records Analysed:** 7,970 after removing rows with missing key fields.

## 📚 Analysis and Topics Covered

| Category | Concepts and Analysis |
|---|---|
| **Data Cleaning** | Handling missing values and preparing the dataset |
| **Content Distribution** | Movies vs TV Shows |
| **Content Ratings** | Distribution of content ratings |
| **Movie Duration** | Movie runtime distribution |
| **Release Trends** | Number of titles by release year |
| **Country Analysis** | Top 10 countries by title count |
| **Year-wise Comparison** | Movies vs TV Shows by release year |

## 📊 Visualizations

The project uses Matplotlib to explore the dataset through different chart types.

| Visualization | Purpose |
|---|---|
| Bar Chart | Compare Movies and TV Shows |
| Pie Chart | Examine content rating distribution |
| Histogram | Understand movie duration distribution |
| Scatter Plot | Explore titles by release year |
| Horizontal Bar Chart | Display the top 10 countries |
| Line Subplots | Compare Movies and TV Shows across release years |

## 🔍 Key Findings

Based on the cleaned dataset of 7,970 titles:

### Content Distribution

| Content Type | Number of Titles |
|---|---:|
| Movies | 5,687 |
| TV Shows | 2,283 |

Movies account for more than twice the number of TV Shows in the analysed catalogue.

### Content Ratings

| Rating | Number of Titles |
|---|---:|
| TV-MA | 2,931 |
| TV-14 | 1,930 |

TV-MA and TV-14 are the two most common content ratings.

### Movie Duration

- **Median movie duration:** 99 minutes.

### Top Countries

| Country | Number of Titles |
|---|---:|
| United States | 2,815 |
| India | 972 |
| United Kingdom | 419 |

### Release Trends

- **2018** is the most common release year, with 1,038 titles.

*Note: In the country analysis, titles associated with multiple countries are counted under their respective country combinations.*

## 🛠️ Technologies Used

- **Python 3** – Programming language
- **Pandas** – Data cleaning, manipulation, and analysis
- **Matplotlib** – Data visualisation
- **Jupyter Notebook** – Interactive development environment

## 📂 Project Structure

```text
Netflix-Data-Analysis-Project-by-Tariq-Ahmed/
│
├── images/
├── Netflix_Data_Analysis_Project_by_Tariq_Ahmed.ipynb
├── netflix_titles.csv
├── requirements.txt
├── LICENSE
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/tariq190106-maker/Netflix-Data-Analysis-Project-by-Tariq-Ahmed.git
```

### 2. Navigate to the Project Directory

```bash
cd Netflix-Data-Analysis-Project-by-Tariq-Ahmed
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook Netflix_Data_Analysis_Project_by_Tariq_Ahmed.ipynb
```

## 🎯 Learning Objectives

- Understand the fundamentals of Exploratory Data Analysis (EDA).
- Perform data cleaning and handle missing values using Pandas.
- Explore and summarise structured datasets.
- Analyse content distribution and release trends.
- Create different types of data visualisations using Matplotlib.
- Interpret data and communicate findings through visual representations.

## 🔍 Explore This Repository

| Tool | Purpose |
|---|---|
| [GitDiagram](https://gitdiagram.com/tariq190106-maker/Netflix-Data-Analysis-Project-by-Tariq-Ahmed) | Explore repository architecture |
| [Gitingest](https://gitingest.com/tariq190106-maker/Netflix-Data-Analysis-Project-by-Tariq-Ahmed) | Generate an AI-friendly codebase digest |
| [DeepWiki](https://deepwiki.com/tariq190106-maker/Netflix-Data-Analysis-Project-by-Tariq-Ahmed) | Explore AI-generated documentation |

## 👨‍💻 Author

**Tariq Ahmed**

- GitHub: [@tariq190106-maker](https://github.com/tariq190106-maker)

## 📄 License

The code in this repository is licensed under the [MIT License](LICENSE).

The dataset retains its original source attribution and applicable terms of use from Kaggle.

---

### Learning. Building. Documenting.
