#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[SocialAction](SocialAction 'TinyLife.Actions.SocialAction')
## SocialAction.GetInProgressTime() Method
Returns the amount of time that this action has "properly" been in progress for.  
This is used by [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') and [SocialAction](SocialAction 'TinyLife.Actions.SocialAction') and returns true only once the first actions are completed or the conversation has started, respectively.  
By default, [ElapsedTime](Action-ElapsedTime 'TinyLife.Actions.Action.ElapsedTime') is returned.  
```csharp
protected override System.TimeSpan GetInProgressTime();
```
#### Returns
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that this action has properly been in progress for  
