# IPL Team & Player Performance Dashboard (Excel)

## Overview
An interactive Excel dashboard analysing IPL-style T20 data: 60 matches (22 March to 19 May 2025), 8 teams, 33 players and 8 venues. It has a team view and a player view built with a data model, PivotTables, PivotCharts and slicers.

> This is a practice project on sample data, not an official IPL record.

## Dashboard Preview
![Team dashboard](images/team_dashboard.png)
![Player dashboard](images/player_dashboard.png)

## Business Problem
A franchise's coaching and analytics staff need one place to compare team and player performance. Match, player, team and venue data sit in separate tables, which makes comparison slow and error-prone.

## Objectives
- Compare teams on matches, wins, runs and wickets
- Identify leading run scorers and wicket takers
- Compare batting strike rate and bowling economy
- See how matches are spread across venues and how they are won

## Key Questions
1. Which teams win and score the most?
2. Which players contribute the most with bat and ball?
3. Does winning the toss relate to winning the match?
4. Do scoring levels differ between teams and venues?

## Dataset
| Table | Type | Rows | Contents |
|---|---|---|---|
| fact_match | Fact | 60 | Date, venue, teams, toss, winner, runs, wickets, overs |
| fact_player | Fact | 201 | Runs, balls, boundaries, overs, wickets, economy per player per match |
| dim_team | Dimension | 8 | Captain, coach, home ground, owner |
| dim_player | Dimension | 33 | Team, role, nationality, age, styles |
| dim_venue | Dimension | 10 | Venue, city, capacity |

## Tools and Skills
Microsoft Excel, Power Query, Power Pivot (star-schema data model), DAX, PivotTables, PivotCharts, slicers, GETPIVOTDATA.

## Process
1. Loaded the source tables with Power Query
2. Built a data model linking fact and dimension tables
3. Created DAX measures (total runs, total wickets, matches played, strike rate)
4. Summarised with PivotTables
5. Designed the team and player dashboards

## Insights (from the raw tables)
- 20,944 runs were scored in 60 matches, about 175 per team innings.
- Royal Challengers Bengaluru had the highest average score (182.6); Mumbai Indians the lowest (170.8).
- In the player records, Virat Kohli leads with 982 runs, ahead of Yashasvi Jaiswal (608) and Jos Buttler (597).
- Jasprit Bumrah leads with 25 wickets, ahead of Arshdeep Singh (19) and Deepak Chahar (17).

## Data Limitations
- In 10 of 60 matches, the recorded winner is not one of the two teams playing, so win-based conclusions are unreliable.
- Player records do not cover every performance (7,463 player runs against 20,944 match runs).

## Repository Structure
```
ipl-performance-dashboard/
├── README.md
├── dashboard/
│   └── IPL_Performance_Dashboard.xlsx
└── images/
    ├── team_dashboard.png
    └── player_dashboard.png
```

## How to Use
Download the workbook, open it in desktop Excel, and use the slicers on the dashboards to filter.
- In the current dashboard, team matches, wins, runs and wickets only cover matches where the team is listed as Team1, and runs and wickets include the opponent's.
- The venue chart counts teams rather than matches, Win Type sums runs rather than counting matches, and the Economy card is a sum, not a rate.
- The Total Teams card shows 0 although the data has 8 teams, and the strike rate chart also plots a sum of strike rates, which is not a meaningful measure.
