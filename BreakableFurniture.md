#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects')
## BreakableFurniture Class
Breakable furniture is [Furniture](Furniture 'TinyLife.Objects.Furniture') that can be [Broken](BreakableFurniture-Broken 'TinyLife.Objects.BreakableFurniture.Broken') and then repaired.  
An object of this class is automatically returned in [Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)](FurnitureType-Construct(int--_Map_Vector2_Nullable-Guid-) 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)') if no [ConstructedType](FurnitureType-TypeSettings-ConstructedType 'TinyLife.Objects.FurnitureType.TypeSettings.ConstructedType') is set.  
```csharp
public class BreakableFurniture : TinyLife.Objects.Furniture,
TinyLife.Objects.IUpdatingObject
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; [Furniture](Furniture 'TinyLife.Objects.Furniture') &#129106; BreakableFurniture  

Derived  
&#8627; [ScreenObject](ScreenObject 'TinyLife.Objects.ScreenObject')  

Implements [IUpdatingObject](IUpdatingObject 'TinyLife.Objects.IUpdatingObject')  
### Constructors
- [BreakableFurniture(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)](BreakableFurniture-BreakableFurniture(Guid_FurnitureType_int--_Map_Vector2) 'TinyLife.Objects.BreakableFurniture.BreakableFurniture(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)')
### Fields
- [Broken](BreakableFurniture-Broken 'TinyLife.Objects.BreakableFurniture.Broken')
### Methods
- [ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)](BreakableFurniture-ActionUpdate(Action_GameTime_TimeSpan_GameSpeed_bool) 'TinyLife.Objects.BreakableFurniture.ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)')
- [GetDescription()](BreakableFurniture-GetDescription() 'TinyLife.Objects.BreakableFurniture.GetDescription()')
- [GetPrice()](BreakableFurniture-GetPrice() 'TinyLife.Objects.BreakableFurniture.GetPrice()')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](BreakableFurniture-Update(GameTime_TimeSpan_GameSpeed) 'TinyLife.Objects.BreakableFurniture.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [WearDown(System.TimeSpan)](BreakableFurniture-WearDown(TimeSpan) 'TinyLife.Objects.BreakableFurniture.WearDown(System.TimeSpan)')
