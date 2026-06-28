# Part 3: Regression-Based Business Insights & Model Interpretation

## Business Problem Summary

This project analyzes the factors associated with monthly sales across retail stores using regression analysis. The objective is to identify which operational and business variables have the strongest relationship with sales and provide evidence-based recommendations for business leadership.



## Dataset Description

The dataset contains monthly retail store performance data, including operational, marketing, customer, and store characteristics.

### Dependent Variable

- Monthly Sales

### Independent Variables

- Marketing Spend
- Footfall
- Inventory Availability (%)
- Customer Rating
- Average Discount (%)
- Store Type (Dummy Variables)



## Regression Approach

Three regression models were developed:

1. Simple Regression using Marketing Spend
2. Simple Regression using Footfall
3. Multiple Regression using Marketing Spend, Footfall, Inventory Availability, and Store Type dummy variables

The models were evaluated using:

- R²
- Adjusted R²
- P-values
- Coefficient interpretation
- Residual analysis



## Dummy Variable Approach

Dummy variables were created for the categorical variable **Store Type**.

Reference category:

**Mall**

Dummy variables created:

- Store_Airport
- Store_HighStreet
- Store_Residential

The reference category was excluded to avoid the dummy variable trap.



## Model Comparison Summary

| Model | R² |
|------|------|
| Simple Regression (Marketing Spend) | 0.1672 |
| Simple Regression (Footfall) | 0.7363 |
| Multiple Regression | 0.8199 |

The multiple regression model achieved the highest explanatory power and was selected as the final model.



## Final Model Selected

The multiple regression model was selected because:

- It explained approximately 82% of the variation in monthly sales.
- It included multiple business drivers.
- It provided the strongest business insights for decision-making.



## Business Recommendation

The analysis suggests that leadership should prioritize:

- Increasing customer footfall
- Maintaining high inventory availability
- Continuing strategic marketing investment
- Improving the performance of residential stores

These factors showed the strongest statistical association with monthly sales.



## Assumptions and Limitations

- Regression identifies associations, not causation.
- Some business factors were not included in the dataset.
- External events and market conditions may also influence sales.
- Prediction errors remain for some stores, as shown by the residual analysis.



## Screenshots Included

- simple_regression_output.png
- multiple_regression_output.png
- residuals_preview.png
- model_comparison_preview.png



## Repository Structure


part3_regression_insights/
├── data/
├── analysis/
├── outputs/
├── screenshots/
└── README.md




## Conclusion

The multiple regression model provided the strongest explanation of monthly sales performance and can support evidence-based retail business decisions. The findings highlight the importance of customer footfall, marketing investment, and inventory availability while recognizing the limitations of regression analysis.