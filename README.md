# SECOM Semiconductor Yield Prediction

Predicting wafer pass/fail from fab sensor data, with a focus on rare failures and explainability.

## Data
UCI SECOM dataset: real semiconductor manufacturing data. 1,567 wafers, 590 anonymized sensors,
104 failures (about 7%, imbalance of about 14:1).

## What I did
1. **SQL**: Loaded the data into SQLite and used SQL to analyze pass/fail counts and monthly fail rates.
2. **Cleaning**: Reduced 590 sensors to 446 by removing sensors that were over 50% missing (28)
   or constant (116), and filling remaining gaps with median values.
   Missing values appeared in groups with identical rates, suggesting sensors from the same
   tool or step go offline together.
3. **Modeling**: Logistic regression with class weighting for the rare failures.
4. **Validation**: 10-fold stratified cross-validation, because a single split with only 26 test
   failures gave a misleadingly optimistic result.
5. **Explainability**: Identified the sensors most linked to failure.

## Results
| Version | Method | Testing | Balanced error |
|---|---|---|---|
| V1 | All 446 sensors | Single split | 46.5% |
| V2 | Top-40 sensor selection | Single split | 27.0% (optimistic) |
| V2 | Top-40 sensor selection | 10-fold CV | **32.5% ± 8.0** |

Plain accuracy was misleading (83% while catching only 19% of failures), so I report
balanced error and failure recall. V2 performs on par with the UCI published baseline (about 33.5%).

## Key finding
The strongest failure signals came from **pairs of highly correlated sensors with opposite weights**
(sensors 434/436, correlation 0.99; sensors 64/65, correlation 0.84). This suggests failures relate
to a **mismatch between two related measurements**, not a single sensor value.
In a real fab, I would confirm this with process engineers.

## Other observations
- The monthly fail rate shifted strongly over time: 22.2% in July (only 63 wafers),
  9.2% in August, 2.9% in September and 6.1% in October. In a fab, a shift like this
  would prompt a check of process or tool changes in that period.

## Lessons
- With rare failures, single-split results can mislead. Always cross-validate.
- Removing noisy sensors mattered more than model complexity.
- Correlated sensors make individual weights unstable, so they should be interpreted as
  pairs or groups, not as single causes.

## Tools
Python, pandas, SQL (SQLite), scikit-learn, matplotlib. Built in Google Colab.

## How to run
Open `secom_yield_prediction.ipynb` in Google Colab and choose Runtime → Run all.
The data is downloaded automatically from the UCI repository.
