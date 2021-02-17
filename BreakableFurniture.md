#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects')
## BreakableFurniture Class
Breakable furniture is [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') that can be [Broken](./BreakableFurniture-Broken.md 'TinyLife.Objects.BreakableFurniture.Broken') and then repaired.  
An object of this class is automatically returned in [Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)](./FurnitureType-Construct(int--_Map_Vector2_Nullable-Guid-).md 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)') if no [ConstructedType](./FurnitureType-TypeSettings-ConstructedType.md 'TinyLife.Objects.FurnitureType.TypeSettings.ConstructedType') is set.  
```csharp
public class BreakableFurniture : Furniture,
IUpdatingObject
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](./MapObject.md 'TinyLife.Objects.MapObject') &#129106; [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') &#129106; BreakableFurniture  

Derived  
&#8627; [ScreenObject](./ScreenObject.md 'TinyLife.Objects.ScreenObject')  

Implements [IUpdatingObject](./IUpdatingObject.md 'TinyLife.Objects.IUpdatingObject')  
### Constructors
- [BreakableFurniture(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)](./BreakableFurniture-BreakableFurniture(Guid_FurnitureType_int--_Map_Vector2).md 'TinyLife.Objects.BreakableFurniture.BreakableFurniture(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)')
### Fields
- [Broken](./BreakableFurniture-Broken.md 'TinyLife.Objects.BreakableFurniture.Broken')
### Methods
- [ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)](./BreakableFurniture-ActionUpdate(Action_GameTime_TimeSpan_GameSpeed_bool).md 'TinyLife.Objects.BreakableFurniture.ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)')
- [GetDescription()](./BreakableFurniture-GetDescription().md 'TinyLife.Objects.BreakableFurniture.GetDescription()')
- [GetPrice()](./BreakableFurniture-GetPrice().md 'TinyLife.Objects.BreakableFurniture.GetPrice()')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./BreakableFurniture-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Objects.BreakableFurniture.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [WearDown(System.TimeSpan)](./BreakableFurniture-WearDown(TimeSpan).md 'TinyLife.Objects.BreakableFurniture.WearDown(System.TimeSpan)')
