#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects')
## ActionSpot Class
An action spot is a [AbstractSpot](./AbstractSpot.md 'TinyLife.Objects.AbstractSpot') extension that is used by [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') to declare a location that a [Person](./Person.md 'TinyLife.Objects.Person') can interact with the furniture at  
```csharp
public class ActionSpot : AbstractSpot
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [AbstractSpot](./AbstractSpot.md 'TinyLife.Objects.AbstractSpot') &#129106; ActionSpot  
### Constructors
- [ActionSpot(Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, float, MLEM.Misc.Direction2[])](./ActionSpot-ActionSpot(Vector2_Vector2_float_Direction2--).md 'TinyLife.Objects.ActionSpot.ActionSpot(Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, float, MLEM.Misc.Direction2[])')
- [ActionSpot(Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2[])](./ActionSpot-ActionSpot(Vector2_Direction2--).md 'TinyLife.Objects.ActionSpot.ActionSpot(Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2[])')
- [ActionSpot(Microsoft.Xna.Framework.Vector2, float, MLEM.Misc.Direction2[])](./ActionSpot-ActionSpot(Vector2_float_Direction2--).md 'TinyLife.Objects.ActionSpot.ActionSpot(Microsoft.Xna.Framework.Vector2, float, MLEM.Misc.Direction2[])')
### Fields
- [CategoryRestriction](./ActionSpot-CategoryRestriction.md 'TinyLife.Objects.ActionSpot.CategoryRestriction')
- [DrawLayer](./ActionSpot-DrawLayer.md 'TinyLife.Objects.ActionSpot.DrawLayer')
### Methods
- [GetFreeDirections(TinyLife.Objects.Furniture, TinyLife.Objects.Person)](./ActionSpot-GetFreeDirections(Furniture_Person).md 'TinyLife.Objects.ActionSpot.GetFreeDirections(TinyLife.Objects.Furniture, TinyLife.Objects.Person)')
- [GetOccupants(TinyLife.Objects.Furniture, bool)](./ActionSpot-GetOccupants(Furniture_bool).md 'TinyLife.Objects.ActionSpot.GetOccupants(TinyLife.Objects.Furniture, bool)')
