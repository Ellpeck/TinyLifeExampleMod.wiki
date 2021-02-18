#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects')
## Furniture Class
A furniture is an instance of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') which is placed in the world, or in a [Person](Person 'TinyLife.Objects.Person')'s hand.  
To register a custom furniture, use [Register(TinyLife.Objects.FurnitureType.TypeSettings)](FurnitureType-Register(TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  
```csharp
public class Furniture : TinyLife.Objects.MapObject,
TinyLife.World.IPricedObject
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; Furniture  

Derived  
&#8627; [BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture')  
&#8627; [CornerFurniture](CornerFurniture 'TinyLife.Objects.CornerFurniture')  
&#8627; [Fence](Fence 'TinyLife.Objects.Fence')  
&#8627; [FoodTypedItem](FoodTypedItem 'TinyLife.Objects.FoodTypedItem')  
&#8627; [Gravestone](Gravestone 'TinyLife.Objects.Gravestone')  
&#8627; [Painting](Painting 'TinyLife.Objects.Painting')  

Implements [IPricedObject](IPricedObject 'TinyLife.World.IPricedObject')  
### Constructors
- [Furniture(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)](Furniture-Furniture(Guid_FurnitureType_int--_Map_Vector2) 'TinyLife.Objects.Furniture.Furniture(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)')
### Fields
- [Colors](Furniture-Colors 'TinyLife.Objects.Furniture.Colors')
- [Rotation](Furniture-Rotation 'TinyLife.Objects.Furniture.Rotation')
- [Type](Furniture-Type 'TinyLife.Objects.Furniture.Type')
### Properties
- [Area](Furniture-Area 'TinyLife.Objects.Furniture.Area')
- [ParentFurniture](Furniture-ParentFurniture 'TinyLife.Objects.Furniture.ParentFurniture')
- [ParentObjectSpot](Furniture-ParentObjectSpot 'TinyLife.Objects.Furniture.ParentObjectSpot')
- [VisualPosition](Furniture-VisualPosition 'TinyLife.Objects.Furniture.VisualPosition')
### Methods
- [AddChild(TinyLife.Objects.Furniture, MLEM.Misc.Direction2, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;)](Furniture-AddChild(Furniture_Direction2_Nullable-Vector2-) 'TinyLife.Objects.Furniture.AddChild(TinyLife.Objects.Furniture, MLEM.Misc.Direction2, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;)')
- [AddChild&lt;T&gt;(TinyLife.Objects.FurnitureType, MLEM.Misc.Direction2, int[], System.Nullable&lt;System.Guid&gt;, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;)](Furniture-AddChild-T-(FurnitureType_Direction2_int--_Nullable-Guid-_Nullable-Vector2-) 'TinyLife.Objects.Furniture.AddChild&lt;T&gt;(TinyLife.Objects.FurnitureType, MLEM.Misc.Direction2, int[], System.Nullable&lt;System.Guid&gt;, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;)')
- [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, MLEM.Misc.Direction2, int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool)](Furniture-Draw(GameTime_SpriteBatch_Vector2_Vector2_Nullable-Color-_Direction2_int--_float_bool_Furniture_ObjectSpot_float_bool) 'TinyLife.Objects.Furniture.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, MLEM.Misc.Direction2, int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool)')
- [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)](Furniture-Draw(GameTime_SpriteBatch_Vector2_Nullable-Color-) 'TinyLife.Objects.Furniture.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)')
- [DrawUi(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, MLEM.Ui.Elements.Element, float, int[])](Furniture-DrawUi(GameTime_SpriteBatch_Element_float_int--) 'TinyLife.Objects.Furniture.DrawUi(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, MLEM.Ui.Elements.Element, float, int[])')
- [GetActionSpotInfo(TinyLife.Objects.Person, TinyLife.Objects.ActionSpot, MLEM.Misc.Direction2)](Furniture-GetActionSpotInfo(Person_ActionSpot_Direction2) 'TinyLife.Objects.Furniture.GetActionSpotInfo(TinyLife.Objects.Person, TinyLife.Objects.ActionSpot, MLEM.Misc.Direction2)')
- [GetAiPriority(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)](Furniture-GetAiPriority(Person_ObjectCategory) 'TinyLife.Objects.Furniture.GetAiPriority(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)')
- [GetCategories(TinyLife.Objects.Person)](Furniture-GetCategories(Person) 'TinyLife.Objects.Furniture.GetCategories(TinyLife.Objects.Person)')
- [GetChildren&lt;T&gt;()](Furniture-GetChildren-T-() 'TinyLife.Objects.Furniture.GetChildren&lt;T&gt;()')
- [GetDescription()](Furniture-GetDescription() 'TinyLife.Objects.Furniture.GetDescription()')
- [GetFreeActionSpot(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)](Furniture-GetFreeActionSpot(Person_ObjectCategory) 'TinyLife.Objects.Furniture.GetFreeActionSpot(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)')
- [GetFreeActionSpotInfo(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)](Furniture-GetFreeActionSpotInfo(Person_ObjectCategory) 'TinyLife.Objects.Furniture.GetFreeActionSpotInfo(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)')
- [GetFreeActionSpots(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)](Furniture-GetFreeActionSpots(Person_ObjectCategory) 'TinyLife.Objects.Furniture.GetFreeActionSpots(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)')
- [GetFreeObjectSpot(TinyLife.Objects.FurnitureType, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;)](Furniture-GetFreeObjectSpot(FurnitureType_Nullable-Vector2-) 'TinyLife.Objects.Furniture.GetFreeObjectSpot(TinyLife.Objects.FurnitureType, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;)')
- [GetPrice()](Furniture-GetPrice() 'TinyLife.Objects.Furniture.GetPrice()')
- [Intersects(MLEM.Misc.RectangleF)](Furniture-Intersects(RectangleF) 'TinyLife.Objects.Furniture.Intersects(MLEM.Misc.RectangleF)')
- [OnAdded()](Furniture-OnAdded() 'TinyLife.Objects.Furniture.OnAdded()')
- [OnNeighborChanged(TinyLife.Objects.Furniture)](Furniture-OnNeighborChanged(Furniture) 'TinyLife.Objects.Furniture.OnNeighborChanged(TinyLife.Objects.Furniture)')
- [OnRemoved()](Furniture-OnRemoved() 'TinyLife.Objects.Furniture.OnRemoved()')
- [RemoveChildren&lt;T&gt;(System.Predicate&lt;T&gt;)](Furniture-RemoveChildren-T-(Predicate-T-) 'TinyLife.Objects.Furniture.RemoveChildren&lt;T&gt;(System.Predicate&lt;T&gt;)')
- [SetChild(TinyLife.Objects.ObjectSpot, TinyLife.Objects.Furniture, MLEM.Misc.Direction2)](Furniture-SetChild(ObjectSpot_Furniture_Direction2) 'TinyLife.Objects.Furniture.SetChild(TinyLife.Objects.ObjectSpot, TinyLife.Objects.Furniture, MLEM.Misc.Direction2)')
- [SetChild(TinyLife.Objects.ObjectSpot, TinyLife.Objects.FurnitureType, MLEM.Misc.Direction2, int[], System.Nullable&lt;System.Guid&gt;)](Furniture-SetChild(ObjectSpot_FurnitureType_Direction2_int--_Nullable-Guid-) 'TinyLife.Objects.Furniture.SetChild(TinyLife.Objects.ObjectSpot, TinyLife.Objects.FurnitureType, MLEM.Misc.Direction2, int[], System.Nullable&lt;System.Guid&gt;)')
- [SetParent(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot)](Furniture-SetParent(Furniture_ObjectSpot) 'TinyLife.Objects.Furniture.SetParent(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot)')
- [Validate()](Furniture-Validate() 'TinyLife.Objects.Furniture.Validate()')
