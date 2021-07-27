#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## Light Class
A light is a semi-object that can be added to a [Map](Map 'TinyLife.World.Map') using [AddLight(Light)](Map#TinyLife_World_Map_AddLight(TinyLife_Objects_Light) 'TinyLife.World.Map.AddLight(TinyLife.Objects.Light)').  
A light draws a light texture onto a lightmap and, as such, adds lighting to the rendered world.  
```csharp
public class Light
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Light  
### Constructors
<a name='TinyLife_Objects_Light_Light(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Color)'></a>
## Light.Light(Map, Vector2, TextureRegion, Vector2, Color) Constructor
Creates a new light with the given settings  
```csharp
public Light(TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 position, MLEM.Textures.TextureRegion texture, Microsoft.Xna.Framework.Vector2 size, Microsoft.Xna.Framework.Color color);
```
#### Parameters
<a name='TinyLife_Objects_Light_Light(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Color)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to add the light to
  
<a name='TinyLife_Objects_Light_Light(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Color)_position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The light's position, in world space
  
<a name='TinyLife_Objects_Light_Light(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Color)_texture'></a>
`texture` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The light's texture
  
<a name='TinyLife_Objects_Light_Light(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Color)_size'></a>
`size` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The size of the light, centered on its [position](Light#TinyLife_Objects_Light_Light(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Color)_position 'TinyLife.Objects.Light.Light(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, MLEM.Textures.TextureRegion, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Color).position')
  
<a name='TinyLife_Objects_Light_Light(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Color)_color'></a>
`color` [Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')  
The color to render the light with
  
  
### Fields
<a name='TinyLife_Objects_Light_CircleTexture'></a>
## Light.CircleTexture Field
A texture that can be used as the [Texture](Light#TinyLife_Objects_Light_Texture 'TinyLife.Objects.Light.Texture') of a light that is circular  
```csharp
public static readonly TextureRegion CircleTexture;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_Objects_Light_Color'></a>
## Light.Color Field
The color that this light renders with.  
Note that, when drawing, this color is passed through [MLEM.Extensions.ColorExtensions.Invert(Microsoft.Xna.Framework.Color)](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Extensions.ColorExtensions.Invert#MLEM_Extensions_ColorExtensions_Invert_Microsoft_Xna_Framework_Color_ 'MLEM.Extensions.ColorExtensions.Invert(Microsoft.Xna.Framework.Color)') due to the way the lightmap is drawn.  
```csharp
public Color Color;
```
#### Field Value
[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')
  
<a name='TinyLife_Objects_Light_IsDisabled'></a>
## Light.IsDisabled Field
Whether this light is currently disabled.  
If a light is disabled, it will not be rendered.  
```csharp
public bool IsDisabled;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_Light_Map'></a>
## Light.Map Field
The map that this light is on  
```csharp
public readonly Map Map;
```
#### Field Value
[Map](Map 'TinyLife.World.Map')
  
<a name='TinyLife_Objects_Light_Size'></a>
## Light.Size Field
The size, in world space, of this light, centered on its [Position](Light#TinyLife_Objects_Light_Position 'TinyLife.Objects.Light.Position')
```csharp
public Vector2 Size;
```
#### Field Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
<a name='TinyLife_Objects_Light_Texture'></a>
## Light.Texture Field
The texture that this light currently has.  
A custom texture can be used, or any of the static texture regions in this class, including [CircleTexture](Light#TinyLife_Objects_Light_CircleTexture 'TinyLife.Objects.Light.CircleTexture').  
```csharp
public readonly TextureRegion Texture;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_Objects_Light_UpwardsOffset'></a>
## Light.UpwardsOffset Field
An offset from this light's [Position](Light#TinyLife_Objects_Light_Position 'TinyLife.Objects.Light.Position'), in world space, that is vertical-only (and transformed using [ToVisualY(Vector2)](Extensions#TinyLife_Utilities_Extensions_ToVisualY(Microsoft_Xna_Framework_Vector2) 'TinyLife.Utilities.Extensions.ToVisualY(Microsoft.Xna.Framework.Vector2)')).  
```csharp
public Vector2 UpwardsOffset;
```
#### Field Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
### Properties
<a name='TinyLife_Objects_Light_Position'></a>
## Light.Position Property
The position of this light, in world space.  
Note that, if this position is changed, this light's current [MapSection](MapSection 'TinyLife.World.MapSection') is changed automatically if needed.  
```csharp
public Microsoft.Xna.Framework.Vector2 Position { get; set; }
```
#### Property Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
### Methods
<a name='TinyLife_Objects_Light_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)'></a>
## Light.Draw(GameTime, SpriteBatch) Method
Draws the light in the world with the given sprite batch, at its current [Position](Light#TinyLife_Objects_Light_Position 'TinyLife.Objects.Light.Position') and with its current [Color](Light#TinyLife_Objects_Light_Color 'TinyLife.Objects.Light.Color')
```csharp
public virtual void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch);
```
#### Parameters
<a name='TinyLife_Objects_Light_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's current time, which can be used for animations
  
<a name='TinyLife_Objects_Light_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to draw the light with
  
  
