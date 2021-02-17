#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[ObjectSpot](./ObjectSpot.md 'TinyLife.Objects.ObjectSpot')
## ObjectSpot(Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Vector2, System.Predicate&lt;TinyLife.Objects.FurnitureType&gt;, float, MLEM.Misc.Direction2[]) Constructor
Creates a new object spot with the given settings  
```csharp
public ObjectSpot(Microsoft.Xna.Framework.Vector2 offset, Microsoft.Xna.Framework.Vector2 visualOffset, System.Predicate<TinyLife.Objects.FurnitureType> isFurnitureAllowed, float yOffset=0f, params MLEM.Misc.Direction2[] validDirections);
```
#### Parameters
<a name='TinyLife-Objects-ObjectSpot-ObjectSpot(Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Predicate-TinyLife-Objects-FurnitureType-_float_MLEM-Misc-Direction2--)-offset'></a>
`offset` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The offset on both the x and y axis that this spot has  
  
<a name='TinyLife-Objects-ObjectSpot-ObjectSpot(Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Predicate-TinyLife-Objects-FurnitureType-_float_MLEM-Misc-Direction2--)-visualOffset'></a>
`visualOffset` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The visual offset on both the x and y axis that this spot has  
  
<a name='TinyLife-Objects-ObjectSpot-ObjectSpot(Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Predicate-TinyLife-Objects-FurnitureType-_float_MLEM-Misc-Direction2--)-isFurnitureAllowed'></a>
`isFurnitureAllowed` [System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')  
A predicate that determines if the given [FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType') is allowed to be put into this spot  
  
<a name='TinyLife-Objects-ObjectSpot-ObjectSpot(Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Predicate-TinyLife-Objects-FurnitureType-_float_MLEM-Misc-Direction2--)-yOffset'></a>
`yOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The offset on the visual y axis  
  
<a name='TinyLife-Objects-ObjectSpot-ObjectSpot(Microsoft-Xna-Framework-Vector2_Microsoft-Xna-Framework-Vector2_System-Predicate-TinyLife-Objects-FurnitureType-_float_MLEM-Misc-Direction2--)-validDirections'></a>
`validDirections` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The directions that this spot can be accessed from  
  
