#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')
## FurnitureType.SlotIntoActionSpot(Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, float, int, Microsoft.Xna.Framework.Vector2, float) Method
A helper method that modifies [depthPos](#TinyLife-Objects-FurnitureType-SlotIntoActionSpot(Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_float_int_Microsoft-Xna-Framework-Vector2_float)-depthPos 'TinyLife.Objects.FurnitureType.SlotIntoActionSpot(Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, float, int, Microsoft.Xna.Framework.Vector2, float).depthPos') and [depthOffset](#TinyLife-Objects-FurnitureType-SlotIntoActionSpot(Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_float_int_Microsoft-Xna-Framework-Vector2_float)-depthOffset 'TinyLife.Objects.FurnitureType.SlotIntoActionSpot(Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, float, int, Microsoft.Xna.Framework.Vector2, float).depthOffset') so that they can be used for depth calculations that will make an object look as if it was slotted into the given action spot  
```csharp
public void SlotIntoActionSpot(Microsoft.Xna.Framework.Vector2 furniturePosition, MLEM.Misc.Direction2 furnitureRotation, float visualWidth, int spotDrawLayer, ref Microsoft.Xna.Framework.Vector2 depthPos, out float depthOffset);
```
#### Parameters
<a name='TinyLife-Objects-FurnitureType-SlotIntoActionSpot(Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_float_int_Microsoft-Xna-Framework-Vector2_float)-furniturePosition'></a>
`furniturePosition` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position of the furniture to slot into  
  
<a name='TinyLife-Objects-FurnitureType-SlotIntoActionSpot(Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_float_int_Microsoft-Xna-Framework-Vector2_float)-furnitureRotation'></a>
`furnitureRotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation of the furniture to slot into  
  
<a name='TinyLife-Objects-FurnitureType-SlotIntoActionSpot(Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_float_int_Microsoft-Xna-Framework-Vector2_float)-visualWidth'></a>
`visualWidth` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The width, in display-space pixels, of the object that should be slotted into the action spot  
  
<a name='TinyLife-Objects-FurnitureType-SlotIntoActionSpot(Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_float_int_Microsoft-Xna-Framework-Vector2_float)-spotDrawLayer'></a>
`spotDrawLayer` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The layer (of the furniture's textures) that the object should be drawn on top of  
  
<a name='TinyLife-Objects-FurnitureType-SlotIntoActionSpot(Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_float_int_Microsoft-Xna-Framework-Vector2_float)-depthPos'></a>
`depthPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The current position of the object to slot into the furniture, which is modified to contain the final depth position  
  
<a name='TinyLife-Objects-FurnitureType-SlotIntoActionSpot(Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_float_int_Microsoft-Xna-Framework-Vector2_float)-depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The offset added to the object's depth when it is slotted into the action spot  
  
