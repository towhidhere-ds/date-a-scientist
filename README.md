# OKCupid Date-A-Scientist Project

## Overview

This project analyzes user data from the online dating platform **OkCupid** to explore whether machine learning can predict users’ astrological signs based on their profile information. Dating apps like OkCupid rely heavily on data science to suggest matches and improve user interactions. By examining user profiles, this project aims to understand patterns in the data and evaluate the feasibility of predicting zodiac signs.

## Objective

* Define the problem: Can a machine learning model predict a user’s astrological sign using their OkCupid profile features?
* Prepare and clean the data for analysis.
* Explore key patterns and trends in the dataset.
* Build and evaluate machine learning models to attempt prediction.

## Data Source

* **File:** `profiles.csv` (provided by Codecademy)
* **Content:** User profile attributes such as age, lifestyle choices, education, personal preferences, and more.

## Methods

1. **Data Preparation**

   * Cleaned and preprocessed user profiles.
   * Handled missing values and encoded categorical features.

2. **Exploratory Data Analysis (EDA)**

   * Identified trends and patterns across user features.
   * Visualized distributions of key attributes.

3. **Modeling**

   * Implemented machine learning models (e.g., k-Nearest Neighbors).
   * Evaluated performance using a **confusion matrix**.

4. **Evaluation**

   * Compared predicted signs against true signs to assess accuracy.
   * Observed that certain signs (Cancer, Gemini, Leo, Virgo) were predicted more frequently, but accuracy remained low.

## Key Findings

* The models tested performed no better than random guessing.
* Astrological signs appear largely independent of observable profile features such as lifestyle choices, education, or personal preferences.
* While some patterns were identified, they were insufficient for reliable predictions.
* Predicting zodiac signs from OkCupid profile data is unlikely to provide meaningful value for the matching process.

## Conclusion

Machine learning models were unable to reliably predict users’ astrological signs using the available profile features. This suggests that zodiac signs are not strongly reflected in observable user data. Although more data or advanced techniques may improve performance, current results indicate that this is not a practical application of predictive modeling for OkCupid profiles.

## Next Steps

* Reassess whether predicting astrological signs is feasible with profile data alone.
* Explore additional types of data, such as essay responses or behavioral patterns, to improve predictive power.
* Experiment with different models and hyperparameter tuning to confirm limitations are due to the problem itself, not modeling choices.

## Tools & Libraries

* Python
* Pandas, NumPy (data handling)
* Matplotlib, Seaborn (visualizations)
* scikit-learn (machine learning)
