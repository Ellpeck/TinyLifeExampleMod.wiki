#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## ActionVariety Struct
An action variety is a modification to a [ActionType](ActionType 'TinyLife.Actions.ActionType') that represents a slightly changed version of the generic action type.  
Action varieties are used, for example, by [TinyLife.Actions.ActionType.PrepareFood](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.PrepareFood 'TinyLife.Actions.ActionType.PrepareFood') to determine the kind of food that should be prepared.  
```csharp
public struct ActionVariety
```
### Constructors
<a name='TinyLife_Actions_ActionVariety_ActionVariety(string)'></a>
## ActionVariety.ActionVariety(string) Constructor
Creates a new action variety with the given name  
```csharp
public ActionVariety(string name);
```
#### Parameters
<a name='TinyLife_Actions_ActionVariety_ActionVariety(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of this action variety
  
  
### Fields
<a name='TinyLife_Actions_ActionVariety_CanExecute'></a>
## ActionVariety.CanExecute Field
A function that returns whether or not this action variety can currently be chosen.  
This is an extension of [CanExecute](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_CanExecute 'TinyLife.Actions.ActionType.TypeSettings.CanExecute')
```csharp
public CanExecuteDelegate CanExecute;
```
#### Field Value
[CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)')
  
<a name='TinyLife_Actions_ActionVariety_Description'></a>
## ActionVariety.Description Field
A function that is called to describe this action variety in more detail.  
This is used in the menu that pops up when the underlying [ActionType](ActionType 'TinyLife.Actions.ActionType') is picked.  
```csharp
public Func<string> Description;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')
  
<a name='TinyLife_Actions_ActionVariety_DisplayName'></a>
## ActionVariety.DisplayName Field
A function that is called to describe this action variety.  
This is used in the menu that pops up when the underlying [ActionType](ActionType 'TinyLife.Actions.ActionType') is picked.  
```csharp
public Func<string> DisplayName;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')
  
<a name='TinyLife_Actions_ActionVariety_Name'></a>
## ActionVariety.Name Field
The name of this action variety  
```csharp
public string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Actions_ActionVariety_PassivePriority'></a>
## ActionVariety.PassivePriority Field
A function that returns the passive priority of this action variety.  
This is an extension of [PassivePriority](ActionType_AiSettings#TinyLife_Actions_ActionType_AiSettings_PassivePriority 'TinyLife.Actions.ActionType.AiSettings.PassivePriority')
```csharp
public Func<Person,int> PassivePriority;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
