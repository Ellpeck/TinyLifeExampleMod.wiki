#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## AbstractSpot Class
An [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') is a base class for [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot') and [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot').  
```csharp
public abstract class AbstractSpot
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; AbstractSpot  

Derived  
&#8627; [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')  
&#8627; [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')  
### Constructors
<a name='TinyLife_Objects_AbstractSpot_AbstractSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2__)'></a>
## AbstractSpot.AbstractSpot(Vector2, Vector2, float, Direction2[]) Constructor
Creates a new spot with the given data.  
This is called by [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot') and [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot').  
```csharp
protected AbstractSpot(Microsoft.Xna.Framework.Vector2 offset, Microsoft.Xna.Framework.Vector2 visualOffset, float yOffset, MLEM.Misc.Direction2[] validDirections);
```
#### Parameters
<a name='TinyLife_Objects_AbstractSpot_AbstractSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2__)_offset'></a>
`offset` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The offset on both the x and y axis that this spot has
  
<a name='TinyLife_Objects_AbstractSpot_AbstractSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2__)_visualOffset'></a>
`visualOffset` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The visual offset on both the x and y axis that this spot has
  
<a name='TinyLife_Objects_AbstractSpot_AbstractSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2__)_yOffset'></a>
`yOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The offset on the visual y axis
  
<a name='TinyLife_Objects_AbstractSpot_AbstractSpot(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_float_MLEM_Misc_Direction2__)_validDirections'></a>
`validDirections` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The directions that this spot can be accessed from
  
  
### Fields
<a name='TinyLife_Objects_AbstractSpot_DrawLayer'></a>
## AbstractSpot.DrawLayer Field
The layer that a person slotted into this action spot using [OccupyActionSpot(Furniture, ActionSpot, bool, Nullable&lt;Direction2&gt;)](Person#TinyLife_Objects_Person_OccupyActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ActionSpot_bool_System_Nullable_MLEM_Misc_Direction2_) 'TinyLife.Objects.Person.OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)') is drawn on.  
By default, this is set to return 0, meaning it will be drawn on top of the first layer of this furniture.  
```csharp
public Func<Furniture,int> DrawLayer;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Furniture](Furniture 'TinyLife.Objects.Furniture')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
<a name='TinyLife_Objects_AbstractSpot_Group'></a>
## AbstractSpot.Group Field
The groups that this spot has, which is interpreted as a bit flag.  
Two action spots with overlapping groups ((g1 AND g2) != 0) cannot both be occupied by two different people.  
This is used by things lke [TinyLife.Objects.FurnitureType.ModernBed](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.ModernBed 'TinyLife.Objects.FurnitureType.ModernBed') to stop people from sitting on a side there someone is already sleeping.  
By default, this is set to 0, meaning there is no group set.  
```csharp
public int Group;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Objects_AbstractSpot_Offset'></a>
## AbstractSpot.Offset Field
The offset on both the x and y axis that this spot has from the position of the [Furniture](Furniture 'TinyLife.Objects.Furniture') it belongs to  
```csharp
protected internal Vector2 Offset;
```
#### Field Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
<a name='TinyLife_Objects_AbstractSpot_ValidDirections'></a>
## AbstractSpot.ValidDirections Field
The [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') values that this spot can be accessed from.  
These directions are relative to the owning [Furniture](Furniture 'TinyLife.Objects.Furniture')'s [MLEM.Misc.Direction2.Up](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2.Up 'MLEM.Misc.Direction2.Up') direction.  
Note that, for a lot of actions, including [Sit(Furniture, GameSpeed, ActionSpot)](Action#TinyLife_Actions_Action_Sit(TinyLife_Objects_Furniture_TinyLife_GameSpeed_TinyLife_Objects_ActionSpot) 'TinyLife.Actions.Action.Sit(TinyLife.Objects.Furniture, TinyLife.GameSpeed, TinyLife.Objects.ActionSpot)'), the first entry in this array will be chosen as the [Person](Person 'TinyLife.Objects.Person')'s rotation.  
```csharp
protected readonly Direction2[] ValidDirections;
```
#### Field Value
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Objects_AbstractSpot_VisualOffset'></a>
## AbstractSpot.VisualOffset Field
The visual offset on both the x and y axis that this spot has from the position of the [Furniture](Furniture 'TinyLife.Objects.Furniture') it belongs to.  
By default, this gets set to the same value as [Offset](AbstractSpot#TinyLife_Objects_AbstractSpot_Offset 'TinyLife.Objects.AbstractSpot.Offset').  
```csharp
protected internal Vector2 VisualOffset;
```
#### Field Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
### Properties
<a name='TinyLife_Objects_AbstractSpot_YOffset'></a>
## AbstractSpot.YOffset Property
The offset on the visual y axis that the [Furniture](Furniture 'TinyLife.Objects.Furniture') or [Person](Person 'TinyLife.Objects.Person') slotted into this spot should render with  
```csharp
public float YOffset { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
### Methods
<a name='TinyLife_Objects_AbstractSpot_DoGroupsOverlap(TinyLife_Objects_AbstractSpot)'></a>
## AbstractSpot.DoGroupsOverlap(AbstractSpot) Method
Returns whether the passed [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot')'s [Group](AbstractSpot#TinyLife_Objects_AbstractSpot_Group 'TinyLife.Objects.AbstractSpot.Group') and this spot's Group overlap.  
Two overlapping groups are groups for which (g1 AND g2) != 0.  
```csharp
public bool DoGroupsOverlap(TinyLife.Objects.AbstractSpot other);
```
#### Parameters
<a name='TinyLife_Objects_AbstractSpot_DoGroupsOverlap(TinyLife_Objects_AbstractSpot)_other'></a>
`other` [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot')  
The action spot whose groups to compare
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether at least one group overlaps
  
<a name='TinyLife_Objects_AbstractSpot_GetLocation(TinyLife_Objects_Furniture_bool)'></a>
## AbstractSpot.GetLocation(Furniture, bool) Method
Returns the location that this spot has in world space, based on the given [Furniture](Furniture 'TinyLife.Objects.Furniture') and its position and rotation.  
```csharp
public Microsoft.Xna.Framework.Vector2 GetLocation(TinyLife.Objects.Furniture furniture, bool visual);
```
#### Parameters
<a name='TinyLife_Objects_AbstractSpot_GetLocation(TinyLife_Objects_Furniture_bool)_furniture'></a>
`furniture` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The furniture that this spot belongs to
  
<a name='TinyLife_Objects_AbstractSpot_GetLocation(TinyLife_Objects_Furniture_bool)_visual'></a>
`visual` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whetehr the [VisualOffset](AbstractSpot#TinyLife_Objects_AbstractSpot_VisualOffset 'TinyLife.Objects.AbstractSpot.VisualOffset') should be used instead of the [Offset](AbstractSpot#TinyLife_Objects_AbstractSpot_Offset 'TinyLife.Objects.AbstractSpot.Offset')
  
#### Returns
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
This spot's location in world space
  
<a name='TinyLife_Objects_AbstractSpot_GetValidDirections(MLEM_Misc_Direction2)'></a>
## AbstractSpot.GetValidDirections(Direction2) Method
Returns the [ValidDirections](AbstractSpot#TinyLife_Objects_AbstractSpot_ValidDirections 'TinyLife.Objects.AbstractSpot.ValidDirections') of this spot, but rotated by the given [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2').  
```csharp
public System.Collections.Generic.IEnumerable<MLEM.Misc.Direction2> GetValidDirections(MLEM.Misc.Direction2 rotation);
```
#### Parameters
<a name='TinyLife_Objects_AbstractSpot_GetValidDirections(MLEM_Misc_Direction2)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The rotations that are valid for this spot
  
