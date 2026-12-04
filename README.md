# Project Title: Predicting Global Water Stress Using different models

**Research question:**
Can socioeconomic and environmental indicators predict which countries are at high risk of water stress?


## Working Procedure

This project tries to predict how much water stress a country faces: **Low, Medium, or High**. Water stress means how much of a country's available water is being used up. It looks at a few basic facts about each country, such as how wealthy it is and how much fresh water it has, and learns patterns that link those facts to the country's water stress level.

## What we did

1. **Collected the data.** We got each country's "official" water-stress rating from the World Resources Institute, and six facts about each country from the World Bank.
2. **Simplified the ratings.** The original ratings had many levels (like "Low-Medium" and "Extremely High"). We grouped them into three: Low, Medium and High.
3. **Cleaned the data.** We removed countries with no rating and filled small gaps in the data with typical (median) values.
4. **Explored the data.** We made charts to see how the facts relate to each other and to water stress.
5. **Trained several models.** We used six standard machine-learning methods plus a "dumb" baseline that always guesses the most common answer, to check whether the models actually learn anything.
6. **Tested them fairly.** We kept 20% of the countries hidden during training and used them only for testing. We also used cross-validation (repeatedly splitting the training data) to get a more reliable comparison.
7. **Picked the best model and checked its mistakes.** We also looked at which facts mattered most.
8. **Added a country lookup.** You can type a country's name and see its real rating, the model's prediction and its key figures.

## What we used

**Data**
- [WRI Aqueduct 4.0](https://www.wri.org/data/aqueduct-40-country-rankings): the water-stress rating for each country (the answer the model tries to predict)
- [World Bank Indicators](https://data.worldbank.org/): the six facts used to make predictions:
  - GDP per capita (income per person)
  - Population growth
  - Share of people living in cities
  - Fresh water available per person
  - Share of water used for farming
  - Share of water used for industry

**Tools**
- Python, in a Jupyter Notebook
- pandas and numpy for handling data
- matplotlib and seaborn for charts
- scikit-learn for the machine-learning models

**Models tried:** Logistic Regression, K-Nearest Neighbors, Decision Tree, Random Forest, Naive Bayes, Support Vector Machine

## Limitations

- **Small dataset.** There are only about 160 countries, so the results can change quite a bit depending on which countries land in the test group.
- **Only six facts.** Water stress depends on many other things (climate, rainfall, infrastructure, policy) that are not included.
- **Data from different years.** For each country we used its most recent value from 2010-2019, so the years are not all the same. The ratings also come from a separate source, so the two may not line up perfectly.
- **Simplified categories.** Merging the original levels into three groups makes the problem easier but loses detail.
- **Patterns, not causes.** The model finds links between the facts and water stress, but this does not prove that one *causes* the other.
- **Country-level only.** A whole country gets a single rating, which hides differences between regions within it.

## How to run

1. Install the libraries: `pip install numpy pandas matplotlib seaborn requests scikit-learn openpyxl jupyter`
2. Open `Water_Stress_Prediction_CSE303.ipynb` in Jupyter and run all cells.
3. You need internet the first time to download the data. After that it uses a saved copy.
4. If the WRI download fails, download the file manually and set `WRI_LOCAL_FILE` in the first settings cell.
