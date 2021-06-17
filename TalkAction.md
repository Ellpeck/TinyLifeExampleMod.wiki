#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## TalkAction Class
TalkAction is a generic social action with a set of pre-defined parameters.  
Things like [PersonalityType](PersonalityType 'TinyLife.PersonalityType') and [TinyLife.Skills.SkillType.Charisma](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Skills.SkillType.Charisma 'TinyLife.Skills.SkillType.Charisma') automatically influence this interaction's [FriendshipGain](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_FriendshipGain 'TinyLife.Actions.TalkAction.TalkSettings.FriendshipGain') and [GoBadlyChance](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_GoBadlyChance 'TinyLife.Actions.TalkAction.TalkSettings.GoBadlyChance').  
[Create(string, Func&lt;Person,float&gt;, TalkSettings)](TalkAction#TinyLife_Actions_TalkAction_Create(string_System_Func_TinyLife_Objects_Person_float__TinyLife_Actions_TalkAction_TalkSettings) 'TinyLife.Actions.TalkAction.Create(string, System.Func&lt;TinyLife.Objects.Person,float&gt;, TinyLife.Actions.TalkAction.TalkSettings)') should be used to create a talk action.  
```csharp
public class TalkAction : TinyLife.Actions.SocialAction
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [SocialAction](SocialAction 'TinyLife.Actions.SocialAction') &#129106; TalkAction  
### Constructors
<a name='TinyLife_Actions_TalkAction_TalkAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)'></a>
## TalkAction.TalkAction(ActionType, ActionInfo) Constructor
Creates a new action from the given [ActionType](ActionType 'TinyLife.Actions.ActionType')
```csharp
public TalkAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife_Actions_TalkAction_TalkAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type to create this action from
  
<a name='TinyLife_Actions_TalkAction_TalkAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The information for this action
  
  
### Properties
<a name='TinyLife_Actions_TalkAction_Settings'></a>
## TalkAction.Settings Property
The [TalkSettings](TalkAction_TalkSettings 'TinyLife.Actions.TalkAction.TalkSettings') for this action, derived from its type's settings  
```csharp
protected TinyLife.Actions.TalkAction.TalkSettings Settings { get; }
```
#### Property Value
[TalkSettings](TalkAction_TalkSettings 'TinyLife.Actions.TalkAction.TalkSettings')
  
### Methods
<a name='TinyLife_Actions_TalkAction_Create(string_System_Func_TinyLife_Objects_Person_float__TinyLife_Actions_TalkAction_TalkSettings)'></a>
## TalkAction.Create(string, Func&lt;Person,float&gt;, TalkSettings) Method
A helper method to create a [TalkAction](TalkAction 'TinyLife.Actions.TalkAction'), which is a very simple implementation of a [SocialAction](SocialAction 'TinyLife.Actions.SocialAction')
```csharp
public static TinyLife.Actions.ActionType.TypeSettings Create(string name, System.Func<TinyLife.Objects.Person,float> priority, TinyLife.Actions.TalkAction.TalkSettings settings);
```
#### Parameters
<a name='TinyLife_Actions_TalkAction_Create(string_System_Func_TinyLife_Objects_Person_float__TinyLife_Actions_TalkAction_TalkSettings)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the action
  
<a name='TinyLife_Actions_TalkAction_Create(string_System_Func_TinyLife_Objects_Person_float__TinyLife_Actions_TalkAction_TalkSettings)_priority'></a>
`priority` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
The passive priority of this action
  
<a name='TinyLife_Actions_TalkAction_Create(string_System_Func_TinyLife_Objects_Person_float__TinyLife_Actions_TalkAction_TalkSettings)_settings'></a>
`settings` [TalkSettings](TalkAction_TalkSettings 'TinyLife.Actions.TalkAction.TalkSettings')  
The additional settings for this action
  
#### Returns
[TypeSettings](ActionType_TypeSettings 'TinyLife.Actions.ActionType.TypeSettings')  
A new TypeSettings instance with the given settings, which initializes a [TalkAction](TalkAction 'TinyLife.Actions.TalkAction') when constructed
  
<a name='TinyLife_Actions_TalkAction_IsConversationCompleted()'></a>
## TalkAction.IsConversationCompleted() Method
SocialAction version of [IsCompleted()](SocialAction#TinyLife_Actions_SocialAction_IsCompleted() 'TinyLife.Actions.SocialAction.IsCompleted()').  
This method returns whether or not the conversation should be marked as completed.  
Note that this method is only called for the [IsMain](SocialAction#TinyLife_Actions_SocialAction_IsMain 'TinyLife.Actions.SocialAction.IsMain') part of the conversation.  
```csharp
protected override TinyLife.Actions.Action.CompletionType IsConversationCompleted();
```
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
Whether or not this conversation is completed
  
<a name='TinyLife_Actions_TalkAction_OnCompleted(TinyLife_Actions_Action_CompletionType)'></a>
## TalkAction.OnCompleted(CompletionType) Method
This method is called when this action [IsCompleted()](Action#TinyLife_Actions_Action_IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), or if it is canceled from an outside source.  
Note that, if this method is called as a result of [IsCompleted()](Action#TinyLife_Actions_Action_IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), the [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType') passed will be the same.  
```csharp
public override void OnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife_Actions_TalkAction_OnCompleted(TinyLife_Actions_Action_CompletionType)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type that this action completed with
  
  
<a name='TinyLife_Actions_TalkAction_UpdateConversation(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## TalkAction.UpdateConversation(GameTime, TimeSpan, GameSpeed) Method
SocialAction version of [Update(GameTime, TimeSpan, GameSpeed)](SocialAction#TinyLife_Actions_SocialAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.SocialAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)').  
This method is called every update frame during an active conversation.  
By default, this method only increases [ConversationTime](SocialAction#TinyLife_Actions_SocialAction_ConversationTime 'TinyLife.Actions.SocialAction.ConversationTime').  
```csharp
protected override void UpdateConversation(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_TalkAction_UpdateConversation(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_Actions_TalkAction_UpdateConversation(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time passed in game time
  
<a name='TinyLife_Actions_TalkAction_UpdateConversation(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The current game speed
  
  
### Events
<a name='TinyLife_Actions_TalkAction_OnEvaluate'></a>
## TalkAction.OnEvaluate Event
An event that is invoked when [Evaluate(SocialAction)](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_Evaluate(TinyLife_Actions_SocialAction) 'TinyLife.Actions.TalkAction.TalkSettings.Evaluate(TinyLife.Actions.SocialAction)') is called.  
A mod can subscribe to this event to change the outcome of any basic conversation.  
```csharp
public static event OnEvaluate;
```
#### Event Type
[EvaluationResult(SocialAction, float, float, float, float, float)](TalkAction_TalkSettings_EvaluationResult(SocialAction_float_float_float_float_float) 'TinyLife.Actions.TalkAction.TalkSettings.EvaluationResult(TinyLife.Actions.SocialAction, float, float, float, float, float)')
  
<a name='TinyLife_Actions_TalkAction_OnTalkFailure'></a>
## TalkAction.OnTalkFailure Event
An event that is invoked together with [OnFailure](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_OnFailure 'TinyLife.Actions.TalkAction.TalkSettings.OnFailure').  
A mod can subscribe to this event to change the outcome of any basic conversation.  
```csharp
public static event OnTalkFailure;
```
#### Event Type
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[SocialAction](SocialAction 'TinyLife.Actions.SocialAction')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='TinyLife_Actions_TalkAction_OnTalkSuccess'></a>
## TalkAction.OnTalkSuccess Event
An event that is invoked together with [OnSuccess](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_OnSuccess 'TinyLife.Actions.TalkAction.TalkSettings.OnSuccess').  
A mod can subscribe to this event to change the outcome of any basic conversation.  
```csharp
public static event OnTalkSuccess;
```
#### Event Type
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[SocialAction](SocialAction 'TinyLife.Actions.SocialAction')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
