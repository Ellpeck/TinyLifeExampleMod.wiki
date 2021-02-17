#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[AbstractSpot](./AbstractSpot.md 'TinyLife.Objects.AbstractSpot')
## AbstractSpot.GetLocation(TinyLife.Objects.Furniture, bool) Method
Returns the location that this spot has in world space, based on the given [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') and its position and rotation.  
```csharp
public Microsoft.Xna.Framework.Vector2 GetLocation(TinyLife.Objects.Furniture furniture, bool visual);
```
#### Parameters
<a name='TinyLife-Objects-AbstractSpot-GetLocation(TinyLife-Objects-Furniture_bool)-furniture'></a>
`furniture` [Furniture](./Furniture.md 'TinyLife.Objects.Furniture')  
The furniture that this spot belongs to  
  
<a name='TinyLife-Objects-AbstractSpot-GetLocation(TinyLife-Objects-Furniture_bool)-visual'></a>
`visual` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whetehr the [VisualOffset](./AbstractSpot-VisualOffset.md 'TinyLife.Objects.AbstractSpot.VisualOffset') should be used instead of the [Offset](./AbstractSpot-Offset.md 'TinyLife.Objects.AbstractSpot.Offset')  
  
#### Returns
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
This spot's location in world space  
