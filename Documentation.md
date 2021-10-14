<a name='assembly'></a>
# Documentation

## Contents

- [Auth](#T-NFL-Com-Auth 'NFL.Com.Auth')
  - [GetAuth()](#M-NFL-Com-Auth-GetAuth 'NFL.Com.Auth.GetAuth')
- [Const](#T-NFL-ESPN-Fantasy-Const 'NFL.ESPN.Fantasy.Const')
  - [nflTeamIdToNFLTeam](#F-NFL-ESPN-Fantasy-Const-nflTeamIdToNFLTeam 'NFL.ESPN.Fantasy.Const.nflTeamIdToNFLTeam')
  - [nflTeamIdToNFLTeamAbbreviation](#F-NFL-ESPN-Fantasy-Const-nflTeamIdToNFLTeamAbbreviation 'NFL.ESPN.Fantasy.Const.nflTeamIdToNFLTeamAbbreviation')
- [CurrentData](#T-NFL-Com-CurrentData 'NFL.Com.CurrentData')
  - [GetData(auth)](#M-NFL-Com-CurrentData-GetData-NFL-Com-Auth- 'NFL.Com.CurrentData.GetData(NFL.Com.Auth)')
- [Match](#T-NFL-Com-Match 'NFL.Com.Match')
  - [GetMatch(auth,matchid)](#M-NFL-Com-Match-GetMatch-NFL-Com-Auth,System-String- 'NFL.Com.Match.GetMatch(NFL.Com.Auth,System.String)')
- [MatchesList](#T-NFL-Com-MatchesList 'NFL.Com.MatchesList')
  - [GetMatchs(auth,matchid)](#M-NFL-Com-MatchesList-GetMatchs-NFL-Com-Auth,System-String[]- 'NFL.Com.MatchesList.GetMatchs(NFL.Com.Auth,System.String[])')
- [Rosters](#T-NFL-ESPN-Fantasy-Rosters 'NFL.ESPN.Fantasy.Rosters')
  - [GetRosters(leagueid,season)](#M-NFL-ESPN-Fantasy-Rosters-GetRosters-System-String,System-Int32- 'NFL.ESPN.Fantasy.Rosters.GetRosters(System.String,System.Int32)')
- [Scoreboard](#T-NFL-ESPN-Fantasy-Scoreboard 'NFL.ESPN.Fantasy.Scoreboard')
  - [GetScore(leagueid,season)](#M-NFL-ESPN-Fantasy-Scoreboard-GetScore-System-String,System-Int32- 'NFL.ESPN.Fantasy.Scoreboard.GetScore(System.String,System.Int32)')
- [Standings](#T-NFL-Com-Standings 'NFL.Com.Standings')
  - [GetStandings(auth,week,season,seasonType)](#M-NFL-Com-Standings-GetStandings-NFL-Com-Auth,System-Int32,System-Int32,System-String- 'NFL.Com.Standings.GetStandings(NFL.Com.Auth,System.Int32,System.Int32,System.String)')
- [Week](#T-NFL-Com-Week 'NFL.Com.Week')
  - [GetWeek(auth,week,season,seasonType)](#M-NFL-Com-Week-GetWeek-NFL-Com-Auth,System-Int32,System-Int32,System-String- 'NFL.Com.Week.GetWeek(NFL.Com.Auth,System.Int32,System.Int32,System.String)')

<a name='T-NFL-Com-Auth'></a>
## Auth `type`

##### Namespace

NFL.Com

##### Summary

Authentication for NFL.com API. Refresh every hour.

<a name='M-NFL-Com-Auth-GetAuth'></a>
### GetAuth() `method`

##### Summary

Creates an authentication token. Must pass through other requests.

##### Parameters

This method has no parameters.

<a name='T-NFL-ESPN-Fantasy-Const'></a>
## Const `type`

##### Namespace

NFL.ESPN.Fantasy

##### Summary

Constant data for ESPN Fantasy

<a name='F-NFL-ESPN-Fantasy-Const-nflTeamIdToNFLTeam'></a>
### nflTeamIdToNFLTeam `constants`

<a name='F-NFL-ESPN-Fantasy-Const-nflTeamIdToNFLTeamAbbreviation'></a>
### nflTeamIdToNFLTeamAbbreviation `constants`

<a name='T-NFL-Com-CurrentData'></a>
## CurrentData `type`

##### Namespace

NFL.Com

##### Summary

Fetches data from NFL.com about the current week and season.

<a name='M-NFL-Com-CurrentData-GetData-NFL-Com-Auth-'></a>
### GetData(auth) `method`

##### Summary

Fetches data from NFL.com about the current week and season.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| auth | [NFL.Com.Auth](#T-NFL-Com-Auth 'NFL.Com.Auth') | Authentication from the Auth class |

<a name='T-NFL-Com-Match'></a>
## Match `type`

##### Namespace

NFL.Com

##### Summary

Data on a match from NFL.com

<a name='M-NFL-Com-Match-GetMatch-NFL-Com-Auth,System-String-'></a>
### GetMatch(auth,matchid) `method`

##### Summary

Fetches data for a match from NFL.com

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| auth | [NFL.Com.Auth](#T-NFL-Com-Auth 'NFL.Com.Auth') | Authentication from the Auth class |
| matchid | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | ID of a match. Unique to NFL.com. Fetch current matches from NFL.Com.Week class. |

<a name='T-NFL-Com-MatchesList'></a>
## MatchesList `type`

##### Namespace

NFL.Com

##### Summary

Data for multiple matches from NFL.com. Same as Match class but for multiple matches

<a name='M-NFL-Com-MatchesList-GetMatchs-NFL-Com-Auth,System-String[]-'></a>
### GetMatchs(auth,matchid) `method`

##### Summary

Fetches data for matchs from NFL.com.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| auth | [NFL.Com.Auth](#T-NFL-Com-Auth 'NFL.Com.Auth') | Authentication from the Auth class |
| matchid | [System.String[]](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String[] 'System.String[]') | IDs of matches. Unique to NFL.com. Fetch current matches from NFL.Com.Week class. |

<a name='T-NFL-ESPN-Fantasy-Rosters'></a>
## Rosters `type`

##### Namespace

NFL.ESPN.Fantasy

##### Summary

Roster data for all teams

<a name='M-NFL-ESPN-Fantasy-Rosters-GetRosters-System-String,System-Int32-'></a>
### GetRosters(leagueid,season) `method`

##### Summary

Gets rosters for all teams from league

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| leagueid | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | ID of league. Found in league URL. Must be viewable to the public. |
| season | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Year of season. |

<a name='T-NFL-ESPN-Fantasy-Scoreboard'></a>
## Scoreboard `type`

##### Namespace

NFL.ESPN.Fantasy

##### Summary

Gets scoreboard info from league

<a name='M-NFL-ESPN-Fantasy-Scoreboard-GetScore-System-String,System-Int32-'></a>
### GetScore(leagueid,season) `method`

##### Summary

Fetches scoreboard data from ESPN Fantasy.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| leagueid | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | ID of league. Found in league URL. Must be viewable to the public. |
| season | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Year of season. |

<a name='T-NFL-Com-Standings'></a>
## Standings `type`

##### Namespace

NFL.Com

##### Summary

Current NFL standings from NFL.com

<a name='M-NFL-Com-Standings-GetStandings-NFL-Com-Auth,System-Int32,System-Int32,System-String-'></a>
### GetStandings(auth,week,season,seasonType) `method`

##### Summary

Fetches current standings from NFL.com.

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| auth | [NFL.Com.Auth](#T-NFL-Com-Auth 'NFL.Com.Auth') | Authentication from the Auth class |
| week | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Week of standings to get. Fetch from the CurrentData class. |
| season | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Year of season. Fetch from the CurrentData class. |
| seasonType | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Fetch from the CurrentData class. |

<a name='T-NFL-Com-Week'></a>
## Week `type`

##### Namespace

NFL.Com

##### Summary

Information for the week's matches

<a name='M-NFL-Com-Week-GetWeek-NFL-Com-Auth,System-Int32,System-Int32,System-String-'></a>
### GetWeek(auth,week,season,seasonType) `method`

##### Summary

Fetches match data from a week from NFL.com

##### Returns



##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| auth | [NFL.Com.Auth](#T-NFL-Com-Auth 'NFL.Com.Auth') | Authentication from the Auth class |
| week | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Week of standings to get. Fetch from the CurrentData class. |
| season | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Year of season. Fetch from the CurrentData class. |
| seasonType | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Fetch from the CurrentData class. |
