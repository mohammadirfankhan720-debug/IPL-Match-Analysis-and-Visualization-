# IPL Data Analysis & Visualization

A Python-based exploratory data analysis (EDA) project on IPL match data. The notebook examines team results, toss decisions, player awards, scoring performances, bowling figures, and match venues using Pandas and data visualizations.

## Project at a glance

| Item | Details |
|---|---|
| Dataset size | 74 matches × 21 columns (initial inspection) |
| Missing values | 0 reported in the initial null-value check |
| Tools | Python, Pandas, NumPy, Matplotlib, Seaborn |
| Environment | Jupyter Notebook |
| Main file | `visulization_project.ipynb` |

## Questions explored

- Which teams recorded the most match wins?
- What toss decisions did teams make?
- How often did the toss winner also win the match?
- Were matches more often won by runs or wickets?
- Which players received the most Player of the Match awards?
- Which players had the highest aggregate of recorded match top scores?
- Which bowlers recorded the strongest wicket figures?
- Which venues hosted the most matches?

## Selected findings

| Finding | Result | What it suggests |
|---|---:|---|
| Toss winner also won the match | 48.65% (36 of 74 matches) | In this dataset, winning the toss did not guarantee a match victory; the toss winner won fewer than half of the matches. |
| Most Player of the Match awards | Kuldeep Yadav — 4 | Kuldeep Yadav received the most awards among the players in these 74 records. |
| Highest individual score | Quinton de Kock — 140 | This was the highest single-match score recorded in the dataset. |
| Highest win by runs | Chennai — 91 runs | Chennai recorded the largest runs-margin victory in the dataset. |
| Most represented venue | Wankhede Stadium, Mumbai — 21 matches | Wankhede hosted the largest number of matches among the venues listed. |
| Next most represented venue | Dr DY Patil Sports Academy, Mumbai — 20 matches | This venue was close behind Wankhede in match count. |

**Interpretation note:** The notebook groups 'highscore' by `top_scorer' and sums it. That is an aggregate of match-level high scores, not necessarily a player's official season or career total. The dataset's season and coverage are not identified in the notebook, so findings are limited to the 74 records supplied.

## Visualizations

### Match wins by team
![Match wins by team](assets/team_wins.png)

### Toss decision distribution
![Toss decision distribution](assets/toss_decisions.png)

### Matches by venue
![Matches by venue](assets/venue_distribution.png)

## Repository structure

```text
IPL-Data-Analysis/
├── data/
│   └── IPL (2).csv
├── assets/
│   ├── team_wins.png
│   ├── toss_decisions.png
│   └── venue_distribution.png
├── visulization_project.ipynb
└── README.md
```

Place the CSV in the project folder (or update the notebook's path accordingly). The original notebook currently contains a machine-specific Windows file path; use a relative path such as:

```python
df = pd.read_csv("data/IPL (2).csv")
```

## Run locally

1. Download or clone this repository.
2. Install the dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. Start Jupyter:

   ```bash
   jupyter notebook
   ```

4. Open `visulization_project.ipynb` and run the cells from top to bottom.

## Skills demonstrated

- Data loading and inspection with Pandas
- Missing-value checks and descriptive statistics
- Filtering, sorting, grouping, and aggregation
- Exploratory data analysis
- Categorical and numerical data visualization
- Communicating findings from data

## Limitations and next steps

- Add the dataset's source, season, and coverage details.
- Re-run the notebook from a clean kernel and resolve the CSV path and bowling-analysis cell issues.
- Add season-wise comparisons and deeper player/team metrics.
- Build an interactive dashboard in Power BI or Plotly.

## Author

**Afsana**

Data Analysis Project | Python • Pandas • NumPy • Matplotlib • Seaborn
