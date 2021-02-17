#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Goals](./TinyLife-Goals.md 'TinyLife.Goals').[JobType](./JobType.md 'TinyLife.Goals.JobType')
## JobType.OffWorkDays Field
A set of [System.DayOfWeek](https://docs.microsoft.com/en-us/dotnet/api/System.DayOfWeek 'System.DayOfWeek') values which are days off of this job.  
On [Weekday](./GameImpl-Weekday.md 'TinyLife.GameImpl.Weekday')s contained in this list, the [WorkHours](./JobType-WorkHours.md 'TinyLife.Goals.JobType.WorkHours') don't apply.  
```csharp
public readonly DayOfWeek[] OffWorkDays;
```
#### Field Value
[System.DayOfWeek](https://docs.microsoft.com/en-us/dotnet/api/System.DayOfWeek 'System.DayOfWeek')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
