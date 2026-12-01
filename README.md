![Delphi: the crowd is the oracle. Shall we trust the crowd?](web/assets/readme-banner.png)

In ancient Greece, Delphi was home to the Pythia, the oracle that everyone would travel to see.

In this little experiment, I want to make the controversial claim that Kalshi is today's new oracle.

This is because, if you think about it, people who bet on Kalshi have access to inputs that no deep learning model could have.

So I want to see whether Kalshi was right, for tonight's games or for any night of this season. And, if I think it might be right about tonight's game, I want to see where my bet would land if I put X dollars on it.

---

To run it locally, you can just:

1. Set up a Google Cloud project.
2. Enable the [Agent Platform API](https://console.cloud.google.com/apis/library/aiplatform.googleapis.com).
3. Clone the repository and navigate to the project folder:

   ```
   git clone https://github.com/lucabarattini/delphi.git
   cd delphi
   ```

4. Run `gcloud auth application-default login`. If your default gcloud project is not the one from
   step 1, add `VERTEXAI_PROJECT=<that project>` to a `.env` file in the folder.
5. Run `uv run app.py`, then open http://localhost:8000.

### Or, you could just use [delphi.cloud.run](https://delphi.cloud.run) :)
---

### Where the data comes from

| File | What is in it |
| --- | --- |
| [`data/games.csv`](data/games.csv) | Every NBA game since October 2024 (3,135 games), from the [Kaggle NBA dataset](https://www.kaggle.com/datasets/eoinamoore/historical-nba-data-and-player-box-scores). |
| [`data/kalshi_t3.csv`](data/kalshi_t3.csv) | One row per Kalshi game market this season (724 markets, from Oct 3 to Nov 29, 2026): the question Kalshi asks, bid and ask 5, 3 and 1 minutes before tip-off, and whether that team won. Delphi uses the price 3 minutes before tip-off. |

Both files are written by [`build.py`](build.py). 

---

### The three agents

Delphi splits the work between three agents, so that each one has a single job and a short context.

```mermaid
flowchart LR
    Q([Your question]) --> P[Planner]
    P -- get_current_games --> K[(Kalshi)]
    P -- analyze_game --> G1[Game Analyst 1]
    P -- analyze_game --> G2[Game Analyst 2]
    P -- analyze_game --> G3[Game Analyst ...]
    G1 & G2 & G3 -- JSON findings --> W[Verdict Writer]
    W --> A([The answer and Delphi's pick])
```
The game cards rendered on the right in the website are built from the tool results, not from the Writer's text, so they can't show hallucinated numbers. 
The middle pane shows every agent's context while it grows, including the JSON
the agents pass to each other.

A few hard limits keep every answer under 5 minutes: at most 15 Game Analysts, 4 of them at a time, 4 turns each, and
4 minutes for the research. If the time runs out, the Writer answers with what came back.

| Tool | Called by | What it does |
| --- | --- | --- |
| `get_current_games` | Planner | The night's games on Kalshi: both markets with bid and ask, game time and the crowd's favorite.|
| `analyze_game` | Planner | Starts one Game Analyst on one game. |
| `get_historical_records` | Game Analyst | A team's record before that night, every game this season with whether Kalshi's favorite won.|
| `get_historical_bets` | Game Analyst | How often teams priced like this one won this season. |
| `simulate_order` | Planner | Walks the live order book on the hunt for various amount: contracts, average price, fee, payout and loss.|

The Planner and the Game Analysts run on Gemini 3.8 Flash, and the Verdict Writer on Gemini 4 Argon, all through
LiteLLM and Vertex AI with low reasoning effort. When Vertex is too busy for one model, the call falls back to the other.

Conversations are kept in memory for your session only.

---

### Try it by asking the following demo questions

TBD based on the output when I will run it after all the changes