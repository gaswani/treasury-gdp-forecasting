# gaswani – Treasury GDP Forecasting (Python & ML) Training

This repository contains notebooks and data for forecasting **real quarterly GDP** using
both classical time-series econometric models (ARIMA/SARIMA, ETS) and modern machine learning
models (Prophet, LightGBM, LSTM).

## Project Structure

```
TREASURYPROJECT/
│
├── data_raw/
│   └── Real_Quarterly_GDP_2013-2024_Data.xlsx
│
├── data_cleaned/
│   └── real_quarterly_gdp_cleaned.csv
│
├── data_preparation.ipynb
├── Final_real_quarterly_gdp.ipynb
├── requirements.txt
└── .gitignore
```

---

## 1. Clone the Repository

```bash
git clone https://github.com/gaswani/treasury-gdp-forecasting.git
cd treasury-gdp-forecasting
```



---

## 2. Create and Activate a Virtual Environment (Python 3.11)

Create the environment:

```bash
python3.11 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate   # macOS / Linux
.venv\Scripts\activate  # Windows
```

Check Python version:

```bash
python --version
# Expected: Python 3.11.9
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4. Run the Notebooks

Launch Jupyter:

```bash
jupyter notebook
```

Then open:

- `data_preparation.ipynb`
- `Final_real_quarterly_gdp.ipynb`

---

## 5. Updating Dependencies

If you install new packages:

```bash
pip freeze > requirements.txt
```

---

## Contribution

Feel free to fork or explore my repositories:

**https://github.com/gaswani**
