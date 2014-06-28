### GetActiveTimers();
Counts how many timers running.

Parameters:
* This function hasn't any parameters.


**Example Usage :**
```pawn
public OnGameModeInit()
{
	printf("Total active timers : %d", GetActiveTimers());
	return 1;
}
```