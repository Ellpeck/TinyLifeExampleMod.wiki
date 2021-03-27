#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions')
## OutOfTownAction Class
An out-of-town action is an action where the [Person](Person 'TinyLife.Objects.Person') finds the closest exit road and then exits the city using that road.  
Out-of-town actions are things like going to work, where the destination location isn't visible to the player.  
```csharp
public abstract class OutOfTownAction : TinyLife.Actions.MultiAction
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; OutOfTownAction  
### Constructors
- [OutOfTownAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo, bool, TinyLife.NeedType[])](OutOfTownAction-OutOfTownAction(ActionType_ActionInfo_bool_NeedType--) 'TinyLife.Actions.OutOfTownAction.OutOfTownAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo, bool, TinyLife.NeedType[])')
### Fields
- [NeedsToTakeCareOf](OutOfTownAction-NeedsToTakeCareOf 'TinyLife.Actions.OutOfTownAction.NeedsToTakeCareOf')
### Methods
- [AndThenInitialize()](OutOfTownAction-AndThenInitialize() 'TinyLife.Actions.OutOfTownAction.AndThenInitialize()')
- [AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](OutOfTownAction-AndThenUpdate(GameTime_TimeSpan_GameSpeed) 'TinyLife.Actions.OutOfTownAction.AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [CanEnqueueConversation(TinyLife.Objects.Person, TinyLife.Actions.ActionType)](OutOfTownAction-CanEnqueueConversation(Person_ActionType) 'TinyLife.Actions.OutOfTownAction.CanEnqueueConversation(TinyLife.Objects.Person, TinyLife.Actions.ActionType)')
- [CausesExtremelyFastSpeed()](OutOfTownAction-CausesExtremelyFastSpeed() 'TinyLife.Actions.OutOfTownAction.CausesExtremelyFastSpeed()')
- [CreateFirstActions()](OutOfTownAction-CreateFirstActions() 'TinyLife.Actions.OutOfTownAction.CreateFirstActions()')
- [GetClosestExitRoad()](OutOfTownAction-GetClosestExitRoad() 'TinyLife.Actions.OutOfTownAction.GetClosestExitRoad()')
- [GetNextAction(TinyLife.Actions.Action.CompletionType)](OutOfTownAction-GetNextAction(CompletionType) 'TinyLife.Actions.OutOfTownAction.GetNextAction(TinyLife.Actions.Action.CompletionType)')
