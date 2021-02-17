#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType').[ActionType.TypeSettings](./ActionType-TypeSettings.md 'TinyLife.Actions.ActionType.TypeSettings')
## TypeSettings(string, TinyLife.Objects.ObjectCategory, System.Func&lt;TinyLife.Actions.ActionType,TinyLife.Actions.ActionInfo,TinyLife.Actions.Action&gt;) Constructor
Creates a new type settings instance with the given values  
```csharp
public TypeSettings(string name, TinyLife.Objects.ObjectCategory context, System.Func<TinyLife.Actions.ActionType,TinyLife.Actions.ActionInfo,TinyLife.Actions.Action> construct);
```
#### Parameters
<a name='TinyLife-Actions-ActionType-TypeSettings-TypeSettings(string_TinyLife-Objects-ObjectCategory_System-Func-TinyLife-Actions-ActionType_TinyLife-Actions-ActionInfo_TinyLife-Actions-Action-)-name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of this action type  
  
<a name='TinyLife-Actions-ActionType-TypeSettings-TypeSettings(string_TinyLife-Objects-ObjectCategory_System-Func-TinyLife-Actions-ActionType_TinyLife-Actions-ActionInfo_TinyLife-Actions-Action-)-context'></a>
`context` [ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory')  
A combined [ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory') flag that represents all of the objects that this action can be executed on  
  
<a name='TinyLife-Actions-ActionType-TypeSettings-TypeSettings(string_TinyLife-Objects-ObjectCategory_System-Func-TinyLife-Actions-ActionType_TinyLife-Actions-ActionInfo_TinyLife-Actions-Action-)-construct'></a>
`construct` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[ActionType](./ActionType.md 'TinyLife.Actions.ActionType')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[Action](./Action.md 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')  
A function that is called in [Construct(TinyLife.Actions.ActionInfo, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;)](./ActionType-Construct(ActionInfo_Nullable-ActionVariety-).md 'TinyLife.Actions.ActionType.Construct(TinyLife.Actions.ActionInfo, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;)') to create a new action instance.  
  
