#### [Tiny Life](Home 'Home')
### [TinyLife.Goals](TinyLife_Goals 'TinyLife.Goals')
## Job Class
A job is a kind of work that a [Person](Job#TinyLife_Goals_Job_Person 'TinyLife.Goals.Job.Person') can have.  
The person's current job is accessible using [Job](Person#TinyLife_Objects_Person_Job 'TinyLife.Objects.Person.Job').  
A job instance is constructed from its underlying [JobType](JobType 'TinyLife.Goals.JobType').  
```csharp
public class Job : MLEM.Misc.GenericDataHolder
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Job  
### Constructors
<a name='TinyLife_Goals_Job_Job(TinyLife_Goals_JobType_TinyLife_Objects_Person)'></a>
## Job.Job(JobType, Person) Constructor
Creates a new job from the given settings  
```csharp
public Job(TinyLife.Goals.JobType type, TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Goals_Job_Job(TinyLife_Goals_JobType_TinyLife_Objects_Person)_type'></a>
`type` [JobType](JobType 'TinyLife.Goals.JobType')  
The underlying job type
  
<a name='TinyLife_Goals_Job_Job(TinyLife_Goals_JobType_TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that should have this job
  
  
### Fields
<a name='TinyLife_Goals_Job_MaxLevel'></a>
## Job.MaxLevel Field
The maximum level that a [Job](Job 'TinyLife.Goals.Job') can have.  
A job's level goes from 0 to this value, inclusively.  
```csharp
public const int MaxLevel = 9;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Goals_Job_Type'></a>
## Job.Type Field
The underlying [JobType](JobType 'TinyLife.Goals.JobType') that this job results from  
```csharp
public readonly JobType Type;
```
#### Field Value
[JobType](JobType 'TinyLife.Goals.JobType')
  
### Properties
<a name='TinyLife_Goals_Job_CurrentHourlyPay'></a>
## Job.CurrentHourlyPay Property
The amount of tiny bucks that this job pays per hour. This is based on [HourlyPay](JobType#TinyLife_Goals_JobType_HourlyPay 'TinyLife.Goals.JobType.HourlyPay') and the current [Level](Job#TinyLife_Goals_Job_Level 'TinyLife.Goals.Job.Level').  
```csharp
public float CurrentHourlyPay { get; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Goals_Job_Level'></a>
## Job.Level Property
The current level that this job is at.  
Note that the default level is 0, and the level goes up to a maximum of [MaxLevel](Job#TinyLife_Goals_Job_MaxLevel 'TinyLife.Goals.Job.MaxLevel').  
```csharp
public int Level { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Goals_Job_Performance'></a>
## Job.Performance Property
This job's current performance, ranging from 0 to 1, representing the percentage of work performance.  
The default value is 0.5.  
```csharp
public float Performance { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Goals_Job_Person'></a>
## Job.Person Property
The [Person](Job#TinyLife_Goals_Job_Person 'TinyLife.Goals.Job.Person') that currently has this job  
```csharp
public TinyLife.Objects.Person Person { get; set; }
```
#### Property Value
[Person](Person 'TinyLife.Objects.Person')
  
### Methods
<a name='TinyLife_Goals_Job_AddLevel(int)'></a>
## Job.AddLevel(int) Method
Adds (or removes) the given amount of levels to this job's [Level](Job#TinyLife_Goals_Job_Level 'TinyLife.Goals.Job.Level').  
Note that the level value is automatically clamped between 0 and [MaxLevel](Job#TinyLife_Goals_Job_MaxLevel 'TinyLife.Goals.Job.MaxLevel'), inclusively.  
```csharp
public void AddLevel(int level);
```
#### Parameters
<a name='TinyLife_Goals_Job_AddLevel(int)_level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The level to add to this job's current level
  
  
<a name='TinyLife_Goals_Job_AddPerformance(float)'></a>
## Job.AddPerformance(float) Method
Adds (or removes) the given amount of performance to this job's [Performance](Job#TinyLife_Goals_Job_Performance 'TinyLife.Goals.Job.Performance').  
If the total [Performance](Job#TinyLife_Goals_Job_Performance 'TinyLife.Goals.Job.Performance') rolls over (below 0 or above 1), [AddLevel(int)](Job#TinyLife_Goals_Job_AddLevel(int) 'TinyLife.Goals.Job.AddLevel(int)') is called and the performace is reset accordingly.  
```csharp
public void AddPerformance(float performance);
```
#### Parameters
<a name='TinyLife_Goals_Job_AddPerformance(float)_performance'></a>
`performance` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount to add or remove to the current performance
  
  
<a name='TinyLife_Goals_Job_HasRequiredPromotionSkills()'></a>
## Job.HasRequiredPromotionSkills() Method
Checks whether this job's [Person](Job#TinyLife_Goals_Job_Person 'TinyLife.Goals.Job.Person') has all of the [RequiredPromotionSkills](JobType#TinyLife_Goals_JobType_RequiredPromotionSkills 'TinyLife.Goals.JobType.RequiredPromotionSkills')
```csharp
public bool HasRequiredPromotionSkills();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the skills required for promotion are present
  
<a name='TinyLife_Goals_Job_Update(System_TimeSpan)'></a>
## Job.Update(TimeSpan) Method
Updates this job, changing the [Performance](Job#TinyLife_Goals_Job_Performance 'TinyLife.Goals.Job.Performance') and [Level](Job#TinyLife_Goals_Job_Level 'TinyLife.Goals.Job.Level') according to this job's person's current actions.  
This is called in [Update(GameTime, TimeSpan, GameSpeed)](Person#TinyLife_Objects_Person_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)').  
```csharp
public void Update(System.TimeSpan passedInGame);
```
#### Parameters
<a name='TinyLife_Goals_Job_Update(System_TimeSpan)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed in game since the last update
  
  
<a name='TinyLife_Goals_Job_Validate(TinyLife_Objects_Person)'></a>
## Job.Validate(Person) Method
This method is called when this object is loaded from disk.  
```csharp
public bool Validate(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Goals_Job_Validate(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
