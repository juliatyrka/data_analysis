# Data Analysis & Python Projects

Hi, I'm **Julia**, a IT student looking for an internship / junior role in **data analysis / Python development**.
This repository collects my projects and exercises in Python, pandas and data analysis.

📫 [LinkedIn](https://www.linkedin.com/in/julia-tyrka-dsw/) · ✉️ [email] juliatyrka05@gmail.com · 📍 Wrocław, Poland

## Tech stack
Python · PostgreSQL · pandas · NumPy · Matplotlib · Docker · Jupyter / Google Colab · Git · Azure

## Projects

| Project | What it does | Skills shown |
|---|---|---|
| [Super Bowl & TV](projects/super-bowl-tv) | Analysis of Super Bowl viewership, score margins and halftime performers | data loading, `groupby`, plotting |
| [LEGO sets](projects/lego-sets) | Share of licensed (Star Wars) sets and release-year trends | data cleaning, `pivot_table`, filtering |
| [Man United in the Premier League](projects/premier-league-man-utd) | Win ratio and expected goals (xG) vs. actual goals, 2022–2025 | datetime handling, aggregation, xG analysis |
| [NYC schools SAT](projects/nyc-schools-sat) | Best math schools, top-10 by total SAT, borough with highest variance | sorting, `groupby().agg()` |
| [Sleep health](projects/sleep-health) | Occupations with lowest sleep duration/quality, insomnia ratio by BMI | grouping, ratios, dictionaries |
| [Genetic algorithm](projects/genetic-algorithm) | Binary GA implemented from scratch (selection, crossover, mutation) + knapsack problem with penalty function *(notebook in Polish)* | algorithms, NumPy, optimisation |
| [User registration](projects/user-registration) | Validation of name, e-mail and password + registration flow | functions, error handling, unit tests |

## Learning notebooks
[`learning/`](learning) contains my NumPy and pandas practice notebooks (exercises based on the Zero To Mastery course).

## How to run
```bash
git clone https://github.com/juliatyrka/data_analysis.git
cd data_analysis
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cd projects/super-bowl-tv && python main_tv.py
```
Each project folder contains its own data files.

## Data sources
Kaggle / DataCamp
