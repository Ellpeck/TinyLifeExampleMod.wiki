#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[Action](Action 'TinyLife.Actions.Action')
## Action.ForceFail Field
This value can be set to true to force [IsCompleted()](Action-IsCompleted() 'TinyLife.Actions.Action.IsCompleted()') to return [Failed](Action-CompletionType#Action-CompletionType-Failed 'TinyLife.Actions.Action.CompletionType.Failed').  
This is useful if there is an erroring calculation in your [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](Action-Update(GameTime_TimeSpan_GameSpeed) 'TinyLife.Actions.Action.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') code etc.  
```csharp
protected bool ForceFail;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
