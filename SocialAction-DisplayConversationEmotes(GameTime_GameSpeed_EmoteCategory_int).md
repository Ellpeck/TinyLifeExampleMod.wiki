#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[SocialAction](./SocialAction.md 'TinyLife.Actions.SocialAction')
## SocialAction.DisplayConversationEmotes(Microsoft.Xna.Framework.GameTime, TinyLife.GameSpeed, TinyLife.Actions.EmoteCategory, int) Method
Helper method to display emotes over each conversation partner in a back and forth fashion to make it seem like they are conversing  
```csharp
protected bool DisplayConversationEmotes(Microsoft.Xna.Framework.GameTime time, TinyLife.GameSpeed speed, TinyLife.Actions.EmoteCategory possibleCategories, int totalEmoteAmount=int.MaxValue);
```
#### Parameters
<a name='TinyLife-Actions-SocialAction-DisplayConversationEmotes(Microsoft-Xna-Framework-GameTime_TinyLife-GameSpeed_TinyLife-Actions-EmoteCategory_int)-time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time  
  
<a name='TinyLife-Actions-SocialAction-DisplayConversationEmotes(Microsoft-Xna-Framework-GameTime_TinyLife-GameSpeed_TinyLife-Actions-EmoteCategory_int)-speed'></a>
`speed` [GameSpeed](./GameSpeed.md 'TinyLife.GameSpeed')  
The game's current speed  
  
<a name='TinyLife-Actions-SocialAction-DisplayConversationEmotes(Microsoft-Xna-Framework-GameTime_TinyLife-GameSpeed_TinyLife-Actions-EmoteCategory_int)-possibleCategories'></a>
`possibleCategories` [EmoteCategory](./EmoteCategory.md 'TinyLife.Actions.EmoteCategory')  
A combined flag representing the categories that emotes can be picked from  
  
<a name='TinyLife-Actions-SocialAction-DisplayConversationEmotes(Microsoft-Xna-Framework-GameTime_TinyLife-GameSpeed_TinyLife-Actions-EmoteCategory_int)-totalEmoteAmount'></a>
`totalEmoteAmount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The total amount of emotes that should be shown (not per person, but in total)  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If [totalEmoteAmount](#TinyLife-Actions-SocialAction-DisplayConversationEmotes(Microsoft-Xna-Framework-GameTime_TinyLife-GameSpeed_TinyLife-Actions-EmoteCategory_int)-totalEmoteAmount 'TinyLife.Actions.SocialAction.DisplayConversationEmotes(Microsoft.Xna.Framework.GameTime, TinyLife.GameSpeed, TinyLife.Actions.EmoteCategory, int).totalEmoteAmount') is set, true is returned if the emote back-and-forth is completed  
