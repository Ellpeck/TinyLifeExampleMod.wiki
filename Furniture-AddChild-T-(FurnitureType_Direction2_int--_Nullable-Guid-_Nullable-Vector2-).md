#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[Furniture](Furniture 'TinyLife.Objects.Furniture')
## Furniture.AddChild&lt;T&gt;(TinyLife.Objects.FurnitureType, MLEM.Misc.Direction2, int[], System.Nullable&lt;System.Guid&gt;, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;) Method
Adds a child to this furniture, setting its parent ([SetParent(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot)](Furniture-SetParent(Furniture_ObjectSpot) 'TinyLife.Objects.Furniture.SetParent(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot)')) to this furniture.  
```csharp
public T AddChild<T>(TinyLife.Objects.FurnitureType type, MLEM.Misc.Direction2 rotation, int[] colors=null, System.Nullable<System.Guid> id=null, System.Nullable<Microsoft.Xna.Framework.Vector2> position=null)
    where T : TinyLife.Objects.Furniture;
```
#### Type parameters
<a name='TinyLife-Objects-Furniture-AddChild-T-(TinyLife-Objects-FurnitureType_MLEM-Misc-Direction2_int--_System-Nullable-System-Guid-_System-Nullable-Microsoft-Xna-Framework-Vector2-)-T'></a>
`T`  
The type of furniture that the child is  

Constraints [Furniture](Furniture 'TinyLife.Objects.Furniture')  
  
#### Parameters
<a name='TinyLife-Objects-Furniture-AddChild-T-(TinyLife-Objects-FurnitureType_MLEM-Misc-Direction2_int--_System-Nullable-System-Guid-_System-Nullable-Microsoft-Xna-Framework-Vector2-)-type'></a>
`type` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The type of furniture to construct as the child  
  
<a name='TinyLife-Objects-Furniture-AddChild-T-(TinyLife-Objects-FurnitureType_MLEM-Misc-Direction2_int--_System-Nullable-System-Guid-_System-Nullable-Microsoft-Xna-Framework-Vector2-)-rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The desired rotation of the child furniture  
  
<a name='TinyLife-Objects-Furniture-AddChild-T-(TinyLife-Objects-FurnitureType_MLEM-Misc-Direction2_int--_System-Nullable-System-Guid-_System-Nullable-Microsoft-Xna-Framework-Vector2-)-colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors that the child should have  
  
<a name='TinyLife-Objects-Furniture-AddChild-T-(TinyLife-Objects-FurnitureType_MLEM-Misc-Direction2_int--_System-Nullable-System-Guid-_System-Nullable-Microsoft-Xna-Framework-Vector2-)-id'></a>
`id` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The id that the child should have, random by default  
  
<a name='TinyLife-Objects-Furniture-AddChild-T-(TinyLife-Objects-FurnitureType_MLEM-Misc-Direction2_int--_System-Nullable-System-Guid-_System-Nullable-Microsoft-Xna-Framework-Vector2-)-position'></a>
`position` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The position that the object spot to add this child to should be closest too. If null, no position will be preferred. Defaults to null.  
  
#### Returns
[T](#TinyLife-Objects-Furniture-AddChild-T-(TinyLife-Objects-FurnitureType_MLEM-Misc-Direction2_int--_System-Nullable-System-Guid-_System-Nullable-Microsoft-Xna-Framework-Vector2-)-T 'TinyLife.Objects.Furniture.AddChild&lt;T&gt;(TinyLife.Objects.FurnitureType, MLEM.Misc.Direction2, int[], System.Nullable&lt;System.Guid&gt;, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;).T')  
The child that was added, or null if it doesn't match the type specified  
