# ScheduledTaskCompletedEventArgs(*T*).State Property 
 

Gets an arbitrary state object.

**Namespace:**&nbsp;<a href="d33a669c-284c-a5f6-7523-48f6490eef18">NerdyDuck.Scheduler</a><br />**Assembly:**&nbsp;NerdyDuck.Scheduler (in NerdyDuck.Scheduler.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public Object State { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property State As Object
	Get
```

**C++**<br />
``` C++
public:
property Object^ State {
	Object^ get ();
}
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />The return value of the executed task. May be a null reference (`Nothing` in Visual Basic).

## See Also


#### Reference
<a href="d6ea7d2e-b4fe-c172-ea14-976b1ae4a4c6">ScheduledTaskCompletedEventArgs(T) Class</a><br /><a href="d33a669c-284c-a5f6-7523-48f6490eef18">NerdyDuck.Scheduler Namespace</a><br />
