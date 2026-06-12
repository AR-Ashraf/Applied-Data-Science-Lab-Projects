# 🚀 SpaceX Falcon 9 First Stage Landing Prediction

![Python](https://img.shields.io/badge/Python-3.7%2B-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-scikit--learn-orange)
![Data Science](https://img.shields.io/badge/IBM-Data%20Science%20Capstone-lightblue)
![License](https://img.shields.io/badge/License-MIT-green)

## 📌 Project Overview

SpaceX advertises Falcon 9 rocket launches at **$62 million**, significantly undercutting competitors who charge upward of **$165 million** per launch. A major reason for this cost advantage is SpaceX's ability to **reuse the first stage** of the rocket.

This project builds a **machine learning pipeline** to predict whether the Falcon 9 first stage will land successfully — enabling cost estimation for competing launch providers bidding against SpaceX.

---

## 🗂️ Project Structure

```
├── jupyter-labs-spacex-data-collection-api.ipynb   # Data collection via SpaceX REST API
├── jupyter-labs-webscraping.ipynb                  # Wikipedia web scraping with BeautifulSoup
├── labs-jupyter-spacex-Data_wrangling.ipynb        # Data wrangling & training labels
├── jupyter-labs-eda-sql-coursera_sqllite.ipynb     # SQL-based EDA using SQLite
├── edadataviz.ipynb                                # Visual EDA with Matplotlib & Seaborn
├── lab_jupyter_launch_site_location.ipynb          # Interactive launch site maps with Folium
├── SpaceX_Machine_Learning_Prediction_Part_5.ipynb # ML models & evaluation
└── README.md
```

---

## 📊 Workflow

### 1. 📡 Data Collection
**Notebook:** `jupyter-labs-spacex-data-collection-api.ipynb`
- Pulled historical Falcon 9 launch records from the SpaceX REST API (`/v4/launches/past`)
- Enriched data with booster version, payload mass, orbit, launch site coordinates, and core landing outcomes via additional API calls
- Cleaned and filtered data to Falcon 9 launches only (pre Nov 2020)

**Notebook:** `jupyter-labs-webscraping.ipynb`
- Scraped the [Wikipedia Falcon 9 launch history table](https://en.wikipedia.org/wiki/List_of_Falcon_9_and_Falcon_Heavy_launches) using `BeautifulSoup`
- Parsed HTML tables to extract structured launch records including booster version, payload, orbit, and landing outcome
- Exported to `spacex_web_scraped.csv`

### 2. 🔧 Data Wrangling
**Notebook:** `labs-jupyter-spacex-Data_wrangling.ipynb`
- Handled missing values (imputed `PayloadMass` with column mean)
- Created binary classification target label: `Class = 1` (successful landing), `Class = 0` (unsuccessful)
- Outcome categories mapped: `True Ocean`, `True RTLS`, `True ASDS` → success; rest → failure

### 3. 🗃️ Exploratory Data Analysis — SQL
**Notebook:** `jupyter-labs-eda-sql-coursera_sqllite.ipynb`
- Loaded SpaceX dataset into a **SQLite** database
- Wrote SQL queries to answer 10 analytical questions including:
  - Unique launch sites
  - Total payload mass by NASA (CRS)
  - First successful ground pad landing date
  - Boosters with drone ship success and payload 4000–6000 kg
  - Ranked landing outcomes between 2010–2017

### 4. 📈 Exploratory Data Analysis — Visualization
**Notebook:** `edadataviz.ipynb`
- Analyzed relationships between `FlightNumber`, `PayloadMass`, `LaunchSite`, `Orbit`, and `Class`
- Plotted orbit-wise success rates, yearly launch trends, and feature distributions
- Applied **One-Hot Encoding** on categorical features (`Orbit`, `LaunchSite`, `LandingPad`, `Serial`)
- Standardized features for ML readiness

### 5. 🗺️ Interactive Launch Site Maps
**Notebook:** `lab_jupyter_launch_site_location.ipynb`
- Built interactive **Folium** maps marking all launch sites
- Color-coded success (green) / failure (red) markers using `MarkerCluster`
- Calculated and visualized distances from each launch site to:
  - Nearest coastline
  - Nearest city
  - Nearest highway
  - Nearest railway

### 6. 🤖 Machine Learning Prediction
**Notebook:** `SpaceX_Machine_Learning_Prediction_Part_5.ipynb`
- Split data into training/test sets (80/20, `random_state=2`)
- Tuned four classifiers using **GridSearchCV (cv=10)**:
  - Logistic Regression
  - Support Vector Machine (SVM)
  - Decision Tree Classifier
  - K-Nearest Neighbors (KNN)
- Evaluated models on test set and plotted confusion matrices

---

## 🏆 Model Results

| Model | Best CV Accuracy | Test Accuracy |
|---|---|---|
| Logistic Regression | ~0.85 | ~0.83 |
| Support Vector Machine | ~0.85 | ~0.83 |
| Decision Tree | ~0.85 | ~0.83 |
| K-Nearest Neighbors | ~0.85 | ~0.83 |

> All four models performed comparably on this dataset. **Decision Tree** and **SVM** were the most consistent across validation folds.

---

## 🛠️ Technologies Used

| Category | Tools |
|---|---|
| Language | Python 3.7+ |
| Data Manipulation | Pandas, NumPy |
| Data Collection | Requests, BeautifulSoup |
| Visualization | Matplotlib, Seaborn, Folium |
| Machine Learning | scikit-learn (GridSearchCV, SVM, LR, DT, KNN) |
| Database | SQLite, ipython-sql |
| Environment | Jupyter Notebook |

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn folium beautifulsoup4 requests sqlalchemy ipython-sql prettytable
```

### Run the Notebooks
Clone the repository and run notebooks in order:
```bash
git clone https://github.com/AR-Ashraf/Applied-Data-Science-Lab-Projects.git
cd Applied-Data-Science-Lab-Projects
jupyter notebook
```

Run notebooks in this order:
1. `jupyter-labs-spacex-data-collection-api.ipynb`
2. `jupyter-labs-webscraping.ipynb`
3. `labs-jupyter-spacex-Data_wrangling.ipynb`
4. `jupyter-labs-eda-sql-coursera_sqllite.ipynb`
5. `edadataviz.ipynb`
6. `lab_jupyter_launch_site_location.ipynb`
7. `SpaceX_Machine_Learning_Prediction_Part_5.ipynb`

---

## 🔍 Key Findings

- **Launch success rate improved significantly over time** — later flight numbers show much higher landing success
- **KSC LC 39A** has the highest overall success rate among all launch sites
- **LEO and ISS orbits** tend to have higher landing success rates compared to GTO
- **Higher payload mass** does not necessarily reduce landing success for experienced boosters
- All launch sites are located **near the coastline** and close to the equator to maximize orbital efficiency
- Launch sites are strategically distanced from populated areas for safety

---

## 📄 Dataset

Data sourced from:
- [SpaceX REST API](https://github.com/r-spacex/SpaceX-API)
- [Wikipedia — List of Falcon 9 and Falcon Heavy launches](https://en.wikipedia.org/wiki/List_of_Falcon_9_and_Falcon_Heavy_launches)
- [IBM Skills Network hosted datasets](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBM-DS0321EN-SkillsNetwork/datasets/)

---

## 🎓 Acknowledgements

This project is the capstone of the **IBM Data Science Professional Certificate** on Coursera.  
Course instructors: Lakshmi Holla, Rav Ahuja — IBM Skills Network.
