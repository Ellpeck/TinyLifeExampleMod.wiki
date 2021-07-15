#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## SocialAction Class
A social action is an action that involves two [Person](Person 'TinyLife.Objects.Person') instances.  
Before a social action "actually" starts, both parties have to have the action as their current action.  
For this to happen, the person that initiates the action follows the [Partner](SocialAction#TinyLife_Actions_SocialAction_Partner 'TinyLife.Actions.SocialAction.Partner') until they reach them (or give up).  
```csharp
public abstract class SocialAction : TinyLife.Actions.Action
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; SocialAction  

Derived  
&#8627; [TalkAction](TalkAction 'TinyLife.Actions.TalkAction')  
### Constructors
<a name='TinyLife_Actions_SocialAction_SocialAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)'></a>
## SocialAction.SocialAction(ActionType, ActionInfo) Constructor
Creates a new action from the given [ActionType](ActionType 'TinyLife.Actions.ActionType')
```csharp
public SocialAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife_Actions_SocialAction_SocialAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type to create this action from
  
<a name='TinyLife_Actions_SocialAction_SocialAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The information for this action
  
  
### Fields
<a name='TinyLife_Actions_SocialAction_PartnerCompletion'></a>
## SocialAction.PartnerCompletion Field
The current completion type of the [Partner](SocialAction#TinyLife_Actions_SocialAction_Partner 'TinyLife.Actions.SocialAction.Partner')'s action.  
If this is not set, the partner completion is irrelevant for this action's completion behavior.  
```csharp
protected Nullable<CompletionType> PartnerCompletion;
```
#### Field Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
### Properties
<a name='TinyLife_Actions_SocialAction_ConversationTime'></a>
## SocialAction.ConversationTime Property
The amount of time that the actual conversation has been going on for.  
This is the total amount of time ([ElapsedTime](Action#TinyLife_Actions_Action_ElapsedTime 'TinyLife.Actions.Action.ElapsedTime')) minus the amount of time it took for the [IsMain](SocialAction#TinyLife_Actions_SocialAction_IsMain 'TinyLife.Actions.SocialAction.IsMain')[Person](Person 'TinyLife.Objects.Person') to reach the [Partner](SocialAction#TinyLife_Actions_SocialAction_Partner 'TinyLife.Actions.SocialAction.Partner').  
```csharp
public System.TimeSpan ConversationTime { get; set; }
```
#### Property Value
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')
  
<a name='TinyLife_Actions_SocialAction_Id'></a>
## SocialAction.Id Property
The internal id of this action  
```csharp
protected System.Guid Id { get; set; }
```
#### Property Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')
  
<a name='TinyLife_Actions_SocialAction_IsMain'></a>
## SocialAction.IsMain Property
Whether or not this is the action that started the social interaction  
The [PartnerAction](SocialAction#TinyLife_Actions_SocialAction_PartnerAction 'TinyLife.Actions.SocialAction.PartnerAction') will always have the inverse value of this value.  
```csharp
public bool IsMain { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Actions_SocialAction_Partner'></a>
## SocialAction.Partner Property
The [Person](Person 'TinyLife.Objects.Person') that we're interacting with  
```csharp
public TinyLife.Objects.Person Partner { get; }
```
#### Property Value
[Person](Person 'TinyLife.Objects.Person')
  
<a name='TinyLife_Actions_SocialAction_PartnerAction'></a>
## SocialAction.PartnerAction Property
The [SocialAction](SocialAction 'TinyLife.Actions.SocialAction') that the [Partner](SocialAction#TinyLife_Actions_SocialAction_Partner 'TinyLife.Actions.SocialAction.Partner') of this action instantiated as part of the interaction  
```csharp
public TinyLife.Actions.SocialAction PartnerAction { get; }
```
#### Property Value
[SocialAction](SocialAction 'TinyLife.Actions.SocialAction')
  
### Methods
<a name='TinyLife_Actions_SocialAction_CanCancel(TinyLife_Actions_Action)'></a>
## SocialAction.CanCancel(Action) Method
Returns whether or not this action can be canceled by the given outside source.  
Note that the outside source can be null, and if it is, it means that the player canceled the action manually.  
By default, actions can only be canceled if the [cancelSource](SocialAction#TinyLife_Actions_SocialAction_CanCancel(TinyLife_Actions_Action)_cancelSource 'TinyLife.Actions.SocialAction.CanCancel(TinyLife.Actions.Action).cancelSource') is null.  
```csharp
public override bool CanCancel(TinyLife.Actions.Action cancelSource);
```
#### Parameters
<a name='TinyLife_Actions_SocialAction_CanCancel(TinyLife_Actions_Action)_cancelSource'></a>
`cancelSource` [Action](Action 'TinyLife.Actions.Action')  
The source of the cancelation, or null if the player canceled it
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the action can be canceled
  
<a name='TinyLife_Actions_SocialAction_CanMultitask(TinyLife_Actions_Action)'></a>
## SocialAction.CanMultitask(Action) Method
Return true on this method if this action can be multi-tasked along with the passed [Action](Action 'TinyLife.Actions.Action').  
To actually check this property, [CanMultitask(Action, Action)](Action#TinyLife_Actions_Action_CanMultitask(TinyLife_Actions_Action_TinyLife_Actions_Action) 'TinyLife.Actions.Action.CanMultitask(TinyLife.Actions.Action, TinyLife.Actions.Action)') should be used as it compares both objects.  
A multi-tasking is an action that [IsCurrent](Action#TinyLife_Actions_Action_IsCurrent 'TinyLife.Actions.Action.IsCurrent') along with another action.  
By default, multi-tasking is disallowed for any action.  
```csharp
public override bool CanMultitask(TinyLife.Actions.Action other);
```
#### Parameters
<a name='TinyLife_Actions_SocialAction_CanMultitask(TinyLife_Actions_Action)_other'></a>
`other` [Action](Action 'TinyLife.Actions.Action')  
The action to multi-task with
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action can be multi-tasked
  
<a name='TinyLife_Actions_SocialAction_GetDisplayName()'></a>
## SocialAction.GetDisplayName() Method
Returns a localized string that explains this action in short.  
By default, this method returns [GetDisplayName(ActionInfo, bool)](ActionType#TinyLife_Actions_ActionType_GetDisplayName(TinyLife_Actions_ActionInfo_bool) 'TinyLife.Actions.ActionType.GetDisplayName(TinyLife.Actions.ActionInfo, bool)').  
```csharp
public override string GetDisplayName();
```
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
This action's display name
  
<a name='TinyLife_Actions_SocialAction_GetInProgressTime()'></a>
## SocialAction.GetInProgressTime() Method
Returns the amount of time that this action has "properly" been in progress for.  
This is used by [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') and [SocialAction](SocialAction 'TinyLife.Actions.SocialAction') and returns true only once the first actions are completed or the conversation has started, respectively.  
By default, [ElapsedTime](Action#TinyLife_Actions_Action_ElapsedTime 'TinyLife.Actions.Action.ElapsedTime') is returned.  
```csharp
public override System.TimeSpan GetInProgressTime();
```
#### Returns
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that this action has properly been in progress for
  
<a name='TinyLife_Actions_SocialAction_GetTimeWeWaitForPartner()'></a>
## SocialAction.GetTimeWeWaitForPartner() Method
Returns the amount of time that the [Person](Person 'TinyLife.Objects.Person') should wait for their [Partner](SocialAction#TinyLife_Actions_SocialAction_Partner 'TinyLife.Actions.SocialAction.Partner') for before the interaction is canceled.  
By default, this method returns 30 minutes if the [Partner](SocialAction#TinyLife_Actions_SocialAction_Partner 'TinyLife.Actions.SocialAction.Partner')[IsCloseForTalking(Vector2)](Person#TinyLife_Objects_Person_IsCloseForTalking(Microsoft_Xna_Framework_Vector2) 'TinyLife.Objects.Person.IsCloseForTalking(Microsoft.Xna.Framework.Vector2)'), and 15 minutes otherwise.  
```csharp
protected virtual System.TimeSpan GetTimeWeWaitForPartner();
```
#### Returns
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of in-game time that this person should wait for their partner
  
<a name='TinyLife_Actions_SocialAction_Initialize()'></a>
## SocialAction.Initialize() Method
This method is called when the action is first started by a [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person').  
Note that it is not called when the action gets added to the [ActionQueue](Person#TinyLife_Objects_Person_ActionQueue 'TinyLife.Objects.Person.ActionQueue'), but when it is moved to [CurrentActions](Person#TinyLife_Objects_Person_CurrentActions 'TinyLife.Objects.Person.CurrentActions').  
```csharp
public override void Initialize();
```
  
<a name='TinyLife_Actions_SocialAction_InitializeConversation()'></a>
## SocialAction.InitializeConversation() Method
SocialAction version of [Initialize()](SocialAction#TinyLife_Actions_SocialAction_Initialize() 'TinyLife.Actions.SocialAction.Initialize()').  
This method is called when the conversation part of this action first starts.  
By default, this method does nothing.  
```csharp
protected virtual void InitializeConversation();
```
  
<a name='TinyLife_Actions_SocialAction_InvokeForBoth(System_Action_TinyLife_Objects_Person_TinyLife_Objects_Person_)'></a>
## SocialAction.InvokeForBoth(Action&lt;Person,Person&gt;) Method
Invokes the given action for both the [Person](Person 'TinyLife.Objects.Person') and the [Partner](SocialAction#TinyLife_Actions_SocialAction_Partner 'TinyLife.Actions.SocialAction.Partner'), passing both of them in the following way:  
```csharp
  
action(Person, Partner);  
action(Partner, Person);  
```
```csharp
public void InvokeForBoth(System.Action<TinyLife.Objects.Person,TinyLife.Objects.Person> action);
```
#### Parameters
<a name='TinyLife_Actions_SocialAction_InvokeForBoth(System_Action_TinyLife_Objects_Person_TinyLife_Objects_Person_)_action'></a>
`action` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[Person](Person 'TinyLife.Objects.Person')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
The action to invoke for both people of this conversation
  
  
<a name='TinyLife_Actions_SocialAction_IsCompleted()'></a>
## SocialAction.IsCompleted() Method
This method is called every update frame by a [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person') if this action [IsCurrent](Action#TinyLife_Actions_Action_IsCurrent 'TinyLife.Actions.Action.IsCurrent') to check if it should be stopped.  
If this returns a result other than [Completed](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Completed 'TinyLife.Actions.Action.CompletionType.Completed'), [OnCompleted(CompletionType)](Action#TinyLife_Actions_Action_OnCompleted(TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.Action.OnCompleted(TinyLife.Actions.Action.CompletionType)') will be called and the action is stopped.  
By default, only [ForceFail](Action#TinyLife_Actions_Action_ForceFail 'TinyLife.Actions.Action.ForceFail') modifies the completion type, otherwise [Active](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Active 'TinyLife.Actions.Action.CompletionType.Active') is returned.  
```csharp
public sealed override TinyLife.Actions.Action.CompletionType IsCompleted();
```
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The current completion type of this action
  
<a name='TinyLife_Actions_SocialAction_IsConversationCompleted()'></a>
## SocialAction.IsConversationCompleted() Method
SocialAction version of [IsCompleted()](SocialAction#TinyLife_Actions_SocialAction_IsCompleted() 'TinyLife.Actions.SocialAction.IsCompleted()').  
This method returns whether or not the conversation should be marked as completed.  
Note that this method is only called for the [IsMain](SocialAction#TinyLife_Actions_SocialAction_IsMain 'TinyLife.Actions.SocialAction.IsMain') part of the conversation.  
```csharp
protected virtual TinyLife.Actions.Action.CompletionType IsConversationCompleted();
```
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
Whether or not this conversation is completed
  
<a name='TinyLife_Actions_SocialAction_OnCompleted(TinyLife_Actions_Action_CompletionType)'></a>
## SocialAction.OnCompleted(CompletionType) Method
This method is called when this action [IsCompleted()](Action#TinyLife_Actions_Action_IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), or if it is canceled from an outside source.  
Note that, if this method is called as a result of [IsCompleted()](Action#TinyLife_Actions_Action_IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), the [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType') passed will be the same.  
```csharp
public override void OnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife_Actions_SocialAction_OnCompleted(TinyLife_Actions_Action_CompletionType)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type that this action completed with
  
  
<a name='TinyLife_Actions_SocialAction_SpeakInConversation(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_System_Nullable_TinyLife_Actions_EmoteCategory__System_Nullable_TinyLife_Objects_SpeakStyle__int)'></a>
## SocialAction.SpeakInConversation(GameTime, GameSpeed, EmoteCategory, SpeakStyle, Nullable&lt;EmoteCategory&gt;, Nullable&lt;SpeakStyle&gt;, int) Method
Helper method to display emotes over each conversation partner in a back and forth fashion to make it seem like they are conversing  
```csharp
protected bool SpeakInConversation(Microsoft.Xna.Framework.GameTime time, TinyLife.GameSpeed speed, TinyLife.Actions.EmoteCategory emoteCategories, TinyLife.Objects.SpeakStyle speakStyles, System.Nullable<TinyLife.Actions.EmoteCategory> partnerEmoteCategories=null, System.Nullable<TinyLife.Objects.SpeakStyle> partnerSpeakStyles=null, int totalAmount=int.MaxValue);
```
#### Parameters
<a name='TinyLife_Actions_SocialAction_SpeakInConversation(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_System_Nullable_TinyLife_Actions_EmoteCategory__System_Nullable_TinyLife_Objects_SpeakStyle__int)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_SocialAction_SpeakInConversation(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_System_Nullable_TinyLife_Actions_EmoteCategory__System_Nullable_TinyLife_Objects_SpeakStyle__int)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed
  
<a name='TinyLife_Actions_SocialAction_SpeakInConversation(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_System_Nullable_TinyLife_Actions_EmoteCategory__System_Nullable_TinyLife_Objects_SpeakStyle__int)_emoteCategories'></a>
`emoteCategories` [EmoteCategory](EmoteCategory 'TinyLife.Actions.EmoteCategory')  
A combined flag representing the categories that emotes can be picked from
  
<a name='TinyLife_Actions_SocialAction_SpeakInConversation(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_System_Nullable_TinyLife_Actions_EmoteCategory__System_Nullable_TinyLife_Objects_SpeakStyle__int)_speakStyles'></a>
`speakStyles` [SpeakStyle](SpeakStyle 'TinyLife.Objects.SpeakStyle')  
The speak styles to use for speech sounds, can be a combined flag
  
<a name='TinyLife_Actions_SocialAction_SpeakInConversation(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_System_Nullable_TinyLife_Actions_EmoteCategory__System_Nullable_TinyLife_Objects_SpeakStyle__int)_partnerEmoteCategories'></a>
`partnerEmoteCategories` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[EmoteCategory](EmoteCategory 'TinyLife.Actions.EmoteCategory')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The emote categories for the interaction partner to use, or null to use [emoteCategories](SocialAction#TinyLife_Actions_SocialAction_SpeakInConversation(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_System_Nullable_TinyLife_Actions_EmoteCategory__System_Nullable_TinyLife_Objects_SpeakStyle__int)_emoteCategories 'TinyLife.Actions.SocialAction.SpeakInConversation(Microsoft.Xna.Framework.GameTime, TinyLife.GameSpeed, TinyLife.Actions.EmoteCategory, TinyLife.Objects.SpeakStyle, System.Nullable&lt;TinyLife.Actions.EmoteCategory&gt;, System.Nullable&lt;TinyLife.Objects.SpeakStyle&gt;, int).emoteCategories')
  
<a name='TinyLife_Actions_SocialAction_SpeakInConversation(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_System_Nullable_TinyLife_Actions_EmoteCategory__System_Nullable_TinyLife_Objects_SpeakStyle__int)_partnerSpeakStyles'></a>
`partnerSpeakStyles` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[SpeakStyle](SpeakStyle 'TinyLife.Objects.SpeakStyle')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The speak styles for the interaction partner to use, or null to use [speakStyles](SocialAction#TinyLife_Actions_SocialAction_SpeakInConversation(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_System_Nullable_TinyLife_Actions_EmoteCategory__System_Nullable_TinyLife_Objects_SpeakStyle__int)_speakStyles 'TinyLife.Actions.SocialAction.SpeakInConversation(Microsoft.Xna.Framework.GameTime, TinyLife.GameSpeed, TinyLife.Actions.EmoteCategory, TinyLife.Objects.SpeakStyle, System.Nullable&lt;TinyLife.Actions.EmoteCategory&gt;, System.Nullable&lt;TinyLife.Objects.SpeakStyle&gt;, int).speakStyles')
  
<a name='TinyLife_Actions_SocialAction_SpeakInConversation(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_System_Nullable_TinyLife_Actions_EmoteCategory__System_Nullable_TinyLife_Objects_SpeakStyle__int)_totalAmount'></a>
`totalAmount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The total amount of emotes that should be shown (not per person, but in total)
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If [totalAmount](SocialAction#TinyLife_Actions_SocialAction_SpeakInConversation(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_System_Nullable_TinyLife_Actions_EmoteCategory__System_Nullable_TinyLife_Objects_SpeakStyle__int)_totalAmount 'TinyLife.Actions.SocialAction.SpeakInConversation(Microsoft.Xna.Framework.GameTime, TinyLife.GameSpeed, TinyLife.Actions.EmoteCategory, TinyLife.Objects.SpeakStyle, System.Nullable&lt;TinyLife.Actions.EmoteCategory&gt;, System.Nullable&lt;TinyLife.Objects.SpeakStyle&gt;, int).totalAmount') is set, true is returned if the emote back-and-forth is completed
  
<a name='TinyLife_Actions_SocialAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## SocialAction.Update(GameTime, TimeSpan, GameSpeed) Method
This method is called every update frame if this action [IsCurrent](Action#TinyLife_Actions_Action_IsCurrent 'TinyLife.Actions.Action.IsCurrent').  
By default, only the [ElapsedTime](Action#TinyLife_Actions_Action_ElapsedTime 'TinyLife.Actions.Action.ElapsedTime') is modified in this method and [ActionUpdate(Action, GameTime, TimeSpan, GameSpeed, bool)](MapObject#TinyLife_Objects_MapObject_ActionUpdate(TinyLife_Actions_Action_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_bool) 'TinyLife.Objects.MapObject.ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)') is called.  
```csharp
public override void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_SocialAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_SocialAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Actions_SocialAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed setting
  
  
<a name='TinyLife_Actions_SocialAction_UpdateConversation(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## SocialAction.UpdateConversation(GameTime, TimeSpan, GameSpeed) Method
SocialAction version of [Update(GameTime, TimeSpan, GameSpeed)](SocialAction#TinyLife_Actions_SocialAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.SocialAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)').  
This method is called every update frame during an active conversation.  
By default, this method only increases [ConversationTime](SocialAction#TinyLife_Actions_SocialAction_ConversationTime 'TinyLife.Actions.SocialAction.ConversationTime').  
```csharp
protected virtual void UpdateConversation(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_SocialAction_UpdateConversation(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_Actions_SocialAction_UpdateConversation(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time passed in game time
  
<a name='TinyLife_Actions_SocialAction_UpdateConversation(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The current game speed
  
  
<a name='TinyLife_Actions_SocialAction_Validate(TinyLife_Objects_Person)'></a>
## SocialAction.Validate(Person) Method
Validates this action's data.  
This is called when a map is loaded from disk.  
When returning false on this method, the action is removed from the [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person').  
```csharp
public override bool Validate(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Actions_SocialAction_Validate(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that this action belongs to
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the action is still valid (or if it has invalid data)
  
