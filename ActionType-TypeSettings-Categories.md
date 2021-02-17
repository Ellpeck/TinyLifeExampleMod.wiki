#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType').[ActionType.TypeSettings](./ActionType-TypeSettings.md 'TinyLife.Actions.ActionType.TypeSettings')
## ActionType.TypeSettings.Categories Property
The categories of this action type. The categories are strings at the start of this action type's [Name](./ActionType-TypeSettings-Name.md 'TinyLife.Actions.ActionType.TypeSettings.Name') delimited with a slash (/) character.  
This property automatically returns a substring of [Name](./ActionType-TypeSettings-Name.md 'TinyLife.Actions.ActionType.TypeSettings.Name'), converted to an array.  
```csharp
public string[] Categories { get; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
