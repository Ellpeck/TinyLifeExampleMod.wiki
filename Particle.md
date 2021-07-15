#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## Particle Class
A particle is a [MLEM.Animations.SpriteAnimation](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Animations.SpriteAnimation 'MLEM.Animations.SpriteAnimation') that can be moved and displayed in world space.  
A particle is simply a [MapObject](MapObject 'TinyLife.Objects.MapObject') that does not collide or interact directly with the world, but has all of the same properties.  
A new particle can be added for display using [Spawn(Particle)](Particle#TinyLife_Objects_Particle_Spawn(TinyLife_Objects_Particle) 'TinyLife.Objects.Particle.Spawn(TinyLife.Objects.Particle)').  
```csharp
public class Particle
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Particle  
### Constructors
<a name='TinyLife_Objects_Particle_Particle(MLEM_Animations_SpriteAnimation_System_TimeSpan_Microsoft_Xna_Framework_Vector2)'></a>
## Particle.Particle(SpriteAnimation, TimeSpan, Vector2) Constructor
Creates a new particle with the given settings  
```csharp
public Particle(MLEM.Animations.SpriteAnimation animation, System.TimeSpan timeToLive, Microsoft.Xna.Framework.Vector2 position);
```
#### Parameters
<a name='TinyLife_Objects_Particle_Particle(MLEM_Animations_SpriteAnimation_System_TimeSpan_Microsoft_Xna_Framework_Vector2)_animation'></a>
`animation` [MLEM.Animations.SpriteAnimation](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Animations.SpriteAnimation 'MLEM.Animations.SpriteAnimation')  
The animation that this particle should display with
  
<a name='TinyLife_Objects_Particle_Particle(MLEM_Animations_SpriteAnimation_System_TimeSpan_Microsoft_Xna_Framework_Vector2)_timeToLive'></a>
`timeToLive` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of real time that this particle should stay alive for
  
<a name='TinyLife_Objects_Particle_Particle(MLEM_Animations_SpriteAnimation_System_TimeSpan_Microsoft_Xna_Framework_Vector2)_position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that this particle should have, in world space
  
  
<a name='TinyLife_Objects_Particle_Particle(MLEM_Textures_TextureRegion_System_TimeSpan_Microsoft_Xna_Framework_Vector2)'></a>
## Particle.Particle(TextureRegion, TimeSpan, Vector2) Constructor
Creates a new particle with the given settings  
```csharp
public Particle(MLEM.Textures.TextureRegion region, System.TimeSpan timeToLive, Microsoft.Xna.Framework.Vector2 position);
```
#### Parameters
<a name='TinyLife_Objects_Particle_Particle(MLEM_Textures_TextureRegion_System_TimeSpan_Microsoft_Xna_Framework_Vector2)_region'></a>
`region` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The texture that this particle should display with
  
<a name='TinyLife_Objects_Particle_Particle(MLEM_Textures_TextureRegion_System_TimeSpan_Microsoft_Xna_Framework_Vector2)_timeToLive'></a>
`timeToLive` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of real time that this particle should stay alive for
  
<a name='TinyLife_Objects_Particle_Particle(MLEM_Textures_TextureRegion_System_TimeSpan_Microsoft_Xna_Framework_Vector2)_position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that this particle should have, in world space
  
  
### Fields
<a name='TinyLife_Objects_Particle_Alpha'></a>
## Particle.Alpha Field
An [MLEM.Misc.Easings.Easing](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Easings.Easing 'MLEM.Misc.Easings.Easing') that determines how this particle's alpha changes based on its [TimeToLive](Particle#TinyLife_Objects_Particle_TimeToLive 'TinyLife.Objects.Particle.TimeToLive') and [TimeLived](Particle#TinyLife_Objects_Particle_TimeLived 'TinyLife.Objects.Particle.TimeLived')
```csharp
public Easing Alpha;
```
#### Field Value
[MLEM.Misc.Easings.Easing](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Easings.Easing 'MLEM.Misc.Easings.Easing')
  
<a name='TinyLife_Objects_Particle_Animation'></a>
## Particle.Animation Field
The [MLEM.Animations.SpriteAnimation](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Animations.SpriteAnimation 'MLEM.Animations.SpriteAnimation') that this particle displays over its lifespan  
```csharp
protected readonly SpriteAnimation Animation;
```
#### Field Value
[MLEM.Animations.SpriteAnimation](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Animations.SpriteAnimation 'MLEM.Animations.SpriteAnimation')
  
<a name='TinyLife_Objects_Particle_AttachedFurniture'></a>
## Particle.AttachedFurniture Field
The furniture that this particle is attached to.  
If this is set, [DrawColumns(Map, Vector2, SpriteBatch, Vector2, TextureRegion, Color, float, Point, bool, Furniture, AbstractSpot, Direction2, float, bool, bool, bool, bool, bool)](MapObject#TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool) 'TinyLife.Objects.MapObject.DrawColumns(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Textures.TextureRegion, Microsoft.Xna.Framework.Color, float, Microsoft.Xna.Framework.Point, bool, TinyLife.Objects.Furniture, TinyLife.Objects.AbstractSpot, MLEM.Misc.Direction2, float, bool, bool, bool, bool, bool)') is used to draw this particle with the [ParentFurniture](Furniture#TinyLife_Objects_Furniture_ParentFurniture 'TinyLife.Objects.Furniture.ParentFurniture') and [ParentObjectSpot](Furniture#TinyLife_Objects_Furniture_ParentObjectSpot 'TinyLife.Objects.Furniture.ParentObjectSpot') of the object set here.  
```csharp
public Furniture AttachedFurniture;
```
#### Field Value
[Furniture](Furniture 'TinyLife.Objects.Furniture')
  
<a name='TinyLife_Objects_Particle_DepthOffset'></a>
## Particle.DepthOffset Field
The amount of tiles that this particle's depth display calculation is offset by, from its [Position](Particle#TinyLife_Objects_Particle_Position 'TinyLife.Objects.Particle.Position')
```csharp
public Vector2 DepthOffset;
```
#### Field Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
<a name='TinyLife_Objects_Particle_DrawOffset'></a>
## Particle.DrawOffset Field
The amount of tiles that this particle's display position is offset by, from its [Position](Particle#TinyLife_Objects_Particle_Position 'TinyLife.Objects.Particle.Position')
```csharp
public Vector2 DrawOffset;
```
#### Field Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
<a name='TinyLife_Objects_Particle_Friction'></a>
## Particle.Friction Field
The friction that is applied to this particle's [Motion](Particle#TinyLife_Objects_Particle_Motion 'TinyLife.Objects.Particle.Motion') every [Update(GameTime, TimeSpan, GameSpeed)](Particle#TinyLife_Objects_Particle_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.Particle.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame  
```csharp
public Vector2 Friction;
```
#### Field Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
<a name='TinyLife_Objects_Particle_Gravity'></a>
## Particle.Gravity Field
The amount that this particle's [Motion](Particle#TinyLife_Objects_Particle_Motion 'TinyLife.Objects.Particle.Motion') should be modified by each update frame  
```csharp
public float Gravity;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Objects_Particle_Motion'></a>
## Particle.Motion Field
The amount that this particle's [Position](Particle#TinyLife_Objects_Particle_Position 'TinyLife.Objects.Particle.Position') is modified by each [Update(GameTime, TimeSpan, GameSpeed)](Particle#TinyLife_Objects_Particle_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.Particle.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame  
```csharp
public Vector2 Motion;
```
#### Field Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
<a name='TinyLife_Objects_Particle_Position'></a>
## Particle.Position Field
The position in the world of this particle  
```csharp
public Vector2 Position;
```
#### Field Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
<a name='TinyLife_Objects_Particle_Scale'></a>
## Particle.Scale Field
An [MLEM.Misc.Easings.Easing](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Easings.Easing 'MLEM.Misc.Easings.Easing') that determines how this particle's scale (display size) changes based on its [TimeToLive](Particle#TinyLife_Objects_Particle_TimeToLive 'TinyLife.Objects.Particle.TimeToLive') and [TimeLived](Particle#TinyLife_Objects_Particle_TimeLived 'TinyLife.Objects.Particle.TimeLived')
```csharp
public Easing Scale;
```
#### Field Value
[MLEM.Misc.Easings.Easing](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Easings.Easing 'MLEM.Misc.Easings.Easing')
  
<a name='TinyLife_Objects_Particle_TimeLived'></a>
## Particle.TimeLived Field
The amount of real time that this particle has lived for.  
This time span will always be lower than or equal to [TimeToLive](Particle#TinyLife_Objects_Particle_TimeToLive 'TinyLife.Objects.Particle.TimeToLive').  
```csharp
protected TimeSpan TimeLived;
```
#### Field Value
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')
  
<a name='TinyLife_Objects_Particle_TimeToLive'></a>
## Particle.TimeToLive Field
The amount of real time that this particle should stay alive for until it disappears  
```csharp
public TimeSpan TimeToLive;
```
#### Field Value
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')
  
<a name='TinyLife_Objects_Particle_UpwardsMotion'></a>
## Particle.UpwardsMotion Field
The motion that this particle's [UpwardsOffset](Particle#TinyLife_Objects_Particle_UpwardsOffset 'TinyLife.Objects.Particle.UpwardsOffset') is moved by every update frame.  
If [Gravity](Particle#TinyLife_Objects_Particle_Gravity 'TinyLife.Objects.Particle.Gravity') is set, this value is modified by [Gravity](Particle#TinyLife_Objects_Particle_Gravity 'TinyLife.Objects.Particle.Gravity') every update frame as well.  
This value is not affected by [Friction](Particle#TinyLife_Objects_Particle_Friction 'TinyLife.Objects.Particle.Friction').  
```csharp
public Vector2 UpwardsMotion;
```
#### Field Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
<a name='TinyLife_Objects_Particle_UpwardsOffset'></a>
## Particle.UpwardsOffset Field
The offset from this particle's [Position](Particle#TinyLife_Objects_Particle_Position 'TinyLife.Objects.Particle.Position') that is added in visual space only, using [ToVisualY(Vector2)](Extensions#TinyLife_Utilities_Extensions_ToVisualY(Microsoft_Xna_Framework_Vector2) 'TinyLife.Utilities.Extensions.ToVisualY(Microsoft.Xna.Framework.Vector2)').  
This value is used by [VisualPosition](Particle#TinyLife_Objects_Particle_VisualPosition 'TinyLife.Objects.Particle.VisualPosition').  
```csharp
public Vector2 UpwardsOffset;
```
#### Field Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
### Properties
<a name='TinyLife_Objects_Particle_Map'></a>
## Particle.Map Property
The map that this particle is on.  
Note that this always returns [Map](GameImpl#TinyLife_GameImpl_Map 'TinyLife.GameImpl.Map')
```csharp
protected static TinyLife.World.Map Map { get; }
```
#### Property Value
[Map](Map 'TinyLife.World.Map')
  
<a name='TinyLife_Objects_Particle_VisualPosition'></a>
## Particle.VisualPosition Property
The position that this particle has in world space, but with the [UpwardsOffset](Particle#TinyLife_Objects_Particle_UpwardsOffset 'TinyLife.Objects.Particle.UpwardsOffset') applied.  
This offset represents the world space version of what the camera sees.  
```csharp
public Microsoft.Xna.Framework.Vector2 VisualPosition { get; }
```
#### Property Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
### Methods
<a name='TinyLife_Objects_Particle_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)'></a>
## Particle.Draw(GameTime, SpriteBatch) Method
Draws this particle on the current [Map](Particle#TinyLife_Objects_Particle_Map 'TinyLife.Objects.Particle.Map'), at the current [Position](Particle#TinyLife_Objects_Particle_Position 'TinyLife.Objects.Particle.Position').  
```csharp
public virtual void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch);
```
#### Parameters
<a name='TinyLife_Objects_Particle_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current time
  
<a name='TinyLife_Objects_Particle_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
  
<a name='TinyLife_Objects_Particle_Spawn(TinyLife_Objects_Particle)'></a>
## Particle.Spawn(Particle) Method
Adds a new particle to the map  
```csharp
public static void Spawn(TinyLife.Objects.Particle particle);
```
#### Parameters
<a name='TinyLife_Objects_Particle_Spawn(TinyLife_Objects_Particle)_particle'></a>
`particle` [Particle](Particle 'TinyLife.Objects.Particle')  
The particle to spawn
  
  
<a name='TinyLife_Objects_Particle_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## Particle.Update(GameTime, TimeSpan, GameSpeed) Method
The update method, which is called every update frame by the underlying [Map](Particle#TinyLife_Objects_Particle_Map 'TinyLife.Objects.Particle.Map')
```csharp
public virtual void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Objects_Particle_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_Objects_Particle_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed since the last call
  
<a name='TinyLife_Objects_Particle_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  
  
