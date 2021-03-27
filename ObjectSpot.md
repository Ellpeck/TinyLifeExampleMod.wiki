#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects')
## ObjectSpot Class
An object spot is a [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') extension that is used by [Furniture](Furniture 'TinyLife.Objects.Furniture') to declare a location that another [Furniture](Furniture 'TinyLife.Objects.Furniture') object can be slotted into.  
This behavior is used for things like plates on counters, flower pots on bedside tables etc.  
```csharp
public class ObjectSpot : TinyLife.Objects.AbstractSpot
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') &#129106; ObjectSpot  
### Constructors
- [ObjectSpot(Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Predicate&lt;TinyLife.Objects.FurnitureType&gt;, float, MLEM.Misc.Direction2[])](ObjectSpot-ObjectSpot(Vector2_Vector2_Predicate-FurnitureType-_float_Direction2--) 'TinyLife.Objects.ObjectSpot.ObjectSpot(Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Predicate&lt;TinyLife.Objects.FurnitureType&gt;, float, MLEM.Misc.Direction2[])')
- [ObjectSpot(Microsoft.Xna.Framework.Vector2, System.Predicate&lt;TinyLife.Objects.FurnitureType&gt;, float, MLEM.Misc.Direction2[])](ObjectSpot-ObjectSpot(Vector2_Predicate-FurnitureType-_float_Direction2--) 'TinyLife.Objects.ObjectSpot.ObjectSpot(Microsoft.Xna.Framework.Vector2, System.Predicate&lt;TinyLife.Objects.FurnitureType&gt;, float, MLEM.Misc.Direction2[])')
### Fields
- [IsFurnitureAllowed](ObjectSpot-IsFurnitureAllowed 'TinyLife.Objects.ObjectSpot.IsFurnitureAllowed')
### Methods
- [BarSpots()](ObjectSpot-BarSpots() 'TinyLife.Objects.ObjectSpot.BarSpots()')
- [CounterSpots(bool)](ObjectSpot-CounterSpots(bool) 'TinyLife.Objects.ObjectSpot.CounterSpots(bool)')
- [DoubleShelf(float)](ObjectSpot-DoubleShelf(float) 'TinyLife.Objects.ObjectSpot.DoubleShelf(float)')
- [GetContents&lt;T&gt;(TinyLife.Objects.Furniture, bool)](ObjectSpot-GetContents-T-(Furniture_bool) 'TinyLife.Objects.ObjectSpot.GetContents&lt;T&gt;(TinyLife.Objects.Furniture, bool)')
- [TableSpots(Microsoft.Xna.Framework.Point)](ObjectSpot-TableSpots(Point) 'TinyLife.Objects.ObjectSpot.TableSpots(Microsoft.Xna.Framework.Point)')
