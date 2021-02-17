#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[ScreenObject](./ScreenObject.md 'TinyLife.Objects.ScreenObject')
## ScreenObject.ScreenContent Field
A string representing the image that is displayed on this object's screen.  
This field's value will have "Screen" prepended to it and all furniture [MLEM.Data.DataTextureAtlas](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.DataTextureAtlas 'MLEM.Data.DataTextureAtlas') instances that are registered will be searched for the image.  
This value resets every [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, MLEM.Misc.Direction2, int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool)](./ScreenObject-Draw(GameTime_SpriteBatch_Vector2_Vector2_Nullable-Color-_Direction2_int--_float_bool_Furniture_ObjectSpot_float_bool).md 'TinyLife.Objects.ScreenObject.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, MLEM.Misc.Direction2, int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, float, bool)') call, so you have to set it perpetually.  
```csharp
public string ScreenContent;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
