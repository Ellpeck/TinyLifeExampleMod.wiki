#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## Room Class
A room is an area on a [Map](Room#TinyLife_World_Room_Map 'TinyLife.World.Room.Map') that is surrounded by [Wall](Wall 'TinyLife.World.Wall') objects  
```csharp
public class Room
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Room  
### Fields
<a name='TinyLife_World_Room_Center'></a>
## Room.Center Field
The position that is considered to be the center of this room.  
This is the average of all of its covered [Tiles](Room#TinyLife_World_Room_Tiles 'TinyLife.World.Room.Tiles'), and the [MapSection](MapSection 'TinyLife.World.MapSection') that this room is on is determined by this value.  
```csharp
public readonly Point Center;
```
#### Field Value
[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')
  
<a name='TinyLife_World_Room_CoveredSections'></a>
## Room.CoveredSections Field
A set of [MapSection](MapSection 'TinyLife.World.MapSection') instances that are covered by this room  
```csharp
public readonly HashSet<MapSection> CoveredSections;
```
#### Field Value
[System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[MapSection](MapSection 'TinyLife.World.MapSection')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')
  
<a name='TinyLife_World_Room_Map'></a>
## Room.Map Field
The map that this room is on  
```csharp
public readonly Map Map;
```
#### Field Value
[Map](Map 'TinyLife.World.Map')
  
<a name='TinyLife_World_Room_Tiles'></a>
## Room.Tiles Field
A set of [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point') positions on the [Map](Room#TinyLife_World_Room_Map 'TinyLife.World.Room.Map') that are contained in this room  
```csharp
public readonly HashSet<Point> Tiles;
```
#### Field Value
[System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')
  
### Properties
<a name='TinyLife_World_Room_FullyRoofed'></a>
## Room.FullyRoofed Property
A property that stores whether this room is fully roofed, that is, whether all of its [Tiles](Room#TinyLife_World_Room_Tiles 'TinyLife.World.Room.Tiles') are covered by a [Roof](Roof 'TinyLife.World.Roof').  
This property is evaluated automatically in [Validate()](Room#TinyLife_World_Room_Validate() 'TinyLife.World.Room.Validate()').  
```csharp
public bool FullyRoofed { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
### Methods
<a name='TinyLife_World_Room_GetConnectedRooms(TinyLife_Objects_Person)'></a>
## Room.GetConnectedRooms(Person) Method
Returns a set of [Room](Room 'TinyLife.World.Room') objects which are connected to this room.  
A connected room is a room that is directly adjacent, and that a [Person](Person 'TinyLife.Objects.Person') can walk into through an [Opening](Opening 'TinyLife.World.Opening').  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.World.Room> GetConnectedRooms(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_World_Room_GetConnectedRooms(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Room](Room 'TinyLife.World.Room')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of connected rooms
  
<a name='TinyLife_World_Room_GetDecorativeRating()'></a>
## Room.GetDecorativeRating() Method
Returns the combined decorative rating of all of the [Furniture](Furniture 'TinyLife.Objects.Furniture') in this room.  
This method uses the [DecorativeRating](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_DecorativeRating 'TinyLife.Objects.FurnitureType.TypeSettings.DecorativeRating') function.  
```csharp
public int GetDecorativeRating();
```
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The combined decorative rating
  
<a name='TinyLife_World_Room_GetLights()'></a>
## Room.GetLights() Method
Returns all of the [Light](Light 'TinyLife.Objects.Light') instances that are contained in this room  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.Objects.Light> GetLights();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Light](Light 'TinyLife.Objects.Light')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
All of the lights in this room
  
<a name='TinyLife_World_Room_GetObjects_T_()'></a>
## Room.GetObjects&lt;T&gt;() Method
Returns all of the [MapObject](MapObject 'TinyLife.Objects.MapObject') instances that are contained in this room  
```csharp
public System.Collections.Generic.IEnumerable<T> GetObjects<T>()
    where T : TinyLife.Objects.MapObject;
```
#### Type parameters
<a name='TinyLife_World_Room_GetObjects_T_()_T'></a>
`T`  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](Room#TinyLife_World_Room_GetObjects_T_()_T 'TinyLife.World.Room.GetObjects&lt;T&gt;().T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
All of the objects in this room
  
<a name='TinyLife_World_Room_GetWalls(bool)'></a>
## Room.GetWalls(bool) Method
Returns all of the [Wall](Wall 'TinyLife.World.Wall') instances that are border walls or internal walls of this room.  
An internal wall is a wall for which both sides are contained in the room, rather than just one.  
```csharp
public System.Collections.Generic.IEnumerable<(TinyLife.World.Wall,int)> GetWalls(bool borderOnly);
```
#### Parameters
<a name='TinyLife_World_Room_GetWalls(bool)_borderOnly'></a>
`borderOnly` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether to return border walls only, or include internal walls
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[Wall](Wall 'TinyLife.World.Wall')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of walls and their included sides of this room
  
<a name='TinyLife_World_Room_IsSameRoom(System_Collections_Generic_ICollection_Microsoft_Xna_Framework_Point_)'></a>
## Room.IsSameRoom(ICollection&lt;Point&gt;) Method
Returns whether this room has the same covered [Tiles](Room#TinyLife_World_Room_Tiles 'TinyLife.World.Room.Tiles') as the given collection  
```csharp
public bool IsSameRoom(System.Collections.Generic.ICollection<Microsoft.Xna.Framework.Point> tiles);
```
#### Parameters
<a name='TinyLife_World_Room_IsSameRoom(System_Collections_Generic_ICollection_Microsoft_Xna_Framework_Point_)_tiles'></a>
`tiles` [System.Collections.Generic.ICollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')  
The tiles to query
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the covered tiles are the same, false otherwise
  
<a name='TinyLife_World_Room_Validate()'></a>
## Room.Validate() Method
This method is called in [ValidateRooms(Point)](Map#TinyLife_World_Map_ValidateRooms(Microsoft_Xna_Framework_Point) 'TinyLife.World.Map.ValidateRooms(Microsoft.Xna.Framework.Point)') to ensure that this room is still valid  
```csharp
public bool Validate();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
