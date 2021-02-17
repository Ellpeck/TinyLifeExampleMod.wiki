#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Goals](./TinyLife-Goals.md 'TinyLife.Goals')
## JobType Class
A job type is a singleton containing various kinds of data for a [Job](./Job.md 'TinyLife.Goals.Job') instance.  
New jobs can be registered using [Register(TinyLife.Goals.JobType)](./JobType-Register(JobType).md 'TinyLife.Goals.JobType.Register(TinyLife.Goals.JobType)').  
```csharp
public class JobType : GenericDataHolder
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; JobType  
### Constructors
- [JobType(string, float, MonoGame.Extended.Range&lt;int&gt;, System.DayOfWeek[])](./JobType-JobType(string_float_Range-int-_DayOfWeek--).md 'TinyLife.Goals.JobType.JobType(string, float, MonoGame.Extended.Range&lt;int&gt;, System.DayOfWeek[])')
### Fields
- [HourlyPay](./JobType-HourlyPay.md 'TinyLife.Goals.JobType.HourlyPay')
- [Name](./JobType-Name.md 'TinyLife.Goals.JobType.Name')
- [OffWorkDays](./JobType-OffWorkDays.md 'TinyLife.Goals.JobType.OffWorkDays')
- [Types](./JobType-Types.md 'TinyLife.Goals.JobType.Types')
- [WorkHours](./JobType-WorkHours.md 'TinyLife.Goals.JobType.WorkHours')
### Methods
- [Construct(TinyLife.Objects.Person)](./JobType-Construct(Person).md 'TinyLife.Goals.JobType.Construct(TinyLife.Objects.Person)')
- [GetDisplayName(System.Nullable&lt;int&gt;)](./JobType-GetDisplayName(Nullable-int-).md 'TinyLife.Goals.JobType.GetDisplayName(System.Nullable&lt;int&gt;)')
- [IsTimeToWork(System.Nullable&lt;System.TimeSpan&gt;)](./JobType-IsTimeToWork(Nullable-TimeSpan-).md 'TinyLife.Goals.JobType.IsTimeToWork(System.Nullable&lt;System.TimeSpan&gt;)')
- [Register(TinyLife.Goals.JobType)](./JobType-Register(JobType).md 'TinyLife.Goals.JobType.Register(TinyLife.Goals.JobType)')
- [ToScheduleString()](./JobType-ToScheduleString().md 'TinyLife.Goals.JobType.ToScheduleString()')
