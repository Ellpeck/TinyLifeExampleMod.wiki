#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[SocialAction](./SocialAction.md 'TinyLife.Actions.SocialAction')
## SocialAction.IsConversationCompleted() Method
SocialAction version of [IsCompleted()](./SocialAction-IsCompleted().md 'TinyLife.Actions.SocialAction.IsCompleted()').  
This method returns whether or not the conversation should be marked as completed.  
Note that this method is only called for the [IsMain](./SocialAction-IsMain.md 'TinyLife.Actions.SocialAction.IsMain') part of the conversation.  
```csharp
protected virtual TinyLife.Actions.Action.CompletionType IsConversationCompleted();
```
#### Returns
[Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')  
Whether or not this conversation is completed  
