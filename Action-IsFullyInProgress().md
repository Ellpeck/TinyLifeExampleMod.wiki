#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.IsFullyInProgress() Method
Returns whether this action is currently "properly" in progress.  
This is used by [MultiAction](./MultiAction.md 'TinyLife.Actions.MultiAction') and [SocialAction](./SocialAction.md 'TinyLife.Actions.SocialAction') and returns true only once the first actions are completed or the conversation has started, respectively.  
By default, this method returns true if [GetInProgressTime()](./Action-GetInProgressTime().md 'TinyLife.Actions.Action.GetInProgressTime()') is greater than [System.TimeSpan.Zero](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan.Zero 'System.TimeSpan.Zero').  
```csharp
public virtual bool IsFullyInProgress();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is fully in progress  
