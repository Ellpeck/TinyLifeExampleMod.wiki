#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions')
## TalkAction Class
TalkAction is a generic social action with a set of pre-defined parameters.  
Things like [PersonalityType](./PersonalityType.md 'TinyLife.PersonalityType') and [TinyLife.Skills.SkillType.Charisma](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Skills.SkillType.Charisma 'TinyLife.Skills.SkillType.Charisma') automatically influence this interaction's [FriendshipGain](./TalkAction-TalkSettings-FriendshipGain.md 'TinyLife.Actions.TalkAction.TalkSettings.FriendshipGain') and [GoBadlyChance](./TalkAction-TalkSettings-GoBadlyChance.md 'TinyLife.Actions.TalkAction.TalkSettings.GoBadlyChance').  
[Create(string, System.Func&lt;TinyLife.Objects.Person,int&gt;, TinyLife.Actions.TalkAction.TalkSettings)](./TalkAction-Create(string_Func-Person_int-_TalkSettings).md 'TinyLife.Actions.TalkAction.Create(string, System.Func&lt;TinyLife.Objects.Person,int&gt;, TinyLife.Actions.TalkAction.TalkSettings)') should be used to create a talk action.  
```csharp
public class TalkAction : SocialAction
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](./Action.md 'TinyLife.Actions.Action') &#129106; [SocialAction](./SocialAction.md 'TinyLife.Actions.SocialAction') &#129106; TalkAction  
### Constructors
- [TalkAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)](./TalkAction-TalkAction(ActionType_ActionInfo).md 'TinyLife.Actions.TalkAction.TalkAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)')
### Properties
- [Settings](./TalkAction-Settings.md 'TinyLife.Actions.TalkAction.Settings')
### Methods
- [Create(string, System.Func&lt;TinyLife.Objects.Person,int&gt;, TinyLife.Actions.TalkAction.TalkSettings)](./TalkAction-Create(string_Func-Person_int-_TalkSettings).md 'TinyLife.Actions.TalkAction.Create(string, System.Func&lt;TinyLife.Objects.Person,int&gt;, TinyLife.Actions.TalkAction.TalkSettings)')
- [IsConversationCompleted()](./TalkAction-IsConversationCompleted().md 'TinyLife.Actions.TalkAction.IsConversationCompleted()')
- [OnCompleted(TinyLife.Actions.Action.CompletionType)](./TalkAction-OnCompleted(CompletionType).md 'TinyLife.Actions.TalkAction.OnCompleted(TinyLife.Actions.Action.CompletionType)')
- [UpdateConversation(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./TalkAction-UpdateConversation(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Actions.TalkAction.UpdateConversation(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
