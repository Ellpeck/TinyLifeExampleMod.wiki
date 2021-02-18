#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[ActionType](ActionType 'TinyLife.Actions.ActionType').[ActionType.AiSettings](ActionType-AiSettings 'TinyLife.Actions.ActionType.AiSettings')
## ActionType.AiSettings.CanDoRandomly Field
A value that determines whether or not this action can be started randomly by the AI.  
A random action will only be started if the corresponding person's [ActionQueue](Person-ActionQueue 'TinyLife.Objects.Person.ActionQueue') is empty.  
If this value is false, but [SolvedNeeds](ActionType-AiSettings-SolvedNeeds 'TinyLife.Actions.ActionType.AiSettings.SolvedNeeds') is true, this action will still be started if the need set is low.  
Note that, for this value to have an effect, the [PassivePriority](ActionType-AiSettings-PassivePriority 'TinyLife.Actions.ActionType.AiSettings.PassivePriority') needs to be greater than 0.  
```csharp
public bool CanDoRandomly;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
