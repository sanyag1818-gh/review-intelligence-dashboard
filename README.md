# Dashboard setup BI

Customer Review Sentiment Analysis for Business Decision Support — Team Review Intelligence.

This folder contains the complete project package: the Streamlit dashboard, source and split data, model training and analysis scripts, saved model, results, tests, and project documentation. The virtual environment is not included; create it using the steps below.

## Run the dashboard

> **Why does it open at `localhost`?** `localhost` always means *your own computer*. Streamlit starts a small web server on the machine that runs it, so a link such as `http://localhost:8501` works only for the person who started it. It is not a website that others can open. To give teammates or reviewers a link, see **[Share the dashboard](#share-the-dashboard-so-others-can-open-it-without-installing-anything)** below.

### Before you start

- Python **3.13** (recommended: the saved model was trained on 3.13.0) or **3.12** (the automated tests ran on 3.12.16). Get it at <https://www.python.org/downloads/>; on Windows, tick **Add python.exe to PATH** in the installer.
- An internet connection for the first run, to download the packages (a few minutes).
- The **whole** project folder. The ZIP extracts its files directly, without an enclosing folder, so extract it into a new empty folder (for example `Dashboard setup BI`). Do not move individual files out of it.

### Option 1: one click (recommended)

| System | What to do |
|---|---|
| Windows | Double-click `run_dashboard.bat` |
| macOS / Linux | In a terminal in this folder run `bash run_dashboard.sh` |

The launcher finds Python 3.13 or 3.12, creates `.venv`, installs `requirements.txt`, runs `check_setup.py`, and starts the dashboard. Your browser opens at <http://localhost:8501>; if it does not, paste that address into the browser. The first run takes a few minutes; later runs start in seconds. Stop the dashboard with `Ctrl+C` in the terminal window.

### Option 2: type the commands yourself

**Windows (PowerShell)**

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe check_setup.py
.\.venv\Scripts\python.exe -m streamlit run app.py
```

Use `py -3.12` if you have Python 3.12 instead of 3.13.

**macOS or Linux**

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python check_setup.py
.venv/bin/python -m streamlit run app.py
```

The saved model was trained with Python 3.13.0 and the package versions recorded in `models/model_settings.json`. The core numerical and model packages are pinned in `requirements.txt` so the saved model loads reliably; Streamlit is specified with a minimum version (`streamlit>=1.40`). If the saved model cannot be loaded (for example, a different scikit-learn version), the dashboard trains an equivalent TF-IDF + Logistic Regression model from `data/train.csv` and shows a notice. The dashboard tests in `docs/TEST_REPORT.md` were run on Python 3.12.16.

### Share the dashboard so others can open it without installing anything

Pick one option.

**A. Permanent public link with Streamlit Community Cloud (free; best for a course submission or portfolio)**

1. Push this project to a GitHub repository (the whole folder, including `data/` and `models/`). The repository must be public, or you must give Streamlit access to it.
2. Sign in at <https://share.streamlit.io> with GitHub and choose **Create app**.
3. Select the repository and branch. For **Main file path**, enter the path to `app.py` inside the repository. If this project is in a sub-folder, include it, for example `main_projects/Review_Intelligence/Dashboard setup BI/app.py`; use your own repository's path.
4. Under **Advanced settings**, choose **Python 3.13** (or 3.12), then click **Deploy**. Streamlit installs `requirements.txt` from the same folder as `app.py`; the first start takes a few minutes.
5. Copy the address it gives you (it ends in `.streamlit.app`) and paste it into the line below and into the top of your GitHub repository description.

> **Live demo:** _not published yet. After deploying, replace this line with your `https://….streamlit.app` address._

The free tier may put an idle app to sleep; opening the link wakes it after a short wait.

**B. Same Wi-Fi or lab network, no deployment**

Start the dashboard so that other devices can reach it:

```bash
.venv/bin/python -m streamlit run app.py --server.address 0.0.0.0
```

(on Windows use `.\.venv\Scripts\python.exe`). Teammates on the same network then open `http://YOUR-COMPUTER-IP:8501`, where `YOUR-COMPUTER-IP` is shown by `ipconfig` (Windows) or `ifconfig` / `ip addr` (macOS / Linux). Your computer must stay on and your firewall must allow port 8501. This works only while you run it.

**C. Screen share or the demo recording** for a quick demonstration.

### If something goes wrong

| Message or symptom | Fix |
|---|---|
| `Python 3.12 or 3.13 was not found` | Install Python 3.13 or 3.12 and run the launcher again (on Windows, tick *Add python.exe to PATH*). |
| `No module named streamlit` / package missing | Run the install command again: `.venv/bin/python -m pip install -r requirements.txt` (Windows: `.\.venv\Scripts\python.exe -m pip install -r requirements.txt`). |
| `Missing file: data/train.csv` (or another file) | Extract the whole ZIP into one folder, or clone the whole repository. |
| Notice about the saved model and a fallback model | The installed scikit-learn differs from the pinned one. The dashboard still works; install the pinned versions to use `models/team_model.joblib`. |
| `Port 8501 is already in use` | Close the other dashboard window, or run with `--server.port 8502`. |
| The browser shows nothing | Paste `http://localhost:8501` into the address bar. Teammates cannot open your localhost; use the sharing options above. |
| Windows blocks `run_dashboard.bat` | Choose **More info**, then **Run anyway**, or use Option 2. |

`python check_setup.py` (run with the environment's Python) reports missing packages and files with a fix for each.

## Dashboard pages

| Page | What it contains |
|---|---|
| Dashboard | Summary indicators, review distributions, category views, and review examples |
| Reviews Analysis | Division, Department, and Class summaries, rates, and model comparison |
| Model Performance | Accuracy, precision, recall, F1, Macro-F1, confusion matrices, and threshold analysis |
| Business Insights | Model terms, word frequencies, exploratory themes, helpful negative reviews, product signals, and misclassified examples |
| Try a Review | Text input with prediction and probability |
| About Project | Objective, data, method, and limitations |

“Not recommended” (`Recommended IND = 0`) is treated as the positive class. The dashboard opens at threshold **0.50** and provides a control for **0.29**, the threshold selected on validation data. On the held-out test set, 0.29 gives F1 0.775 and Macro-F1 0.860; 0.50 gives F1 0.723 and Macro-F1 0.836. The lower threshold detects more not-recommended reviews and also generates more false alarms. Review flagged text before taking action.

## Data and model

The raw Kaggle file has 23,486 records. Preparation removes 845 records without usable review text and 7 duplicate review texts, leaving 22,634. The stratified split contains 18,107 training, 2,263 validation, and 2,264 test reviews. Missing Division, Department, and Class values are filled with `Unknown`; missing titles are retained and treated as empty by the model input step. The source Division value `Initmates` is preserved as found in the source file.

The model combines `Title` and `Review Text`, applies word TF-IDF features (unigrams and bigrams), and fits Logistic Regression. The selected configuration uses `C = 3`, `min_df = 3`, `max_df = 0.95`, sublinear TF, no stop-word removal, and no class weighting. See `docs/MODEL_REPORT.md` for the training and validation details and `Report.md` for the full project report.

## Project files

| Path | Contents |
|---|---|
| `app.py`, `dashboard_core.py`, `charts.py`, `theme.py`, `.streamlit/` | Streamlit pages, data/model integration, charts, styling, and configuration |
| `data/` | Raw source dataset and prepared `train.csv`, `validation.csv`, and `test.csv` |
| `src/preprocess_data.py`, `src/inspect_data.py` | Data inspection, cleaning, and split preparation |
| `src/train_team_model.py` | Baseline, validation search, final model training, and result generation |
| `models/` | Saved `team_model.joblib` and `model_settings.json` |
| `results/` | Data checks, validation search, model comparison, confusion matrices, and test predictions |
| `evaluation_analysis.py`, `model_evaluation_and_business_analysis.ipynb`, `evaluation_output/` | Business and model evaluation analysis, tables, and figures |
| `tests/`, `docs/TEST_REPORT.md` | Automated dashboard tests and recorded test results |
| `docs/MODEL_REPORT.md`, `docs/evaluation_results_section.md` | Model-development record and analysis results |
| `Report.md` | Full project report |
| `requirements.txt`, `run_dashboard.bat`, `run_dashboard.sh`, `check_setup.py` | Dependencies, one-click launchers for Windows and macOS/Linux, and a setup checker |
| `.gitignore`, `.gitattributes` | Git settings (keeps the virtual environment out of the repository and line endings correct for the launchers) |

## Re-run project outputs

Run commands from the project folder (the folder that contains `app.py`) after installing the requirements.

### Windows PowerShell

```powershell
.\.venv\Scripts\python.exe src\inspect_data.py
.\.venv\Scripts\python.exe src\preprocess_data.py
.\.venv\Scripts\python.exe src\train_team_model.py
.\.venv\Scripts\python.exe evaluation_analysis.py
.\.venv\Scripts\python.exe tests\test_dashboard.py
```

### macOS or Linux

```bash
.venv/bin/python src/inspect_data.py
.venv/bin/python src/preprocess_data.py
.venv/bin/python src/train_team_model.py
.venv/bin/python evaluation_analysis.py
.venv/bin/python tests/test_dashboard.py
```

The business-analysis script uses the saved model and project outputs as configured by the included files. Re-running training or analysis rewrites generated files under `models/`, `results/`, and `evaluation_output/`. The included `docs/TEST_REPORT.md` records 66/66 automated checks passed on Python 3.12.16, and the same 66/66 after the setup and sharing update (section E of that file). Floating-point values can vary slightly across library versions.

## Important interpretation notes

- The dataset contains no review dates, so the implemented project does not show a review-time trend.
- Category and product complaint rates are descriptive and may be unstable for small groups.
- Text themes and model terms are exploratory associations, not proof of a cause.
- Predictions are intended to prioritize human review, not replace it.


## Dataset source

[Women's E-Commerce Clothing Reviews on Kaggle](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews). The original dataset is included under `data/` with attribution to its Kaggle source. Refer to the Kaggle listing for its current license information.
