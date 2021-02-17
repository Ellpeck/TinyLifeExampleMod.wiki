#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType').[ActionType.AiSettings](./ActionType-AiSettings.md 'TinyLife.Actions.ActionType.AiSettings')
## ActionType.AiSettings.SolvedNeeds Field
The need that this action solves when invoked.  
The action doesn't need to actually solve this need in its implementation, but instead, this value is used to determine which actions to choose from if a person's needs are low.  
Defaults to null.  
```csharp
public NeedType[] SolvedNeeds;
```
#### Field Value
[NeedType](./NeedType.md 'TinyLife.NeedType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
