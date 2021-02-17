#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions')
## SocialAction Class
A social action is an action that involves two [Person](./Person.md 'TinyLife.Objects.Person') instances.  
Before a social action "actually" starts, both parties have to have the action as their current action.  
For this to happen, the person that initiates the action follows the [Partner](./SocialAction-Partner.md 'TinyLife.Actions.SocialAction.Partner') until they reach them (or give up).  
```csharp
public abstract class SocialAction : Action
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](./Action.md 'TinyLife.Actions.Action') &#129106; SocialAction  

Derived  
&#8627; [TalkAction](./TalkAction.md 'TinyLife.Actions.TalkAction')  
### Constructors
- [SocialAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)](./SocialAction-SocialAction(ActionType_ActionInfo).md 'TinyLife.Actions.SocialAction.SocialAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)')
### Fields
- [PartnerCompletion](./SocialAction-PartnerCompletion.md 'TinyLife.Actions.SocialAction.PartnerCompletion')
### Properties
- [ConversationTime](./SocialAction-ConversationTime.md 'TinyLife.Actions.SocialAction.ConversationTime')
- [Id](./SocialAction-Id.md 'TinyLife.Actions.SocialAction.Id')
- [IsMain](./SocialAction-IsMain.md 'TinyLife.Actions.SocialAction.IsMain')
- [Partner](./SocialAction-Partner.md 'TinyLife.Actions.SocialAction.Partner')
- [PartnerAction](./SocialAction-PartnerAction.md 'TinyLife.Actions.SocialAction.PartnerAction')
### Methods
- [CanCancel(TinyLife.Actions.Action)](./SocialAction-CanCancel(Action).md 'TinyLife.Actions.SocialAction.CanCancel(TinyLife.Actions.Action)')
- [CanMultitask(TinyLife.Actions.Action)](./SocialAction-CanMultitask(Action).md 'TinyLife.Actions.SocialAction.CanMultitask(TinyLife.Actions.Action)')
- [DisplayConversationEmotes(Microsoft.Xna.Framework.GameTime, TinyLife.GameSpeed, TinyLife.Actions.EmoteCategory, int)](./SocialAction-DisplayConversationEmotes(GameTime_GameSpeed_EmoteCategory_int).md 'TinyLife.Actions.SocialAction.DisplayConversationEmotes(Microsoft.Xna.Framework.GameTime, TinyLife.GameSpeed, TinyLife.Actions.EmoteCategory, int)')
- [GetDisplayName()](./SocialAction-GetDisplayName().md 'TinyLife.Actions.SocialAction.GetDisplayName()')
- [GetInProgressTime()](./SocialAction-GetInProgressTime().md 'TinyLife.Actions.SocialAction.GetInProgressTime()')
- [GetTimeWeWaitForPartner()](./SocialAction-GetTimeWeWaitForPartner().md 'TinyLife.Actions.SocialAction.GetTimeWeWaitForPartner()')
- [Initialize()](./SocialAction-Initialize().md 'TinyLife.Actions.SocialAction.Initialize()')
- [InitializeConversation()](./SocialAction-InitializeConversation().md 'TinyLife.Actions.SocialAction.InitializeConversation()')
- [InvokeForBoth(System.Action&lt;TinyLife.Objects.Person,TinyLife.Objects.Person&gt;)](./SocialAction-InvokeForBoth(Action-Person_Person-).md 'TinyLife.Actions.SocialAction.InvokeForBoth(System.Action&lt;TinyLife.Objects.Person,TinyLife.Objects.Person&gt;)')
- [IsCompleted()](./SocialAction-IsCompleted().md 'TinyLife.Actions.SocialAction.IsCompleted()')
- [IsConversationCompleted()](./SocialAction-IsConversationCompleted().md 'TinyLife.Actions.SocialAction.IsConversationCompleted()')
- [OnCompleted(TinyLife.Actions.Action.CompletionType)](./SocialAction-OnCompleted(CompletionType).md 'TinyLife.Actions.SocialAction.OnCompleted(TinyLife.Actions.Action.CompletionType)')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./SocialAction-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Actions.SocialAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [UpdateConversation(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./SocialAction-UpdateConversation(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Actions.SocialAction.UpdateConversation(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [Validate(TinyLife.Objects.Person)](./SocialAction-Validate(Person).md 'TinyLife.Actions.SocialAction.Validate(TinyLife.Objects.Person)')
