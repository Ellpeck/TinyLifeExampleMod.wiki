#### [Tiny Life](Home 'Home')
### [TinyLife](TinyLife 'TinyLife')
## NeedType Class
A need is a desire that a [Person](Person 'TinyLife.Objects.Person') can have to a given extent.  
To register a custom need type, use [Register(NeedType)](NeedType#TinyLife_NeedType_Register(TinyLife_NeedType) 'TinyLife.NeedType.Register(TinyLife.NeedType)').  
```csharp
public class NeedType
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; NeedType  
### Constructors
<a name='TinyLife_NeedType_NeedType(string_System_Func_TinyLife_Objects_Person_float__System_Func_TinyLife_Objects_Person_TinyLife_Actions_ActionType__System_Func_TinyLife_Objects_Person_System_TimeSpan__float)'></a>
## NeedType.NeedType(string, Func&lt;Person,float&gt;, Func&lt;Person,ActionType&gt;, Func&lt;Person,TimeSpan&gt;, float) Constructor
Instantiates a new need type with the given settings  
```csharp
public NeedType(string name, System.Func<TinyLife.Objects.Person,float> passiveReduction, System.Func<TinyLife.Objects.Person,TinyLife.Actions.ActionType> needLowAction=null, System.Func<TinyLife.Objects.Person,System.TimeSpan> needLowTime=null, float solveImportance=0f);
```
#### Parameters
<a name='TinyLife_NeedType_NeedType(string_System_Func_TinyLife_Objects_Person_float__System_Func_TinyLife_Objects_Person_TinyLife_Actions_ActionType__System_Func_TinyLife_Objects_Person_System_TimeSpan__float)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of this need
  
<a name='TinyLife_NeedType_NeedType(string_System_Func_TinyLife_Objects_Person_float__System_Func_TinyLife_Objects_Person_TinyLife_Actions_ActionType__System_Func_TinyLife_Objects_Person_System_TimeSpan__float)_passiveReduction'></a>
`passiveReduction` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
The amount that this need instance's [Value](Need#TinyLife_Need_Value 'TinyLife.Need.Value') is reduced by automatically every update frame
  
<a name='TinyLife_NeedType_NeedType(string_System_Func_TinyLife_Objects_Person_float__System_Func_TinyLife_Objects_Person_TinyLife_Actions_ActionType__System_Func_TinyLife_Objects_Person_System_TimeSpan__float)_needLowAction'></a>
`needLowAction` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[ActionType](ActionType 'TinyLife.Actions.ActionType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
The action that is executed when this need's value is very low
  
<a name='TinyLife_NeedType_NeedType(string_System_Func_TinyLife_Objects_Person_float__System_Func_TinyLife_Objects_Person_TinyLife_Actions_ActionType__System_Func_TinyLife_Objects_Person_System_TimeSpan__float)_needLowTime'></a>
`needLowTime` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
The amount of in-game time until [needLowAction](NeedType#TinyLife_NeedType_NeedType(string_System_Func_TinyLife_Objects_Person_float__System_Func_TinyLife_Objects_Person_TinyLife_Actions_ActionType__System_Func_TinyLife_Objects_Person_System_TimeSpan__float)_needLowAction 'TinyLife.NeedType.NeedType(string, System.Func&lt;TinyLife.Objects.Person,float&gt;, System.Func&lt;TinyLife.Objects.Person,TinyLife.Actions.ActionType&gt;, System.Func&lt;TinyLife.Objects.Person,System.TimeSpan&gt;, float).needLowAction') is enqueued
  
<a name='TinyLife_NeedType_NeedType(string_System_Func_TinyLife_Objects_Person_float__System_Func_TinyLife_Objects_Person_TinyLife_Actions_ActionType__System_Func_TinyLife_Objects_Person_System_TimeSpan__float)_solveImportance'></a>
`solveImportance` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The priority for solving this need over other needs, where higher numbers are more urgent
  
  
### Fields
<a name='TinyLife_NeedType_Name'></a>
## NeedType.Name Field
The name of this need.  
Used for [Localization](Localization 'TinyLife.Localization') purposes and saving to disk.  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_NeedType_NeedLowAction'></a>
## NeedType.NeedLowAction Field
The [ActionType](ActionType 'TinyLife.Actions.ActionType') that is constructed and executed when this need type's [Value](Need#TinyLife_Need_Value 'TinyLife.Need.Value') is very low  
```csharp
public readonly Func<Person,ActionType> NeedLowAction;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[ActionType](ActionType 'TinyLife.Actions.ActionType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
<a name='TinyLife_NeedType_NeedLowTime'></a>
## NeedType.NeedLowTime Field
The amount of in-game time that needs to pass until [NeedLowAction](NeedType#TinyLife_NeedType_NeedLowAction 'TinyLife.NeedType.NeedLowAction') is constructed and enqueued  
```csharp
public readonly Func<Person,TimeSpan> NeedLowTime;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
<a name='TinyLife_NeedType_PassiveReduction'></a>
## NeedType.PassiveReduction Field
The amount that a need instance's [Value](Need#TinyLife_Need_Value 'TinyLife.Need.Value') is reduced by automatically every update frame  
```csharp
public readonly Func<Person,float> PassiveReduction;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
<a name='TinyLife_NeedType_SolveImportance'></a>
## NeedType.SolveImportance Field
The priority for solving this need over other needs, where higher numbers represent a more urgent need.  
This value defaults to 0, meaning it has no special importance.  
```csharp
public readonly float SolveImportance;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_NeedType_Types'></a>
## NeedType.Types Field
A list of all of the need types that are currently registered.  
Register custom need types using [Register(NeedType)](NeedType#TinyLife_NeedType_Register(TinyLife_NeedType) 'TinyLife.NeedType.Register(TinyLife.NeedType)').  
```csharp
public static readonly IList<NeedType> Types;
```
#### Field Value
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[NeedType](NeedType 'TinyLife.NeedType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')
  
### Methods
<a name='TinyLife_NeedType_Register(TinyLife_NeedType)'></a>
## NeedType.Register(NeedType) Method
Register the [NeedType](NeedType 'TinyLife.NeedType') specified to the [Types](NeedType#TinyLife_NeedType_Types 'TinyLife.NeedType.Types') dictionary  
```csharp
public static TinyLife.NeedType Register(TinyLife.NeedType type);
```
#### Parameters
<a name='TinyLife_NeedType_Register(TinyLife_NeedType)_type'></a>
`type` [NeedType](NeedType 'TinyLife.NeedType')  
The need type to register
  
#### Returns
[NeedType](NeedType 'TinyLife.NeedType')  
The need typep passed, for chaining
  
