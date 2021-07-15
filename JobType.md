#### [Tiny Life](Home 'Home')
### [TinyLife.Goals](TinyLife_Goals 'TinyLife.Goals')
## JobType Class
A job type is a singleton containing various kinds of data for a [Job](Job 'TinyLife.Goals.Job') instance.  
New jobs can be registered using [Register(JobType)](JobType#TinyLife_Goals_JobType_Register(TinyLife_Goals_JobType) 'TinyLife.Goals.JobType.Register(TinyLife.Goals.JobType)').  
```csharp
public class JobType : MLEM.Misc.GenericDataHolder
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; JobType  
### Constructors
<a name='TinyLife_Goals_JobType_JobType(string_float_MonoGame_Extended_Range_int__System_DayOfWeek__)'></a>
## JobType.JobType(string, float, Range&lt;int&gt;, DayOfWeek[]) Constructor
Creates a new job type with the given settings  
```csharp
public JobType(string name, float hourlyPay, MonoGame.Extended.Range<int> workHours, params System.DayOfWeek[] offWorkDays);
```
#### Parameters
<a name='TinyLife_Goals_JobType_JobType(string_float_MonoGame_Extended_Range_int__System_DayOfWeek__)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the job
  
<a name='TinyLife_Goals_JobType_JobType(string_float_MonoGame_Extended_Range_int__System_DayOfWeek__)_hourlyPay'></a>
`hourlyPay` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The hourly wage that this job yields
  
<a name='TinyLife_Goals_JobType_JobType(string_float_MonoGame_Extended_Range_int__System_DayOfWeek__)_workHours'></a>
`workHours` [MonoGame.Extended.Range&lt;](https://docs.microsoft.com/en-us/dotnet/api/MonoGame.Extended.Range-1 'MonoGame.Extended.Range`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/MonoGame.Extended.Range-1 'MonoGame.Extended.Range`1')  
A range of hours to work each day
  
<a name='TinyLife_Goals_JobType_JobType(string_float_MonoGame_Extended_Range_int__System_DayOfWeek__)_offWorkDays'></a>
`offWorkDays` [System.DayOfWeek](https://docs.microsoft.com/en-us/dotnet/api/System.DayOfWeek 'System.DayOfWeek')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The days of the week that are off work
  
  
### Fields
<a name='TinyLife_Goals_JobType_HourlyPay'></a>
## JobType.HourlyPay Field
The amount of dollars that being at the job for an hour pays.  
In [TinyLife.Actions.WorkAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.WorkAction 'TinyLife.Actions.WorkAction'), this is automatically added to the household funds.  
```csharp
public readonly float HourlyPay;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Goals_JobType_Name'></a>
## JobType.Name Field
The name of this job type  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Goals_JobType_OffWorkDays'></a>
## JobType.OffWorkDays Field
A set of [System.DayOfWeek](https://docs.microsoft.com/en-us/dotnet/api/System.DayOfWeek 'System.DayOfWeek') values which are days off of this job.  
On [Weekday](GameImpl#TinyLife_GameImpl_Weekday 'TinyLife.GameImpl.Weekday')s contained in this list, the [WorkHours](JobType#TinyLife_Goals_JobType_WorkHours 'TinyLife.Goals.JobType.WorkHours') don't apply.  
```csharp
public readonly DayOfWeek[] OffWorkDays;
```
#### Field Value
[System.DayOfWeek](https://docs.microsoft.com/en-us/dotnet/api/System.DayOfWeek 'System.DayOfWeek')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Goals_JobType_Types'></a>
## JobType.Types Field
A registry of all [JobType](JobType 'TinyLife.Goals.JobType') instances in the game and mods.  
Register new jobs using [Register(JobType)](JobType#TinyLife_Goals_JobType_Register(TinyLife_Goals_JobType) 'TinyLife.Goals.JobType.Register(TinyLife.Goals.JobType)').  
```csharp
public static readonly IDictionary<string,JobType> Types;
```
#### Field Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[JobType](JobType 'TinyLife.Goals.JobType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
  
<a name='TinyLife_Goals_JobType_WorkHours'></a>
## JobType.WorkHours Field
A [System.Range](https://docs.microsoft.com/en-us/dotnet/api/System.Range 'System.Range') of hours that this job requires each day.  
Note that the [MonoGame.Extended.Range&lt;&gt;.Min](https://docs.microsoft.com/en-us/dotnet/api/MonoGame.Extended.Range-1.Min 'MonoGame.Extended.Range`1.Min') value is inclusive, but the [MonoGame.Extended.Range&lt;&gt;.Max](https://docs.microsoft.com/en-us/dotnet/api/MonoGame.Extended.Range-1.Max 'MonoGame.Extended.Range`1.Max') value is exclusive.  
```csharp
public readonly Range<int> WorkHours;
```
#### Field Value
[MonoGame.Extended.Range&lt;](https://docs.microsoft.com/en-us/dotnet/api/MonoGame.Extended.Range-1 'MonoGame.Extended.Range`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/MonoGame.Extended.Range-1 'MonoGame.Extended.Range`1')
  
