VIDEO GAME SALES: EXPLORATORY DATA ANALYSIS

1. Project Overview
This project explores video gmaes sales across different geographical regions, identifying patterns, trends and variations in sales performance in the regions included. It also investigates publishers and the characteristics of games associated with high global sales.

The analyses uses Python and its data analysis and visualisation libraries to explore the dataset, identify interesting and unusual observations and further investigate them to come up with conclusions, increase insight or highlight directions for further analysis. 


2. Dataset
The dataset is the Video Game Sales dataset obtained from Kaggle.
https://www.kaggle.com/datasets/gregorut/videogamesales




3. Research Objectives
The project focuses on two main objectives:

- The conduction of an exploratory data analysis of video game sales between 1984 to 2016 across the specified geographical regions, identifying patterns, distributions and variations in regional sales performance.
- To identify publishers with the strongest representation among global sales outliers and investigate the characteristics of their high-performing games, particularly in relation to genre, platform and release year.


4. Tools and Methods:
   Libraries used include:
   Pandas, Numpy, Matplotlib, Seaborn

   Analytical methods included:
   Data inspection and cleaning
   Descriptive statistics, including mean, median and interquartile range
   Frequency distributions and categorical comparisons
   Outlier identificatio using the IQR method
   Correlation analyses
   Univariate and bivariate analyses and visualisations


5. Key Findings
North America recorded the highest average regional sales at 260,000 copies followed by Europe at 150,000, Japan at 80000 and other regions at 50,000. Mean sales were higher than median sales across all geographical categories, indicating that relatively high-selling games influenced the averages.

Electronic Arts recorded the highest number of game releases however, Nintendo had the highest proportion of games classified as global sales outliers among the publsihers examined at approximately 46%

Further investigation of Nintendo's games explored differences across genres and platforms, as well as the relationship between release year and global sales. The correlation between release year and global sales was approximately -0.10, indicating a very weak negative linear association.

6. Limitations

Several limitations were identified during the analysis
The dataset contains 271 records with missing release year information.
There are 58 missing publisher values and an additional 203 records labelled "Unknown".
Publisher names may contain inconsistencies arising from aliases, name changes, mergers and acquisitions.
The period over which the recorded sales were accumulated is not explicitly specified.
Geographical categories have different scopes, as North America and Europe represent continental markets while Japan represents a single country.
The Rest of the World category combines multiple markets, limiting country-specific comparisons.
The dataset's sales threshold means it may not represent all video games released during the specified period.

7. Conclusion

This project demonstrates how exploratory data analysis can be used to identify patterns in video game sales, compare geographical markets and investigate characteristics associated with high-selling games.
The findings also highlight the importance of considering data quality, geographical scope and dataset limitations when interpreting analytical results.
Further investigation using more detailed geographical data, verified publisher information and a clearly defined sales measurement period could provide a deeper understanding of video game sales performance.