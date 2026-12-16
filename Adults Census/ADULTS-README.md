# Adult Census Income – Exploratory Data Analysis

## Project Overview

This project explores the Adult Census Income dataset through exploratory data analysis (EDA), with the aim of identifying patterns and relationships between demographic characteristics, educational attainment, occupation, working hours and income.

The analysis focuses on understanding how different characteristics are distributed across the dataset, investigating associations between variables, and considering how demographic and socioeconomic factors may relate to income. It also examines the importance of responsible data interpretation, particularly when analysing sensitive demographic information and groups with limited representation.

## Dataset

The project uses the Adult Census Income dataset, which contains demographic and employment-related information collected from the 1994 US Census.
https://www.kaggle.com/datasets/uciml/adult-census-income

The original dataset contains **32,561 records and 15 attributes**, including:

- **Demographic variables:** Age, sex, race, marital status and native country.
- **Educational variables:** Education and education-num.
- **Employment variables:** Work class, occupation and hours worked per week.
- **Financial variables:** Capital gain, capital loss and income.
- **Sampling information:** Final weight (fnlwgt).

The target income variable is divided into two categories: `<=50K` and `>50K`.

The dataset also contains categorical missing-value placeholders (`?`), which were considered during data cleaning and interpretation.

## Project Objectives

The analysis was structured around the following objectives:

1. Examine the distribution and characteristics of numerical and categorical variables.
2. Identify unusual values, outliers and potential data-quality concerns.
3. Investigate relationships between demographic, educational and occupational characteristics and income.
4. Explore the representation of different countries and geographical regions across the dataset.
5. Apply correlation analysis to investigate linear relationships between selected numerical variables.
6. Reflect on fairness, privacy, accountability and responsible data use.

## Analysis and Methodology

### 1. Data Inspection and Cleaning

Initial data inspection involved examining the structure, data types, missing values, descriptive statistics and duplicate records.

Categorical missing-value placeholders were identified, and the dataset was reviewed for duplicate observations. The `fnlwgt` variable was also examined to understand its role in the analysis.

The final sampling weight estimates how many people in the wider population each record represents. It was therefore used in selected analyses to explore weighted population distributions rather than relying exclusively on raw sample frequencies.

### 2. Univariate Exploratory Data Analysis

Descriptive statistics and visualisations were used to investigate the distributions of key numerical variables, including:

- Age
- Final weight (`fnlwgt`)
- Education level (`education-num`)
- Hours worked per week
- Capital gain
- Capital loss

Histograms and boxplots were used to examine distributions, spread and potential outliers. The interquartile range (IQR) method was applied to identify statistically unusual observations.

Categorical variables were explored using frequency distributions and bar charts.

**Key observations:**

- Age displayed a relatively mild right-skewed distribution, with a greater concentration of observations between approximately 17 and 50 years.
- Hours worked per week showed a concentration around the standard working week, with observations above 52.5 hours identified as statistical outliers using the IQR method.
- Capital gain and capital loss were heavily right-skewed, with a substantial proportion of records containing zero values.
- The large number of zero values in capital gain resulted in positive values being flagged as outliers by the IQR method. This demonstrated that statistical outliers are not necessarily invalid or unrealistic observations.
- A smaller group of 159 records had capital gains exceeding 60,000. These observations were recorded at the dataset's top-coded value of 99,999.

The analysis also highlighted the importance of distinguishing between unusual observations and data errors.

### 3. Bivariate Analysis and Research Question

The central research question explored was:

**What associations exist between educational attainment, occupation and income, and how does gender representation vary across these categories?**

The analysis investigated the following relationships:

- Educational attainment and income.
- Educational attainment and sex.
- Occupation and income.
- Occupation and sex.

Percentage distributions and cross-tabulations were used to examine how income categories and gender representation varied across educational and occupational groups.

The analysis aimed to identify educational and occupational categories with higher proportions of individuals earning above $50K, before examining gender representation within these categories.

This approach helped distinguish between the proportion of individuals earning above $50K within a category and the gender composition of that category.

Additional categorical analysis was used to investigate the occupations represented among individuals with particularly high capital gains. Professional specialty occupations had the highest frequency, followed by executive-managerial and sales occupations. However, raw frequencies alone cannot establish which occupations have the highest likelihood of recording such gains.

### 4. Weighted Population Analysis

The `fnlwgt` variable was explored to examine how the sample distribution compared with weighted population estimates.

