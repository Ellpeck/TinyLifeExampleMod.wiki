#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects')
## ObjectSpot Class
An object spot is a [AbstractSpot](./AbstractSpot.md 'TinyLife.Objects.AbstractSpot') extension that is used by [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') to declare a location that another [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') object can be slotted into.  
This behavior is used for things like plates on counters, flower pots on bedside tables etc.  
```csharp
public class ObjectSpot : AbstractSpot
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [AbstractSpot](./AbstractSpot.md 'TinyLife.Objects.AbstractSpot') &#129106; ObjectSpot  
### Constructors
- [ObjectSpot(Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Predicate&lt;TinyLife.Objects.FurnitureType&gt;, float, MLEM.Misc.Direction2[])](./ObjectSpot-ObjectSpot(Vector2_Vector2_Predicate-FurnitureType-_float_Direction2--).md 'TinyLife.Objects.ObjectSpot.ObjectSpot(Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Predicate&lt;TinyLife.Objects.FurnitureType&gt;, float, MLEM.Misc.Direction2[])')
- [ObjectSpot(Microsoft.Xna.Framework.Vector2, System.Predicate&lt;TinyLife.Objects.FurnitureType&gt;, float, MLEM.Misc.Direction2[])](./ObjectSpot-ObjectSpot(Vector2_Predicate-FurnitureType-_float_Direction2--).md 'TinyLife.Objects.ObjectSpot.ObjectSpot(Microsoft.Xna.Framework.Vector2, System.Predicate&lt;TinyLife.Objects.FurnitureType&gt;, float, MLEM.Misc.Direction2[])')
### Fields
- [IsFurnitureAllowed](./ObjectSpot-IsFurnitureAllowed.md 'TinyLife.Objects.ObjectSpot.IsFurnitureAllowed')
### Methods
- [CounterSpots(bool)](./ObjectSpot-CounterSpots(bool).md 'TinyLife.Objects.ObjectSpot.CounterSpots(bool)')
- [GetContents&lt;T&gt;(TinyLife.Objects.Furniture, bool)](./ObjectSpot-GetContents-T-(Furniture_bool).md 'TinyLife.Objects.ObjectSpot.GetContents&lt;T&gt;(TinyLife.Objects.Furniture, bool)')
- [TableSpots(Microsoft.Xna.Framework.Point)](./ObjectSpot-TableSpots(Point).md 'TinyLife.Objects.ObjectSpot.TableSpots(Microsoft.Xna.Framework.Point)')
