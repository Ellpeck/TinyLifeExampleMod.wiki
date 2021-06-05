#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions').[ActionType](ActionType 'TinyLife.Actions.ActionType')
## ActionType.AiSettings Struct
A set of settings that [TypeSettings](ActionType_TypeSettings 'TinyLife.Actions.ActionType.TypeSettings') uses to determine how [PersonAi](PersonAi 'TinyLife.Objects.PersonAi') should deal with this [ActionType](ActionType 'TinyLife.Actions.ActionType')
```csharp
public struct ActionType.AiSettings
```
### Fields
<a name='TinyLife_Actions_ActionType_AiSettings_CanDoAtAnyPoint'></a>
## ActionType.AiSettings.CanDoAtAnyPoint Field
A value that determines whether or not this action can be started randomly, at any point, by the AI.  
Whereas [CanDoRandomly](ActionType_AiSettings#TinyLife_Actions_ActionType_AiSettings_CanDoRandomly 'TinyLife.Actions.ActionType.AiSettings.CanDoRandomly') actions can only be started when the [ActionQueue](Person#TinyLife_Objects_Person_ActionQueue 'TinyLife.Objects.Person.ActionQueue') is empty, an action with this flag can always be started randomly.  
If this value is false, but [SolvedNeeds](ActionType_AiSettings#TinyLife_Actions_ActionType_AiSettings_SolvedNeeds 'TinyLife.Actions.ActionType.AiSettings.SolvedNeeds') is true, this action will still be started if the need set is low.  
Note that, for this value to have an effect, the [PassivePriority](ActionType_AiSettings#TinyLife_Actions_ActionType_AiSettings_PassivePriority 'TinyLife.Actions.ActionType.AiSettings.PassivePriority') needs to be greater than 0.  
```csharp
public bool CanDoAtAnyPoint;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Actions_ActionType_AiSettings_CanDoRandomly'></a>
## ActionType.AiSettings.CanDoRandomly Field
A value that determines whether or not this action can be started randomly by the AI.  
A random action will only be started if the corresponding person's [ActionQueue](Person#TinyLife_Objects_Person_ActionQueue 'TinyLife.Objects.Person.ActionQueue') is empty.  
If this value is false, but [SolvedNeeds](ActionType_AiSettings#TinyLife_Actions_ActionType_AiSettings_SolvedNeeds 'TinyLife.Actions.ActionType.AiSettings.SolvedNeeds') is true, this action will still be started if the need set is low.  
Note that, for this value to have an effect, the [PassivePriority](ActionType_AiSettings#TinyLife_Actions_ActionType_AiSettings_PassivePriority 'TinyLife.Actions.ActionType.AiSettings.PassivePriority') needs to be greater than 0.  
```csharp
public bool CanDoRandomly;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Actions_ActionType_AiSettings_NeedsFreeActionSpot'></a>
## ActionType.AiSettings.NeedsFreeActionSpot Field
A value that determines whether this action needs to find a free [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot') on the object that it is invoked on.  
This value only has an effect if this action can be executed on any [Furniture](Furniture 'TinyLife.Objects.Furniture').  
This value defaults to true.  
```csharp
public bool NeedsFreeActionSpot;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Actions_ActionType_AiSettings_PassivePriority'></a>
## ActionType.AiSettings.PassivePriority Field
A function that returns the passive priority of this action type.  
By default, the passive priority is 0, meaning this action will never be executed randomly.  
The higher the passive priority, the more likely it is that this action will be invoked randomly by a person.  
This function is usually only queried through [GetPassiveActionPriority(ActionType)](Person#TinyLife_Objects_Person_GetPassiveActionPriority(TinyLife_Actions_ActionType) 'TinyLife.Objects.Person.GetPassiveActionPriority(TinyLife.Actions.ActionType)'), as personality modifiers and the like get applied there.  
```csharp
public Func<Person,float> PassivePriority;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
<a name='TinyLife_Actions_ActionType_AiSettings_SolvedNeeds'></a>
## ActionType.AiSettings.SolvedNeeds Field
The need that this action solves when invoked.  
The action doesn't need to actually solve this need in its implementation, but instead, this value is used to determine which actions to choose from if a person's needs are low.  
Defaults to null.  
```csharp
public NeedType[] SolvedNeeds;
```
#### Field Value
[NeedType](NeedType 'TinyLife.NeedType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
