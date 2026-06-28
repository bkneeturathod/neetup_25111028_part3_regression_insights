# Model Comparison

## Overview

Three regression models were developed to identify the factors associated with monthly sales. Two simple linear regression models evaluated the individual effect of marketing spend and footfall, while a multiple regression model combined multiple business variables to improve explanatory power.



## Model Comparison

| Model               | Dependent Variable | Independent Variable(s)                                               | R²     | Significant Variables                                                | Business Usefulness                                                                      | Limitations                                                                                                        |
| ------------------- | ------------------ | --------------------------------------------------------------------- | ------ | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Simple Regression 1 | Monthly Sales      | Marketing Spend                                                       | 0.1672 | Marketing Spend                                                      | Demonstrates that increased marketing investment is associated with higher sales.        | Explains only a small proportion of sales variation.                                                               |
| Simple Regression 2 | Monthly Sales      | Footfall                                                              | 0.7363 | Footfall                                                             | Strong predictor of monthly sales and useful for estimating store performance.           | Does not consider operational or store-specific factors.                                                           |
| Multiple Regression | Monthly Sales      | Marketing Spend, Footfall, Inventory Availability, Store Type Dummies | 0.8199 | Marketing Spend, Footfall, Inventory Availability, Store Residential | Provides the strongest business insights by considering multiple factors simultaneously. | Some dummy variables are not statistically significant, and regression measures association rather than causation. |



## Interpretation

The multiple regression model achieved the highest R² value (0.8199), explaining approximately 82% of the variation in monthly sales. This represents a substantial improvement over both simple regression models.

Footfall emerged as the strongest predictor of monthly sales, while marketing spend and inventory availability also showed statistically significant positive relationships. The Residential store dummy variable indicated significantly lower sales compared to the reference category (Mall), whereas the Airport and High Street store types were not statistically significant.



## Final Model Selection

The multiple regression model was selected as the final model because it:

* Achieved the highest explanatory power (R² = 0.8199).
* Incorporated multiple operational and marketing factors.
* Produced meaningful business insights for decision-making.
* Better reflected the complexity of real-world retail performance than the simple regression models.

Although the multiple regression model performed well, it does not capture every factor affecting sales. External influences such as local competition, economic conditions, customer preferences, and seasonal events were not included in the dataset and may also contribute to store performance.
