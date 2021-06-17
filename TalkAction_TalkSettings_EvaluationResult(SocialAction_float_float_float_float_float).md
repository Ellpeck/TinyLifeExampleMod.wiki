#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions').[TalkAction](TalkAction 'TinyLife.Actions.TalkAction').[TalkSettings](TalkAction_TalkSettings 'TinyLife.Actions.TalkAction.TalkSettings')
## TalkAction.TalkSettings.EvaluationResult(SocialAction, float, float, float, float, float) Delegate
A delegate that is used for [Evaluate(SocialAction)](TalkAction_TalkSettings#TinyLife_Actions_TalkAction_TalkSettings_Evaluate(TinyLife_Actions_SocialAction) 'TinyLife.Actions.TalkAction.TalkSettings.Evaluate(TinyLife.Actions.SocialAction)')
```csharp
public delegate void TalkAction.TalkSettings.EvaluationResult(TinyLife.Actions.SocialAction action, ref float romanceGain, ref float friendshipGain, ref float romanceLoss, ref float friendshipLoss, ref float goBadlyChance);
```
#### Parameters
<a name='TinyLife_Actions_TalkAction_TalkSettings_EvaluationResult(TinyLife_Actions_SocialAction_float_float_float_float_float)_action'></a>
`action` [SocialAction](SocialAction 'TinyLife.Actions.SocialAction')  
The action that is being evaluated
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_EvaluationResult(TinyLife_Actions_SocialAction_float_float_float_float_float)_romanceGain'></a>
`romanceGain` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount of romance points that should be gained as a result of this action succeeding, which already has all default changes applied
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_EvaluationResult(TinyLife_Actions_SocialAction_float_float_float_float_float)_friendshipGain'></a>
`friendshipGain` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount of friendship points that should be gained as a result of this action succeeding, which already has all default changes applied
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_EvaluationResult(TinyLife_Actions_SocialAction_float_float_float_float_float)_romanceLoss'></a>
`romanceLoss` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount of romance points that should be lost as a result of this action going badly, which already has all default changes applied
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_EvaluationResult(TinyLife_Actions_SocialAction_float_float_float_float_float)_friendshipLoss'></a>
`friendshipLoss` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount of friendship points that should be lost as a result of this action going badly, which already has all default changes applied
  
<a name='TinyLife_Actions_TalkAction_TalkSettings_EvaluationResult(TinyLife_Actions_SocialAction_float_float_float_float_float)_goBadlyChance'></a>
`goBadlyChance` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The chance, between 0 and 1, that the conversation should end badly. This value already has all of the default changes applied.
  
