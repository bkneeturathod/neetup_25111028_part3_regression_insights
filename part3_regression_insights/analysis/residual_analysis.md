 Residual Analysis

## Overview

Residual analysis was performed using the final multiple regression model to evaluate how accurately the model predicted monthly sales for each store.

Residuals were calculated as:

**Residual = Actual Monthly Sales − Predicted Monthly Sales**

A positive residual indicates that the model under-predicted sales, while a negative residual indicates that the model over-predicted sales.



## Largest Positive Residuals

| Observation | Store ID | Actual Sales | Predicted Sales | Residual |
|-------------|----------|-------------:|----------------:|----------:|
| 291 | STR-1073 | 813316.71 | 707767.97 | 105548.74 |
| 118 | STR-1030 | 820519.04 | 715770.95 | 104748.09 |
| 112 | STR-1028 | 713611.16 | 614751.11 | 98860.05 |
| 125 | STR-1032 | 914544.17 | 815726.57 | 98817.60 |
| 200 | STR-1050 | 735786.64 | 642285.15 | 93501.49 |

### Interpretation

These stores achieved higher sales than predicted by the regression model. This suggests that additional factors not included in the model, such as local promotions, customer loyalty, store management, or seasonal demand, may have positively influenced sales.

The model under-predicted the performance of these stores.



## Largest Negative Residuals

| Observation | Store ID | Actual Sales | Predicted Sales | Residual |
|-------------|----------|-------------:|----------------:|----------:|
| 67 | STR-1017 | 685379.08 | 844194.64 | -158815.56 |
| 90 | STR-1023 | 627171.90 | 749860.67 | -122688.77 |
| 45 | STR-1012 | 595467.60 | 713439.74 | -117972.14 |
| 26 | STR-1007 | 800451.94 | 902543.28 | -102091.34 |
| 33 | STR-1009 | 641865.03 | 743585.50 | -101720.47 |

### Interpretation

These stores generated lower sales than predicted by the model. Possible reasons include operational challenges, stronger local competition, temporary disruptions, staffing issues, or other external factors not captured in the available dataset.

The model over-predicted the performance of these stores.



## Overall Assessment

The final multiple regression model achieved an R² value of approximately **0.82**, indicating strong predictive performance. However, the residual analysis demonstrates that prediction errors still exist for certain stores.

The model performs well overall but cannot capture every business factor influencing sales. Local market conditions, customer preferences, competitive activity, and seasonal effects may explain the remaining variation.

Overall, the residuals indicate that the model is suitable for business decision-making while acknowledging that regression identifies statistical associations rather than perfect predictions.