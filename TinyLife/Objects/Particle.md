# [Particle](./Particle.md)

Namespace: [TinyLife]() > [Objects]()

Assembly: Tiny Life.dll

## Summary
A particle is a [SpriteAnimation](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Animations/SpriteAnimation.md) that can be moved and displayed in world space.  A particle is simply a [MapObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) that does not collide or interact directly with the world, but has all of the same properties.  A new particle can be added for display using [Particle)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle/Spawn(TinyLife/Objects/Particle).md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Particle ( [`TextureRegion`](./Particle.md), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2) ) | Creates a new particle with the given settings | 
| Particle ( [`SpriteAnimation`](./Particle.md), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2) ) | Creates a new particle with the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Alpha | An [Easing](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Misc/Easings/Easing.md) that determines how this particle's alpha changes based on its [TimeToLive](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle.md) and [TimeLived](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle.md) | 
| DepthOffset | The amount of tiles that this particle's depth display calculation is offset by, from its [Position](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle.md) | 
| DepthOverride | An optional override for this particle's depth calculations.  If this value is set, it is used as the depth position of this particle, and [DepthOffset](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle.md) is ignored. | 
| DrawOffset | The amount of tiles that this particle's display position is offset by, from its [Position](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle.md) | 
| Friction | The friction that is applied to this particle's [Motion](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle.md) every [GameSpeed)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle/Update(Microsoft/Xna/Framework/GameTime,System/TimeSpan,TinyLife/GameSpeed).md) frame | 
| Gravity | The amount that this particle's [Motion](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle.md) should be modified by each update frame.  This value only has an effect if [GroundLevel](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle.md) is set. | 
| GroundLevel | An optional y value for the position that this particle should treat as the ground.  If this is set, this particle will have [Gravity](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle.md). | 
| Motion | The amount that this particle's [Position](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle.md) is modified by each [GameSpeed)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle/Update(Microsoft/Xna/Framework/GameTime,System/TimeSpan,TinyLife/GameSpeed).md) frame | 
| Position | The position in the world of this particle | 
| Scale | An [Easing](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Misc/Easings/Easing.md) that determines how this particle's scale (display size) changes based on its [TimeToLive](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle.md) and [TimeLived](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle.md) | 
| TimeToLive | The amount of real time that this particle should stay alive for until it disappears | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Draw ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2) ) | Draws this particle on the current [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle.md), at the current [Position](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle.md). | 
| Update ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`GameSpeed`](./../GameSpeed.md) ) | The update method, which is called every update frame by the underlying [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Particle.md) | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Spawn ( [`Particle`](./Particle.md) ) | Adds a new particle to the map | 


