#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[Action](Action 'TinyLife.Actions.Action')
## Action.IsFullyInProgress() Method
Returns whether this action is currently "properly" in progress.  
This is used by [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') and [SocialAction](SocialAction 'TinyLife.Actions.SocialAction') and returns true only once the first actions are completed or the conversation has started, respectively.  
By default, this method returns true if [GetInProgressTime()](Action-GetInProgressTime() 'TinyLife.Actions.Action.GetInProgressTime()') is greater than [System.TimeSpan.Zero](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan.Zero 'System.TimeSpan.Zero').  
```csharp
public virtual bool IsFullyInProgress();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is fully in progress  
