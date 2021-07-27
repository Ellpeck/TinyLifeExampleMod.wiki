#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## ActionSpot Class
An action spot is a [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') extension that is used by [Furniture](Furniture 'TinyLife.Objects.Furniture') to declare a location that a [Person](Person 'TinyLife.Objects.Person') can interact with the furniture at  
```csharp
public class ActionSpot : TinyLife.Objects.AbstractSpot
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') &#129106; ActionSpot  
### Constructors
<a name='TinyLife_Objects_ActionSpot_ActionSpot(Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2__)'></a>
## ActionSpot.ActionSpot(Vector2, float, Direction2[]) Constructor
Creates a new action spot with the given settings  
```csharp
public ActionSpot(Microsoft.Xna.Framework.Vector2 offset, float yOffset, params MLEM.Misc.Direction2[] validDirections);
```
#### Parameters
<a name='TinyLife_Objects_ActionSpot_ActionSpot(Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2__)_offset'></a>
`offset` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The offset on both the x and y axis that this spot has
  
<a name='TinyLife_Objects_ActionSpot_ActionSpot(Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2__)_yOffset'></a>
`yOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The offset on the visual y axis
  
<a name='TinyLife_Objects_ActionSpot_ActionSpot(Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2__)_validDirections'></a>
`validDirections` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The directions that this spot can be accessed from
  
  
<a name='TinyLife_Objects_ActionSpot_ActionSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2__)'></a>
## ActionSpot.ActionSpot(Vector2, Vector2, float, Direction2[]) Constructor
Creates a new action spot with the given settings  
```csharp
public ActionSpot(Microsoft.Xna.Framework.Vector2 offset, Microsoft.Xna.Framework.Vector2 visualOffset, float yOffset, params MLEM.Misc.Direction2[] validDirections);
```
#### Parameters
<a name='TinyLife_Objects_ActionSpot_ActionSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2__)_offset'></a>
`offset` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The offset on both the x and y axis that this spot has
  
<a name='TinyLife_Objects_ActionSpot_ActionSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2__)_visualOffset'></a>
`visualOffset` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The visual offset on both the x and y axis that this spot has
  
<a name='TinyLife_Objects_ActionSpot_ActionSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2__)_yOffset'></a>
`yOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The offset on the visual y axis
  
<a name='TinyLife_Objects_ActionSpot_ActionSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2__)_validDirections'></a>
`validDirections` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The directions that this spot can be accessed from
  
  
<a name='TinyLife_Objects_ActionSpot_ActionSpot(Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2__)'></a>
## ActionSpot.ActionSpot(Vector2, Direction2[]) Constructor
Creates a new action spot with the given settings  
```csharp
public ActionSpot(Microsoft.Xna.Framework.Vector2 offset, params MLEM.Misc.Direction2[] validDirections);
```
#### Parameters
<a name='TinyLife_Objects_ActionSpot_ActionSpot(Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2__)_offset'></a>
`offset` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The offset on both the x and y axis that this spot has
  
<a name='TinyLife_Objects_ActionSpot_ActionSpot(Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2__)_validDirections'></a>
`validDirections` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The directions that this spot can be accessed from
  
  
### Fields
<a name='TinyLife_Objects_ActionSpot_CategoryRestriction'></a>
## ActionSpot.CategoryRestriction Field
The categories that this [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot') is restricted to.  
This is used by things like [TinyLife.Objects.FurnitureType.ModernBed](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.ModernBed 'TinyLife.Objects.FurnitureType.ModernBed') to declare separate spots for sitting on and sleeping on.  
By default, this is set to null.  
```csharp
public ObjectCategory CategoryRestriction;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
### Methods
<a name='TinyLife_Objects_ActionSpot_AllSpots(Microsoft_Xna_Framework_Point_TinyLife_Objects_ObjectCategory)'></a>
## ActionSpot.AllSpots(Point, ObjectCategory) Method
Returns an array of action spots with four valid directions for each location within the given [size](ActionSpot#TinyLife_Objects_ActionSpot_AllSpots(Microsoft_Xna_Framework_Point_TinyLife_Objects_ObjectCategory)_size 'TinyLife.Objects.ActionSpot.AllSpots(Microsoft.Xna.Framework.Point, TinyLife.Objects.ObjectCategory).size').  
This is the default behavior for furniture that doesn't have manually set action spots.  
```csharp
public static TinyLife.Objects.ActionSpot[] AllSpots(Microsoft.Xna.Framework.Point size, TinyLife.Objects.ObjectCategory categoryRestriction=null);
```
#### Parameters
<a name='TinyLife_Objects_ActionSpot_AllSpots(Microsoft_Xna_Framework_Point_TinyLife_Objects_ObjectCategory)_size'></a>
`size` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The size of the furniture
  
<a name='TinyLife_Objects_ActionSpot_AllSpots(Microsoft_Xna_Framework_Point_TinyLife_Objects_ObjectCategory)_categoryRestriction'></a>
`categoryRestriction` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
An optional [CategoryRestriction](ActionSpot#TinyLife_Objects_ActionSpot_CategoryRestriction 'TinyLife.Objects.ActionSpot.CategoryRestriction')
  
#### Returns
[ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
An array of all spots within the size
  
<a name='TinyLife_Objects_ActionSpot_BedSpots(bool)'></a>
## ActionSpot.BedSpots(bool) Method
A helper method that returns an array of [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot') instances at the locations that they have to be for a bed.  
The spots returned also contain spots that a person can sit on if there's not already someone laying in the bed.  
This method can be used for single and double beds.  
```csharp
public static TinyLife.Objects.ActionSpot[] BedSpots(bool single=false);
```
#### Parameters
<a name='TinyLife_Objects_ActionSpot_BedSpots(bool)_single'></a>
`single` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the bed in question is a single bed (or a double bed)
  
#### Returns
[ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
A set of action spots for the bed
  
<a name='TinyLife_Objects_ActionSpot_BenchSpots()'></a>
## ActionSpot.BenchSpots() Method
A helper method that returns an array of [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot') instances at locations relevant for benches and sofas.  
This is used by objects like [TinyLife.Objects.FurnitureType.SimpleBench](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.SimpleBench 'TinyLife.Objects.FurnitureType.SimpleBench') and [TinyLife.Objects.FurnitureType.SimpleSofa](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.SimpleSofa 'TinyLife.Objects.FurnitureType.SimpleSofa').  
```csharp
public static TinyLife.Objects.ActionSpot[] BenchSpots();
```
#### Returns
[ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
An array of action spots for benches and sofas
  
<a name='TinyLife_Objects_ActionSpot_GetFreeDirections(TinyLife_Objects_Furniture_TinyLife_Objects_Person)'></a>
## ActionSpot.GetFreeDirections(Furniture, Person) Method
Returns a set of [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') values that this spot can be accessed from.  
Valid directions will have an empty space that a [Person](Person 'TinyLife.Objects.Person') can stand in, but not necessarily walk to.  
The returned value is used by [GetFreeActionSpots(Person, ObjectCategory)](Furniture#TinyLife_Objects_Furniture_GetFreeActionSpots(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory) 'TinyLife.Objects.Furniture.GetFreeActionSpots(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)') and [GetFreeActionSpotInfo(Person, ObjectCategory)](Furniture#TinyLife_Objects_Furniture_GetFreeActionSpotInfo(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory) 'TinyLife.Objects.Furniture.GetFreeActionSpotInfo(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)') to find a location adjacent to this action spot that a [Person](Person 'TinyLife.Objects.Person') can walk to.  
```csharp
public System.Collections.Generic.IEnumerable<MLEM.Misc.Direction2> GetFreeDirections(TinyLife.Objects.Furniture furniture, TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Objects_ActionSpot_GetFreeDirections(TinyLife_Objects_Furniture_TinyLife_Objects_Person)_furniture'></a>
`furniture` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The furnituret that this action spot belongs to
  
<a name='TinyLife_Objects_ActionSpot_GetFreeDirections(TinyLife_Objects_Furniture_TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person trying to use this action spot
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of directions that are considered free, or an empty set if there are none
  
<a name='TinyLife_Objects_ActionSpot_GetOccupants(TinyLife_Objects_Furniture_bool)'></a>
## ActionSpot.GetOccupants(Furniture, bool) Method
Returns a set of the [Person](Person 'TinyLife.Objects.Person') instances that are currently occupying this action spot.  
Note that an action spot is also marked as occupied if the person is currently on their way to it.  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.Objects.Person> GetOccupants(TinyLife.Objects.Furniture furniture, bool includeGroup=false);
```
#### Parameters
<a name='TinyLife_Objects_ActionSpot_GetOccupants(TinyLife_Objects_Furniture_bool)_furniture'></a>
`furniture` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The furnituret that this action spot belongs to
  
<a name='TinyLife_Objects_ActionSpot_GetOccupants(TinyLife_Objects_Furniture_bool)_includeGroup'></a>
`includeGroup` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether to include other action spots that have at least one of the same [Group](AbstractSpot#TinyLife_Objects_AbstractSpot_Group 'TinyLife.Objects.AbstractSpot.Group')
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Person](Person 'TinyLife.Objects.Person')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of people interacting with this action spot
  
<a name='TinyLife_Objects_ActionSpot_GetPicnicBenchDrawLayer(TinyLife_Objects_Furniture)'></a>
## ActionSpot.GetPicnicBenchDrawLayer(Furniture) Method
This is a helper method used by [PicnicTableSpots(Point)](ActionSpot#TinyLife_Objects_ActionSpot_PicnicTableSpots(Microsoft_Xna_Framework_Point) 'TinyLife.Objects.ActionSpot.PicnicTableSpots(Microsoft.Xna.Framework.Point)').  
Since picnic tables have their benches attached, their [DrawLayer](AbstractSpot#TinyLife_Objects_AbstractSpot_DrawLayer 'TinyLife.Objects.AbstractSpot.DrawLayer') needs to be based on the [CameraRotation](Options#TinyLife_Options_CameraRotation 'TinyLife.Options.CameraRotation'), which is what this method calculates.  
```csharp
public static int GetPicnicBenchDrawLayer(TinyLife.Objects.Furniture furniture);
```
#### Parameters
<a name='TinyLife_Objects_ActionSpot_GetPicnicBenchDrawLayer(TinyLife_Objects_Furniture)_furniture'></a>
`furniture` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The object whose draw layer to get
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The draw layer as required by [DrawLayer](AbstractSpot#TinyLife_Objects_AbstractSpot_DrawLayer 'TinyLife.Objects.AbstractSpot.DrawLayer')
  
<a name='TinyLife_Objects_ActionSpot_PicnicTableSpots(Microsoft_Xna_Framework_Point)'></a>
## ActionSpot.PicnicTableSpots(Point) Method
A helper method that returns an array of [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot') instances at locations relevant for picnic-style tables that have attached benches.  
This is used by objects like [TinyLife.Objects.FurnitureType.SimplePicnicTable](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.SimplePicnicTable 'TinyLife.Objects.FurnitureType.SimplePicnicTable').  
```csharp
public static TinyLife.Objects.ActionSpot[] PicnicTableSpots(Microsoft.Xna.Framework.Point size);
```
#### Parameters
<a name='TinyLife_Objects_ActionSpot_PicnicTableSpots(Microsoft_Xna_Framework_Point)_size'></a>
`size` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The size of the picnic table furniture
  
#### Returns
[ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
An array of action spots for picnic tables
  
