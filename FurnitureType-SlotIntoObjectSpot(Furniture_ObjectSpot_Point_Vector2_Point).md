#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')
## FurnitureType.SlotIntoObjectSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Point) Method
A helper method that modifies [depthPos](#TinyLife-Objects-FurnitureType-SlotIntoObjectSpot(TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Point)-depthPos 'TinyLife.Objects.FurnitureType.SlotIntoObjectSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Point).depthPos') and [drawSize](#TinyLife-Objects-FurnitureType-SlotIntoObjectSpot(TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Point)-drawSize 'TinyLife.Objects.FurnitureType.SlotIntoObjectSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Point).drawSize') to make an object look like it is slotted into the given [ObjectSpot](./ObjectSpot.md 'TinyLife.Objects.ObjectSpot')  
```csharp
public static void SlotIntoObjectSpot(TinyLife.Objects.Furniture parent, TinyLife.Objects.ObjectSpot spot, Microsoft.Xna.Framework.Point furnitureSize, ref Microsoft.Xna.Framework.Vector2 depthPos, out Microsoft.Xna.Framework.Point drawSize);
```
#### Parameters
<a name='TinyLife-Objects-FurnitureType-SlotIntoObjectSpot(TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Point)-parent'></a>
`parent` [Furniture](./Furniture.md 'TinyLife.Objects.Furniture')  
The furniture that the object spot belongs to  
  
<a name='TinyLife-Objects-FurnitureType-SlotIntoObjectSpot(TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Point)-spot'></a>
`spot` [ObjectSpot](./ObjectSpot.md 'TinyLife.Objects.ObjectSpot')  
The object spot to slot into  
  
<a name='TinyLife-Objects-FurnitureType-SlotIntoObjectSpot(TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Point)-furnitureSize'></a>
`furnitureSize` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The size of the furniture  
  
<a name='TinyLife-Objects-FurnitureType-SlotIntoObjectSpot(TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Point)-depthPos'></a>
`depthPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the object that should be slotted into the spot is currently in. This value is modified to contain the final depth position.  
  
<a name='TinyLife-Objects-FurnitureType-SlotIntoObjectSpot(TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Point)-drawSize'></a>
`drawSize` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The size, in world space, that the object slotted into the spot will have, which is the amount of tiles it will cover when in the object spot  
  
