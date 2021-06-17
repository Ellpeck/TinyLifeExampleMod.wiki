#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions').[ActionType](ActionType 'TinyLife.Actions.ActionType')
## ActionType.CanExecuteResult Enum
An enumeration that represents whether or not an action can be executed. This is used by [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)').  
```csharp
public enum ActionType.CanExecuteResult

```
#### Fields
<a name='TinyLife_Actions_ActionType_CanExecuteResult_BlockedByEmotionModifier'></a>
`BlockedByEmotionModifier` 17  
A result that should be returned if a specific [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier') blocks an action  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_Expired'></a>
`Expired` 16  
A result that should be returned if the action obejct is considered expired  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_Hidden'></a>
`Hidden` 0  
A result that causes the action to be hidden from the actions menu (and thus be unstartable)  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_HoldingItem'></a>
`HoldingItem` 2  
A result that should be returned when the [Person](Person 'TinyLife.Objects.Person') in question is currently holding an item which interferes with the action in some way  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_NoChair'></a>
`NoChair` 4  
A result that should be returned when a chair is required for the action, but there is none present  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_NoMatchingObjectAround'></a>
`NoMatchingObjectAround` 14  
A result that should be returned if some object that is required for an action is missing, like a sink for cleaning a dish  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_NoSpace'></a>
`NoSpace` 3  
A result that should be returned when the [Furniture](Furniture 'TinyLife.Objects.Furniture') in question has no space for an item  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_NotEnoughMoney'></a>
`NotEnoughMoney` 5  
A result that should be returned when there is not enough money in the [Household](Household 'TinyLife.World.Household') to execute this action  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_NotEnoughSkill'></a>
`NotEnoughSkill` 6  
A result that should be returned if the [Person](Person 'TinyLife.Objects.Person') in question does not have a skill level high enough to execute this action  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_NotYours'></a>
`NotYours` 8  
A result that should be returned if the [Person](Person 'TinyLife.Objects.Person') does not own the [MapObject](MapObject 'TinyLife.Objects.MapObject') that this action is executed on  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_ObjectBroken'></a>
`ObjectBroken` 13  
A result that should be returned if the [BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture') involved in the action is broken  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_TooEmbarrassed'></a>
`TooEmbarrassed` 10  
A result that should be returned if the [Person](Person 'TinyLife.Objects.Person') is considered too embarrassed to do something  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_TooFar'></a>
`TooFar` 7  
A result that should be returned if the [Person](Person 'TinyLife.Objects.Person') in question is too far away to execute this action  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_TooSad'></a>
`TooSad` 11  
A result that should be returned if the [Person](Person 'TinyLife.Objects.Person') is considered too sad to do something  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_TooStunned'></a>
`TooStunned` 19  
A result that should be returned if a person is [TinyLife.Emotions.EmotionType.Stunned](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Stunned 'TinyLife.Emotions.EmotionType.Stunned') and it prevents an action  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_TooUncomfortable'></a>
`TooUncomfortable` 9  
A result that should be returned if the [Person](Person 'TinyLife.Objects.Person') is considered emotionally too uncomfortable to do something  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_UtilitiesDisabled'></a>
`UtilitiesDisabled` 15  
A result that should be returned if the [Household](Household 'TinyLife.World.Household')'s utilities are disabled due to unpaid bills  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_Valid'></a>
`Valid` 1  
A result that causes the action to be executable both by [PersonAi](PersonAi 'TinyLife.Objects.PersonAi') and by a player  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_WaitingRequired'></a>
`WaitingRequired` 18  
A result that should be returned if an action has to be waited for due to a cooldown  
  
<a name='TinyLife_Actions_ActionType_CanExecuteResult_WrongRelationshipType'></a>
`WrongRelationshipType` 12  
A result that should be returned if the [Person](Person 'TinyLife.Objects.Person') has the wrong [Relationship](Relationship 'TinyLife.Relationship') to a given other person  
  