Weighted percentages were calculated for selected demographic and occupational categories, including race and occupation.

This provided an additional perspective on representation beyond the number of records in each category.

The analysis highlighted that sampling weights do not increase the actual number of observations available for a subgroup. Consequently, very small groups can still produce unstable estimates, even when weights are applied.

For example, the Armed-Forces occupational category contained very few observations, while private-house-service occupations also represented a relatively small proportion of the weighted population estimate. Findings involving these groups therefore require caution.

### 5. Geographical Analysis

The original dataset was merged with an additional country-to-region lookup table using `native-country` as the common variable.

A new region variable was introduced to allow geographical analysis at a broader level.

Cross-tabulations were used to explore the distribution of occupations across geographical regions.

The analysis used row-normalised percentages to examine the occupational composition within each region. This allowed comparisons of occupational distributions across regions rather than simply comparing the number of records in each region.

### 6. Correlation Analysis

Correlation analysis was selected as the advanced EDA approach instead of clustering.

A Pearson correlation matrix and heatmap were created to investigate linear relationships between selected numerical variables, including:

- Age
- Hours worked per week
- Education level
- Capital gain
- Capital loss

The initial correlation results showed generally weak linear relationships between the numerical variables examined. For example, some of the strongest positive correlations were approximately 0.08, while the relationship between capital gain and capital loss was approximately -0.03.

These results suggest that the selected variables do not exhibit strong linear associations in the overall dataset.

The analysis also considered the possibility that relationships may differ across occupational groups. Grouped correlation matrices were explored as an extension, although correlations within very small occupational categories must be interpreted particularly cautiously.

## Ethical Considerations and Responsible Data Use

The final stage of the assignment considered the ethical implications of analysing demographic and socioeconomic information.

Variables such as race, sex, age and native country can be sensitive because they relate to personal characteristics that may be used to discriminate against individuals or groups. Income, occupation, education and marital status also reveal aspects of a person's socioeconomic circumstances and personal life.

The analysis considered several ethical concerns:

- **Fairness:** Differences in demographic and occupational representation may influence the reliability of findings. Small occupational groups create a risk of representation bias and require cautious interpretation.
- **Accountability:** Visualisations can mislead stakeholders if percentages, denominators, sampling weights or subgroup sizes are not clearly explained.
- **Interpretability:** Analytical methods, data-cleaning decisions and limitations must be transparent so that findings can be understood and evaluated.
- **Responsibility:** Misuse of demographic and income patterns could contribute to discriminatory profiling or unfair decisions in areas such as recruitment, financial services and employment.

Privacy-preserving techniques, including anonymisation and noise addition, were considered as potential ways to reduce disclosure risks when handling or sharing sensitive data.

## Key Limitations

Several limitations were identified throughout the analysis:

- The dataset represents a particular population and period (1994), so findings should not be assumed to reflect present-day income or employment patterns.
- Missing-value placeholders and incomplete records may affect some analyses.
- The use of sampling weights provides population estimates but does not eliminate uncertainty, particularly for small subgroups.
- Some occupational categories contain very few observations, limiting the reliability of comparisons involving those groups.
- The IQR method can flag legitimate observations as outliers, particularly in highly skewed distributions with many zero values.
- Pearson correlation measures linear relationships and does not establish causation or capture every possible nonlinear relationship.
- Descriptive comparisons cannot establish why income or representation differs between demographic and occupational groups.
- The dataset's variables and categories may not capture all the factors that influence income, employment and educational outcomes.

## Tools and Technologies

- **Python** – Data analysis and manipulation.
- **Pandas** – Data cleaning, grouping, aggregation and cross-tabulation.
- **NumPy** – Numerical operations and derived variables.
- **Matplotlib** – Data visualisation.
- **Seaborn** – Statistical visualisation, including correlation heatmaps.
- **Jupyter Notebook** – Interactive analysis and documentation.

## Conclusion

This project demonstrates the use of exploratory data analysis to investigate demographic, educational, occupational and income-related patterns within a census dataset.

The analysis combined descriptive statistics, visualisations, cross-tabulations, sampling weights, geographical grouping and correlation analysis to develop a broader understanding of the relationships present in the data.

An important outcome was recognising that analytical results must be interpreted in context. Differences in percentages, unusual observations and correlations can provide useful investigative insights, but they do not independently establish causation, discrimination or the reasons behind observed patterns.

The project therefore emphasises not only the technical process of analysing data, but also the importance of critical interpretation, transparency and responsible data use.