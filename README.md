# Customer Review Recommendation (Pipeline Project)

End-to-end **scikit-learn** pipeline to predict whether a customer **recommends** a clothing item from numeric, categorical, and text review features. Preprocessing is wrapped in a single **`Pipeline`** with **`ColumnTransformer`**; tuning uses **`GridSearchCV`**; evaluation uses a held-out test set.

## Getting Started

Detailed setup, data paths, and submission notes are in **[`starter/README.md`](starter/README.md)**.

### Dependencies

See [`requirements.txt`](requirements.txt). Core stack: `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `seaborn`, `notebook`; optional `spacy`.

### Installation

From this directory (`dsnd-pipelines-project/`):

```bash
python -m venv .venv
```

Windows PowerShell:

```bash
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Then open the notebook from the `starter/` folder (see `starter/README.md`).

## Testing

No separate automated test suite. Run the notebook with **Kernel → Restart & Run All** and verify metrics and outputs.

### Break Down Tests

- All code cells run without errors.  
- Train/test split occurs before any model fit or grid search.  
- Reported metrics reflect evaluation on the test split only.

## Project Instructions

Primary artifact: completed notebook under **`starter/`** (e.g. `starter.ipynb`). Ensure relative paths to `starter/data/reviews.csv` remain correct. See **`starter/README.md`** for layout and methods summary.

## Built With

* [NumPy](https://numpy.org/)
* [pandas](https://pandas.pydata.org/)
* [scikit-learn](https://scikit-learn.org/)
* [Matplotlib](https://matplotlib.org/)
* [seaborn](https://seaborn.pydata.org/)
* [Project Jupyter](https://jupyter.org/)
* [spaCy](https://spacy.io/) (optional)

## License

[License](LICENSE.txt)
