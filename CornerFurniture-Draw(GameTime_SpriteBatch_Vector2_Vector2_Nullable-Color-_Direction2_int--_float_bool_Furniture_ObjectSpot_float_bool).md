#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[CornerFurniture](CornerFurniture 'TinyLife.Objects.CornerFurniture')
## CornerFurniture.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, MLEM.Misc.Direction2, int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool) Method
Draws this furniture in the world with the given settings.  
This is a more generalized version of [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)](Furniture-Draw(GameTime_SpriteBatch_Vector2_Nullable-Color-) 'TinyLife.Objects.Furniture.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)')  
```csharp
public override void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 pos, Microsoft.Xna.Framework.Vector2 drawPos, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor, MLEM.Misc.Direction2 rotation, int[] colors, float drawScale, bool pivot, TinyLife.Objects.Furniture parent, TinyLife.Objects.ObjectSpot parentSpot, float depthOffset, bool held);
```
#### Parameters
<a name='TinyLife-Objects-CornerFurniture-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-_MLEM-Misc-Direction2_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool)-time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game time  
  
<a name='TinyLife-Objects-CornerFurniture-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-_MLEM-Misc-Direction2_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool)-batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to draw with  
  
<a name='TinyLife-Objects-CornerFurniture-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-_MLEM-Misc-Direction2_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool)-pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in world space, that the furniture is at  
  
<a name='TinyLife-Objects-CornerFurniture-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-_MLEM-Misc-Direction2_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool)-drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in draw space, to draw the furniture at  
  
<a name='TinyLife-Objects-CornerFurniture-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-_MLEM-Misc-Direction2_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool)-overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
An optional color to override the default colors of the furniture  
  
<a name='TinyLife-Objects-CornerFurniture-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-_MLEM-Misc-Direction2_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool)-rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation of the furniture  
  
<a name='TinyLife-Objects-CornerFurniture-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-_MLEM-Misc-Direction2_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool)-colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to draw the furniture with  
  
<a name='TinyLife-Objects-CornerFurniture-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-_MLEM-Misc-Direction2_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool)-drawScale'></a>
`drawScale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw the furniture with  
  
<a name='TinyLife-Objects-CornerFurniture-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-_MLEM-Misc-Direction2_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool)-pivot'></a>
`pivot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not to move the furniture by its texture's pivot point  
  
<a name='TinyLife-Objects-CornerFurniture-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-_MLEM-Misc-Direction2_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool)-parent'></a>
`parent` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The object that this furniture is latched on to, or null if there is none  
  
<a name='TinyLife-Objects-CornerFurniture-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-_MLEM-Misc-Direction2_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool)-parentSpot'></a>
`parentSpot` [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')  
The object spot that this furntiture is in, or null if there is none  
  
<a name='TinyLife-Objects-CornerFurniture-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-_MLEM-Misc-Direction2_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool)-depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
A value that is added onto the calculated depth of the object  
  
<a name='TinyLife-Objects-CornerFurniture-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-_MLEM-Misc-Direction2_int--_float_bool_TinyLife-Objects-Furniture_TinyLife-Objects-ObjectSpot_float_bool)-held'></a>
`held` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this item is currently being held by a [Person](Person 'TinyLife.Objects.Person')  
  
