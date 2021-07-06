#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## MapSection Class
A map section is a small area in a [TinyLife.World.MapSection.Map](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.World.MapSection.Map 'TinyLife.World.MapSection.Map') that actually contains the area's objects.  
A map section is always [Size](MapSection#TinyLife_World_MapSection_Size 'TinyLife.World.MapSection.Size')x[Size](MapSection#TinyLife_World_MapSection_Size 'TinyLife.World.MapSection.Size') tiles large.  
```csharp
public class MapSection : MLEM.Misc.GenericDataHolder
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; MapSection  
### Constructors
<a name='TinyLife_World_MapSection_MapSection(TinyLife_World_Map_Microsoft_Xna_Framework_Point)'></a>
## MapSection.MapSection(Map, Point) Constructor
Creates a new map section on the given map, with the given section position.  
Also fills this map's tile array with the Grass tile.  
```csharp
public MapSection(TinyLife.World.Map map, Microsoft.Xna.Framework.Point sectionPos);
```
#### Parameters
<a name='TinyLife_World_MapSection_MapSection(TinyLife_World_Map_Microsoft_Xna_Framework_Point)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map
  
<a name='TinyLife_World_MapSection_MapSection(TinyLife_World_Map_Microsoft_Xna_Framework_Point)_sectionPos'></a>
`sectionPos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The section coordinates
  
  
### Fields
<a name='TinyLife_World_MapSection_SectionPos'></a>
## MapSection.SectionPos Field
The position, in section coordinates, of this section on the map.  
```csharp
public readonly Point SectionPos;
```
#### Field Value
[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')
  
<a name='TinyLife_World_MapSection_Size'></a>
## MapSection.Size Field
The constant size of each map section.  
This value is set to 8.  
```csharp
public const int Size = 8;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
### Properties
<a name='TinyLife_World_MapSection_Pos'></a>
## MapSection.Pos Property
The position, in tile coordinates, of this section's top left corner.  
```csharp
public Microsoft.Xna.Framework.Point Pos { get; }
```
#### Property Value
[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')
  
### Methods
<a name='TinyLife_World_MapSection_RemoveOutdatedRooms()'></a>
## MapSection.RemoveOutdatedRooms() Method
Removes all outdated rooms on this map.  
This is called by [AddWall(Wall, bool)](Map#TinyLife_World_Map_AddWall(TinyLife_World_Wall_bool) 'TinyLife.World.Map.AddWall(TinyLife.World.Wall, bool)') and a few other methods.  
```csharp
public System.Collections.Generic.List<TinyLife.World.Room> RemoveOutdatedRooms();
```
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Room](Room 'TinyLife.World.Room')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
The rooms that were removed
  
<a name='TinyLife_World_MapSection_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## MapSection.Update(GameTime, TimeSpan, GameSpeed) Method
Updates this map section and all of the objects on it  
```csharp
public void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_World_MapSection_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_World_MapSection_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed in game
  
<a name='TinyLife_World_MapSection_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  
  
<a name='TinyLife_World_MapSection_Validate()'></a>
## MapSection.Validate() Method
This method is called when this object is loaded from disk.  
When called on a map section, each of its [MapObject](MapObject 'TinyLife.Objects.MapObject') instances is validated.  
```csharp
public void Validate();
```
  
