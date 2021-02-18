#### [Tiny Life](Home 'Home')
### [TinyLife.Goals](TinyLife-Goals 'TinyLife.Goals').[JobType](JobType 'TinyLife.Goals.JobType')
## JobType.OffWorkDays Field
A set of [System.DayOfWeek](https://docs.microsoft.com/en-us/dotnet/api/System.DayOfWeek 'System.DayOfWeek') values which are days off of this job.  
On [Weekday](GameImpl-Weekday 'TinyLife.GameImpl.Weekday')s contained in this list, the [WorkHours](JobType-WorkHours 'TinyLife.Goals.JobType.WorkHours') don't apply.  
```csharp
public readonly DayOfWeek[] OffWorkDays;
```
#### Field Value
[System.DayOfWeek](https://docs.microsoft.com/en-us/dotnet/api/System.DayOfWeek 'System.DayOfWeek')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
