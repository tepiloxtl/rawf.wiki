# Response pagination

These APIs returns paginated responses:
* GetUserCompletionProgress
* GetUserWantToPlayList
* [!] GetUserRecentlyPlayedGames
* GetUsersIFollow
* GetUsersFollowingMe
* GetGameLeaderboards
* GetLeaderboardEntries
* GetUserGameLeaderboards
* [!] GetGameList
* [!] GetAchievementUnlocks
* GetComments
* GetRecentGameAwards
* [!] GetTicketData

All of the endpoints accepts alongside their own specific arguments, `c` for amount of entries returned per response, and `o` for amount of entries to skip

Most of them follows common response format of
`"Count": 20,`
`"Total": 120,`
`"Results": []`

Endpoints with [!] next to them returns only what would be inside the `Results` list, omitting `Count` and `Total` entirely. From what I know they were once not paginated, but were updated in response to growing site popularity, and were left as is to not break old software?

Some results may also report `Total` count thats inconsistent with whats actually being returned. So far I've found `GetGameLeaderboards` to do so, because of hidden leaderboards. https://github.com/RetroAchievements/RAWeb/issues/3090

# Date and timezones

Out of all endpoints, most of them returns date and time in either `2023-10-27T02:52:34+00:00` or `2023-10-27 00:30:04`. While it does look like site tries to do something "smart" with dates (maybe tracking user/requester timezone and returning time in that zone), but in fact, it seems that all times are returned in UTC-0? This requires more inquiry.  
There are other time formats too, like `2023-12-27T13:51:14.000000Z` here and there too  
I'm being told these are also because of keeping legacy API consistent