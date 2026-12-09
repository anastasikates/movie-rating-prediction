# IMDb Rating Prediction
Academic team project: exploratory analysis and regression modelling of IMDb ratings using 5,043 original movie records.

## Methods and original results
Python, pandas, NumPy, matplotlib, seaborn, scikit-learn, statsmodels. Missing values, correlation analysis, feature engineering, train/test split, five-fold cross-validation, Ridge/Lasso tuning, Random Forest and Gradient Boosting.

| Model | Test R² | RMSE | MAE |
| --- | ---: | ---: | ---: |
| Gradient Boosting | 0.6140 | 0.6775 | 0.4831 |
| Random Forest | 0.6008 | 0.6889 | 0.4966 |
| Lasso | 0.4738 | 0.7910 | 0.5776 |
| Ridge | 0.4736 | 0.7911 | 0.5777 |
| Linear regression | 0.4732 | 0.7914 | 0.5779 |

These are saved outputs of the original notebook, not a new evaluation. The notebook retrieves the [source CSV](https://raw.githubusercontent.com/dphi-official/Datasets/master/movie_metadata.csv) if absent. Check the dataset's terms before redistributing it.

## Run
Install dependencies with `pip install -r requirements.txt`, open `predicting_movie_success.ipynb` and run cells in order. Network access or a local copy of `movie_metadata.csv` is required. The original notebook has not been rerun for this portfolio package.

## Limitations
This is not a pre-release forecast: vote counts, reviews and gross revenue are post-release features. Imputation before splitting and scaling before cross-validation may cause leakage; a future version should fit preprocessing inside each training fold using a pipeline. Duplicate film records should be checked and grouped when splitting. R² measures explained variance, not the percentage of correct predictions. Original notebook preserved unchanged.

## Project Presentation

[View the full project presentation](project_presentation.pdf)
