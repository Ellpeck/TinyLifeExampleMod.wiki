#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Goals](./TinyLife-Goals.md 'TinyLife.Goals').[JobType](./JobType.md 'TinyLife.Goals.JobType')
## JobType.IsTimeToWork(System.Nullable&lt;System.TimeSpan&gt;) Method
Returns whether the given time (or the game's current time) is in the bounds of [WorkHours](./JobType-WorkHours.md 'TinyLife.Goals.JobType.WorkHours') and outside of the bounds of [OffWorkDays](./JobType-OffWorkDays.md 'TinyLife.Goals.JobType.OffWorkDays').  
If this method returns true, [TinyLife.Actions.WorkAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.WorkAction 'TinyLife.Actions.WorkAction') can be started.  
```csharp
public bool IsTimeToWork(System.Nullable<System.TimeSpan> time=null);
```
#### Parameters
<a name='TinyLife-Goals-JobType-IsTimeToWork(System-Nullable-System-TimeSpan-)-time'></a>
`time` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The current time. Defaults to [CurrentTime](./GameImpl-CurrentTime.md 'TinyLife.GameImpl.CurrentTime').  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if it is time to work, false otherwise  
