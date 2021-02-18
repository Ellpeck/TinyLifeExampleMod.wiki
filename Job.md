#### [Tiny Life](Home 'Home')
### [TinyLife.Goals](TinyLife-Goals 'TinyLife.Goals')
## Job Class
A job is a kind of work that a [Person](Job-Person 'TinyLife.Goals.Job.Person') can have.  
The person's current job is accessible using [Job](Person-Job 'TinyLife.Objects.Person.Job').  
A job instance is constructed from its underlying [JobType](JobType 'TinyLife.Goals.JobType').  
```csharp
public class Job : MLEM.Misc.GenericDataHolder
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Job  
### Constructors
- [Job(TinyLife.Goals.JobType, TinyLife.Objects.Person)](Job-Job(JobType_Person) 'TinyLife.Goals.Job.Job(TinyLife.Goals.JobType, TinyLife.Objects.Person)')
### Fields
- [Type](Job-Type 'TinyLife.Goals.Job.Type')
### Properties
- [CurrentHourlyPay](Job-CurrentHourlyPay 'TinyLife.Goals.Job.CurrentHourlyPay')
- [Level](Job-Level 'TinyLife.Goals.Job.Level')
- [Performance](Job-Performance 'TinyLife.Goals.Job.Performance')
- [Person](Job-Person 'TinyLife.Goals.Job.Person')
### Methods
- [AddLevel(int)](Job-AddLevel(int) 'TinyLife.Goals.Job.AddLevel(int)')
- [AddPerformance(float)](Job-AddPerformance(float) 'TinyLife.Goals.Job.AddPerformance(float)')
- [Update(System.TimeSpan)](Job-Update(TimeSpan) 'TinyLife.Goals.Job.Update(System.TimeSpan)')
- [Validate(TinyLife.Objects.Person)](Job-Validate(Person) 'TinyLife.Goals.Job.Validate(TinyLife.Objects.Person)')
