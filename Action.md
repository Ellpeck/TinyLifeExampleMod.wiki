#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions')
## Action Class
An action is something that a [Person](Person 'TinyLife.Objects.Person') does.  
An action is always derived from an underlying [ActionType](ActionType 'TinyLife.Actions.ActionType') that contains various action settings.  
Actions can be queued up for a person ([ActionQueue](Person-ActionQueue 'TinyLife.Objects.Person.ActionQueue')) or currently active ([CurrentActions](Person-CurrentActions 'TinyLife.Objects.Person.CurrentActions')).  
To create a more complex action, it is best to extend [MultiAction](MultiAction 'TinyLife.Actions.MultiAction').  
```csharp
public abstract class Action : MLEM.Misc.GenericDataHolder
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Action  

Derived  
&#8627; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction')  
&#8627; [PathfindAction](PathfindAction 'TinyLife.Actions.PathfindAction')  
&#8627; [SocialAction](SocialAction 'TinyLife.Actions.SocialAction')  
&#8627; [TellPeopleToLeaveRoomAction](TellPeopleToLeaveRoomAction 'TinyLife.Actions.TellPeopleToLeaveRoomAction')  
### Constructors
- [Action(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)](Action-Action(ActionType_ActionInfo) 'TinyLife.Actions.Action.Action(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)')
### Fields
- [ForceFail](Action-ForceFail 'TinyLife.Actions.Action.ForceFail')
- [Info](Action-Info 'TinyLife.Actions.Action.Info')
- [Random](Action-Random 'TinyLife.Actions.Action.Random')
- [Type](Action-Type 'TinyLife.Actions.Action.Type')
### Properties
- [ElapsedTime](Action-ElapsedTime 'TinyLife.Actions.Action.ElapsedTime')
- [IsCurrent](Action-IsCurrent 'TinyLife.Actions.Action.IsCurrent')
- [IsUnderlying](Action-IsUnderlying 'TinyLife.Actions.Action.IsUnderlying')
- [Map](Action-Map 'TinyLife.Actions.Action.Map')
- [Person](Action-Person 'TinyLife.Actions.Action.Person')
- [StartedAutomatically](Action-StartedAutomatically 'TinyLife.Actions.Action.StartedAutomatically')
- [Variety](Action-Variety 'TinyLife.Actions.Action.Variety')
### Methods
- [CanCancel(TinyLife.Actions.Action)](Action-CanCancel(Action) 'TinyLife.Actions.Action.CanCancel(TinyLife.Actions.Action)')
- [CanEnqueueConversation(TinyLife.Objects.Person, TinyLife.Actions.ActionType)](Action-CanEnqueueConversation(Person_ActionType) 'TinyLife.Actions.Action.CanEnqueueConversation(TinyLife.Objects.Person, TinyLife.Actions.ActionType)')
- [CanMultitask(TinyLife.Actions.Action)](Action-CanMultitask(Action) 'TinyLife.Actions.Action.CanMultitask(TinyLife.Actions.Action)')
- [CanMultitask(TinyLife.Actions.Action, TinyLife.Actions.Action)](Action-CanMultitask(Action_Action) 'TinyLife.Actions.Action.CanMultitask(TinyLife.Actions.Action, TinyLife.Actions.Action)')
- [CausesExtremelyFastSpeed()](Action-CausesExtremelyFastSpeed() 'TinyLife.Actions.Action.CausesExtremelyFastSpeed()')
- [CompleteIfNeedFull(TinyLife.NeedType, TinyLife.Actions.Action.CompletionType)](Action-CompleteIfNeedFull(NeedType_CompletionType) 'TinyLife.Actions.Action.CompleteIfNeedFull(TinyLife.NeedType, TinyLife.Actions.Action.CompletionType)')
- [CompleteInTime(System.TimeSpan, TinyLife.Skills.SkillType, float)](Action-CompleteInTime(TimeSpan_SkillType_float) 'TinyLife.Actions.Action.CompleteInTime(System.TimeSpan, TinyLife.Skills.SkillType, float)')
- [FindAllFreeFurniture(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType, bool, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, int, bool)](Action-FindAllFreeFurniture(Person_ObjectCategory_FurnitureType_bool_Nullable-Vector2-_int_bool) 'TinyLife.Actions.Action.FindAllFreeFurniture(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType, bool, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, int, bool)')
- [FindAllFreePeople(TinyLife.Actions.ActionType, TinyLife.Objects.Person, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, int)](Action-FindAllFreePeople(ActionType_Person_Nullable-Vector2-_int) 'TinyLife.Actions.Action.FindAllFreePeople(TinyLife.Actions.ActionType, TinyLife.Objects.Person, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, int)')
- [FindFreeFurniture(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, bool)](Action-FindFreeFurniture(Person_ObjectCategory_FurnitureType_Nullable-Vector2-_bool) 'TinyLife.Actions.Action.FindFreeFurniture(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, bool)')
- [GetChair(TinyLife.Objects.Furniture)](Action-GetChair(Furniture) 'TinyLife.Actions.Action.GetChair(TinyLife.Objects.Furniture)')
- [GetDisplayName()](Action-GetDisplayName() 'TinyLife.Actions.Action.GetDisplayName()')
- [GetIconObject()](Action-GetIconObject() 'TinyLife.Actions.Action.GetIconObject()')
- [GetInProgressTime()](Action-GetInProgressTime() 'TinyLife.Actions.Action.GetInProgressTime()')
- [GetNextAction(TinyLife.Actions.Action.CompletionType)](Action-GetNextAction(CompletionType) 'TinyLife.Actions.Action.GetNextAction(TinyLife.Actions.Action.CompletionType)')
- [GetPlaceDirection(TinyLife.Objects.FurnitureType)](Action-GetPlaceDirection(FurnitureType) 'TinyLife.Actions.Action.GetPlaceDirection(TinyLife.Objects.FurnitureType)')
- [GetTableSpot(TinyLife.Objects.Furniture)](Action-GetTableSpot(Furniture) 'TinyLife.Actions.Action.GetTableSpot(TinyLife.Objects.Furniture)')
- [Initialize()](Action-Initialize() 'TinyLife.Actions.Action.Initialize()')
- [IsCompleted()](Action-IsCompleted() 'TinyLife.Actions.Action.IsCompleted()')
- [IsFullyInProgress()](Action-IsFullyInProgress() 'TinyLife.Actions.Action.IsFullyInProgress()')
- [OnCompleted(TinyLife.Actions.Action.CompletionType)](Action-OnCompleted(CompletionType) 'TinyLife.Actions.Action.OnCompleted(TinyLife.Actions.Action.CompletionType)')
- [PutDownOrGoTo(TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType[])](Action-PutDownOrGoTo(ObjectCategory_FurnitureType--) 'TinyLife.Actions.Action.PutDownOrGoTo(TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType[])')
- [Sit(TinyLife.Objects.Furniture, TinyLife.GameSpeed)](Action-Sit(Furniture_GameSpeed) 'TinyLife.Actions.Action.Sit(TinyLife.Objects.Furniture, TinyLife.GameSpeed)')
- [TryForceFail(TinyLife.Actions.ActionType.CanExecuteResult)](Action-TryForceFail(CanExecuteResult) 'TinyLife.Actions.Action.TryForceFail(TinyLife.Actions.ActionType.CanExecuteResult)')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](Action-Update(GameTime_TimeSpan_GameSpeed) 'TinyLife.Actions.Action.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [Validate(TinyLife.Objects.Person)](Action-Validate(Person) 'TinyLife.Actions.Action.Validate(TinyLife.Objects.Person)')
