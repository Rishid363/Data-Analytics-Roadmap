# Project 2: Team Performance and Match Strategy Analysis

## Scenario
A cricket team has inconsistent results. Coaches want evidence about batting consistency, bowling efficiency, player combinations, venues and match situations.

## Dataset
Use a licensed/public ball-by-ball or match-level dataset. Record source, license, seasons and row grain. Possible fields: match_id, date, venue, innings, batting_team, bowling_team, batter, bowler, runs_batter, extras, total_runs, wicket_type, over, ball and result. Not every source contains all fields.

## Business questions
1. Which batters are consistent? Compare innings, average, strike rate and variability, not runs alone.
2. Batting performance in powerplay, middle and death?
3. Best bowlers by phase? Compare economy, wickets and sample size.
4. Venue scoring and chasing patterns?
5. Is toss decision associated with winning? Association is not causation.
6. Most productive partnerships?
7. Effective player combinations?
8. Patterns in losses: early wickets, low death scoring, expensive overs or chasing issues?
9. Do findings vary by season, opponent or format?

For T20, define powerplay overs 1–6, middle 7–15 and death 16–20. State the convention and adapt to other formats.

Metrics: batting average = runs/dismissals (handle not-outs); strike rate = runs/balls faced × 100; bowling economy = runs conceded/overs (calculate legal balls correctly); bowling strike rate = legal balls/bowler-credited wickets. Also analyse partnership runs/balls, run rate and wickets lost by phase.

Use SQL for phase summaries/rankings, pandas for cleaning/EDA, Power BI for player/phase/venue/result dashboards, and a final evidence-based strategy report.

Caveats: format, role, batting position, opponent strength, sample size, rain-shortened matches, extras and scoring rules. Avoid comparing raw totals across unequal opportunities.
