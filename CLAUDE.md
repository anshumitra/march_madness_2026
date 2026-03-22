# March Madness 2026 Bracket Predictor

An AI-powered multi-agent system for predicting the 2026 NCAA Men's Basketball Tournament.

## Agent Team (6 Agents)

| Agent | Role | Specialty |
|-------|------|-----------|
| `data-analyst` | Statistical analysis | KenPom ratings, efficiency metrics, shooting splits, advanced stats |
| `historical-trends` | Historical patterns | 40 years of tournament data, upset frequencies, championship profiles |
| `player-scout` | Player evaluation | Star power ratings, matchup advantages, injury impacts |
| `matchup-analyzer` | Style matchups | Pace/tempo, inside/outside balance, coaching, stylistic advantages |
| `momentum-tracker` | Narratives & intangibles | Hot streaks, Cinderella energy, coaching pedigree, team of destiny |
| `bracket-predictor` | Master synthesizer | Combines all 5 agents into final bracket (uses Opus model) |

## Data Files

All in `data/` directory:
- `bracket_2026.json` - Complete bracket with all 4 regions and first round results
- `team_rankings.json` - Power rankings for all 32 remaining teams with KenPom data
- `key_players.json` - Top 36 players with stats, narratives, and full injury report
- `historical_upsets.json` - Upset rates by seed, round patterns, championship rules

## Usage

Run `/predict` to execute the full prediction pipeline, or talk to individual agents:
- "Ask the data-analyst to compare Duke vs TCU statistically"
- "Ask the momentum-tracker which teams have Cinderella energy"
- "Ask the bracket-predictor to generate the full bracket"

## Tournament Status (as of March 21, 2026)

First round complete. Second round games happening March 21-22.
- **Upsets so far**: #11 VCU over #6 UNC, #11 Texas over #6 BYU, #12 High Point over #5 Wisconsin, #10 Texas A&M over #7 Saint Mary's
- **Close calls**: #1 Duke trailed #16 Siena at halftime, #7 Kentucky needed OT
- **Dominant performances**: Florida 114-55, Purdue 104-71, UConn's Reed 31pts/27reb
