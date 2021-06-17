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
If this is null, the action can always be executed (if the [RequiredSkill](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_RequiredSkill 'TinyLife.Actions.TalkAction.TalkSettings.RequiredSkill') is present).  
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
public SkillType GainedSkill;
```
#### Field Value
[SkillType](SkillType 'TinyLife.Skills.SkillType')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_GainedSkillAmount'></a>
## TalkAction.TalkSettings.GainedSkillAmount Field
The amount of the [GainedSkill](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_GainedSkill 'TinyLife.Actions.TalkAction.TalkSettings.GainedSkill') that is gained  
```csharp
public int GainedSkillAmount;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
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
Note that this value only has an effect if [LoweredEmotionAmount](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_LoweredEmotionAmount 'TinyLife.Actions.TalkAction.TalkSettings.LoweredEmotionAmount') is greater than 0.  
```csharp
public EmotionType LoweredEmotion;
```
#### Field Value
[EmotionType](EmotionType 'TinyLife.Emotions.EmotionType')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_LoweredEmotionAmount'></a>
## TalkAction.TalkSettings.LoweredEmotionAmount Field
The amount that [LoweredEmotion](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_LoweredEmotion 'TinyLife.Actions.TalkAction.TalkSettings.LoweredEmotion') is lowered by when this action is successful for both conversation partners.  
Note that this value only has an effect if [LoweredEmotion](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_LoweredEmotion 'TinyLife.Actions.TalkAction.TalkSettings.LoweredEmotion') is non-null.  
```csharp
public float LoweredEmotionAmount;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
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
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_RequiredEmotion'></a>
## TalkAction.TalkSettings.RequiredEmotion Field
The [EmotionType](EmotionType 'TinyLife.Emotions.EmotionType') that is required for this action to be available  
```csharp
public EmotionType RequiredEmotion;
```
#### Field Value
[EmotionType](EmotionType 'TinyLife.Emotions.EmotionType')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_RequiredSkill'></a>
## TalkAction.TalkSettings.RequiredSkill Field
The [Skill](Skill 'TinyLife.Skills.Skill') that is required for this action to be available  
```csharp
public SkillType RequiredSkill;
```
#### Field Value
[SkillType](SkillType 'TinyLife.Skills.SkillType')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_RequiredSkillLevel'></a>
## TalkAction.TalkSettings.RequiredSkillLevel Field
The skill level of [RequiredSkill](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_RequiredSkill 'TinyLife.Actions.TalkAction.TalkSettings.RequiredSkill') that is required for this action to be available  
```csharp
public int RequiredSkillLevel;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_RestoredNeed'></a>
## TalkAction.TalkSettings.RestoredNeed Field
The need (alongside [TinyLife.NeedType.Social](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.NeedType.Social 'TinyLife.NeedType.Social')) that is restored during the conversation  
```csharp
public NeedType RestoredNeed;
```
#### Field Value
[NeedType](NeedType 'TinyLife.NeedType')
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_RestoredNeedAmount'></a>
## TalkAction.TalkSettings.RestoredNeedAmount Field
The amount of [RestoredNeed](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_RestoredNeed 'TinyLife.Actions.TalkAction.TalkSettings.RestoredNeed') that is restored each update frame  
```csharp
public float RestoredNeedAmount;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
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
This takes into account all of the parameters, including [CanExecute](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_CanExecute 'TinyLife.Actions.TalkAction.TalkSettings.CanExecute'), [RequiredSkill](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_RequiredSkill 'TinyLife.Actions.TalkAction.TalkSettings.RequiredSkill') and [RequiredEmotion](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_RequiredEmotion 'TinyLife.Actions.TalkAction.TalkSettings.RequiredEmotion').  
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
  
  
