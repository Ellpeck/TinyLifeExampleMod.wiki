#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType').[ActionType.AiSettings](./ActionType-AiSettings.md 'TinyLife.Actions.ActionType.AiSettings')
## ActionType.AiSettings.NeedsFreeActionSpot Field
A value that determines whether this action needs to find a free [ActionSpot](./ActionSpot.md 'TinyLife.Objects.ActionSpot') on the object that it is invoked on.  
This value only has an effect if this action can be executed on any [Furniture](./Furniture.md 'TinyLife.Objects.Furniture').  
This value defaults to true.  
```csharp
public bool NeedsFreeActionSpot;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
