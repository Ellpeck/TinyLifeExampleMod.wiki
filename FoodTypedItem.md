#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects')
## FoodTypedItem Class
A furniture is an instance of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') which is placed in the world, or in a [Person](Person 'TinyLife.Objects.Person')'s hand.  
To register a custom furniture, use [Register(TinyLife.Objects.FurnitureType.TypeSettings)](FurnitureType-Register(TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  
```csharp
public class FoodTypedItem : TinyLife.Objects.Furniture
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; [Furniture](Furniture 'TinyLife.Objects.Furniture') &#129106; FoodTypedItem  

Derived  
&#8627; [Food](Food 'TinyLife.Objects.Food')  
### Constructors
- [FoodTypedItem(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)](FoodTypedItem-FoodTypedItem(Guid_FurnitureType_int--_Map_Vector2) 'TinyLife.Objects.FoodTypedItem.FoodTypedItem(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)')
### Fields
- [Creator](FoodTypedItem-Creator 'TinyLife.Objects.FoodTypedItem.Creator')
- [FoodType](FoodTypedItem-FoodType 'TinyLife.Objects.FoodTypedItem.FoodType')
### Methods
- [GetHoverInfo()](FoodTypedItem-GetHoverInfo() 'TinyLife.Objects.FoodTypedItem.GetHoverInfo()')
- [Validate()](FoodTypedItem-Validate() 'TinyLife.Objects.FoodTypedItem.Validate()')
