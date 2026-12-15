# Customer churn analysis with a Streamlit app

An end-to-end churn project on the IBM Telco Customer Churn data (7,043 customers): data download and
preparation, exploratory charts, four classification models, and an interactive **Streamlit** app to explore the
data, the charts and every model's results.

```mermaid
flowchart LR
    A[Kaggle: Telco Customer Churn] --> B[data_download.py<br/>clean, encode, scale]
    B --> C[data_visualization.py<br/>charts]
    B --> D[model_building.py<br/>4 models, reports, confusion matrices]
    C --> E[app.py<br/>Streamlit app]
    D --> E
```

## What it does

| Step | Script | Details |
|---|---|---|
| Get and prepare the data | `data_download.py` | Downloads the dataset with the Kaggle API; converts `TotalCharges` to numbers and fills its missing values with the median; encodes yes/no columns as 0/1 and other categories as dummy variables; scales tenure and charges |
| Explore | `data_visualization.py` | Churn counts, distribution of monthly charges, correlation heatmap, churn against tenure and against monthly charges |
| Model | `model_building.py` | Logistic regression, decision tree, random forest and gradient boosting on a stratified 80/20 split; saves each model, its classification report and its confusion matrix |
| Present | `app.py` | A Streamlit app with a data preview, the charts, the metrics, the confusion matrices and a side-by-side comparison of the models |

## Run it

```bash
pip install -r requirements.txt
# Kaggle credentials: ~/.kaggle/kaggle.json, or the KAGGLE_USERNAME and KAGGLE_KEY environment variables
python run_app.py        # runs the three steps, then opens the app
```

Or step by step: `python data_download.py`, `python data_visualization.py`, `python model_building.py`,
`streamlit run app.py`.

## Possible improvements

- Fit the scaler on the training rows only (it is currently fitted before the split).
- Tune the decision threshold for recall, since missing a churner usually costs more than a false alarm.
- Add a page to score a single customer with the saved model.

## Data

IBM sample data set *Telco Customer Churn*, via [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).

## Author

**Charles Igah** - Ph.D. candidate in computer vision and robotics (Universidad de Navarra), research engineer at
CEIT and Lecturer at Pan-Atlantic University.
[Portfolio](https://igahcharles.github.io) · [LinkedIn](https://www.linkedin.com/in/charles-igah-887a8ba9/) · [Google Scholar](https://scholar.google.com/citations?user=KdwtNi0AAAAJ&hl=en)
