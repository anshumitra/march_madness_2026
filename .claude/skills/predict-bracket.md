---
name: predict-bracket
description: "Run the full March Madness prediction pipeline. Dispatches 5 specialist agents in parallel to analyze every remaining matchup, then synthesizes their analysis into a complete bracket prediction from the current round through the championship."
---

# March Madness 2026 Bracket Prediction Pipeline

You are orchestrating a 6-agent prediction team to generate the ultimate 2026 March Madness bracket.

## Pipeline Steps

### Step 1: Load Current Tournament State
Read all data files to understand where the tournament stands:
- `data/bracket_2026.json` for current bracket state
- `data/team_rankings.json` for team profiles
- `data/key_players.json` for player data and injuries
- `data/historical_upsets.json` for historical patterns

### Step 2: Dispatch Parallel Analysis
Launch 5 specialist agents simultaneously to analyze the remaining matchups:

1. **data-analyst**: "Analyze all 16 second-round matchups statistically. For each game, provide the statistical edge percentage and your pick. Read data files in the data/ directory first."

2. **historical-trends**: "Analyze all 16 second-round matchups through historical patterns. For each matchup, identify relevant historical trends and flag potential upsets. Read data files in the data/ directory first."

3. **player-scout**: "Evaluate the player matchups for all 16 second-round games. Identify the best player on the court for each game and how star power will impact outcomes. Read data files in the data/ directory first."

4. **matchup-analyzer**: "Analyze the stylistic matchups for all 16 second-round games. Determine which team's style gives them an advantage in each specific matchup. Read data files in the data/ directory first."

5. **momentum-tracker**: "Rate the momentum and narrative factors for all 32 remaining teams. Identify Cinderella candidates, letdown risks, and teams of destiny. Read data files in the data/ directory first."

### Step 3: Synthesize with Bracket Predictor
Launch the **bracket-predictor** agent with all 5 agents' analysis compiled. The bracket predictor synthesizes everything into the final bracket.

### Step 4: Output the Final Bracket
Present the complete bracket prediction in a clear, visual format showing:
- Every game prediction from current round through championship
- Confidence levels for each pick
- Key upset picks highlighted
- Final Four and Champion with reasoning
- A "bracket confidence score" (1-100) for the overall bracket

## Running This Pipeline

To run the full pipeline, use the `/predict` command or ask for a "bracket prediction."

The pipeline takes 3-5 minutes to complete as agents work in parallel. The result is a comprehensive, data-backed bracket prediction designed to win your bracket pool.
