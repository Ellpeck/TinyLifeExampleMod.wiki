#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[ActionType](ActionType 'TinyLife.Actions.ActionType').[ActionType.TypeSettings](ActionType-TypeSettings 'TinyLife.Actions.ActionType.TypeSettings')
## ActionType.TypeSettings.Construct Field
A function that is called in [Construct(TinyLife.Actions.ActionInfo, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;)](ActionType-Construct(ActionInfo_Nullable-ActionVariety-) 'TinyLife.Actions.ActionType.Construct(TinyLife.Actions.ActionInfo, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;)') to create a new action instance.  
This should return a new instance of your custom type that extends [Action](Action 'TinyLife.Actions.Action').  
```csharp
public Func<ActionType,ActionInfo,Action> Construct;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[ActionType](ActionType 'TinyLife.Actions.ActionType')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[Action](Action 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')  
