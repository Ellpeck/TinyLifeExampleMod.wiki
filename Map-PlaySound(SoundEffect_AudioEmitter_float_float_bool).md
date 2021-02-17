#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Map](./Map.md 'TinyLife.World.Map')
## Map.PlaySound(Microsoft.Xna.Framework.Audio.SoundEffect, Microsoft.Xna.Framework.Audio.AudioEmitter, float, float, bool) Method
Plays a sound at the given location (in world space) with the given [Microsoft.Xna.Framework.Audio.AudioEmitter](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.AudioEmitter 'Microsoft.Xna.Framework.Audio.AudioEmitter'), whose [Microsoft.Xna.Framework.Audio.AudioEmitter.Position](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.AudioEmitter.Position 'Microsoft.Xna.Framework.Audio.AudioEmitter.Position') can be updated by the caller (in screen space).  
If the sound should move in a static locatdion, use [PlaySound(Microsoft.Xna.Framework.Audio.SoundEffect, Microsoft.Xna.Framework.Vector2, float, float, bool)](./Map-PlaySound(SoundEffect_Vector2_float_float_bool).md 'TinyLife.World.Map.PlaySound(Microsoft.Xna.Framework.Audio.SoundEffect, Microsoft.Xna.Framework.Vector2, float, float, bool)') instead.  
Note that the returned [Microsoft.Xna.Framework.Audio.SoundEffectInstance](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.SoundEffectInstance 'Microsoft.Xna.Framework.Audio.SoundEffectInstance') does not need to be disposed when it is finished playing.  
```csharp
public Microsoft.Xna.Framework.Audio.SoundEffectInstance PlaySound(Microsoft.Xna.Framework.Audio.SoundEffect sound, Microsoft.Xna.Framework.Audio.AudioEmitter emitter, float volume=1f, float pitch=0f, bool loop=false);
```
#### Parameters
<a name='TinyLife-World-Map-PlaySound(Microsoft-Xna-Framework-Audio-SoundEffect_Microsoft-Xna-Framework-Audio-AudioEmitter_float_float_bool)-sound'></a>
`sound` [Microsoft.Xna.Framework.Audio.SoundEffect](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.SoundEffect 'Microsoft.Xna.Framework.Audio.SoundEffect')  
The sound effect to play  
  
<a name='TinyLife-World-Map-PlaySound(Microsoft-Xna-Framework-Audio-SoundEffect_Microsoft-Xna-Framework-Audio-AudioEmitter_float_float_bool)-emitter'></a>
`emitter` [Microsoft.Xna.Framework.Audio.AudioEmitter](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.AudioEmitter 'Microsoft.Xna.Framework.Audio.AudioEmitter')  
The audio emitter, whose [Microsoft.Xna.Framework.Audio.AudioEmitter.Position](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.AudioEmitter.Position 'Microsoft.Xna.Framework.Audio.AudioEmitter.Position') should be set in screen space  
  
<a name='TinyLife-World-Map-PlaySound(Microsoft-Xna-Framework-Audio-SoundEffect_Microsoft-Xna-Framework-Audio-AudioEmitter_float_float_bool)-volume'></a>
`volume` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The sound's volume, between 0 and 1 (default)  
  
<a name='TinyLife-World-Map-PlaySound(Microsoft-Xna-Framework-Audio-SoundEffect_Microsoft-Xna-Framework-Audio-AudioEmitter_float_float_bool)-pitch'></a>
`pitch` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The sound's pitch, between -1, 0 (default) and 1  
  
<a name='TinyLife-World-Map-PlaySound(Microsoft-Xna-Framework-Audio-SoundEffect_Microsoft-Xna-Framework-Audio-AudioEmitter_float_float_bool)-loop'></a>
`loop` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the sound should loop  
  
#### Returns
[Microsoft.Xna.Framework.Audio.SoundEffectInstance](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.SoundEffectInstance 'Microsoft.Xna.Framework.Audio.SoundEffectInstance')  
The sound effect instance that is responsible for playing this sound, which can be stopped or paused  
