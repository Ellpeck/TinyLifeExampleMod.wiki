#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions')
## ActionType Class
Action types are blueprints for [Action](Action 'TinyLife.Actions.Action') instances which can be registered using [Register(TinyLife.Actions.ActionType.TypeSettings)](ActionType-Register(TypeSettings) 'TinyLife.Actions.ActionType.Register(TinyLife.Actions.ActionType.TypeSettings)').  
An action type contains information about its action and can create an instance using [Construct](ActionType-TypeSettings-Construct 'TinyLife.Actions.ActionType.TypeSettings.Construct').  
```csharp
public class ActionType
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ActionType  
### Fields
- [Types](ActionType-Types 'TinyLife.Actions.ActionType.Types')
### Properties
- [Settings](ActionType-Settings 'TinyLife.Actions.ActionType.Settings')
### Methods
- [CanExecuteAll(TinyLife.Actions.ActionInfo, bool, TinyLife.Actions.ActionType.CanExecuteDelegate[])](ActionType-CanExecuteAll(ActionInfo_bool_CanExecuteDelegate--) 'TinyLife.Actions.ActionType.CanExecuteAll(TinyLife.Actions.ActionInfo, bool, TinyLife.Actions.ActionType.CanExecuteDelegate[])')
- [CanPlaceHeldItem(TinyLife.Actions.ActionInfo, bool)](ActionType-CanPlaceHeldItem(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanPlaceHeldItem(TinyLife.Actions.ActionInfo, bool)')
- [CanWorkAtComputer(TinyLife.Actions.ActionInfo, bool)](ActionType-CanWorkAtComputer(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanWorkAtComputer(TinyLife.Actions.ActionInfo, bool)')
- [Construct(TinyLife.Actions.ActionInfo, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;)](ActionType-Construct(ActionInfo_Nullable-ActionVariety-) 'TinyLife.Actions.ActionType.Construct(TinyLife.Actions.ActionInfo, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;)')
- [GetDisplayName(TinyLife.Actions.ActionInfo)](ActionType-GetDisplayName(ActionInfo) 'TinyLife.Actions.ActionType.GetDisplayName(TinyLife.Actions.ActionInfo)')
- [GetMatchingActions(TinyLife.Objects.ObjectCategory)](ActionType-GetMatchingActions(ObjectCategory) 'TinyLife.Actions.ActionType.GetMatchingActions(TinyLife.Objects.ObjectCategory)')
- [HasChair(TinyLife.Actions.ActionInfo, bool)](ActionType-HasChair(ActionInfo_bool) 'TinyLife.Actions.ActionType.HasChair(TinyLife.Actions.ActionInfo, bool)')
- [IsComfortable(TinyLife.Actions.ActionInfo, bool)](ActionType-IsComfortable(ActionInfo_bool) 'TinyLife.Actions.ActionType.IsComfortable(TinyLife.Actions.ActionInfo, bool)')
- [IsDislikedOrMean(TinyLife.Actions.ActionInfo, bool)](ActionType-IsDislikedOrMean(ActionInfo_bool) 'TinyLife.Actions.ActionType.IsDislikedOrMean(TinyLife.Actions.ActionInfo, bool)')
- [IsEmptyHanded(TinyLife.Actions.ActionInfo, bool)](ActionType-IsEmptyHanded(ActionInfo_bool) 'TinyLife.Actions.ActionType.IsEmptyHanded(TinyLife.Actions.ActionInfo, bool)')
- [IsFunctional(TinyLife.Actions.ActionInfo, bool)](ActionType-IsFunctional(ActionInfo_bool) 'TinyLife.Actions.ActionType.IsFunctional(TinyLife.Actions.ActionInfo, bool)')
- [IsHoldingOrPlaceableOn(TinyLife.Actions.ActionInfo, TinyLife.Objects.ObjectCategory, System.Predicate&lt;TinyLife.Objects.Furniture&gt;)](ActionType-IsHoldingOrPlaceableOn(ActionInfo_ObjectCategory_Predicate-Furniture-) 'TinyLife.Actions.ActionType.IsHoldingOrPlaceableOn(TinyLife.Actions.ActionInfo, TinyLife.Objects.ObjectCategory, System.Predicate&lt;TinyLife.Objects.Furniture&gt;)')
- [IsNotEmbarrassed(TinyLife.Actions.ActionInfo, bool)](ActionType-IsNotEmbarrassed(ActionInfo_bool) 'TinyLife.Actions.ActionType.IsNotEmbarrassed(TinyLife.Actions.ActionInfo, bool)')
- [IsReadyForRomance(TinyLife.Actions.ActionInfo, bool)](ActionType-IsReadyForRomance(ActionInfo_bool) 'TinyLife.Actions.ActionType.IsReadyForRomance(TinyLife.Actions.ActionInfo, bool)')
- [Register(TinyLife.Actions.ActionType.TypeSettings)](ActionType-Register(TypeSettings) 'TinyLife.Actions.ActionType.Register(TinyLife.Actions.ActionType.TypeSettings)')
