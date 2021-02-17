#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects')
## Particle Class
A particle is a [MLEM.Animations.SpriteAnimation](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Animations.SpriteAnimation 'MLEM.Animations.SpriteAnimation') that can be moved and displayed in world space.  
A particle is simply a [MapObject](./MapObject.md 'TinyLife.Objects.MapObject') that does not collide or interact directly with the world, but has all of the same properties.  
A new particle can be added for display using [Spawn(TinyLife.Objects.Particle)](./Particle-Spawn(Particle).md 'TinyLife.Objects.Particle.Spawn(TinyLife.Objects.Particle)').  
```csharp
public class Particle
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Particle  
### Constructors
- [Particle(MLEM.Animations.SpriteAnimation, System.TimeSpan, Microsoft.Xna.Framework.Vector2)](./Particle-Particle(SpriteAnimation_TimeSpan_Vector2).md 'TinyLife.Objects.Particle.Particle(MLEM.Animations.SpriteAnimation, System.TimeSpan, Microsoft.Xna.Framework.Vector2)')
- [Particle(MLEM.Textures.TextureRegion, System.TimeSpan, Microsoft.Xna.Framework.Vector2)](./Particle-Particle(TextureRegion_TimeSpan_Vector2).md 'TinyLife.Objects.Particle.Particle(MLEM.Textures.TextureRegion, System.TimeSpan, Microsoft.Xna.Framework.Vector2)')
### Fields
- [Alpha](./Particle-Alpha.md 'TinyLife.Objects.Particle.Alpha')
- [Animation](./Particle-Animation.md 'TinyLife.Objects.Particle.Animation')
- [DepthOffset](./Particle-DepthOffset.md 'TinyLife.Objects.Particle.DepthOffset')
- [DepthOverride](./Particle-DepthOverride.md 'TinyLife.Objects.Particle.DepthOverride')
- [DrawOffset](./Particle-DrawOffset.md 'TinyLife.Objects.Particle.DrawOffset')
- [Friction](./Particle-Friction.md 'TinyLife.Objects.Particle.Friction')
- [Gravity](./Particle-Gravity.md 'TinyLife.Objects.Particle.Gravity')
- [GroundLevel](./Particle-GroundLevel.md 'TinyLife.Objects.Particle.GroundLevel')
- [Motion](./Particle-Motion.md 'TinyLife.Objects.Particle.Motion')
- [Position](./Particle-Position.md 'TinyLife.Objects.Particle.Position')
- [Scale](./Particle-Scale.md 'TinyLife.Objects.Particle.Scale')
- [TimeLived](./Particle-TimeLived.md 'TinyLife.Objects.Particle.TimeLived')
- [TimeToLive](./Particle-TimeToLive.md 'TinyLife.Objects.Particle.TimeToLive')
### Properties
- [Map](./Particle-Map.md 'TinyLife.Objects.Particle.Map')
### Methods
- [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2)](./Particle-Draw(GameTime_SpriteBatch_Vector2).md 'TinyLife.Objects.Particle.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2)')
- [Spawn(TinyLife.Objects.Particle)](./Particle-Spawn(Particle).md 'TinyLife.Objects.Particle.Spawn(TinyLife.Objects.Particle)')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./Particle-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Objects.Particle.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
