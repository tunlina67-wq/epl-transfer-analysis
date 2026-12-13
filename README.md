# EPL Transfer Analysis (2000–2024) – Python & MongoDB

Data analytics project on **10,500+ English Premier League transfers** from the 2000/01 to 2023/24 seasons. The data is loaded into a **MongoDB** database, cleaned with **pandas**, analysed with **MongoDB aggregation pipelines**, and visualised with **Matplotlib** and **Seaborn**.

## Key Questions Answered
1. What are the 20 most expensive transfers in EPL history?
2. Which club spent the most in each of the last 10 seasons?
3. Who are the 10 most expensive U23 players?
4. Which 15 clubs earned the most from selling players?
5. How does transfer spending break down by player nationality?

## Key Findings
- Chelsea dominates the list of record transfers, followed by Manchester City and Manchester United.
- Midfielders are the most expensive position group.
- English players account for roughly €5.96 billion in transfer spending, far more than any other nationality.
- Southampton and Everton earn surprisingly high sales revenue by developing and selling young players.

## Data Cleaning
- **Fee** – parsed text like `26.00m`, `500k`, `free transfer`, `loan fee: 2m` into numeric euros.
- **Market_Value** – converted `m` / `k` values to numbers; invalid entries set to missing.
- **Age** – kept only realistic ages (15–45).
- **Loan_End_Date** – converted to `YYYY-MM-DD`; non-date text removed.
- **Nationality** – filled the one missing value with `Unknown`.
- **Duplicates** – removed repeated "End of loan" and duplicate entries so each real transfer appears once.

## Tech Stack
Python · pandas · NumPy · MongoDB (pymongo) · Matplotlib · Seaborn · Jupyter Notebook

## Project Files
```
├── epl_transfer_analysis.ipynb   # Full analysis with charts
├── transfer_EPL_00-24.csv        # Raw dataset (Transfermarkt-based)
├── requirements.txt
└── README.md
```

## How to Run
1. Install and start MongoDB locally (`mongodb://localhost:27017/`).
2. Install packages: `pip install -r requirements.txt`
3. Open the notebook: `jupyter notebook epl_transfer_analysis.ipynb` and run all cells.

## Author
**Tun Lin Aung** – [GitHub](https://github.com/tunlina67-wq)
