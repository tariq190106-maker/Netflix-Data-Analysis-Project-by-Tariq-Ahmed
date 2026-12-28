# Netflix Data Analysis Project by Tariq Ahmed

Exploratory analysis of the Netflix Movies and TV Shows catalogue (titles up to 2021) using **Pandas** and **Matplotlib**.

## Dataset
`netflix_titles.csv`: 8,807 titles, 12 columns. Source: [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) by Shivam Bansal (Kaggle). After dropping rows with missing key fields, 7,970 titles are analysed.

## Analysis
- Movies vs TV Shows (bar chart)
- Content rating distribution (pie chart)
- Movie duration (histogram)
- Titles by release year (scatter plot)
- Top 10 countries (horizontal bar chart)
- Movies vs TV Shows by release year (line subplots)

## Key findings (cleaned data)
- 5,687 movies and 2,283 TV shows
- TV-MA (2,931) and TV-14 (1,930) are the most common ratings
- Median movie length is 99 minutes
- United States (2,815), India (972) and United Kingdom (419) lead; titles with several countries are counted as a separate combination
- 2018 is the most common release year (1,038 titles)

## Run it
```bash
pip install -r requirements.txt
jupyter notebook Netflix_Data_Analysis_Project_by_Tariq_Ahmed.ipynb
```

## Author
Tariq Ahmed

## License
Code is released under the MIT License (see `LICENSE`). The dataset keeps its own terms from the source.
