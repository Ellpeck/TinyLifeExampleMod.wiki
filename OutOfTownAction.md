#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions')
## OutOfTownAction Class
An out-of-town action is an action where the [Person](./Person.md 'TinyLife.Objects.Person') finds the closest exit road and then exits the city using that road.  
Out-of-town actions are things like going to work, where the destination location isn't visible to the player.  
```csharp
public abstract class OutOfTownAction : MultiAction
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](./Action.md 'TinyLife.Actions.Action') &#129106; [MultiAction](./MultiAction.md 'TinyLife.Actions.MultiAction') &#129106; OutOfTownAction  
### Constructors
- [OutOfTownAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo, TinyLife.NeedType[])](./OutOfTownAction-OutOfTownAction(ActionType_ActionInfo_NeedType--).md 'TinyLife.Actions.OutOfTownAction.OutOfTownAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo, TinyLife.NeedType[])')
### Fields
- [NeedsToTakeCareOf](./OutOfTownAction-NeedsToTakeCareOf.md 'TinyLife.Actions.OutOfTownAction.NeedsToTakeCareOf')
### Methods
- [AndThenInitialize()](./OutOfTownAction-AndThenInitialize().md 'TinyLife.Actions.OutOfTownAction.AndThenInitialize()')
- [AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./OutOfTownAction-AndThenUpdate(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Actions.OutOfTownAction.AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [CanEnqueueConversation(TinyLife.Objects.Person, TinyLife.Actions.ActionType)](./OutOfTownAction-CanEnqueueConversation(Person_ActionType).md 'TinyLife.Actions.OutOfTownAction.CanEnqueueConversation(TinyLife.Objects.Person, TinyLife.Actions.ActionType)')
- [CausesExtremelyFastSpeed()](./OutOfTownAction-CausesExtremelyFastSpeed().md 'TinyLife.Actions.OutOfTownAction.CausesExtremelyFastSpeed()')
- [CreateFirstActions()](./OutOfTownAction-CreateFirstActions().md 'TinyLife.Actions.OutOfTownAction.CreateFirstActions()')
- [GetClosestExitRoad()](./OutOfTownAction-GetClosestExitRoad().md 'TinyLife.Actions.OutOfTownAction.GetClosestExitRoad()')
- [GetNextAction(TinyLife.Actions.Action.CompletionType)](./OutOfTownAction-GetNextAction(CompletionType).md 'TinyLife.Actions.OutOfTownAction.GetNextAction(TinyLife.Actions.Action.CompletionType)')
