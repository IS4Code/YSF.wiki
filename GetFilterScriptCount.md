### GetFilterScriptCount();
Counts how much Filterscripts loaded.

Parameters:
* This function hasn't any parameters.


**Example Usage :**
```pawn
public OnGameModeInit()
{
	printf("Total loaded Filterscripts : %d", GetFilterScriptCount());
	return 1;
}
```