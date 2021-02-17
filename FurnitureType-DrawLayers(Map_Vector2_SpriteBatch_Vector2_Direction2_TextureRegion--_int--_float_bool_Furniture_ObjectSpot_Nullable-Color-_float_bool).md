#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')
## FurnitureType.DrawLayers(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, MLEM.Textures.TextureRegion[], int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, float, bool) Method
Draws the furniture type with the given data  
```csharp
public void DrawLayers(TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 position, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 drawPos, MLEM.Misc.Direction2 rotation, MLEM.Textures.TextureRegion[] layers, int[] colors, float scale, bool pivot=true, TinyLife.Objects.Furniture parent=null, TinyLife.Objects.ObjectSpot spot=null, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor=null, float depthOffset=0f, bool held=false);
```
#### Parameters
<a name='TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-map'></a>
`map` [Map](./Map.md 'TinyLife.World.Map')  
The map to draw the furniture type on  
  
<a name='TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position on the map that the furniture is at  
  
<a name='TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch used for drawing  
  
<a name='TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that this furniture should be drawn at on the screen  
  
<a name='TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation of the furniture  
  
<a name='TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-layers'></a>
`layers` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The textures to draw this furniture with  
  
<a name='TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The indices in the [ColorSchemes](./FurnitureType-TypeSettings-ColorSchemes.md 'TinyLife.Objects.FurnitureType.TypeSettings.ColorSchemes') that the furniture should be drawn with  
  
<a name='TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale that the furniture should be drawn with  
  
<a name='TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-pivot'></a>
`pivot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the furniture should be shifted by its pivot point  
  
<a name='TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-parent'></a>
`parent` [Furniture](./Furniture.md 'TinyLife.Objects.Furniture')  
The parent that the furniture is attached to. Can be null.  
  
<a name='TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-spot'></a>
`spot` [ObjectSpot](./ObjectSpot.md 'TinyLife.Objects.ObjectSpot')  
The object spot that the furniture is on, or null if there is no [parent](#TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-parent 'TinyLife.Objects.FurnitureType.DrawLayers(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, MLEM.Textures.TextureRegion[], int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, float, bool).parent')  
  
<a name='TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The color that should be used to draw this furniture instead of [colors](#TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-colors 'TinyLife.Objects.FurnitureType.DrawLayers(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, MLEM.Textures.TextureRegion[], int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, float, bool).colors')  
  
<a name='TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
A value that is added to the depth calculation for drawing this furniture type  
  
<a name='TinyLife-Objects-FurnitureType-DrawLayers(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2_MLEM-Textures-TextureRegion--_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_System-Nullable-Microsoft-Xna-Framework-Color-_float_bool)-held'></a>
`held` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this item is currently being held by a [Person](./Person.md 'TinyLife.Objects.Person')  
  
