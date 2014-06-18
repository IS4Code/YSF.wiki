SetPlayerAdmin(playerid, bool:admin);

Sets a player as RCON. (Logins him into RCON)

`CMD:rconlogout(playerid, params[])`
`{`
`    if(IsPlayerAdmin(playerid)) SetPlayerAdmin(playerid, false);`
`}`