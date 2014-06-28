### GetActiveTimers();
Counts how many timers running.

**Parameters:**
* This function hasn't any parameters.

**Return Values:**
* Returns 0 if server version unknown.
* Returns server's active timers running.


**Example Usage :**
```pawn
public OnGameModeInit()
{
	printf("Total active timers : %d", GetActiveTimers());
	return 1;
}
```