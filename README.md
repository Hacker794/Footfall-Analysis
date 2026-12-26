# Retail footfall analysis

Does knowing the day of the week help predict how many people visit a shop? On the most recent 20% of observations, adding the weekday to temperature reduced the average absolute error from **139 to 91 visitors per day**, a **34% reduction**.

[Read the notebook](fa.ipynb) · [View the dataset](footfall.csv)

## Comparing the models

The models were fitted on the earliest 80% of observations and evaluated on the remaining dates. A chronological split tests whether a model fitted on earlier dates can predict later ones.

| Linear regression inputs | Test MAE (visitors) | Test R² |
| --- | ---: | ---: |
| Temperature | 138.962 | 0.161 |
| Temperature and day of week | 91.215 | 0.548 |

These are the outputs saved in the notebook. The weekday variable improved predictions on this split. The comparison does not establish that temperature causes visits or that changing staffing would increase sales.

## Reproduce the analysis

Start in the repository root with a Python virtual environment active:

```bash
python3 -m pip install -r requirements.txt
python3 -m jupyter lab fa.ipynb
```

Keep `footfall.csv` beside the notebook and run the cells in order. The weather example requests current data from Open-Meteo, so its prediction varies. The model comparison above uses the historical CSV.

## Outputs

The notebook writes a cleaned dataset and charts to the working directory. Open `interactive_footfall_dashboard.html` in a browser after running the notebook to explore the charts. The [notebook](fa.ipynb) also contains the cleaning audit and the model comparison.

The project was completed for Knull Work Experience Programme Day 5: Data Analysis and Visualisation.
