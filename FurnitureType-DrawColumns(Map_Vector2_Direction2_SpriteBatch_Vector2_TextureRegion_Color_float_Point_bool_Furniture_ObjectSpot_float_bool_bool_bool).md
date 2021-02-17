#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')
## FurnitureType.DrawColumns(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Textures.TextureRegion, Microsoft.Xna.Framework.Color, float, Microsoft.Xna.Framework.Point, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool, bool, bool) Method
Draws the given texture region in columns, which allows for depth calculation in isometric view to be possible.  
Bigger objects, including all furniture, are drawn in this matter.  
```csharp
public static void DrawColumns(TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 position, MLEM.Misc.Direction2 rotation, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 drawPos, MLEM.Textures.TextureRegion texture, Microsoft.Xna.Framework.Color color, float scale, Microsoft.Xna.Framework.Point size, bool pivot=true, TinyLife.Objects.Furniture parent=null, TinyLife.Objects.ObjectSpot spot=null, float depthOffset=0f, bool mirror=false, bool wallHanging=false, bool groundItem=false);
```
#### Parameters
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-map'></a>
`map` [Map](./Map.md 'TinyLife.World.Map')  
The map that the object is on  
  
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the object is on, in world space  
  
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation that this object has, used for some calculations  
  
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to draw with  
  
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to draw at, in draw space  
  
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-texture'></a>
`texture` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The texture region to draw  
  
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-color'></a>
`color` [Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')  
The color to draw with  
  
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw at  
  
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-size'></a>
`size` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The size, in tiles, that this object has  
  
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-pivot'></a>
`pivot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the object should be translated by the texture's pivot point  
  
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-parent'></a>
`parent` [Furniture](./Furniture.md 'TinyLife.Objects.Furniture')  
The object's parent object  
  
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-spot'></a>
`spot` [ObjectSpot](./ObjectSpot.md 'TinyLife.Objects.ObjectSpot')  
The object's parent spot  
  
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
A value that is added to the calculated object's depth  
  
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-mirror'></a>
`mirror` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not to mirror the texture  
  
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-wallHanging'></a>
`wallHanging` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this object is hanging on a wall  
  
<a name='TinyLife-Objects-FurnitureType-DrawColumns(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Textures-TextureRegion_Microsoft-Xna-Framework-Color_float_Microsoft-Xna-Framework-Point_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool_bool_bool)-groundItem'></a>
`groundItem` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this item is considered a ground item (that doesn't have any collisions)  
  
