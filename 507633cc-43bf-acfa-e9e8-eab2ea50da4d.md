# Schedule.DayInMonthOrInterval Property 
 

Gets the calendrical day in a month when a schedule is due, or the interval in days or weeks after which a schedule of type <a href="3ff70f18-0a1c-9846-5d13-b9d1a5c1000d">Daily</a> or <a href="3ff70f18-0a1c-9846-5d13-b9d1a5c1000d">Weekly</a> is due.

**Namespace:**&nbsp;<a href="d33a669c-284c-a5f6-7523-48f6490eef18">NerdyDuck.Scheduler</a><br />**Assembly:**&nbsp;NerdyDuck.Scheduler (in NerdyDuck.Scheduler.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
public Nullable<short> DayInMonthOrInterval { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property DayInMonthOrInterval As Nullable(Of Short)
	Get
```

**C++**<br />
``` C++
public:
property Nullable<short> DayInMonthOrInterval {
	Nullable<short> get ();
}
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/b3h38hb0" target="_blank">Nullable</a>(<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a>)<br />If <a href="f2235d1f-5b91-5656-8352-46327efc3e99">ScheduleType</a> is <a href="3ff70f18-0a1c-9846-5d13-b9d1a5c1000d">MonthlyDay</a>, a positive value means the calendrical day in the month, 0 means the last day in the month, and negative values mean the last day in the month minus the value (second to last, and so on). If <a href="f2235d1f-5b91-5656-8352-46327efc3e99">ScheduleType</a> is <a href="3ff70f18-0a1c-9846-5d13-b9d1a5c1000d">Daily</a> or <a href="3ff70f18-0a1c-9846-5d13-b9d1a5c1000d">Weekly</a>, a positive value specifying the interval of days or weeks; otherwise, a null reference (`Nothing` in Visual Basic).

## See Also


#### Reference
<a href="497767fe-a022-0b5e-e624-705d84b81f8b">Schedule Class</a><br /><a href="d33a669c-284c-a5f6-7523-48f6490eef18">NerdyDuck.Scheduler Namespace</a><br />
