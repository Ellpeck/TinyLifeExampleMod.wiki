#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Goals](./TinyLife-Goals.md 'TinyLife.Goals')
## Job Class
A job is a kind of work that a [Person](./Job-Person.md 'TinyLife.Goals.Job.Person') can have.  
The person's current job is accessible using [Job](./Person-Job.md 'TinyLife.Objects.Person.Job').  
A job instance is constructed from its underlying [JobType](./JobType.md 'TinyLife.Goals.JobType').  
```csharp
public class Job : GenericDataHolder
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Job  
### Constructors
- [Job(TinyLife.Goals.JobType, TinyLife.Objects.Person)](./Job-Job(JobType_Person).md 'TinyLife.Goals.Job.Job(TinyLife.Goals.JobType, TinyLife.Objects.Person)')
### Fields
- [Type](./Job-Type.md 'TinyLife.Goals.Job.Type')
### Properties
- [CurrentHourlyPay](./Job-CurrentHourlyPay.md 'TinyLife.Goals.Job.CurrentHourlyPay')
- [Level](./Job-Level.md 'TinyLife.Goals.Job.Level')
- [Performance](./Job-Performance.md 'TinyLife.Goals.Job.Performance')
- [Person](./Job-Person.md 'TinyLife.Goals.Job.Person')
### Methods
- [AddLevel(int)](./Job-AddLevel(int).md 'TinyLife.Goals.Job.AddLevel(int)')
- [AddPerformance(float)](./Job-AddPerformance(float).md 'TinyLife.Goals.Job.AddPerformance(float)')
- [Update(System.TimeSpan)](./Job-Update(TimeSpan).md 'TinyLife.Goals.Job.Update(System.TimeSpan)')
- [Validate(TinyLife.Objects.Person)](./Job-Validate(Person).md 'TinyLife.Goals.Job.Validate(TinyLife.Objects.Person)')
