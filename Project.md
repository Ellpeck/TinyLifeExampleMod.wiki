#### [Tiny Life](Home 'Home')
### [TinyLife.Goals](TinyLife_Goals 'TinyLife.Goals')
## Project Class
A project is a thing that can be done, saved, completed and monetized by a [Person](Project#TinyLife_Goals_Project_Person 'TinyLife.Goals.Project.Person').  
A project should be used for actions like writing and programming, where there isn't a physical, [MapObject](MapObject 'TinyLife.Objects.MapObject')-based representation of the projecgt in the world (like with paintings).  
```csharp
public class Project : MLEM.Misc.GenericDataHolder
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Project  
### Constructors
<a name='TinyLife_Goals_Project_Project(TinyLife_Objects_Person_string_string)'></a>
## Project.Project(Person, string, string) Constructor
Creates a new project with the given settings  
```csharp
public Project(TinyLife.Objects.Person person, string type, string name);
```
#### Parameters
<a name='TinyLife_Goals_Project_Project(TinyLife_Objects_Person_string_string)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that owns this project
  
<a name='TinyLife_Goals_Project_Project(TinyLife_Objects_Person_string_string)_type'></a>
`type` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The type of the project
  
<a name='TinyLife_Goals_Project_Project(TinyLife_Objects_Person_string_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the project
  
  
### Fields
<a name='TinyLife_Goals_Project_Name'></a>
## Project.Name Field
The name of this project, which is usually user-entered using [OpenTextPrompt(string, Action&lt;string&gt;, Predicate&lt;string&gt;, Rule)](Action#TinyLife_Actions_Action_OpenTextPrompt(string_System_Action_string__System_Predicate_string__MLEM_Ui_Elements_TextField_Rule) 'TinyLife.Actions.Action.OpenTextPrompt(string, System.Action&lt;string&gt;, System.Predicate&lt;string&gt;, MLEM.Ui.Elements.TextField.Rule)')
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Goals_Project_Quality'></a>
## Project.Quality Field
The quality of this project, which defaults to [Terrible](Quality#TinyLife_Skills_Quality_Terrible 'TinyLife.Skills.Quality.Terrible'), and does not have to be used  
```csharp
public Quality Quality;
```
#### Field Value
[Quality](Quality 'TinyLife.Skills.Quality')
  
<a name='TinyLife_Goals_Project_Type'></a>
## Project.Type Field
The type of this project, which is an arbitrary string.  
Book writing projects, for example, have the type set to "Book".  
```csharp
public readonly string Type;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
### Properties
<a name='TinyLife_Goals_Project_DailyPay'></a>
## Project.DailyPay Property
The daily pay value of this project.  
If this is set, and [DailyPayReductionFactor](Project#TinyLife_Goals_Project_DailyPayReductionFactor 'TinyLife.Goals.Project.DailyPayReductionFactor') is also set, daily royalties will be paid to the [Person](Project#TinyLife_Goals_Project_Person 'TinyLife.Goals.Project.Person') that owns it.  
```csharp
public float DailyPay { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Goals_Project_DailyPayReductionFactor'></a>
## Project.DailyPayReductionFactor Property
The amount by which the [DailyPay](Project#TinyLife_Goals_Project_DailyPay 'TinyLife.Goals.Project.DailyPay') of this project is reduced every day.  
If this value is set to 0.1, for example, the [DailyPay](Project#TinyLife_Goals_Project_DailyPay 'TinyLife.Goals.Project.DailyPay') will be multiplied by 1 - 0.1 (= 0.9) every day.  
```csharp
public float DailyPayReductionFactor { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Goals_Project_Person'></a>
## Project.Person Property
The person that owns this project  
```csharp
public TinyLife.Objects.Person Person { get; set; }
```
#### Property Value
[Person](Person 'TinyLife.Objects.Person')
  
<a name='TinyLife_Goals_Project_Progress'></a>
## Project.Progress Property
The progress of this project, which can be an arbitrary number.  
Most projects in the default game use a progress between 0 and 1 or between 0 and 100.  
```csharp
public float Progress { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
### Methods
<a name='TinyLife_Goals_Project_CreateActions(TinyLife_Goals_Project_ActionSettings)'></a>
## Project.CreateActions(ActionSettings) Method
Creates a set of action settings (which can be registered using [RegisterAll(IEnumerable&lt;TypeSettings&gt;)](ActionType#TinyLife_Actions_ActionType_RegisterAll(System_Collections_Generic_IEnumerable_TinyLife_Actions_ActionType_TypeSettings_) 'TinyLife.Actions.ActionType.RegisterAll(System.Collections.Generic.IEnumerable&lt;TinyLife.Actions.ActionType.TypeSettings&gt;)')) that involve creating, continuing and scrapping projects of a specified type.  
It is recommended to use the provided non-default constructor of [ActionSettings](Project_ActionSettings 'TinyLife.Goals.Project.ActionSettings') for this method.  
```csharp
public static System.Collections.Generic.ICollection<TinyLife.Actions.ActionType.TypeSettings> CreateActions(TinyLife.Goals.Project.ActionSettings settings);
```
#### Parameters
<a name='TinyLife_Goals_Project_CreateActions(TinyLife_Goals_Project_ActionSettings)_settings'></a>
`settings` [ActionSettings](Project_ActionSettings 'TinyLife.Goals.Project.ActionSettings')  
The action settings
  
#### Returns
[System.Collections.Generic.ICollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')[TypeSettings](ActionType_TypeSettings 'TinyLife.Actions.ActionType.TypeSettings')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')  
A set of type settings for a start, continue and scrap action
  
<a name='TinyLife_Goals_Project_GetAndReduceDailyPay()'></a>
## Project.GetAndReduceDailyPay() Method
Returns the [DailyPay](Project#TinyLife_Goals_Project_DailyPay 'TinyLife.Goals.Project.DailyPay') value of this project and reduces it by the [DailyPayReductionFactor](Project#TinyLife_Goals_Project_DailyPayReductionFactor 'TinyLife.Goals.Project.DailyPayReductionFactor').  
By default, this method also [Remove()](Project#TinyLife_Goals_Project_Remove() 'TinyLife.Goals.Project.Remove()')s this project if the daily pay reached 0.  
In essence, this method causes one day to pass in the project's eyes.  
```csharp
public virtual float GetAndReduceDailyPay();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The daily pay
  
<a name='TinyLife_Goals_Project_GetVarieties(TinyLife_Actions_ActionInfo_string_System_Predicate_TinyLife_Goals_Project__System_Func_TinyLife_Goals_Project_string_)'></a>
## Project.GetVarieties(ActionInfo, string, Predicate&lt;Project&gt;, Func&lt;Project,string&gt;) Method
Returns the varieties that a [Person](Project#TinyLife_Goals_Project_Person 'TinyLife.Goals.Project.Person') has at their disposal for a given project [Type](Project#TinyLife_Goals_Project_Type 'TinyLife.Goals.Project.Type').  
The varieties returned include all of the projects that the [Person](Project#TinyLife_Goals_Project_Person 'TinyLife.Goals.Project.Person') has in their project list.  
```csharp
public static System.Collections.Generic.IEnumerable<TinyLife.Actions.ActionVariety> GetVarieties(TinyLife.Actions.ActionInfo info, string type, System.Predicate<TinyLife.Goals.Project> condition=null, System.Func<TinyLife.Goals.Project,string> projectDisplayName=null);
```
#### Parameters
<a name='TinyLife_Goals_Project_GetVarieties(TinyLife_Actions_ActionInfo_string_System_Predicate_TinyLife_Goals_Project__System_Func_TinyLife_Goals_Project_string_)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Goals_Project_GetVarieties(TinyLife_Actions_ActionInfo_string_System_Predicate_TinyLife_Goals_Project__System_Func_TinyLife_Goals_Project_string_)_type'></a>
`type` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The type of projects to return varieties for
  
<a name='TinyLife_Goals_Project_GetVarieties(TinyLife_Actions_ActionInfo_string_System_Predicate_TinyLife_Goals_Project__System_Func_TinyLife_Goals_Project_string_)_condition'></a>
`condition` [System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[Project](Project 'TinyLife.Goals.Project')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')  
A condition that determines whether a project should be turned into a variety
  
<a name='TinyLife_Goals_Project_GetVarieties(TinyLife_Actions_ActionInfo_string_System_Predicate_TinyLife_Goals_Project__System_Func_TinyLife_Goals_Project_string_)_projectDisplayName'></a>
`projectDisplayName` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Project](Project 'TinyLife.Goals.Project')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
A function that determines the display name of each project, or null to display its [Name](Project#TinyLife_Goals_Project_Name 'TinyLife.Goals.Project.Name')
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[ActionVariety](ActionVariety 'TinyLife.Actions.ActionVariety')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of action varieties
  
<a name='TinyLife_Goals_Project_MakeProgress(float_TinyLife_GameSpeed_TinyLife_Skills_SkillType_float)'></a>
## Project.MakeProgress(float, GameSpeed, SkillType, float) Method
Makes progress on the project, updating the [Progress](Project#TinyLife_Goals_Project_Progress 'TinyLife.Goals.Project.Progress') value based on the [Person](Project#TinyLife_Goals_Project_Person 'TinyLife.Goals.Project.Person')'s [Skill](Skill 'TinyLife.Skills.Skill') and general efficiency modifier  
```csharp
public virtual void MakeProgress(float amount, TinyLife.GameSpeed speed, TinyLife.Skills.SkillType skill=null, float levelModifier=0.1f);
```
#### Parameters
<a name='TinyLife_Goals_Project_MakeProgress(float_TinyLife_GameSpeed_TinyLife_Skills_SkillType_float)_amount'></a>
`amount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount to add to the [Progress](Project#TinyLife_Goals_Project_Progress 'TinyLife.Goals.Project.Progress')
  
<a name='TinyLife_Goals_Project_MakeProgress(float_TinyLife_GameSpeed_TinyLife_Skills_SkillType_float)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The current game speed
  
<a name='TinyLife_Goals_Project_MakeProgress(float_TinyLife_GameSpeed_TinyLife_Skills_SkillType_float)_skill'></a>
`skill` [SkillType](SkillType 'TinyLife.Skills.SkillType')  
The (optional) skill that influences progress gain using [GetEfficiencyModifier(SkillType, float)](Person#TinyLife_Objects_Person_GetEfficiencyModifier(TinyLife_Skills_SkillType_float) 'TinyLife.Objects.Person.GetEfficiencyModifier(TinyLife.Skills.SkillType, float)')
  
<a name='TinyLife_Goals_Project_MakeProgress(float_TinyLife_GameSpeed_TinyLife_Skills_SkillType_float)_levelModifier'></a>
`levelModifier` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The (optiona) amount that each level of the [skill](Project#TinyLife_Goals_Project_MakeProgress(float_TinyLife_GameSpeed_TinyLife_Skills_SkillType_float)_skill 'TinyLife.Goals.Project.MakeProgress(float, TinyLife.GameSpeed, TinyLife.Skills.SkillType, float).skill') influences progress gain. Defaults to 0.1.
  
  
<a name='TinyLife_Goals_Project_Remove()'></a>
## Project.Remove() Method
Removes this project from the [Person](Project#TinyLife_Goals_Project_Person 'TinyLife.Goals.Project.Person')'s project list, effectively deleting it  
```csharp
public virtual void Remove();
```
  
<a name='TinyLife_Goals_Project_SetDailyPay(float_float_bool)'></a>
## Project.SetDailyPay(float, float, bool) Method
Sets the daily pay amount of this project, optionally based on its [Quality](Project#TinyLife_Goals_Project_Quality 'TinyLife.Goals.Project.Quality').  
If [influencedByQuality](Project#TinyLife_Goals_Project_SetDailyPay(float_float_bool)_influencedByQuality 'TinyLife.Goals.Project.SetDailyPay(float, float, bool).influencedByQuality') is true, the daily pay and daily reduction factor will be modified to suit the quality better.  
```csharp
public void SetDailyPay(float amount, float dailyReductionFactor, bool influencedByQuality=true);
```
#### Parameters
<a name='TinyLife_Goals_Project_SetDailyPay(float_float_bool)_amount'></a>
`amount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount to pay daily
  
<a name='TinyLife_Goals_Project_SetDailyPay(float_float_bool)_dailyReductionFactor'></a>
`dailyReductionFactor` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount that the daily pay should be reduced by. [amount](Project#TinyLife_Goals_Project_SetDailyPay(float_float_bool)_amount 'TinyLife.Goals.Project.SetDailyPay(float, float, bool).amount') is multiplied with 1 - dailyReductionFactor every day.
  
<a name='TinyLife_Goals_Project_SetDailyPay(float_float_bool)_influencedByQuality'></a>
`influencedByQuality` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the current [Quality](Project#TinyLife_Goals_Project_Quality 'TinyLife.Goals.Project.Quality') should have an effect on the pay
  
  
<a name='TinyLife_Goals_Project_Validate(TinyLife_Objects_Person)'></a>
## Project.Validate(Person) Method
Validates this project, setting the [Person](Project#TinyLife_Goals_Project_Person 'TinyLife.Goals.Project.Person') that owns it after the game is loaded.  
```csharp
public virtual bool Validate(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Goals_Project_Validate(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that owns this project
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this project is considered valid
  
