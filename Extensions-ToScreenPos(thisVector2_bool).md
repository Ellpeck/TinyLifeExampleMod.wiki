#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Utilities](./TinyLife-Utilities.md 'TinyLife.Utilities').[Extensions](./Extensions.md 'TinyLife.Utilities.Extensions')
## Extensions.ToScreenPos(Microsoft.Xna.Framework.Vector2, bool) Method
Converts the given world-space position into a draw-space position  
```csharp
public static Microsoft.Xna.Framework.Vector2 ToScreenPos(this Microsoft.Xna.Framework.Vector2 position, bool center=false);
```
#### Parameters
<a name='TinyLife-Utilities-Extensions-ToScreenPos(Microsoft-Xna-Framework-Vector2_bool)-position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to convert  
  
<a name='TinyLife-Utilities-Extensions-ToScreenPos(Microsoft-Xna-Framework-Vector2_bool)-center'></a>
`center` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If this is true, the position will be offset by half a tile, centering it on the screen  
  
#### Returns
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The draw-space position  
