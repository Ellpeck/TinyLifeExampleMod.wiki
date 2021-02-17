#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions')
## Action Class
An action is something that a [Person](./Person.md 'TinyLife.Objects.Person') does.  
An action is always derived from an underlying [ActionType](./ActionType.md 'TinyLife.Actions.ActionType') that contains various action settings.  
Actions can be queued up for a person ([ActionQueue](./Person-ActionQueue.md 'TinyLife.Objects.Person.ActionQueue')) or currently active ([CurrentActions](./Person-CurrentActions.md 'TinyLife.Objects.Person.CurrentActions')).  
To create a more complex action, it is best to extend [MultiAction](./MultiAction.md 'TinyLife.Actions.MultiAction').  
```csharp
public abstract class Action : GenericDataHolder
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Action  

Derived  
&#8627; [MultiAction](./MultiAction.md 'TinyLife.Actions.MultiAction')  
&#8627; [PathfindAction](./PathfindAction.md 'TinyLife.Actions.PathfindAction')  
&#8627; [SocialAction](./SocialAction.md 'TinyLife.Actions.SocialAction')  
&#8627; [TellPeopleToLeaveRoomAction](./TellPeopleToLeaveRoomAction.md 'TinyLife.Actions.TellPeopleToLeaveRoomAction')  
### Constructors
- [Action(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)](./Action-Action(ActionType_ActionInfo).md 'TinyLife.Actions.Action.Action(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)')
### Fields
- [ForceFail](./Action-ForceFail.md 'TinyLife.Actions.Action.ForceFail')
- [Info](./Action-Info.md 'TinyLife.Actions.Action.Info')
- [Random](./Action-Random.md 'TinyLife.Actions.Action.Random')
- [Type](./Action-Type.md 'TinyLife.Actions.Action.Type')
### Properties
- [ElapsedTime](./Action-ElapsedTime.md 'TinyLife.Actions.Action.ElapsedTime')
- [IsCurrent](./Action-IsCurrent.md 'TinyLife.Actions.Action.IsCurrent')
- [IsUnderlying](./Action-IsUnderlying.md 'TinyLife.Actions.Action.IsUnderlying')
- [Map](./Action-Map.md 'TinyLife.Actions.Action.Map')
- [Person](./Action-Person.md 'TinyLife.Actions.Action.Person')
- [StartedAutomatically](./Action-StartedAutomatically.md 'TinyLife.Actions.Action.StartedAutomatically')
- [Variety](./Action-Variety.md 'TinyLife.Actions.Action.Variety')
### Methods
- [CanCancel(TinyLife.Actions.Action)](./Action-CanCancel(Action).md 'TinyLife.Actions.Action.CanCancel(TinyLife.Actions.Action)')
- [CanEnqueueConversation(TinyLife.Objects.Person, TinyLife.Actions.ActionType)](./Action-CanEnqueueConversation(Person_ActionType).md 'TinyLife.Actions.Action.CanEnqueueConversation(TinyLife.Objects.Person, TinyLife.Actions.ActionType)')
- [CanMultitask(TinyLife.Actions.Action)](./Action-CanMultitask(Action).md 'TinyLife.Actions.Action.CanMultitask(TinyLife.Actions.Action)')
- [CanMultitask(TinyLife.Actions.Action, TinyLife.Actions.Action)](./Action-CanMultitask(Action_Action).md 'TinyLife.Actions.Action.CanMultitask(TinyLife.Actions.Action, TinyLife.Actions.Action)')
- [CausesExtremelyFastSpeed()](./Action-CausesExtremelyFastSpeed().md 'TinyLife.Actions.Action.CausesExtremelyFastSpeed()')
- [CompleteIfNeedFull(TinyLife.NeedType, TinyLife.Actions.Action.CompletionType)](./Action-CompleteIfNeedFull(NeedType_CompletionType).md 'TinyLife.Actions.Action.CompleteIfNeedFull(TinyLife.NeedType, TinyLife.Actions.Action.CompletionType)')
- [CompleteInTime(System.TimeSpan, TinyLife.Skills.SkillType, float)](./Action-CompleteInTime(TimeSpan_SkillType_float).md 'TinyLife.Actions.Action.CompleteInTime(System.TimeSpan, TinyLife.Skills.SkillType, float)')
- [FindAllFreeFurniture(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType, bool, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, int, bool)](./Action-FindAllFreeFurniture(Person_ObjectCategory_FurnitureType_bool_Nullable-Vector2-_int_bool).md 'TinyLife.Actions.Action.FindAllFreeFurniture(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType, bool, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, int, bool)')
- [FindAllFreePeople(TinyLife.Actions.ActionType, TinyLife.Objects.Person, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, int)](./Action-FindAllFreePeople(ActionType_Person_Nullable-Vector2-_int).md 'TinyLife.Actions.Action.FindAllFreePeople(TinyLife.Actions.ActionType, TinyLife.Objects.Person, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, int)')
- [FindFreeFurniture(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, bool)](./Action-FindFreeFurniture(Person_ObjectCategory_FurnitureType_Nullable-Vector2-_bool).md 'TinyLife.Actions.Action.FindFreeFurniture(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, bool)')
- [GetChair(TinyLife.Objects.Furniture)](./Action-GetChair(Furniture).md 'TinyLife.Actions.Action.GetChair(TinyLife.Objects.Furniture)')
- [GetDisplayName()](./Action-GetDisplayName().md 'TinyLife.Actions.Action.GetDisplayName()')
- [GetIconObject()](./Action-GetIconObject().md 'TinyLife.Actions.Action.GetIconObject()')
- [GetInProgressTime()](./Action-GetInProgressTime().md 'TinyLife.Actions.Action.GetInProgressTime()')
- [GetNextAction(TinyLife.Actions.Action.CompletionType)](./Action-GetNextAction(CompletionType).md 'TinyLife.Actions.Action.GetNextAction(TinyLife.Actions.Action.CompletionType)')
- [GetPlaceDirection(TinyLife.Objects.FurnitureType)](./Action-GetPlaceDirection(FurnitureType).md 'TinyLife.Actions.Action.GetPlaceDirection(TinyLife.Objects.FurnitureType)')
- [GetTableSpot(TinyLife.Objects.Furniture)](./Action-GetTableSpot(Furniture).md 'TinyLife.Actions.Action.GetTableSpot(TinyLife.Objects.Furniture)')
- [Initialize()](./Action-Initialize().md 'TinyLife.Actions.Action.Initialize()')
- [IsCompleted()](./Action-IsCompleted().md 'TinyLife.Actions.Action.IsCompleted()')
- [IsFullyInProgress()](./Action-IsFullyInProgress().md 'TinyLife.Actions.Action.IsFullyInProgress()')
- [OnCompleted(TinyLife.Actions.Action.CompletionType)](./Action-OnCompleted(CompletionType).md 'TinyLife.Actions.Action.OnCompleted(TinyLife.Actions.Action.CompletionType)')
- [PutDownOrGoTo(TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType[])](./Action-PutDownOrGoTo(ObjectCategory_FurnitureType--).md 'TinyLife.Actions.Action.PutDownOrGoTo(TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType[])')
- [Sit(TinyLife.Objects.Furniture, TinyLife.GameSpeed)](./Action-Sit(Furniture_GameSpeed).md 'TinyLife.Actions.Action.Sit(TinyLife.Objects.Furniture, TinyLife.GameSpeed)')
- [TryForceFail(TinyLife.Actions.ActionType.CanExecuteResult)](./Action-TryForceFail(CanExecuteResult).md 'TinyLife.Actions.Action.TryForceFail(TinyLife.Actions.ActionType.CanExecuteResult)')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./Action-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Actions.Action.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [Validate(TinyLife.Objects.Person)](./Action-Validate(Person).md 'TinyLife.Actions.Action.Validate(TinyLife.Objects.Person)')
