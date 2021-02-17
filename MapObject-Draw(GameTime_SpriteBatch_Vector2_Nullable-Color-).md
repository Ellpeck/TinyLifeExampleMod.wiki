#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[MapObject](./MapObject.md 'TinyLife.Objects.MapObject')
## MapObject.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;) Method
Draws this object on the current [Map](./MapObject-Map.md 'TinyLife.Objects.MapObject.Map'), at the current [Position](./MapObject-Position.md 'TinyLife.Objects.MapObject.Position').  
```csharp
public virtual void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 drawPos, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor);
```
#### Parameters
<a name='TinyLife-Objects-MapObject-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-)-time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current time  
  
<a name='TinyLife-Objects-MapObject-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-)-batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing  
  
<a name='TinyLife-Objects-MapObject-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-)-drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in draw space, to draw this furniture at  
  
<a name='TinyLife-Objects-MapObject-Draw(Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-)-overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The color that should be used instead of this object's actual color. If null, the object's regular color should be used.  
  
