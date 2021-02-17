#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions')
## ActionType Class
Action types are blueprints for [Action](./Action.md 'TinyLife.Actions.Action') instances which can be registered using [Register(TinyLife.Actions.ActionType.TypeSettings)](./ActionType-Register(TypeSettings).md 'TinyLife.Actions.ActionType.Register(TinyLife.Actions.ActionType.TypeSettings)').  
An action type contains information about its action and can create an instance using [Construct](./ActionType-TypeSettings-Construct.md 'TinyLife.Actions.ActionType.TypeSettings.Construct').  
```csharp
public class ActionType
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ActionType  
### Fields
- [Types](./ActionType-Types.md 'TinyLife.Actions.ActionType.Types')
### Properties
- [Settings](./ActionType-Settings.md 'TinyLife.Actions.ActionType.Settings')
### Methods
- [CanExecuteAll(TinyLife.Actions.ActionInfo, bool, TinyLife.Actions.ActionType.CanExecuteDelegate[])](./ActionType-CanExecuteAll(ActionInfo_bool_CanExecuteDelegate--).md 'TinyLife.Actions.ActionType.CanExecuteAll(TinyLife.Actions.ActionInfo, bool, TinyLife.Actions.ActionType.CanExecuteDelegate[])')
- [CanPlaceHeldItem(TinyLife.Actions.ActionInfo, bool)](./ActionType-CanPlaceHeldItem(ActionInfo_bool).md 'TinyLife.Actions.ActionType.CanPlaceHeldItem(TinyLife.Actions.ActionInfo, bool)')
- [CanWorkAtComputer(TinyLife.Actions.ActionInfo, bool)](./ActionType-CanWorkAtComputer(ActionInfo_bool).md 'TinyLife.Actions.ActionType.CanWorkAtComputer(TinyLife.Actions.ActionInfo, bool)')
- [Construct(TinyLife.Actions.ActionInfo, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;)](./ActionType-Construct(ActionInfo_Nullable-ActionVariety-).md 'TinyLife.Actions.ActionType.Construct(TinyLife.Actions.ActionInfo, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;)')
- [GetDisplayName(TinyLife.Actions.ActionInfo)](./ActionType-GetDisplayName(ActionInfo).md 'TinyLife.Actions.ActionType.GetDisplayName(TinyLife.Actions.ActionInfo)')
- [GetMatchingActions(TinyLife.Objects.ObjectCategory)](./ActionType-GetMatchingActions(ObjectCategory).md 'TinyLife.Actions.ActionType.GetMatchingActions(TinyLife.Objects.ObjectCategory)')
- [HasChair(TinyLife.Actions.ActionInfo, bool)](./ActionType-HasChair(ActionInfo_bool).md 'TinyLife.Actions.ActionType.HasChair(TinyLife.Actions.ActionInfo, bool)')
- [IsComfortable(TinyLife.Actions.ActionInfo, bool)](./ActionType-IsComfortable(ActionInfo_bool).md 'TinyLife.Actions.ActionType.IsComfortable(TinyLife.Actions.ActionInfo, bool)')
- [IsDislikedOrMean(TinyLife.Actions.ActionInfo, bool)](./ActionType-IsDislikedOrMean(ActionInfo_bool).md 'TinyLife.Actions.ActionType.IsDislikedOrMean(TinyLife.Actions.ActionInfo, bool)')
- [IsEmptyHanded(TinyLife.Actions.ActionInfo, bool)](./ActionType-IsEmptyHanded(ActionInfo_bool).md 'TinyLife.Actions.ActionType.IsEmptyHanded(TinyLife.Actions.ActionInfo, bool)')
- [IsFunctional(TinyLife.Actions.ActionInfo, bool)](./ActionType-IsFunctional(ActionInfo_bool).md 'TinyLife.Actions.ActionType.IsFunctional(TinyLife.Actions.ActionInfo, bool)')
- [IsHoldingOrPlaceableOn(TinyLife.Actions.ActionInfo, TinyLife.Objects.ObjectCategory, System.Predicate&lt;TinyLife.Objects.Furniture&gt;)](./ActionType-IsHoldingOrPlaceableOn(ActionInfo_ObjectCategory_Predicate-Furniture-).md 'TinyLife.Actions.ActionType.IsHoldingOrPlaceableOn(TinyLife.Actions.ActionInfo, TinyLife.Objects.ObjectCategory, System.Predicate&lt;TinyLife.Objects.Furniture&gt;)')
- [IsNotEmbarrassed(TinyLife.Actions.ActionInfo, bool)](./ActionType-IsNotEmbarrassed(ActionInfo_bool).md 'TinyLife.Actions.ActionType.IsNotEmbarrassed(TinyLife.Actions.ActionInfo, bool)')
- [IsReadyForRomance(TinyLife.Actions.ActionInfo, bool)](./ActionType-IsReadyForRomance(ActionInfo_bool).md 'TinyLife.Actions.ActionType.IsReadyForRomance(TinyLife.Actions.ActionInfo, bool)')
- [Register(TinyLife.Actions.ActionType.TypeSettings)](./ActionType-Register(TypeSettings).md 'TinyLife.Actions.ActionType.Register(TinyLife.Actions.ActionType.TypeSettings)')
