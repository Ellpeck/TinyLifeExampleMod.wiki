#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions').[TalkAction](TalkAction 'TinyLife.Actions.TalkAction')
## TalkAction.TalkSettings Class
Additional settings for [TalkAction](TalkAction 'TinyLife.Actions.TalkAction'), used by [Create(string, Func&lt;Person,float&gt;, TalkSettings)](TalkAction#TinyLife_Actions_TalkAction_Create(string_System_Func_TinyLife_Objects_Person_float__TinyLife_Actions_TalkAction_TalkSettings) 'TinyLife.Actions.TalkAction.Create(string, System.Func&lt;TinyLife.Objects.Person,float&gt;, TinyLife.Actions.TalkAction.TalkSettings)')
```csharp
public class TalkAction.TalkSettings : MLEM.Misc.GenericDataHolder
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; TalkSettings  
### Fields
<a name='TinyLife_Actions_TalkAction_TalkSettings_CanExecute'></a>
## TalkAction.TalkSettings.CanExecute Field
A function that returns whether this action can currently be executed.  
See [CheckCanExecute(ActionInfo, bool)](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_CheckCanExecute(TinyLife_Actions_ActionInfo_bool) 'TinyLife.Actions.TalkAction.TalkSettings.CheckCanExecute(TinyLife.Actions.ActionInfo, bool)') for more information on execution requirements.  
```csharp
public CanExecuteDelegate CanExecute;
```
#### Field Value
[CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_EmoteCategory'></a>
## TalkAction.TalkSettings.EmoteCategory Field
The category of emotes that should be displayed as part of this conversation  
```csharp
public EmoteCategory EmoteCategory;
```
#### Field Value
[EmoteCategory](EmoteCategory 'TinyLife.Actions.EmoteCategory')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_FailEmotion'></a>
## TalkAction.TalkSettings.FailEmotion Field
A [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier') that is added to the person if this talk action fails.  
The talk actions fails if the [GoBadlyChance](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_GoBadlyChance 'TinyLife.Actions.TalkAction.TalkSettings.GoBadlyChance') has been randomly reached.  
```csharp
public EmotionModifier FailEmotion;
```
#### Field Value
[EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_FriendshipGain'></a>
## TalkAction.TalkSettings.FriendshipGain Field
The amount of friendship that can be gained at max.  
If friendship should primiarily be lost through this action (because it is a mean action, for example), set [GoBadlyChance](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_GoBadlyChance 'TinyLife.Actions.TalkAction.TalkSettings.GoBadlyChance') to greater than or equal to 1.  
```csharp
public Func<ActionInfo,uint> FriendshipGain;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_GainedSkill'></a>
## TalkAction.TalkSettings.GainedSkill Field
The skill that is gained if this conversation goes well. Higher levels in this skill also reduce the chance of the conversation going badly.  
```csharp
public (SkillType Type,int Amount) GainedSkill;
```
#### Field Value
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[SkillType](SkillType 'TinyLife.Skills.SkillType')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_GainRomancePercentage'></a>
## TalkAction.TalkSettings.GainRomancePercentage Field
A function that returns what percentage (between 0 and 1) of [FriendshipGain](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_FriendshipGain 'TinyLife.Actions.TalkAction.TalkSettings.FriendshipGain') is added to the relationship as [RomanceLevel](Relationship#TinyLife_Relationship_RomanceLevel 'TinyLife.Relationship.RomanceLevel') rather than [FriendLevel](Relationship#TinyLife_Relationship_FriendLevel 'TinyLife.Relationship.FriendLevel').  
If an interaction is romantic in nature, this function should return a value greater than 0.  
If this function is null, 0% of the friendship gain will be romantic.  
```csharp
public Func<ActionInfo,float> GainRomancePercentage;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_GainSkillOnFailure'></a>
## TalkAction.TalkSettings.GainSkillOnFailure Field
Whether the [GainSkillOnFailure](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_GainSkillOnFailure 'TinyLife.Actions.TalkAction.TalkSettings.GainSkillOnFailure') should be gained on failure rather than success.  
This is useful for skills that are considered "mean", where the gained skill is mischievious etc.  
```csharp
public bool GainSkillOnFailure;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_GoBadlyChance'></a>
## TalkAction.TalkSettings.GoBadlyChance Field
The chance (should be 0 or greater) that this action goes badly and friendship is reduced instead.  
Note that, for very good relationships, this value is multiplied with a value greater than or equal to 0.25. This means that, if an action should go badly with a very high chance, a value greater than 1 should be returned here.  
```csharp
public Func<ActionInfo,float> GoBadlyChance;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_LoweredEmotion'></a>
## TalkAction.TalkSettings.LoweredEmotion Field
An [EmotionType](EmotionType 'TinyLife.Emotions.EmotionType') that is lowered when this action is successful for both conversation partners.  
This uses [LowerEmotion(EmotionType, float, GameSpeed)](Person#TinyLife_Objects_Person_LowerEmotion(TinyLife_Emotions_EmotionType_float_TinyLife_GameSpeed) 'TinyLife.Objects.Person.LowerEmotion(TinyLife.Emotions.EmotionType, float, TinyLife.GameSpeed)') internally.  
```csharp
public (EmotionType Type,float Amount) LoweredEmotion;
```
#### Field Value
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[EmotionType](EmotionType 'TinyLife.Emotions.EmotionType')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_OnFailure'></a>
## TalkAction.TalkSettings.OnFailure Field
An action that is invoked when this talk action fails. Note that this is only invoked for the main partner ([IsMain](SocialAction#TinyLife_Actions_SocialAction_IsMain 'TinyLife.Actions.SocialAction.IsMain')).  
```csharp
public Action<SocialAction> OnFailure;
```
#### Field Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[SocialAction](SocialAction 'TinyLife.Actions.SocialAction')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_OnSuccess'></a>
## TalkAction.TalkSettings.OnSuccess Field
An action that is invoked when this talk action succeeds. Note that this is only invoked for the main partner ([IsMain](SocialAction#TinyLife_Actions_SocialAction_IsMain 'TinyLife.Actions.SocialAction.IsMain')).  
```csharp
public Action<SocialAction> OnSuccess;
```
#### Field Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[SocialAction](SocialAction 'TinyLife.Actions.SocialAction')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_PartnerEmoteCategory'></a>
## TalkAction.TalkSettings.PartnerEmoteCategory Field
The emote categories for the interaction partner to use.  
If this is not set, [EmoteCategory](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_EmoteCategory 'TinyLife.Actions.TalkAction.TalkSettings.EmoteCategory') is used for the partner as well.  
```csharp
public Nullable<EmoteCategory> PartnerEmoteCategory;
```
#### Field Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[EmoteCategory](EmoteCategory 'TinyLife.Actions.EmoteCategory')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_PartnerSpeakStyle'></a>
## TalkAction.TalkSettings.PartnerSpeakStyle Field
The speak styles for the interaction partner to use.  
If this is not set, [SpeakStyle](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_SpeakStyle 'TinyLife.Actions.TalkAction.TalkSettings.SpeakStyle') is used for the partner as well.  
```csharp
public Nullable<SpeakStyle> PartnerSpeakStyle;
```
#### Field Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[SpeakStyle](SpeakStyle 'TinyLife.Objects.SpeakStyle')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_RequiredEmotion'></a>
## TalkAction.TalkSettings.RequiredEmotion Field
The [EmotionType](EmotionType 'TinyLife.Emotions.EmotionType') that is required for this action to be available.  
Internally, this is passed into [RequiredEmotion](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_RequiredEmotion 'TinyLife.Actions.ActionType.TypeSettings.RequiredEmotion').  
```csharp
public EmotionType RequiredEmotion;
```
#### Field Value
[EmotionType](EmotionType 'TinyLife.Emotions.EmotionType')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_RequiredPersonality'></a>
## TalkAction.TalkSettings.RequiredPersonality Field
The [PersonalityType](PersonalityType 'TinyLife.PersonalityType') that is required for this action to be available.  
Internally, this is passed into [RequiredPersonality](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_RequiredPersonality 'TinyLife.Actions.ActionType.TypeSettings.RequiredPersonality').  
```csharp
public PersonalityType RequiredPersonality;
```
#### Field Value
[PersonalityType](PersonalityType 'TinyLife.PersonalityType')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_RequiredSkill'></a>
## TalkAction.TalkSettings.RequiredSkill Field
The [SkillType](SkillType 'TinyLife.Skills.SkillType') and level of the skill that is required for this action to become available.  
When the required skill is leveled up, this action will also be displayed in the list of now-available actions.  
Internally, this is passed into [RequiredSkill](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_RequiredSkill 'TinyLife.Actions.ActionType.TypeSettings.RequiredSkill').  
```csharp
public (SkillType Type,int Level) RequiredSkill;
```
#### Field Value
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[SkillType](SkillType 'TinyLife.Skills.SkillType')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_RestoredNeed'></a>
## TalkAction.TalkSettings.RestoredNeed Field
The need (alongside [TinyLife.NeedType.Social](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.NeedType.Social 'TinyLife.NeedType.Social')) that is restored during the conversation  
```csharp
public (NeedType Type,int Amount) RestoredNeed;
```
#### Field Value
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[NeedType](NeedType 'TinyLife.NeedType')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_SpeakStyle'></a>
## TalkAction.TalkSettings.SpeakStyle Field
The speak styles to use when talking, can be a combined flag  
```csharp
public SpeakStyle SpeakStyle;
```
#### Field Value
[SpeakStyle](SpeakStyle 'TinyLife.Objects.SpeakStyle')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_TalkMinutes'></a>
## TalkAction.TalkSettings.TalkMinutes Field
The amount of in-game minutes that this action should last  
```csharp
public float TalkMinutes;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
### Methods
<a name='TinyLife_Actions_TalkAction_TalkSettings_CheckCanExecute(TinyLife_Actions_ActionInfo_bool)'></a>
## TalkAction.TalkSettings.CheckCanExecute(ActionInfo, bool) Method
Checks whether this [TalkSettings](TalkAction_TalkSettings 'TinyLife.Actions.TalkAction.TalkSettings') instance is currently able to be executed.  
Note that this does not take into account the [RequiredSkill](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_RequiredSkill 'TinyLife.Actions.TalkAction.TalkSettings.RequiredSkill') or [RequiredEmotion](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_RequiredEmotion 'TinyLife.Actions.TalkAction.TalkSettings.RequiredEmotion'), which can be validated using [CanExecute(ActionInfo, bool)](ActionType#TinyLife_Actions_ActionType_CanExecute(TinyLife_Actions_ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecute(TinyLife.Actions.ActionInfo, bool)').  
```csharp
public TinyLife.Actions.ActionType.CanExecuteResult CheckCanExecute(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_TalkAction_TalkSettings_CheckCanExecute(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_CheckCanExecute(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
The execution validity result
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_Evaluate(TinyLife_Actions_SocialAction)'></a>
## TalkAction.TalkSettings.Evaluate(SocialAction) Method
Evaluates these [TalkSettings](TalkAction_TalkSettings 'TinyLife.Actions.TalkAction.TalkSettings') after a [TalkAction](TalkAction 'TinyLife.Actions.TalkAction') has completed.  
This method causes friendship and romance to be added to the involved people's [Relationship](Relationship 'TinyLife.Relationship'), adds the [GainedSkill](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_GainedSkill 'TinyLife.Actions.TalkAction.TalkSettings.GainedSkill') etc.  
This method is automatically called by the main conversation partner ([IsMain](SocialAction#TinyLife_Actions_SocialAction_IsMain 'TinyLife.Actions.SocialAction.IsMain')) in [TalkAction](TalkAction 'TinyLife.Actions.TalkAction').  
```csharp
public virtual void Evaluate(TinyLife.Actions.SocialAction action);
```
#### Parameters
<a name='TinyLife_Actions_TalkAction_TalkSettings_Evaluate(TinyLife_Actions_SocialAction)_action'></a>
`action` [SocialAction](SocialAction 'TinyLife.Actions.SocialAction')  
The action
  
  
