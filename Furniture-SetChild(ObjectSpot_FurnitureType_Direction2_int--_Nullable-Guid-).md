#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Furniture](./Furniture.md 'TinyLife.Objects.Furniture')
## Furniture.SetChild(TinyLife.Objects.ObjectSpot, TinyLife.Objects.FurnitureType, MLEM.Misc.Direction2, int[], System.Nullable&lt;System.Guid&gt;) Method
Sets the child element in the given object spot to the given furniture.  
If there are already children in the given object spot, those are removed prior to adding the new child.  
```csharp
public void SetChild(TinyLife.Objects.ObjectSpot spot, TinyLife.Objects.FurnitureType type, MLEM.Misc.Direction2 rotation, int[] colors=null, System.Nullable<System.Guid> id=null);
```
#### Parameters
<a name='TinyLife-Objects-Furniture-SetChild(TinyLife-Objects-ObjectSpot_TinyLife-Objects-FurnitureType_MLEM-Misc-Direction2_int--_System-Nullable-System-Guid-)-spot'></a>
`spot` [ObjectSpot](./ObjectSpot.md 'TinyLife.Objects.ObjectSpot')  
The spot to add the child to  
  
<a name='TinyLife-Objects-Furniture-SetChild(TinyLife-Objects-ObjectSpot_TinyLife-Objects-FurnitureType_MLEM-Misc-Direction2_int--_System-Nullable-System-Guid-)-type'></a>
`type` [FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')  
The type of furniture to construct as the child  
  
<a name='TinyLife-Objects-Furniture-SetChild(TinyLife-Objects-ObjectSpot_TinyLife-Objects-FurnitureType_MLEM-Misc-Direction2_int--_System-Nullable-System-Guid-)-rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The desired rotation of the child furniture  
  
<a name='TinyLife-Objects-Furniture-SetChild(TinyLife-Objects-ObjectSpot_TinyLife-Objects-FurnitureType_MLEM-Misc-Direction2_int--_System-Nullable-System-Guid-)-colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors that the child should have  
  
<a name='TinyLife-Objects-Furniture-SetChild(TinyLife-Objects-ObjectSpot_TinyLife-Objects-FurnitureType_MLEM-Misc-Direction2_int--_System-Nullable-System-Guid-)-id'></a>
`id` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The id that the child should have, random by default  
  
