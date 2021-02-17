#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.GetInProgressTime() Method
Returns the amount of time that this action has "properly" been in progress for.  
This is used by [MultiAction](./MultiAction.md 'TinyLife.Actions.MultiAction') and [SocialAction](./SocialAction.md 'TinyLife.Actions.SocialAction') and returns true only once the first actions are completed or the conversation has started, respectively.  
By default, [ElapsedTime](./Action-ElapsedTime.md 'TinyLife.Actions.Action.ElapsedTime') is returned.  
```csharp
protected virtual System.TimeSpan GetInProgressTime();
```
#### Returns
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that this action has properly been in progress for  
