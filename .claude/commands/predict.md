---
name: predict
description: "Run the full 6-agent March Madness bracket prediction pipeline"
---

Run the March Madness 2026 bracket prediction pipeline.

Read the skill file at `.claude/skills/predict-bracket.md` for the full pipeline instructions, then execute the pipeline:

1. First, read all 4 data files in `data/` directory to understand tournament state
2. Launch 5 specialist agents in parallel (data-analyst, historical-trends, player-scout, matchup-analyzer, momentum-tracker) to analyze all remaining matchups
3. Compile their analysis and launch the bracket-predictor agent to synthesize the final bracket
4. Present the complete bracket prediction with confidence levels

Make bold picks where the data supports it. This bracket should be record-breaking.