### Properties
<a name='TinyLife_Goals_JobType_RequiredPromotionSkills'></a>
## JobType.RequiredPromotionSkills Property
A set of skills and their level curves that are required for promotion to the next [Level](Job#TinyLife_Goals_Job_Level 'TinyLife.Goals.Job.Level') of this job type.  
The level curve is a multiplier for the job's current [Level](Job#TinyLife_Goals_Job_Level 'TinyLife.Goals.Job.Level') that yields the required skill level. Specifically, the required skill level for any given job level is calculated as `(curve * (jobLevel + 1)).Floor()`.  
```csharp
public (TinyLife.Skills.SkillType Type,float LevelCurve)[] RequiredPromotionSkills { get; set; }
```
#### Property Value
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[SkillType](SkillType 'TinyLife.Skills.SkillType')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
### Methods
<a name='TinyLife_Goals_JobType_Construct(TinyLife_Objects_Person)'></a>
## JobType.Construct(Person) Method
Creates a new [Job](Job 'TinyLife.Goals.Job') from this type's information  
```csharp
public TinyLife.Goals.Job Construct(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Goals_JobType_Construct(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that should have the job
  
#### Returns
[Job](Job 'TinyLife.Goals.Job')  
A new job instance
  
<a name='TinyLife_Goals_JobType_GetDisplayName(System_Nullable_int_)'></a>
## JobType.GetDisplayName(Nullable&lt;int&gt;) Method
Returns the display name of this [JobType](JobType 'TinyLife.Goals.JobType'), based on the given [level](JobType#TinyLife_Goals_JobType_GetDisplayName(System_Nullable_int_)_level 'TinyLife.Goals.JobType.GetDisplayName(System.Nullable&lt;int&gt;).level').  
If no level is given, the job's regular name, without the level-based suffix, is returned.  
```csharp
public string GetDisplayName(System.Nullable<int> level=null);
```
#### Parameters
<a name='TinyLife_Goals_JobType_GetDisplayName(System_Nullable_int_)_level'></a>
`level` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The level
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A localized string representing this job's name
  
<a name='TinyLife_Goals_JobType_GetRequiredPromotionSkills(int)'></a>
## JobType.GetRequiredPromotionSkills(int) Method
Returns the set of skills and levels that are required to promote from the given [jobLevel](JobType#TinyLife_Goals_JobType_GetRequiredPromotionSkills(int)_jobLevel 'TinyLife.Goals.JobType.GetRequiredPromotionSkills(int).jobLevel') to the next level  
```csharp
public System.Collections.Generic.IEnumerable<(TinyLife.Skills.SkillType Type,int Level)> GetRequiredPromotionSkills(int jobLevel);
```
#### Parameters
<a name='TinyLife_Goals_JobType_GetRequiredPromotionSkills(int)_jobLevel'></a>
`jobLevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The current job level
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[SkillType](SkillType 'TinyLife.Skills.SkillType')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of skill types and their required levels for promotion
  
<a name='TinyLife_Goals_JobType_IsTimeToWork(System_Nullable_System_TimeSpan_)'></a>
## JobType.IsTimeToWork(Nullable&lt;TimeSpan&gt;) Method
Returns whether the given time (or the game's current time) is in the bounds of [WorkHours](JobType#TinyLife_Goals_JobType_WorkHours 'TinyLife.Goals.JobType.WorkHours') and outside of the bounds of [OffWorkDays](JobType#TinyLife_Goals_JobType_OffWorkDays 'TinyLife.Goals.JobType.OffWorkDays').  
If this method returns true, [TinyLife.Actions.WorkAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.WorkAction 'TinyLife.Actions.WorkAction') can be started.  
```csharp
public bool IsTimeToWork(System.Nullable<System.TimeSpan> time=null);
```
#### Parameters
<a name='TinyLife_Goals_JobType_IsTimeToWork(System_Nullable_System_TimeSpan_)_time'></a>
`time` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The current time. Defaults to [CurrentTime](GameImpl#TinyLife_GameImpl_CurrentTime 'TinyLife.GameImpl.CurrentTime').
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if it is time to work, false otherwise
  
<a name='TinyLife_Goals_JobType_Register(TinyLife_Goals_JobType)'></a>
## JobType.Register(JobType) Method
Registers the given job type to the [Types](JobType#TinyLife_Goals_JobType_Types 'TinyLife.Goals.JobType.Types') registry  
```csharp
public static void Register(TinyLife.Goals.JobType type);
```
#### Parameters
<a name='TinyLife_Goals_JobType_Register(TinyLife_Goals_JobType)_type'></a>
`type` [JobType](JobType 'TinyLife.Goals.JobType')  
The type to register
  
  
<a name='TinyLife_Goals_JobType_ToScheduleString()'></a>
## JobType.ToScheduleString() Method
Returns a string representation of the schedule.  
The string includes a line that states the [WorkHours](JobType#TinyLife_Goals_JobType_WorkHours 'TinyLife.Goals.JobType.WorkHours') and a line that states the [OffWorkDays](JobType#TinyLife_Goals_JobType_OffWorkDays 'TinyLife.Goals.JobType.OffWorkDays').  
```csharp
public string ToScheduleString();
```
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A string representation of this job's schedule
  
