#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions')
## ActionInfo Class
An action info is a set of information that is required to execute an action  
```csharp
public class ActionInfo : GenericDataHolder
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; ActionInfo  
### Fields
- [ActionLocation](./ActionInfo-ActionLocation.md 'TinyLife.Actions.ActionInfo.ActionLocation')
- [ActionObject](./ActionInfo-ActionObject.md 'TinyLife.Actions.ActionInfo.ActionObject')
### Properties
- [ActionSpot](./ActionInfo-ActionSpot.md 'TinyLife.Actions.ActionInfo.ActionSpot')
- [Map](./ActionInfo-Map.md 'TinyLife.Actions.ActionInfo.Map')
- [Person](./ActionInfo-Person.md 'TinyLife.Actions.ActionInfo.Person')
### Methods
- [AddAuxiliaryObject(TinyLife.Objects.MapObject)](./ActionInfo-AddAuxiliaryObject(MapObject).md 'TinyLife.Actions.ActionInfo.AddAuxiliaryObject(TinyLife.Objects.MapObject)')
- [FromLocation(TinyLife.Objects.Person, Microsoft.Xna.Framework.Vector2)](./ActionInfo-FromLocation(Person_Vector2).md 'TinyLife.Actions.ActionInfo.FromLocation(TinyLife.Objects.Person, Microsoft.Xna.Framework.Vector2)')
- [FromObjectGeneric(TinyLife.Objects.Person, TinyLife.Objects.MapObject)](./ActionInfo-FromObjectGeneric(Person_MapObject).md 'TinyLife.Actions.ActionInfo.FromObjectGeneric(TinyLife.Objects.Person, TinyLife.Objects.MapObject)')
- [GetActionObject&lt;T&gt;()](./ActionInfo-GetActionObject-T-().md 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()')
- [GetInvolvedObject&lt;T&gt;(TinyLife.Objects.ObjectCategory)](./ActionInfo-GetInvolvedObject-T-(ObjectCategory).md 'TinyLife.Actions.ActionInfo.GetInvolvedObject&lt;T&gt;(TinyLife.Objects.ObjectCategory)')
- [GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory)](./ActionInfo-GetInvolvedObjects-T-(ObjectCategory).md 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory)')
- [OccupyFreeActionSpot(TinyLife.Objects.ObjectCategory, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)](./ActionInfo-OccupyFreeActionSpot(ObjectCategory_bool_Nullable-Direction2-).md 'TinyLife.Actions.ActionInfo.OccupyFreeActionSpot(TinyLife.Objects.ObjectCategory, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)')
- [ToFreeActionSpot(TinyLife.Objects.ObjectCategory)](./ActionInfo-ToFreeActionSpot(ObjectCategory).md 'TinyLife.Actions.ActionInfo.ToFreeActionSpot(TinyLife.Objects.ObjectCategory)')
- [Validate(TinyLife.Objects.Person)](./ActionInfo-Validate(Person).md 'TinyLife.Actions.ActionInfo.Validate(TinyLife.Objects.Person)')
