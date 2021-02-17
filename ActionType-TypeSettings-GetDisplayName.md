#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType').[ActionType.TypeSettings](./ActionType-TypeSettings.md 'TinyLife.Actions.ActionType.TypeSettings')
## ActionType.TypeSettings.GetDisplayName Field
A function that determines this action's actual display name.  
The function is given the default display name ([GetDisplayName(TinyLife.Actions.ActionInfo)](./ActionType-GetDisplayName(ActionInfo).md 'TinyLife.Actions.ActionType.GetDisplayName(TinyLife.Actions.ActionInfo)')) and an [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo') for the current situation.  
If this value is null (which it is by default), the default display name will be displayed.  
```csharp
public Func<string,ActionInfo,string> GetDisplayName;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')  
