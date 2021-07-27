#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## ObjectSpot Class
An object spot is a [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') extension that is used by [Furniture](Furniture 'TinyLife.Objects.Furniture') to declare a location that another [Furniture](Furniture 'TinyLife.Objects.Furniture') object can be slotted into.  
This behavior is used for things like plates on counters, flower pots on bedside tables etc.  
```csharp
public class ObjectSpot : TinyLife.Objects.AbstractSpot
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') &#129106; ObjectSpot  
### Constructors
<a name='TinyLife_Objects_ObjectSpot_ObjectSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Predicate_TinyLife_Objects_FurnitureType__float_MLEM_Misc_Direction2__)'></a>
## ObjectSpot.ObjectSpot(Vector2, Vector2, Predicate&lt;FurnitureType&gt;, float, Direction2[]) Constructor
Creates a new object spot with the given settings  
```csharp
public ObjectSpot(Microsoft.Xna.Framework.Vector2 offset, Microsoft.Xna.Framework.Vector2 visualOffset, System.Predicate<TinyLife.Objects.FurnitureType> isFurnitureAllowed, float yOffset=0f, params MLEM.Misc.Direction2[] validDirections);
```
#### Parameters
<a name='TinyLife_Objects_ObjectSpot_ObjectSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Predicate_TinyLife_Objects_FurnitureType__float_MLEM_Misc_Direction2__)_offset'></a>
`offset` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The offset on both the x and y axis that this spot has
  
<a name='TinyLife_Objects_ObjectSpot_ObjectSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Predicate_TinyLife_Objects_FurnitureType__float_MLEM_Misc_Direction2__)_visualOffset'></a>
`visualOffset` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The visual offset on both the x and y axis that this spot has
  
<a name='TinyLife_Objects_ObjectSpot_ObjectSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Predicate_TinyLife_Objects_FurnitureType__float_MLEM_Misc_Direction2__)_isFurnitureAllowed'></a>
`isFurnitureAllowed` [System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')  
A predicate that determines if the given [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') is allowed to be put into this spot
  
<a name='TinyLife_Objects_ObjectSpot_ObjectSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Predicate_TinyLife_Objects_FurnitureType__float_MLEM_Misc_Direction2__)_yOffset'></a>
`yOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The offset on the visual y axis
  
<a name='TinyLife_Objects_ObjectSpot_ObjectSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Predicate_TinyLife_Objects_FurnitureType__float_MLEM_Misc_Direction2__)_validDirections'></a>
`validDirections` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The directions that this spot can be accessed from
  
  
<a name='TinyLife_Objects_ObjectSpot_ObjectSpot(Microsoft_Xna_Framework_Vector2_System_Predicate_TinyLife_Objects_FurnitureType__float_MLEM_Misc_Direction2__)'></a>
## ObjectSpot.ObjectSpot(Vector2, Predicate&lt;FurnitureType&gt;, float, Direction2[]) Constructor
Creates a new object spot with the given settings  
```csharp
public ObjectSpot(Microsoft.Xna.Framework.Vector2 offset, System.Predicate<TinyLife.Objects.FurnitureType> isFurnitureAllowed, float yOffset=0f, params MLEM.Misc.Direction2[] validDirections);
```
#### Parameters
<a name='TinyLife_Objects_ObjectSpot_ObjectSpot(Microsoft_Xna_Framework_Vector2_System_Predicate_TinyLife_Objects_FurnitureType__float_MLEM_Misc_Direction2__)_offset'></a>
`offset` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The offset on both the x and y axis that this spot has
  
<a name='TinyLife_Objects_ObjectSpot_ObjectSpot(Microsoft_Xna_Framework_Vector2_System_Predicate_TinyLife_Objects_FurnitureType__float_MLEM_Misc_Direction2__)_isFurnitureAllowed'></a>
`isFurnitureAllowed` [System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')  
A predicate that determines if the given [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') is allowed to be put into this spot
  
<a name='TinyLife_Objects_ObjectSpot_ObjectSpot(Microsoft_Xna_Framework_Vector2_System_Predicate_TinyLife_Objects_FurnitureType__float_MLEM_Misc_Direction2__)_yOffset'></a>
`yOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The offset on the visual y axis
  
<a name='TinyLife_Objects_ObjectSpot_ObjectSpot(Microsoft_Xna_Framework_Vector2_System_Predicate_TinyLife_Objects_FurnitureType__float_MLEM_Misc_Direction2__)_validDirections'></a>
`validDirections` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The directions that this spot can be accessed from
  
  
### Fields
<a name='TinyLife_Objects_ObjectSpot_IsFurnitureAllowed'></a>
## ObjectSpot.IsFurnitureAllowed Field
A predicate that determines if the given [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') is allowed to be put into this object spot  
```csharp
public readonly Predicate<FurnitureType> IsFurnitureAllowed;
```
#### Field Value
[System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')
  
### Methods
<a name='TinyLife_Objects_ObjectSpot_BarSpots()'></a>
## ObjectSpot.BarSpots() Method
A helper method to create a set of [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot') instances for bars  
```csharp
public static TinyLife.Objects.ObjectSpot[] BarSpots();
```
#### Returns
[ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
A set of object spots for bars
  
<a name='TinyLife_Objects_ObjectSpot_CounterSpots(bool)'></a>
## ObjectSpot.CounterSpots(bool) Method
A helper method to create a set of [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot') instnaces for counters and stoves.  
The resulting set contains a single object spot for [SmallObject](ObjectCategory#TinyLife_Objects_ObjectCategory_SmallObject 'TinyLife.Objects.ObjectCategory.SmallObject') and [CounterObject](ObjectCategory#TinyLife_Objects_ObjectCategory_CounterObject 'TinyLife.Objects.ObjectCategory.CounterObject') object, or [TinyLife.Objects.FurnitureType.PreparedFood](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.PreparedFood 'TinyLife.Objects.FurnitureType.PreparedFood') and [TinyLife.Objects.FurnitureType.Pot](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.Pot 'TinyLife.Objects.FurnitureType.Pot') if [stove](ObjectSpot#TinyLife_Objects_ObjectSpot_CounterSpots(bool)_stove 'TinyLife.Objects.ObjectSpot.CounterSpots(bool).stove') is true.  
```csharp
public static TinyLife.Objects.ObjectSpot[] CounterSpots(bool stove=false);
```
#### Parameters
<a name='TinyLife_Objects_ObjectSpot_CounterSpots(bool)_stove'></a>
`stove` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the object is a stove (or a counter)
  
#### Returns
[ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
A set of object spots for the stove or counter
  
<a name='TinyLife_Objects_ObjectSpot_DeskSpots(float_bool)'></a>
## ObjectSpot.DeskSpots(float, bool) Method
A helper method to create a set of [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot') instances for a desk spot and two chair attachment spots on both sides of the desk  
```csharp
public static TinyLife.Objects.ObjectSpot[] DeskSpots(float yOffset=-0.625f, bool chairs=true);
```
#### Parameters
<a name='TinyLife_Objects_ObjectSpot_DeskSpots(float_bool)_yOffset'></a>
`yOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='TinyLife_Objects_ObjectSpot_DeskSpots(float_bool)_chairs'></a>
`chairs` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
#### Returns
[ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
A set of object spots for desks
  
<a name='TinyLife_Objects_ObjectSpot_DoubleShelfSpots(float)'></a>
## ObjectSpot.DoubleShelfSpots(float) Method
A helper method to create a set of [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot') instances for things that can store two objects side by side (or one big object in the center).  
This method is used by furniture like the [TinyLife.Objects.FurnitureType.SimpleDrawer](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.SimpleDrawer 'TinyLife.Objects.FurnitureType.SimpleDrawer').  
```csharp
public static TinyLife.Objects.ObjectSpot[] DoubleShelfSpots(float height=1f);
```
#### Parameters
<a name='TinyLife_Objects_ObjectSpot_DoubleShelfSpots(float)_height'></a>
`height` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The height of the object's spots. Defaults to 1.
  
#### Returns
[ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
A set of object spots for shelf-like objects
  
<a name='TinyLife_Objects_ObjectSpot_GetContents_T_(TinyLife_Objects_Furniture_bool)'></a>
## ObjectSpot.GetContents&lt;T&gt;(Furniture, bool) Method
Returns the [Furniture](Furniture 'TinyLife.Objects.Furniture') objects that are currently slotted into this spot  
```csharp
public System.Collections.Generic.IEnumerable<T> GetContents<T>(TinyLife.Objects.Furniture furniture, bool includeGroup=false)
    where T : TinyLife.Objects.Furniture;
```
#### Type parameters
<a name='TinyLife_Objects_ObjectSpot_GetContents_T_(TinyLife_Objects_Furniture_bool)_T'></a>
`T`  
The type the child furnitures are expected to be
  
#### Parameters
<a name='TinyLife_Objects_ObjectSpot_GetContents_T_(TinyLife_Objects_Furniture_bool)_furniture'></a>
`furniture` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The furniture that this spot belongs to
  
<a name='TinyLife_Objects_ObjectSpot_GetContents_T_(TinyLife_Objects_Furniture_bool)_includeGroup'></a>
`includeGroup` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether to include other object spots that have at least one of the same [Group](AbstractSpot#TinyLife_Objects_AbstractSpot_Group 'TinyLife.Objects.AbstractSpot.Group')
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](ObjectSpot#TinyLife_Objects_ObjectSpot_GetContents_T_(TinyLife_Objects_Furniture_bool)_T 'TinyLife.Objects.ObjectSpot.GetContents&lt;T&gt;(TinyLife.Objects.Furniture, bool).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of children of this spot, or an empty set if there are none
  
<a name='TinyLife_Objects_ObjectSpot_PicnicTableSpots(Microsoft_Xna_Framework_Point)'></a>
## ObjectSpot.PicnicTableSpots(Point) Method
A helper method that returns an array of [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot') instances at locations relevant for picnic-style tables that have attached benches.  
This is used by objects like [TinyLife.Objects.FurnitureType.SimplePicnicTable](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.SimplePicnicTable 'TinyLife.Objects.FurnitureType.SimplePicnicTable').  
```csharp
public static TinyLife.Objects.ObjectSpot[] PicnicTableSpots(Microsoft.Xna.Framework.Point size);
```
#### Parameters
<a name='TinyLife_Objects_ObjectSpot_PicnicTableSpots(Microsoft_Xna_Framework_Point)_size'></a>
`size` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The size of the picnic table furniture
  
#### Returns
[ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
An array of object spots for picnic tables
  
<a name='TinyLife_Objects_ObjectSpot_TableSpots(Microsoft_Xna_Framework_Point)'></a>
## ObjectSpot.TableSpots(Point) Method
A helper method to create a set of [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot') instances for a table of the given size.  
The resulting set of object spots will have spots for [Chair](ObjectCategory#TinyLife_Objects_ObjectCategory_Chair 'TinyLife.Objects.ObjectCategory.Chair') objects on each side as well as [SmallObject](ObjectCategory#TinyLife_Objects_ObjectCategory_SmallObject 'TinyLife.Objects.ObjectCategory.SmallObject') objects on each tile position.  
```csharp
public static TinyLife.Objects.ObjectSpot[] TableSpots(Microsoft.Xna.Framework.Point size);
```
#### Parameters
<a name='TinyLife_Objects_ObjectSpot_TableSpots(Microsoft_Xna_Framework_Point)_size'></a>
`size` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The size that the table has in tiles
  
#### Returns
[ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
A set of object spots for the table
  
