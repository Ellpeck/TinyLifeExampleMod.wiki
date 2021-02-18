#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[TalkAction](TalkAction 'TinyLife.Actions.TalkAction')
## TalkAction.IsConversationCompleted() Method
SocialAction version of [IsCompleted()](SocialAction-IsCompleted() 'TinyLife.Actions.SocialAction.IsCompleted()').  
This method returns whether or not the conversation should be marked as completed.  
Note that this method is only called for the [IsMain](SocialAction-IsMain 'TinyLife.Actions.SocialAction.IsMain') part of the conversation.  
```csharp
protected override TinyLife.Actions.Action.CompletionType IsConversationCompleted();
```
#### Returns
[Action.CompletionType](Action-CompletionType 'TinyLife.Actions.Action.CompletionType')  
Whether or not this conversation is completed  
