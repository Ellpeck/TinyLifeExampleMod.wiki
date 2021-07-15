#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects').[CornerFurniture](CornerFurniture 'TinyLife.Objects.CornerFurniture')
## CornerFurniture.Counter Class
A counter is a [CornerFurniture](CornerFurniture 'TinyLife.Objects.CornerFurniture') that can have four distinct rotations.  
A corner is only created for a counter if the two neighboring furnitures both face toward the same tile.  
```csharp
public class CornerFurniture.Counter : TinyLife.Objects.CornerFurniture
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; [Furniture](Furniture 'TinyLife.Objects.Furniture') &#129106; [CornerFurniture](CornerFurniture 'TinyLife.Objects.CornerFurniture') &#129106; Counter  
### Constructors
<a name='TinyLife_Objects_CornerFurniture_Counter_Counter(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)'></a>
## CornerFurniture.Counter.Counter(Guid, FurnitureType, int[], Map, Vector2) Constructor
Creates a new furniture instance.  
By default, this is done using [Construct(int[], Map, Vector2, Nullable&lt;Guid&gt;)](FurnitureType#TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_) 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)').  
```csharp
public Counter(System.Guid id, TinyLife.Objects.FurnitureType type, int[] colors, TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 pos);
```
#### Parameters
<a name='TinyLife_Objects_CornerFurniture_Counter_Counter(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The id to apply to the created furniture instance
  
<a name='TinyLife_Objects_CornerFurniture_Counter_Counter(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_type'></a>
`type` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The type to create an instance of
  
<a name='TinyLife_Objects_CornerFurniture_Counter_Counter(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to apply to the furniture
  
<a name='TinyLife_Objects_CornerFurniture_Counter_Counter(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to create the furniture on
  
<a name='TinyLife_Objects_CornerFurniture_Counter_Counter(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the furniture should have
  
  
### Methods
<a name='TinyLife_Objects_CornerFurniture_Counter_GetCornerStatus(System_Collections_Generic_Dictionary_MLEM_Misc_Direction2_MLEM_Misc_Direction2_)'></a>
## CornerFurniture.Counter.GetCornerStatus(Dictionary&lt;Direction2,Direction2&gt;) Method
A method that is used to determine the corner status that this furniture should have, based on the given [neighborRotations](CornerFurniture_Counter#TinyLife_Objects_CornerFurniture_Counter_GetCornerStatus(System_Collections_Generic_Dictionary_MLEM_Misc_Direction2_MLEM_Misc_Direction2_)_neighborRotations 'TinyLife.Objects.CornerFurniture.Counter.GetCornerStatus(System.Collections.Generic.Dictionary&lt;MLEM.Misc.Direction2,MLEM.Misc.Direction2&gt;).neighborRotations').  
The neighbor rotations are previously gathered based on the information returned for each neighbor in [ShouldConnectTo(Furniture)](CornerFurniture#TinyLife_Objects_CornerFurniture_ShouldConnectTo(TinyLife_Objects_Furniture) 'TinyLife.Objects.CornerFurniture.ShouldConnectTo(TinyLife.Objects.Furniture)').  
```csharp
protected override MLEM.Misc.Direction2 GetCornerStatus(System.Collections.Generic.Dictionary<MLEM.Misc.Direction2,MLEM.Misc.Direction2> neighborRotations);
```
#### Parameters
<a name='TinyLife_Objects_CornerFurniture_Counter_GetCornerStatus(System_Collections_Generic_Dictionary_MLEM_Misc_Direction2_MLEM_Misc_Direction2_)_neighborRotations'></a>
`neighborRotations` [System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')  
The rotations of each neighbor, where the keys are the direction that the neighbor is in, and the values are the neighbor's [Rotation](Furniture#TinyLife_Objects_Furniture_Rotation 'TinyLife.Objects.Furniture.Rotation')
  
#### Returns
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The direction of the texture that should be used for this corner, or [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') for no connection
  
<a name='TinyLife_Objects_CornerFurniture_Counter_ShouldConnectTo(TinyLife_Objects_Furniture)'></a>
## CornerFurniture.Counter.ShouldConnectTo(Furniture) Method
A method that determines whether this corner furniture should connect to the given neighboring furniture.  
If this method returns true, the neighbor's rotation is passed to [GetCornerStatus(Dictionary&lt;Direction2,Direction2&gt;)](CornerFurniture#TinyLife_Objects_CornerFurniture_GetCornerStatus(System_Collections_Generic_Dictionary_MLEM_Misc_Direction2_MLEM_Misc_Direction2_) 'TinyLife.Objects.CornerFurniture.GetCornerStatus(System.Collections.Generic.Dictionary&lt;MLEM.Misc.Direction2,MLEM.Misc.Direction2&gt;)').  
```csharp
protected override bool ShouldConnectTo(TinyLife.Objects.Furniture neighbor);
```
#### Parameters
<a name='TinyLife_Objects_CornerFurniture_Counter_ShouldConnectTo(TinyLife_Objects_Furniture)_neighbor'></a>
`neighbor` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The neighbor to connect to
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this object should connect to the neighbor furniture
  
