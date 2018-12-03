Welcome to the AI-project wiki!

### `nba.py` Usage:
1. Manually getting stats using `requests`
```python
import nba_py 
import requests 

scores = 'http://stats.nba.com/stats/scoreboard/?GameDate=11/27/18&LeagueID=00&DayOffset=0'
response = requests.get(scores)
headers = response.json()
```
2. Using the nba_py endpoint [Documentation](https://www.slothparadise.com/nba_py-documentation/):
```python
[IN] 
boxscore_summary = game.BoxscoreSummary("0021600457")
print(boxscore_summary.other_stats())

[OUT] 
[{
 u'LEAD_CHANGES': 5, 
 u'TOTAL_TURNOVERS': 12, 
 u'TEAM_REBOUNDS': 16, 
 u'PTS_FB': 3, 
 u'PTS_2ND_CHANCE': 17, 
 u'LEAGUE_ID': u'00', 
 u'TEAM_ABBREVIATION': u'CLE', 
 u'TIMES_TIED': 11, 
 u'TEAM_TURNOVERS': 0, 
 u'LARGEST_LEAD': 2, 
 u'TEAM_ID': 1610612739, 
 u'PTS_OFF_TO': 14, 
 u'PTS_PAINT': 44, 
 u'TEAM_CITY': u'Cleveland'
 }, 
 {
 u'LEAD_CHANGES': 4, 
 u'TOTAL_TURNOVERS': 20, 
 u'TEAM_REBOUNDS': 9, 
 u'PTS_FB': 16, 
 u'PTS_2ND_CHANCE': 8, 
 u'LEAGUE_ID': u'00', 
 u'TEAM_ABBREVIATION': u'GSW', 
 u'TIMES_TIED': 11, 
 u'TEAM_TURNOVERS': 1, 
 u'LARGEST_LEAD': 14, 
 u'TEAM_ID': 1610612744, 
 u'PTS_OFF_TO': 21, 
 u'PTS_PAINT': 50, 
 u'TEAM_CITY': u'Golden State'
}]
```