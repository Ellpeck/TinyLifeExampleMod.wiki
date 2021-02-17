#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.ForceFail Field
This value can be set to true to force [IsCompleted()](./Action-IsCompleted().md 'TinyLife.Actions.Action.IsCompleted()') to return [Failed](./Action-CompletionType.md#Action-CompletionType-Failed 'TinyLife.Actions.Action.CompletionType.Failed').  
This is useful if there is an erroring calculation in your [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./Action-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Actions.Action.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') code etc.  
```csharp
protected bool ForceFail;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
