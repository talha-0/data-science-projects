# Data science and data warehousing coursework

Project page: https://talha-0.github.io/data-science-projects/

Projects from two courses I took at Hofstra University with Prof. Tzer Hung Low: Data Warehousing (Spring 2026) and CSC 221 Data Science (Fall 2026). Most are team projects. Each project README says who did which part.

The notebooks were written and run in Google Colab and are saved with their charts. Several use data that is licensed or was supplied by the instructor, so that data is not in this repository and those notebooks cannot be rerun from here. The results quoted in each README are taken from the saved outputs.

| Project | Course | Team or solo | What it is |
|---|---|---|---|
| [mac3-factor-imputation](mac3-factor-imputation/) | Data Science, Fall 2026 | Team of 4. Mine: data preparation, EDA, validation framework, bonus | Estimate 17 equity risk-factor exposures for the 2000 and 2007 market peaks from other fields, then test them against the crashes that followed. |
| [sql-2008-crisis-risk-analysis](sql-2008-crisis-risk-analysis/) | Data Warehousing, Spring 2026 | Team of 4. Mine: complex queries, joins, dashboard | SQL analysis of 2007 and 2008 stock risk data: schema, joins, CTE vs view vs subquery, regression of 2008 losses on 2007 risk factors. |
| [portfolio-semantic-search](portfolio-semantic-search/) | Data Warehousing, Spring 2026 | Team of 4. Mine: the data collection pipeline and two extras | Collect text for 988 Russell 1000 companies, summarise with a local LLM, compare embeddings, build keyword, vector and hybrid search. |
| [black-box-return-prediction](black-box-return-prediction/) | Data Science, Fall 2026 | Team of 4. Mine: Part 1 (data checks, outliers, target clipping, feature engineering) | Predict next-quarter stock returns from 25 years of risk factor data, explain the model with SHAP, and test a long/short strategy walk-forward. |
| [nyse-glitch-investigation](nyse-glitch-investigation/) | Data Warehousing, Spring 2026 | Solo | Short pandas exercise on the trades cancelled after the NYSE opening fault of January 24, 2023. |

## How to use this repo

- Start with a project's README. It has the question, who did which part, the results, a few charts, and a "How to reproduce" section.
- Open the `.ipynb` file on GitHub or in Jupyter to read the code and the saved charts. Nothing needs to be installed just to read.
- Two projects can be rerun because their data is public: [nyse-glitch-investigation](nyse-glitch-investigation/) runs as is, and [portfolio-semantic-search](portfolio-semantic-search/) needs your own MongoDB Atlas cluster.
- The other three use licensed data and cannot be rerun from here. For those you can check the code, the saved charts, and for MAC3 the result files in `mac3-factor-imputation/results/`.
- There is no shared environment file. Each project README lists the packages its notebook imports.

Python, pandas, NumPy, scikit-learn, XGBoost, CatBoost, SHAP, Optuna, statsmodels, SQL (SQLite, DuckDB), MongoDB Atlas, BeautifulSoup, Selenium, sentence-transformers, Ollama, matplotlib.

## Notes

- Team projects list who did which part; I only claim the parts marked as mine.
- Three notebooks (MAC3 imputation, the SQL 2008 analysis and Building the Black Box) use licensed vendor data supplied for the course. Their printed data tables and the links to the source files have been removed; charts and code are kept, and the headline numbers are in each README.
- In the portfolio semantic search notebook, database connection strings and email addresses are replaced with placeholders.
