#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[SocialAction](./SocialAction.md 'TinyLife.Actions.SocialAction')
## SocialAction.ConversationTime Property
The amount of time that the actual conversation has been going on for.  
This is the total amount of time ([ElapsedTime](./Action-ElapsedTime.md 'TinyLife.Actions.Action.ElapsedTime')) minus the amount of time it took for the [IsMain](./SocialAction-IsMain.md 'TinyLife.Actions.SocialAction.IsMain')[Person](./Person.md 'TinyLife.Objects.Person') to reach the [Partner](./SocialAction-Partner.md 'TinyLife.Actions.SocialAction.Partner').  
```csharp
public System.TimeSpan ConversationTime { get; set; }
```
#### Property Value
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
