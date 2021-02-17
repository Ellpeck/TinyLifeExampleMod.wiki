#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType').[ActionType.TypeSettings](./ActionType-TypeSettings.md 'TinyLife.Actions.ActionType.TypeSettings')
## ActionType.TypeSettings.Varieties Field
A set of [ActionVariety](./ActionVariety.md 'TinyLife.Actions.ActionVariety') instances that represent different versions of this action.  
If this is set, a menu pops up (like when cooking food) that displays all of the varieties as options to the user.  
When the [PersonAi](./PersonAi.md 'TinyLife.Objects.PersonAi') invokes an action with a variety, it chooses a variety randomly based on its [PassivePriority](./ActionVariety-PassivePriority.md 'TinyLife.Actions.ActionVariety.PassivePriority')  
```csharp
public ActionVariety[] Varieties;
```
#### Field Value
[ActionVariety](./ActionVariety.md 'TinyLife.Actions.ActionVariety')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
