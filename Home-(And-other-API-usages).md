Welcome to the AI-project wiki!

### `nba.py` Usage:
```python
import nba_py 
import requests 

scores = 'http://stats.nba.com/stats/scoreboard/?GameDate=11/27/18&LeagueID=00&DayOffset=0'
response = requests.get(scores)
headers = response.json()
```