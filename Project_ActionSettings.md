#### [Tiny Life](Home 'Home')
### [TinyLife.Goals](TinyLife_Goals 'TinyLife.Goals').[Project](Project 'TinyLife.Goals.Project')
## Project.ActionSettings Struct
A struct that represents a set of settings for [CreateActions(ActionSettings)](Project#TinyLife_Goals_Project_CreateActions(TinyLife_Goals_Project_ActionSettings) 'TinyLife.Goals.Project.CreateActions(TinyLife.Goals.Project.ActionSettings)')
```csharp
public struct Project.ActionSettings
```
### Constructors
<a name='TinyLife_Goals_Project_ActionSettings_ActionSettings(string_TinyLife_Objects_ObjectCategory_string_System_Type)'></a>
## Project.ActionSettings.ActionSettings(string, ObjectCategory, string, Type) Constructor
Constructs new action settings with the given default values  
```csharp
public ActionSettings(string name, TinyLife.Objects.ObjectCategory context, string type, System.Type constructedType);
```
#### Parameters
<a name='TinyLife_Goals_Project_ActionSettings_ActionSettings(string_TinyLife_Objects_ObjectCategory_string_System_Type)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The basic name for the actions
  
<a name='TinyLife_Goals_Project_ActionSettings_ActionSettings(string_TinyLife_Objects_ObjectCategory_string_System_Type)_context'></a>
`context` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The context for the actions
  
<a name='TinyLife_Goals_Project_ActionSettings_ActionSettings(string_TinyLife_Objects_ObjectCategory_string_System_Type)_type'></a>
`type` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The type of project that these actions should relate to
  
<a name='TinyLife_Goals_Project_ActionSettings_ActionSettings(string_TinyLife_Objects_ObjectCategory_string_System_Type)_constructedType'></a>
`constructedType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')  
The type that should be constructed for the start and continue actions
  
  
### Fields
<a name='TinyLife_Goals_Project_ActionSettings_CanContinue'></a>
## Project.ActionSettings.CanContinue Field
A function that determines whether the given project can be continued  
```csharp
public Predicate<Project> CanContinue;
```
#### Field Value
[System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[Project](Project 'TinyLife.Goals.Project')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')
  
<a name='TinyLife_Goals_Project_ActionSettings_CanExecute'></a>
## Project.ActionSettings.CanExecute Field
A [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines whether the actions can be executed  
```csharp
public CanExecuteDelegate CanExecute;
```
#### Field Value
[CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)')
  
<a name='TinyLife_Goals_Project_ActionSettings_ConstructedType'></a>
## Project.ActionSettings.ConstructedType Field
The function that is executed to construct the start and continue actions  
```csharp
public Type ConstructedType;
```
#### Field Value
[System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')
  
<a name='TinyLife_Goals_Project_ActionSettings_ConstructedTypeScrap'></a>
## Project.ActionSettings.ConstructedTypeScrap Field
The function that is used to construct the scrap action.  
If this is null, projects will not be scrappable using these actions.  
```csharp
public Type ConstructedTypeScrap;
```
#### Field Value
[System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')
  
<a name='TinyLife_Goals_Project_ActionSettings_Context'></a>
## Project.ActionSettings.Context Field
The context for the actions  
```csharp
public ObjectCategory Context;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Goals_Project_ActionSettings_IncludeProject'></a>
## Project.ActionSettings.IncludeProject Field
A function that determines whether the given project should be included as an action variety or whether it should be ignored  
```csharp
public Predicate<Project> IncludeProject;
```
#### Field Value
[System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[Project](Project 'TinyLife.Goals.Project')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')
  
<a name='TinyLife_Goals_Project_ActionSettings_Name'></a>
## Project.ActionSettings.Name Field
The basic name of the actions created  
```csharp
public string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Goals_Project_ActionSettings_ProjectDisplayName'></a>
## Project.ActionSettings.ProjectDisplayName Field
A function that determines the display name for a given project.  
If this is null, the project's [Name](Project#TinyLife_Goals_Project_Name 'TinyLife.Goals.Project.Name') is displayed.  
```csharp
public Func<Project,string> ProjectDisplayName;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Project](Project 'TinyLife.Goals.Project')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
<a name='TinyLife_Goals_Project_ActionSettings_RequiredSkill'></a>
## Project.ActionSettings.RequiredSkill Field
The [SkillType](SkillType 'TinyLife.Skills.SkillType') and level of the skill that is required for this action to become available.  
When the required skill is leveled up, this action will also be displayed in the list of now-available actions.  
Internally, this is passed into [RequiredSkill](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_RequiredSkill 'TinyLife.Actions.ActionType.TypeSettings.RequiredSkill').  
```csharp
public (SkillType Type,int Level) RequiredSkill;
```
#### Field Value
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[SkillType](SkillType 'TinyLife.Skills.SkillType')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')
  
<a name='TinyLife_Goals_Project_ActionSettings_Type'></a>
## Project.ActionSettings.Type Field
The project [Type](Project#TinyLife_Goals_Project_Type 'TinyLife.Goals.Project.Type') to use for the actions  
```csharp
public string Type;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
