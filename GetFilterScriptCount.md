### GetFilterScriptCount();
Counts how much Filterscripts loaded.

Parameters:
* scriptname : Filterscript name to load.


**Example Usage :**
```pawn
public OnGameModeInit()
{
	printf("Total loaded Filterscripts : %d", GetFilterScriptCount());
	return 1;
}
```