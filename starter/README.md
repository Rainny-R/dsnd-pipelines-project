# Customer Review Recommendation (Pipeline Project)

This project builds an end-to-end **scikit-learn** machine learning pipeline to predict whether a customer **recommends** a clothing item (`Recommended IND`: 1 = recommend, 0 = not recommend), using **numeric** features (e.g. age, positive feedback count), **categorical** product attributes (division, department, class, clothing id), and **text** from review titles and bodies.

All preprocessing lives in a single **`Pipeline`** (with **`ColumnTransformer`**), so training and inference share the same steps. Hyperparameters are tuned with **`GridSearchCV`**. The model is evaluated on a **held-out test split** with **accuracy, precision, recall**, and related classification metrics.

## Getting Started

Clone or download the repository, then use the **parent folder** of `starter` (`dsnd-pipelines-project/`) for the virtual environment and `pip install`, so `requirements.txt` resolves correctly.

## Repository layout
| Path | Description |
|------|-------------|
| `starter.ipynb` | **Main notebook**: data 
exploration, pipeline definition, baseline training, and 
grid-search fine-tuning. |
| `starter/data/reviews.csv` | Anonymized review dataset 
used by the notebooks. |
| `README.md` | Note about starter materials 
(classroom scaffold). |
| `requirements.txt` | Python dependencies for running the 
notebooks. |
| `LICENSE.txt` | License for the starter repository. |

### Dependencies

Declared in the repo root [`requirements.txt`](../requirements.txt):

```
numpy
pandas
scikit-learn
matplotlib
seaborn
notebook
spacy
```

- **Core modeling:** `numpy`, `pandas`, `scikit-learn`  
- **Plots / EDA:** `matplotlib`, `seaborn`  
- **Environment:** `notebook` (Jupyter)  
- **Optional NLP:** `spacy` (not required for the TF-IDF path in the main notebook)

### Installation

1. Open a terminal and go to the project root (the folder that contains `requirements.txt` and `starter/`):

   ```bash
   cd dsnd-pipelines-project
   ```

2. Create and activate a virtual environment (example: Windows PowerShell):

   ```bash
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Optional: if you use spaCy pipelines that need a small English model:

   ```bash
   python -m spacy download en_core_web_sm
   ```

5. From the project root, start Jupyter from the `starter` folder so data paths work:

   ```bash
   cd starter
   jupyter notebook starter.ipynb
   ```

   Run **Kernel → Restart & Run All** to reproduce outputs end-to-end.

## Testing

There is **no separate automated test suite** (e.g. pytest). Quality checks are done by running the notebook end-to-end.

### Break Down Tests

- **Notebook run:** In Jupyter, use **Kernel → Restart & Run All** on `starter.ipynb` and confirm cells execute without errors.  
- **Sanity checks:** Review printed metrics (accuracy, precision, recall, confusion matrix, classification report) and that train/test splitting happens **before** any fit or search step.

## Project Instructions

**Deliverables:**

- Submit the completed pipeline notebook under `starter/` (in this repo: **`starter/starter.ipynb`**).   
- Keep paths consistent: run Jupyter with the working directory set to **`starter/`** so `data/reviews.csv` loads correctly.  
- Ensure the[`README.md`](../README.md) stays updated if course staff require changes at the project level.

**Layout (this folder):**

| Path | Description |
|------|-------------|
| `starter.ipynb` | Main notebook: exploration, pipeline, training, and tuning. |
| `data/reviews.csv` | Anonymized review dataset. |
| `README.md` | This file: how to run and what to submit. |

**Methods (high level):**

- Train/test split on `X` and `y` before fitting.  
- Preprocessing: imputation + scaling for numeric columns; imputation + one-hot encoding for categoricals; combined title + review text + **TF-IDF** for text.  
- Classifier: e.g. logistic regression with **`GridSearchCV`** on the training split only.  
- Final evaluation on the **test** set.

## Built With

* [NumPy](https://numpy.org/) — Numerical arrays  
* [pandas](https://pandas.pydata.org/) — Tabular data  
* [scikit-learn](https://scikit-learn.org/) — Pipelines, preprocessing, models, metrics, grid search  
* [Matplotlib](https://matplotlib.org/) — Plotting  
* [seaborn](https://seaborn.pydata.org/) — Statistical visualization  
* [Project Jupyter / Notebook](https://jupyter.org/) — Notebook environment  
* [spaCy](https://spacy.io/) — Optional NLP tooling  

## License

[License](../LICENSE.txt)
