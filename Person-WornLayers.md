#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.WornLayers Field
The [ClothesLayer](./ClothesLayer.md 'TinyLife.Objects.ClothesLayer') flags that represent what layers this person is currently wearing.  
Note that this value is not saved to disk, and is reset to ~0 (every layer) every [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./Person-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame.  
```csharp
public ClothesLayer WornLayers;
```
#### Field Value
[ClothesLayer](./ClothesLayer.md 'TinyLife.Objects.ClothesLayer')  
