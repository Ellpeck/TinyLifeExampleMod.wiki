#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[SocialAction](SocialAction 'TinyLife.Actions.SocialAction')
## SocialAction.ConversationTime Property
The amount of time that the actual conversation has been going on for.  
This is the total amount of time ([ElapsedTime](Action-ElapsedTime 'TinyLife.Actions.Action.ElapsedTime')) minus the amount of time it took for the [IsMain](SocialAction-IsMain 'TinyLife.Actions.SocialAction.IsMain')[Person](Person 'TinyLife.Objects.Person') to reach the [Partner](SocialAction-Partner 'TinyLife.Actions.SocialAction.Partner').  
```csharp
public System.TimeSpan ConversationTime { get; set; }
```
#### Property Value
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
