# March Madness 2026 Bracket Predictor

An AI-powered multi-agent system that predicts the 2026 NCAA Men's Basketball Tournament using Claude Code and 6 specialized agents working in parallel.

## What This Does

Runs a full bracket prediction pipeline by dispatching 5 specialist agents simultaneously to analyze every remaining matchup, then synthesizes their analysis into a final bracket prediction through a master bracket-predictor agent.

## The Agent Team

| Agent | Role | What It Analyzes |
|-------|------|-----------------|
| **Data Analyst** | Statistical analysis | KenPom rankings, efficiency metrics, shooting splits, predicted margins |
| **Historical Trends** | Pattern matching | 40 years of tournament data, upset frequencies, seed matchup history, championship profiles |
| **Player Scout** | Talent evaluation | Star power, individual matchups, injury impacts, best-player-on-court analysis |
| **Matchup Analyzer** | Style breakdowns | Pace/tempo conflicts, inside vs outside, coaching edges, stylistic advantages |
| **Momentum Tracker** | Narratives & intangibles | Hot streaks, Cinderella energy, letdown risks, team-of-destiny factors |
| **Bracket Predictor** | Master synthesizer | Combines all 5 agents' analysis into the final bracket from Round of 32 through the championship |

## How It Works

1. All 4 data files in `data/` are loaded (bracket state, team rankings, key players, historical upsets)
2. 5 specialist agents launch **in parallel**, each reading the data and producing a full analysis of all 16 second-round matchups
3. The momentum tracker also performs live web searches for real-time results, injury updates, and narrative context
4. Once all 5 agents report back, the bracket-predictor agent synthesizes their analysis — resolving split decisions, weighing confidence levels, and projecting the full bracket through the championship
5. The final bracket is presented with confidence scores, upset picks, and bold differentiators

## Data Files

| File | Contents |
|------|----------|
| `data/bracket_2026.json` | Complete bracket with all 4 regions, first-round results, and second-round matchups |
| `data/team_rankings.json` | Power rankings for all 32 remaining teams with KenPom data, strengths, and weaknesses |
| `data/key_players.json` | Top 36 players with stats, narratives, and full injury report |
| `data/historical_upsets.json` | Upset rates by seed matchup (1985-2025), round patterns, and championship rules |

## Usage

```
/predict
```

Runs the full 6-agent pipeline. Takes 3-5 minutes as agents work in parallel.

## 2026 Prediction Results

**Champion: Arizona (1-seed, West)**

Final Four: Arizona, Duke, Michigan, Houston

### Bold Picks
- Houston over Florida in the Elite Eight (defending champs upset by elite defense)
- VCU over Illinois in the Second Round (record-breaking 19-point comeback Cinderella)
- St. John's over Kansas (20-1 streak + Pitino in March)
- Tennessee over Virginia (#1 offensive rebounding + Ament's lottery-pick talent)
- Arizona as champion over Duke and Florida (32-2, fully healthy, zero weaknesses)

Bracket Confidence: **80/100**
