# Schedule.GetNextDueDate Method 
 

Calculates the date and time when the task is due (again).

**Namespace:**&nbsp;<a href="d33a669c-284c-a5f6-7523-48f6490eef18">NerdyDuck.Scheduler</a><br />**Assembly:**&nbsp;NerdyDuck.Scheduler (in NerdyDuck.Scheduler.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public DateTimeOffset GetNextDueDate(
	DateTimeOffset currentDate,
	Nullable<DateTimeOffset> lastExecuted
)
```

**VB**<br />
``` VB
Public Function GetNextDueDate ( 
	currentDate As DateTimeOffset,
	lastExecuted As Nullable(Of DateTimeOffset)
) As DateTimeOffset
```

**C++**<br />
``` C++
public:
DateTimeOffset GetNextDueDate(
	DateTimeOffset currentDate, 
	Nullable<DateTimeOffset> lastExecuted
)
```


#### Parameters
&nbsp;<dl><dt>currentDate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">System.DateTimeOffset</a><br />The current date and time.</dd><dt>lastExecuted</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">System.Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>)<br />The date and time when the task was last executed. May be a null reference (`Nothing` in Visual Basic).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a> structure with the next date due.

## Remarks
*currentDate* is required as a parameter, so multiple <a href="497767fe-a022-0b5e-e624-705d84b81f8b">Schedule</a>s can be examined with exactly the same time.

## See Also


#### Reference
<a href="497767fe-a022-0b5e-e624-705d84b81f8b">Schedule Class</a><br /><a href="d33a669c-284c-a5f6-7523-48f6490eef18">NerdyDuck.Scheduler Namespace</a><br />
