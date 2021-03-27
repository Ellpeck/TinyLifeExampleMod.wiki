#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects')
## ActionSpot Class
An action spot is a [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') extension that is used by [Furniture](Furniture 'TinyLife.Objects.Furniture') to declare a location that a [Person](Person 'TinyLife.Objects.Person') can interact with the furniture at  
```csharp
public class ActionSpot : TinyLife.Objects.AbstractSpot
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') &#129106; ActionSpot  
### Constructors
- [ActionSpot(Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, float, MLEM.Misc.Direction2[])](ActionSpot-ActionSpot(Vector2_Vector2_float_Direction2--) 'TinyLife.Objects.ActionSpot.ActionSpot(Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, float, MLEM.Misc.Direction2[])')
- [ActionSpot(Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2[])](ActionSpot-ActionSpot(Vector2_Direction2--) 'TinyLife.Objects.ActionSpot.ActionSpot(Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2[])')
- [ActionSpot(Microsoft.Xna.Framework.Vector2, float, MLEM.Misc.Direction2[])](ActionSpot-ActionSpot(Vector2_float_Direction2--) 'TinyLife.Objects.ActionSpot.ActionSpot(Microsoft.Xna.Framework.Vector2, float, MLEM.Misc.Direction2[])')
### Fields
- [CategoryRestriction](ActionSpot-CategoryRestriction 'TinyLife.Objects.ActionSpot.CategoryRestriction')
- [DrawLayer](ActionSpot-DrawLayer 'TinyLife.Objects.ActionSpot.DrawLayer')
### Methods
- [BedSpots(bool)](ActionSpot-BedSpots(bool) 'TinyLife.Objects.ActionSpot.BedSpots(bool)')
- [GetFreeDirections(TinyLife.Objects.Furniture, TinyLife.Objects.Person)](ActionSpot-GetFreeDirections(Furniture_Person) 'TinyLife.Objects.ActionSpot.GetFreeDirections(TinyLife.Objects.Furniture, TinyLife.Objects.Person)')
- [GetOccupants(TinyLife.Objects.Furniture, bool)](ActionSpot-GetOccupants(Furniture_bool) 'TinyLife.Objects.ActionSpot.GetOccupants(TinyLife.Objects.Furniture, bool)')
