#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[ActionType](ActionType 'TinyLife.Actions.ActionType').[ActionType.TypeSettings](ActionType-TypeSettings 'TinyLife.Actions.ActionType.TypeSettings')
## ActionType.TypeSettings.Varieties Field
A set of [ActionVariety](ActionVariety 'TinyLife.Actions.ActionVariety') instances that represent different versions of this action.  
If this is set, a menu pops up (like when cooking food) that displays all of the varieties as options to the user.  
When the [PersonAi](PersonAi 'TinyLife.Objects.PersonAi') invokes an action with a variety, it chooses a variety randomly based on its [PassivePriority](ActionVariety-PassivePriority 'TinyLife.Actions.ActionVariety.PassivePriority')  
```csharp
public ActionVariety[] Varieties;
```
#### Field Value
[ActionVariety](ActionVariety 'TinyLife.Actions.ActionVariety')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
