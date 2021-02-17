#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Furniture](./Furniture.md 'TinyLife.Objects.Furniture')
## Furniture.AddChild(TinyLife.Objects.Furniture, MLEM.Misc.Direction2, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;) Method
Adds a child to this furniture, setting its parent ([SetParent(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot)](./Furniture-SetParent(Furniture_ObjectSpot).md 'TinyLife.Objects.Furniture.SetParent(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot)')) to this furniture.  
The object spot selected is the first available object spot.  
```csharp
public bool AddChild(TinyLife.Objects.Furniture item, MLEM.Misc.Direction2 rotation, System.Nullable<Microsoft.Xna.Framework.Vector2> position=null);
```
#### Parameters
<a name='TinyLife-Objects-Furniture-AddChild(TinyLife-Objects-Furniture_MLEM-Misc-Direction2_System-Nullable-Microsoft-Xna-Framework-Vector2-)-item'></a>
`item` [Furniture](./Furniture.md 'TinyLife.Objects.Furniture')  
The furniture to add as the child  
  
<a name='TinyLife-Objects-Furniture-AddChild(TinyLife-Objects-Furniture_MLEM-Misc-Direction2_System-Nullable-Microsoft-Xna-Framework-Vector2-)-rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation that the furniture should have, can be the same as the previous rotation  
  
<a name='TinyLife-Objects-Furniture-AddChild(TinyLife-Objects-Furniture_MLEM-Misc-Direction2_System-Nullable-Microsoft-Xna-Framework-Vector2-)-position'></a>
`position` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The position that the object spot to add this child to should be closest too. If null, no position will be preferred. Defaults to null.  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If there was a free object spot to add the furniture to  
