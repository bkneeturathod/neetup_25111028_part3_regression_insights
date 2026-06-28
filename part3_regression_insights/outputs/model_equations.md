# Model Equations

## 1. Simple Regression Model 1: Marketing Spend

### Regression Equation

**Monthly Sales = 560777.35 + (2.1296 × Marketing Spend)**

### Interpretation

* Intercept (560777.35): Estimated monthly sales when marketing spend is zero.
* Marketing Spend Coefficient (2.1296): Every additional ₹1 spent on marketing is associated with approximately ₹2.13 higher monthly sales.
* The relationship is positive and statistically significant (p < 0.001).
* R² = 0.1672, indicating that marketing spend alone explains approximately 16.7% of the variation in monthly sales.



## 2. Simple Regression Model 2: Footfall

### Regression Equation

**Monthly Sales = 446410.58 + (35.6780 × Footfall)**

### Interpretation

* Intercept (446410.58): Estimated monthly sales when footfall is zero.
* Footfall Coefficient (35.6780): Every additional customer is associated with approximately ₹35.68 higher monthly sales.
* The relationship is positive and highly significant (p < 0.001).
* R² = 0.7363, meaning footfall explains approximately 73.6% of the variation in monthly sales.



## 3. Multiple Regression Model

### Regression Equation

Monthly Sales = Intercept

* (1.1767 × Marketing Spend)
* (33.6836 × Footfall)
* (3062.93 × Inventory Availability %)
* (11306.63 × Store_Airport)
  − (11651.28 × Store_HighStreet)
  − (28347.95 × Store_Residential)

### Interpretation of Coefficients

* Marketing Spend: Higher marketing investment is associated with higher monthly sales.
* Footfall: The strongest predictor of monthly sales. Higher customer visits are associated with increased sales.
* Inventory Availability: Better product availability is associated with higher sales.
* Store Airport: Positive coefficient but not statistically significant.
* Store High Street: Slightly lower sales than the reference category, but not statistically significant.
* Store Residential: Significantly lower monthly sales than the reference category.



## Dummy Variable Approach

Dummy variables were created for the categorical variable **Store Type**.

Reference category:

**Mall**

Created dummy variables:

* Store_Airport
* Store_HighStreet
* Store_Residential

The Mall category was excluded to avoid the dummy variable trap (perfect multicollinearity).



## Final Model Selected

The Multiple Regression model was selected because:

* It achieved the highest R² (0.8199).
* It incorporates multiple operational and marketing factors.
* It provides the strongest explanatory power for monthly sales.
* It offers the most useful insights for business decision-making.
