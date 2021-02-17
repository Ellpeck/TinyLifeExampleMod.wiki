#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[SocialAction](./SocialAction.md 'TinyLife.Actions.SocialAction')
## SocialAction.UpdateConversation(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed) Method
SocialAction version of [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./SocialAction-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Actions.SocialAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)').  
This method is called every update frame during an active conversation.  
By default, this method only increases [ConversationTime](./SocialAction-ConversationTime.md 'TinyLife.Actions.SocialAction.ConversationTime').  
```csharp
protected virtual void UpdateConversation(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife-Actions-SocialAction-UpdateConversation(Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed)-time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time  
  
<a name='TinyLife-Actions-SocialAction-UpdateConversation(Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed)-passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time passed in game time  
  
<a name='TinyLife-Actions-SocialAction-UpdateConversation(Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed)-speed'></a>
`speed` [GameSpeed](./GameSpeed.md 'TinyLife.GameSpeed')  
The current game speed  
  
