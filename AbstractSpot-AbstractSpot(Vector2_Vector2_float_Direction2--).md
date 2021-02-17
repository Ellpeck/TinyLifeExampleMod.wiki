#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[AbstractSpot](./AbstractSpot.md 'TinyLife.Objects.AbstractSpot')
## AbstractSpot(Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, float, MLEM.Misc.Direction2[]) Constructor
Creates a new spot with the given data.  
This is called by [ObjectSpot](./ObjectSpot.md 'TinyLife.Objects.ObjectSpot') and [ActionSpot](./ActionSpot.md 'TinyLife.Objects.ActionSpot').  
```csharp
protected AbstractSpot(Microsoft.Xna.Framework.Vector2 offset, Microsoft.Xna.Framework.Vector2 visualOffset, float yOffset, MLEM.Misc.Direction2[] validDirections);
```
#### Parameters
<a name='TinyLife-Objects-AbstractSpot-AbstractSpot(Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_float_MLEM-Misc-Direction2--)-offset'></a>
`offset` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The offset on both the x and y axis that this spot has  
  
<a name='TinyLife-Objects-AbstractSpot-AbstractSpot(Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_float_MLEM-Misc-Direction2--)-visualOffset'></a>
`visualOffset` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The visual offset on both the x and y axis that this spot has  
  
<a name='TinyLife-Objects-AbstractSpot-AbstractSpot(Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_float_MLEM-Misc-Direction2--)-yOffset'></a>
`yOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The offset on the visual y axis  
  
<a name='TinyLife-Objects-AbstractSpot-AbstractSpot(Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_float_MLEM-Misc-Direction2--)-validDirections'></a>
`validDirections` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The directions that this spot can be accessed from  
  
