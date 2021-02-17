#### [Tiny Life](./Home.md 'Home')
### [TinyLife](./TinyLife.md 'TinyLife').[NeedType](./NeedType.md 'TinyLife.NeedType')
## NeedType(string, float, System.Func&lt;TinyLife.Objects.Person,TinyLife.Actions.ActionType&gt;, System.Func&lt;TinyLife.Objects.Person,System.TimeSpan&gt;, float) Constructor
Instantiates a new need type with the given settings  
```csharp
public NeedType(string name, float passiveReduction, System.Func<TinyLife.Objects.Person,TinyLife.Actions.ActionType> needLowAction=null, System.Func<TinyLife.Objects.Person,System.TimeSpan> needLowTime=null, float solveImportance=0f);
```
#### Parameters
<a name='TinyLife-NeedType-NeedType(string_float_System-Func-TinyLife-Objects-Person_TinyLife-Actions-ActionType-_System-Func-TinyLife-Objects-Person_System-TimeSpan-_float)-name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of this need  
  
<a name='TinyLife-NeedType-NeedType(string_float_System-Func-TinyLife-Objects-Person_TinyLife-Actions-ActionType-_System-Func-TinyLife-Objects-Person_System-TimeSpan-_float)-passiveReduction'></a>
`passiveReduction` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount that this need instance's [Value](./Need-Value.md 'TinyLife.Need.Value') is reduced by automatically every update frame  
  
<a name='TinyLife-NeedType-NeedType(string_float_System-Func-TinyLife-Objects-Person_TinyLife-Actions-ActionType-_System-Func-TinyLife-Objects-Person_System-TimeSpan-_float)-needLowAction'></a>
`needLowAction` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](./Person.md 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[ActionType](./ActionType.md 'TinyLife.Actions.ActionType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
The action that is executed when this need's value is very low  
  
<a name='TinyLife-NeedType-NeedType(string_float_System-Func-TinyLife-Objects-Person_TinyLife-Actions-ActionType-_System-Func-TinyLife-Objects-Person_System-TimeSpan-_float)-needLowTime'></a>
`needLowTime` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](./Person.md 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
The amount of in-game time until [needLowAction](#TinyLife-NeedType-NeedType(string_float_System-Func-TinyLife-Objects-Person_TinyLife-Actions-ActionType-_System-Func-TinyLife-Objects-Person_System-TimeSpan-_float)-needLowAction 'TinyLife.NeedType.NeedType(string, float, System.Func&lt;TinyLife.Objects.Person,TinyLife.Actions.ActionType&gt;, System.Func&lt;TinyLife.Objects.Person,System.TimeSpan&gt;, float).needLowAction') is enqueued  
  
<a name='TinyLife-NeedType-NeedType(string_float_System-Func-TinyLife-Objects-Person_TinyLife-Actions-ActionType-_System-Func-TinyLife-Objects-Person_System-TimeSpan-_float)-solveImportance'></a>
`solveImportance` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The priority for solving this need over other needs, where higher numbers are more urgent  
  
