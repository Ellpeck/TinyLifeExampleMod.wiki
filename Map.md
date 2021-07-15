#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## Map Class
A map holds all of the data about a city, like its tiles, its objects and its roads.  
A map is split into [MapSection](MapSection 'TinyLife.World.MapSection') objects which allows faster retrieval of objects in an area.  
```csharp
public class Map : MLEM.Misc.GenericDataHolder
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Map  
### Constructors
<a name='TinyLife_World_Map_Map(string_Microsoft_Xna_Framework_Point)'></a>
## Map.Map(string, Point) Constructor
Creates a new map with the given name and size  
```csharp
public Map(string name, Microsoft.Xna.Framework.Point sizeInSections);
```
#### Parameters
<a name='TinyLife_World_Map_Map(string_Microsoft_Xna_Framework_Point)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of this map
  
<a name='TinyLife_World_Map_Map(string_Microsoft_Xna_Framework_Point)_sizeInSections'></a>
`sizeInSections` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The size, in sections, of this map
  
  
### Fields
<a name='TinyLife_World_Map_MailToSend'></a>
## Map.MailToSend Field
A list of all [Mail](Mail 'TinyLife.World.Mail') that needs to be sent by a mail carrier the next morning.  
To send mail, use [SendMail(Mail)](Map#TinyLife_World_Map_SendMail(TinyLife_World_Mail) 'TinyLife.World.Map.SendMail(TinyLife.World.Mail)').  
```csharp
public readonly List<Mail> MailToSend;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Mail](Mail 'TinyLife.World.Mail')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='TinyLife_World_Map_Name'></a>
## Map.Name Field
The name of this map  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_World_Map_RoadRadius'></a>
## Map.RoadRadius Field
This field holds the radius that roads are required to have (in road tiles) excluding the center dotted line tiles.  
It is set to 2.  
```csharp
public const int RoadRadius = 2;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
### Properties
<a name='TinyLife_World_Map_Size'></a>
## Map.Size Property
The size in tiles that this map has.  
This is always [SizeInSections](Map#TinyLife_World_Map_SizeInSections 'TinyLife.World.Map.SizeInSections') multiplied by [Size](MapSection#TinyLife_World_MapSection_Size 'TinyLife.World.MapSection.Size').  
```csharp
public Microsoft.Xna.Framework.Point Size { get; set; }
```
#### Property Value
[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')
  
<a name='TinyLife_World_Map_SizeInSections'></a>
## Map.SizeInSections Property
The size, in sections (not tiles) that this map has  
```csharp
public Microsoft.Xna.Framework.Point SizeInSections { get; set; }
```
#### Property Value
[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')
  
<a name='TinyLife_World_Map_StaticVersion'></a>
## Map.StaticVersion Property
The static version of this map.  
When a new save file is created, a static version of each map is loaded and used as the save file's basis.  
If the static version of the save file is newer, their save file is updated to the new static map version, which causes all non-lot objects to be copied to the saved map.  
```csharp
public int StaticVersion { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
### Methods
<a name='TinyLife_World_Map_~Map()'></a>
## Map.~Map() Method
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
```csharp
~Map();
```
  
<a name='TinyLife_World_Map_AddHousehold(TinyLife_World_Lot_TinyLife_Objects_Person__)'></a>
## Map.AddHousehold(Lot, Person[]) Method
Adds a new household to this map by calling the [Household](Household 'TinyLife.World.Household') constructor.  
```csharp
public TinyLife.World.Household AddHousehold(TinyLife.World.Lot lot, params TinyLife.Objects.Person[] people);
```
#### Parameters
<a name='TinyLife_World_Map_AddHousehold(TinyLife_World_Lot_TinyLife_Objects_Person__)_lot'></a>
`lot` [Lot](Lot 'TinyLife.World.Lot')  
The lot that the household should live on
  
<a name='TinyLife_World_Map_AddHousehold(TinyLife_World_Lot_TinyLife_Objects_Person__)_people'></a>
`people` [Person](Person 'TinyLife.Objects.Person')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The people to add to the household
  
#### Returns
[Household](Household 'TinyLife.World.Household')  
The newly created household
  
<a name='TinyLife_World_Map_AddLight(TinyLife_Objects_Light)'></a>
## Map.AddLight(Light) Method
Adds the given light to the world at its [Position](Light#TinyLife_Objects_Light_Position 'TinyLife.Objects.Light.Position')
```csharp
public void AddLight(TinyLife.Objects.Light light);
```
#### Parameters
<a name='TinyLife_World_Map_AddLight(TinyLife_Objects_Light)_light'></a>
`light` [Light](Light 'TinyLife.Objects.Light')  
The light to add
  
  
<a name='TinyLife_World_Map_AddLot(Microsoft_Xna_Framework_Rectangle)'></a>
## Map.AddLot(Rectangle) Method
Adds a new lot with the given area to this map's lots  
```csharp
public TinyLife.World.Lot AddLot(Microsoft.Xna.Framework.Rectangle area);
```
#### Parameters
<a name='TinyLife_World_Map_AddLot(Microsoft_Xna_Framework_Rectangle)_area'></a>
`area` [Microsoft.Xna.Framework.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle 'Microsoft.Xna.Framework.Rectangle')  
The area that the new lot should have
  
#### Returns
[Lot](Lot 'TinyLife.World.Lot')  
The newly created lot
  
<a name='TinyLife_World_Map_AddObject(TinyLife_Objects_MapObject)'></a>
## Map.AddObject(MapObject) Method
Adds the given object to this map.  
Note that, if the object's [Id](MapObject#TinyLife_Objects_MapObject_Id 'TinyLife.Objects.MapObject.Id') is already present on this map, this method will cause an exception.  
```csharp
public void AddObject(TinyLife.Objects.MapObject obj);
```
#### Parameters
<a name='TinyLife_World_Map_AddObject(TinyLife_Objects_MapObject)_obj'></a>
`obj` [MapObject](MapObject 'TinyLife.Objects.MapObject')  
The object to add to this map
  
  
<a name='TinyLife_World_Map_AddRoad(Microsoft_Xna_Framework_Point)'></a>
## Map.AddRoad(Point) Method
Adds a road to the map at the given position.  
This doesn't actually add the road tiles, but it notifies the pathfinder that there is a road center at this location.  
```csharp
public void AddRoad(Microsoft.Xna.Framework.Point pos);
```
#### Parameters
<a name='TinyLife_World_Map_AddRoad(Microsoft_Xna_Framework_Point)_pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to add a road to
  
  
<a name='TinyLife_World_Map_AddRoof(TinyLife_World_Roof)'></a>
## Map.AddRoof(Roof) Method
Adds the given roof to this map  
```csharp
public void AddRoof(TinyLife.World.Roof roof);
```
#### Parameters
<a name='TinyLife_World_Map_AddRoof(TinyLife_World_Roof)_roof'></a>
`roof` [Roof](Roof 'TinyLife.World.Roof')  
The roof to add
  
  
<a name='TinyLife_World_Map_AddWall(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)'></a>
## Map.AddWall(Point, Point) Method
Adds the given wall to the given position.  
```csharp
public bool AddWall(Microsoft.Xna.Framework.Point pos, Microsoft.Xna.Framework.Point secondPos);
```
#### Parameters
<a name='TinyLife_World_Map_AddWall(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position that the new wall should have
  
<a name='TinyLife_World_Map_AddWall(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_secondPos'></a>
`secondPos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The second position that the new wall should have
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the wall could be added
  
<a name='TinyLife_World_Map_AddWall(TinyLife_World_Wall_bool)'></a>
## Map.AddWall(Wall, bool) Method
Adds the given wall to the given position.  
Optionally, the [Room](Room 'TinyLife.World.Room') related to that wall is re-calculated.  
```csharp
public bool AddWall(TinyLife.World.Wall wall, bool initializeRooms=true);
```
#### Parameters
<a name='TinyLife_World_Map_AddWall(TinyLife_World_Wall_bool)_wall'></a>
`wall` [Wall](Wall 'TinyLife.World.Wall')  
The wall to add
  
<a name='TinyLife_World_Map_AddWall(TinyLife_World_Wall_bool)_initializeRooms'></a>
`initializeRooms` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether added rooms should have concrete and roofing added to them. Defaults to true.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the wall could be added successfully
  
<a name='TinyLife_World_Map_ApplyCameraRotation(Microsoft_Xna_Framework_Vector2_bool_System_Nullable_MLEM_Misc_Direction2_)'></a>
## Map.ApplyCameraRotation(Vector2, bool, Nullable&lt;Direction2&gt;) Method
Applies the game's current [CameraRotation](Options#TinyLife_Options_CameraRotation 'TinyLife.Options.CameraRotation') to the given position in world space  
```csharp
public Microsoft.Xna.Framework.Vector2 ApplyCameraRotation(Microsoft.Xna.Framework.Vector2 worldPos, bool borderOffset=false, System.Nullable<MLEM.Misc.Direction2> cameraRotation=null);
```
#### Parameters
<a name='TinyLife_World_Map_ApplyCameraRotation(Microsoft_Xna_Framework_Vector2_bool_System_Nullable_MLEM_Misc_Direction2_)_worldPos'></a>
`worldPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in world space
  
<a name='TinyLife_World_Map_ApplyCameraRotation(Microsoft_Xna_Framework_Vector2_bool_System_Nullable_MLEM_Misc_Direction2_)_borderOffset'></a>
`borderOffset` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether a border offset should be applied. This is useful for tiles and other objects that aren't centered in the middle of their tiles, but that use the top-left corner of a tile for positioning.
  
<a name='TinyLife_World_Map_ApplyCameraRotation(Microsoft_Xna_Framework_Vector2_bool_System_Nullable_MLEM_Misc_Direction2_)_cameraRotation'></a>
`cameraRotation` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
An optional override camera rotation which should be used in favor of [CameraRotation](Options#TinyLife_Options_CameraRotation 'TinyLife.Options.CameraRotation')
  
#### Returns
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position in world space, but with camera rotation appplied
  
<a name='TinyLife_World_Map_ApplyInverseCameraRotation(Microsoft_Xna_Framework_Vector2_System_Nullable_MLEM_Misc_Direction2_)'></a>
## Map.ApplyInverseCameraRotation(Vector2, Nullable&lt;Direction2&gt;) Method
Applies the game's current [CameraRotation](Options#TinyLife_Options_CameraRotation 'TinyLife.Options.CameraRotation') to the given position in world space in reverse, undoing the action done by [ApplyCameraRotation(Vector2, bool, Nullable&lt;Direction2&gt;)](Map#TinyLife_World_Map_ApplyCameraRotation(Microsoft_Xna_Framework_Vector2_bool_System_Nullable_MLEM_Misc_Direction2_) 'TinyLife.World.Map.ApplyCameraRotation(Microsoft.Xna.Framework.Vector2, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)')
```csharp
public Microsoft.Xna.Framework.Vector2 ApplyInverseCameraRotation(Microsoft.Xna.Framework.Vector2 worldPos, System.Nullable<MLEM.Misc.Direction2> cameraRotation=null);
```
#### Parameters
<a name='TinyLife_World_Map_ApplyInverseCameraRotation(Microsoft_Xna_Framework_Vector2_System_Nullable_MLEM_Misc_Direction2_)_worldPos'></a>
`worldPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in world space
  
<a name='TinyLife_World_Map_ApplyInverseCameraRotation(Microsoft_Xna_Framework_Vector2_System_Nullable_MLEM_Misc_Direction2_)_cameraRotation'></a>
`cameraRotation` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
An optional override camera rotation which should be used in favor of [CameraRotation](Options#TinyLife_Options_CameraRotation 'TinyLife.Options.CameraRotation')
  
#### Returns
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position in world space, but without camera rotation appplied
  
<a name='TinyLife_World_Map_CanWalkBetween(TinyLife_Objects_Person_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)'></a>
## Map.CanWalkBetween(Person, Point, Point) Method
Returns whether the given person can walk between the two given positions.  
Internally, this method only queries whether [GetPathCost(Person, Point, Point)](Map#TinyLife_World_Map_GetPathCost(TinyLife_Objects_Person_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point) 'TinyLife.World.Map.GetPathCost(TinyLife.Objects.Person, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point)') is lower than [MLEM.Pathfinding.AStar&lt;&gt;.InfiniteCost](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Pathfinding.AStar-1.InfiniteCost 'MLEM.Pathfinding.AStar`1.InfiniteCost').  
Note that, for this method to return a proper result, [nextPos](Map#TinyLife_World_Map_CanWalkBetween(TinyLife_Objects_Person_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_nextPos 'TinyLife.World.Map.CanWalkBetween(TinyLife.Objects.Person, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point).nextPos') has to be directly or diagonally adjacent to [currPos](Map#TinyLife_World_Map_CanWalkBetween(TinyLife_Objects_Person_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_currPos 'TinyLife.World.Map.CanWalkBetween(TinyLife.Objects.Person, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point).currPos').  
```csharp
public bool CanWalkBetween(TinyLife.Objects.Person person, Microsoft.Xna.Framework.Point currPos, Microsoft.Xna.Framework.Point nextPos);
```
#### Parameters
<a name='TinyLife_World_Map_CanWalkBetween(TinyLife_Objects_Person_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to get the path cost for
  
<a name='TinyLife_World_Map_CanWalkBetween(TinyLife_Objects_Person_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_currPos'></a>
`currPos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The current position
  
<a name='TinyLife_World_Map_CanWalkBetween(TinyLife_Objects_Person_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_nextPos'></a>
`nextPos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The next, neighboring position
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the two locations can be walked between
  
<a name='TinyLife_World_Map_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_bool_System_Nullable_MLEM_Misc_RectangleF_)'></a>
## Map.Draw(GameTime, SpriteBatch, bool, Nullable&lt;RectangleF&gt;) Method
Draws this map and all of its objects.  
Note that drawing in this manner uses multiple [Microsoft.Xna.Framework.Graphics.RenderTarget2D](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.RenderTarget2D 'Microsoft.Xna.Framework.Graphics.RenderTarget2D') objects, for things like the ground and the lightmaps.  
```csharp
public void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, bool selectionMode, System.Nullable<MLEM.Misc.RectangleF> visibleArea=null);
```
#### Parameters
<a name='TinyLife_World_Map_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_bool_System_Nullable_MLEM_Misc_RectangleF_)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_World_Map_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_bool_System_Nullable_MLEM_Misc_RectangleF_)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_World_Map_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_bool_System_Nullable_MLEM_Misc_RectangleF_)_selectionMode'></a>
`selectionMode` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether we're drawing in selection mode ("ShowSelectionEffect" cheat displays this mode)
  
<a name='TinyLife_World_Map_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_bool_System_Nullable_MLEM_Misc_RectangleF_)_visibleArea'></a>
`visibleArea` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The area that is visible to the camera. If this is null, [MLEM.Cameras.Camera.GetVisibleRectangle](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Cameras.Camera.GetVisibleRectangle 'MLEM.Cameras.Camera.GetVisibleRectangle') is used instead
  
  
<a name='TinyLife_World_Map_GetClosestEmptyTile(Microsoft_Xna_Framework_Vector2_int_bool_bool_bool)'></a>
## Map.GetClosestEmptyTile(Vector2, int, bool, bool, bool) Method
Returns the position of the closest tile that is empty.  
An empty tile is a tile that has no [MapObject](MapObject 'TinyLife.Objects.MapObject') instances on it.  
```csharp
public System.Nullable<Microsoft.Xna.Framework.Point> GetClosestEmptyTile(Microsoft.Xna.Framework.Vector2 pos, int radius=2, bool ignorePeople=true, bool hasToBeOnLot=false, bool sameRoom=false);
```
#### Parameters
<a name='TinyLife_World_Map_GetClosestEmptyTile(Microsoft_Xna_Framework_Vector2_int_bool_bool_bool)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to be close to
  
<a name='TinyLife_World_Map_GetClosestEmptyTile(Microsoft_Xna_Framework_Vector2_int_bool_bool_bool)_radius'></a>
`radius` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The radius to search for empty tiles in
  
<a name='TinyLife_World_Map_GetClosestEmptyTile(Microsoft_Xna_Framework_Vector2_int_bool_bool_bool)_ignorePeople'></a>
`ignorePeople` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not people should be ignored. If this is true, the returned empty tile might currently be occupied by a [Person](Person 'TinyLife.Objects.Person').
  
<a name='TinyLife_World_Map_GetClosestEmptyTile(Microsoft_Xna_Framework_Vector2_int_bool_bool_bool)_hasToBeOnLot'></a>
`hasToBeOnLot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the returned tile position has to be part of a [Lot](Lot 'TinyLife.World.Lot')
  
<a name='TinyLife_World_Map_GetClosestEmptyTile(Microsoft_Xna_Framework_Vector2_int_bool_bool_bool)_sameRoom'></a>
`sameRoom` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the returned tile position has to be in the same room as [pos](Map#TinyLife_World_Map_GetClosestEmptyTile(Microsoft_Xna_Framework_Vector2_int_bool_bool_bool)_pos 'TinyLife.World.Map.GetClosestEmptyTile(Microsoft.Xna.Framework.Vector2, int, bool, bool, bool).pos')
  
#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The closest empty tile, or null if there isn't one
  
<a name='TinyLife_World_Map_GetClosestExitRoad(Microsoft_Xna_Framework_Vector2)'></a>
## Map.GetClosestExitRoad(Vector2) Method
Returns the point of the road that is at the edge of the map and the [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') that the map border is in, and is also closest to the given position.  
Since every map is expected to have at least one exit road, no checking is done to ensure that one exists.  
```csharp
public (Microsoft.Xna.Framework.Point,MLEM.Misc.Direction2) GetClosestExitRoad(Microsoft.Xna.Framework.Vector2 position);
```
#### Parameters
<a name='TinyLife_World_Map_GetClosestExitRoad(Microsoft_Xna_Framework_Vector2)_position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
  
#### Returns
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
The closest exit road
  
<a name='TinyLife_World_Map_GetClosestRoad(Microsoft_Xna_Framework_Point_int)'></a>
## Map.GetClosestRoad(Point, int) Method
Returns the clost road marker to the given position, keeping the given radius in mind.  
```csharp
public System.Nullable<Microsoft.Xna.Framework.Point> GetClosestRoad(Microsoft.Xna.Framework.Point pos, int radius);
```
#### Parameters
<a name='TinyLife_World_Map_GetClosestRoad(Microsoft_Xna_Framework_Point_int)_pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to find the closest road to
  
<a name='TinyLife_World_Map_GetClosestRoad(Microsoft_Xna_Framework_Point_int)_radius'></a>
`radius` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The radius, in tiles, to search for roads in
  
#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The closest road point
  
<a name='TinyLife_World_Map_GetClosestSidewalk(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Vector2)'></a>
## Map.GetClosestSidewalk(Point, Vector2) Method
Returns the closest sidewalk position to the given road position.  
A sidewalk is a tile whose name starts with "Concrete" that is [RoadRadius](Map#TinyLife_World_Map_RoadRadius 'TinyLife.World.Map.RoadRadius')+1 tiles away from the road marker.  
Note that the road position must have [IsRoad(Point)](Map#TinyLife_World_Map_IsRoad(Microsoft_Xna_Framework_Point) 'TinyLife.World.Map.IsRoad(Microsoft.Xna.Framework.Point)') return true for it.  
```csharp
public System.Nullable<Microsoft.Xna.Framework.Point> GetClosestSidewalk(Microsoft.Xna.Framework.Point road, Microsoft.Xna.Framework.Vector2 pos);
```
#### Parameters
<a name='TinyLife_World_Map_GetClosestSidewalk(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Vector2)_road'></a>
`road` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The road marker
  
<a name='TinyLife_World_Map_GetClosestSidewalk(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Vector2)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to which the distance should be shortest
  
#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The closest sidewalk position
  
<a name='TinyLife_World_Map_GetDeadPerson(System_Guid)'></a>
## Map.GetDeadPerson(Guid) Method
Returns a dead [Person](Person 'TinyLife.Objects.Person') with the given [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid') id  
```csharp
public TinyLife.Objects.Person GetDeadPerson(System.Guid id);
```
#### Parameters
<a name='TinyLife_World_Map_GetDeadPerson(System_Guid)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The id to get a dead person by
  
#### Returns
[Person](Person 'TinyLife.Objects.Person')  
The dead person instance, or null if there is none
  
<a name='TinyLife_World_Map_GetDepth(Microsoft_Xna_Framework_Vector2_float_bool_bool_bool)'></a>
## Map.GetDepth(Vector2, float, bool, bool, bool) Method
Gets the depth that should be used for drawing a [Wall](Wall 'TinyLife.World.Wall') or [Tile](Tile 'TinyLife.World.Tile') at the given position  
```csharp
public float GetDepth(Microsoft.Xna.Framework.Vector2 worldPos, float offset=0f, bool center=true, bool borderOffset=false, bool applyCameraRotation=true);
```
#### Parameters
<a name='TinyLife_World_Map_GetDepth(Microsoft_Xna_Framework_Vector2_float_bool_bool_bool)_worldPos'></a>
`worldPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to get depth for, in tile coordinates
  
<a name='TinyLife_World_Map_GetDepth(Microsoft_Xna_Framework_Vector2_float_bool_bool_bool)_offset'></a>
`offset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
An offset added to the depth value
  
<a name='TinyLife_World_Map_GetDepth(Microsoft_Xna_Framework_Vector2_float_bool_bool_bool)_center'></a>
`center` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the position should be centered on the x axis
  
<a name='TinyLife_World_Map_GetDepth(Microsoft_Xna_Framework_Vector2_float_bool_bool_bool)_borderOffset'></a>
`borderOffset` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the map border offset should be applied to the camera rotation using [ApplyCameraRotation(Vector2, bool, Nullable&lt;Direction2&gt;)](Map#TinyLife_World_Map_ApplyCameraRotation(Microsoft_Xna_Framework_Vector2_bool_System_Nullable_MLEM_Misc_Direction2_) 'TinyLife.World.Map.ApplyCameraRotation(Microsoft.Xna.Framework.Vector2, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)'). This value only has an effect if [applyCameraRotation](Map#TinyLife_World_Map_GetDepth(Microsoft_Xna_Framework_Vector2_float_bool_bool_bool)_applyCameraRotation 'TinyLife.World.Map.GetDepth(Microsoft.Xna.Framework.Vector2, float, bool, bool, bool).applyCameraRotation') is true
  
<a name='TinyLife_World_Map_GetDepth(Microsoft_Xna_Framework_Vector2_float_bool_bool_bool)_applyCameraRotation'></a>
`applyCameraRotation` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the game's current [CameraRotation](Options#TinyLife_Options_CameraRotation 'TinyLife.Options.CameraRotation') should be applied using [ApplyCameraRotation(Vector2, bool, Nullable&lt;Direction2&gt;)](Map#TinyLife_World_Map_ApplyCameraRotation(Microsoft_Xna_Framework_Vector2_bool_System_Nullable_MLEM_Misc_Direction2_) 'TinyLife.World.Map.ApplyCameraRotation(Microsoft.Xna.Framework.Vector2, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)')
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The depth to pass to the draw call
  
<a name='TinyLife_World_Map_GetExitRoads()'></a>
## Map.GetExitRoads() Method
Returns the positions of all of the roads that are at the borders of this map and the [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') that the map border is in  
```csharp
public System.Collections.Generic.IEnumerable<(Microsoft.Xna.Framework.Point,MLEM.Misc.Direction2)> GetExitRoads();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
All of the exit roads out of this map
  
<a name='TinyLife_World_Map_GetHousehold(TinyLife_Objects_Person)'></a>
## Map.GetHousehold(Person) Method
Returns the household that the given [Person](Person 'TinyLife.Objects.Person') lives in  
```csharp
public TinyLife.World.Household GetHousehold(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_World_Map_GetHousehold(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to query
  
#### Returns
[Household](Household 'TinyLife.World.Household')  
The person's household, or null if there is none
  
<a name='TinyLife_World_Map_GetHousehold(TinyLife_World_Lot)'></a>
## Map.GetHousehold(Lot) Method
Returns the household that lives on the given [Lot](Lot 'TinyLife.World.Lot')
```csharp
public TinyLife.World.Household GetHousehold(TinyLife.World.Lot lot);
```
#### Parameters
<a name='TinyLife_World_Map_GetHousehold(TinyLife_World_Lot)_lot'></a>
`lot` [Lot](Lot 'TinyLife.World.Lot')  
The lot to query
  
#### Returns
[Household](Household 'TinyLife.World.Household')  
The household that lives on the lot, or null if none lives there
  
<a name='TinyLife_World_Map_GetHouseholds()'></a>
## Map.GetHouseholds() Method
Returns a set of all of the [Household](Household 'TinyLife.World.Household') instances that live on this map  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.World.Household> GetHouseholds();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Household](Household 'TinyLife.World.Household')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
This map's households
  
<a name='TinyLife_World_Map_GetLot(Microsoft_Xna_Framework_Point)'></a>
## Map.GetLot(Point) Method
Returns the lot that is present at the given position.  
The lot returned will always have its [Area](Lot#TinyLife_World_Lot_Area 'TinyLife.World.Lot.Area') contain the passed position.  
```csharp
public TinyLife.World.Lot GetLot(Microsoft.Xna.Framework.Point pos);
```
#### Parameters
<a name='TinyLife_World_Map_GetLot(Microsoft_Xna_Framework_Point)_pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to query
  
#### Returns
[Lot](Lot 'TinyLife.World.Lot')  
The lot at that position, or null if there is none
  
<a name='TinyLife_World_Map_GetLot(System_Guid)'></a>
## Map.GetLot(Guid) Method
Returns the lot with the given id on this map.  
The returned lot's [Id](Lot#TinyLife_World_Lot_Id 'TinyLife.World.Lot.Id') will equal the given id.  
```csharp
public TinyLife.World.Lot GetLot(System.Guid id);
```
#### Parameters
<a name='TinyLife_World_Map_GetLot(System_Guid)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The id that the lot should have
  
#### Returns
[Lot](Lot 'TinyLife.World.Lot')  
The lot with the given id
  
<a name='TinyLife_World_Map_GetLots()'></a>
## Map.GetLots() Method
Returns a set of all of the [Lot](Lot 'TinyLife.World.Lot') objects on this map  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.World.Lot> GetLots();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Lot](Lot 'TinyLife.World.Lot')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
This map's lots
  
<a name='TinyLife_World_Map_GetObject_T_(System_Guid)'></a>
## Map.GetObject&lt;T&gt;(Guid) Method
Returns the object with the given id of the given type.  
If there is no object with that id, or its type does not match, null is returned.  
```csharp
public T GetObject<T>(System.Guid id)
    where T : TinyLife.Objects.MapObject;
```
#### Type parameters
<a name='TinyLife_World_Map_GetObject_T_(System_Guid)_T'></a>
`T`  
The type that the object is expected to have
  
#### Parameters
<a name='TinyLife_World_Map_GetObject_T_(System_Guid)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The id that the returned object should have
  
#### Returns
[T](Map#TinyLife_World_Map_GetObject_T_(System_Guid)_T 'TinyLife.World.Map.GetObject&lt;T&gt;(System.Guid).T')  
The object, or null if there is no matching one
  
<a name='TinyLife_World_Map_GetObjects_T_(MLEM_Misc_RectangleF)'></a>
## Map.GetObjects&lt;T&gt;(RectangleF) Method
Returns a set of objects that are present in the given area.  
```csharp
public System.Collections.Generic.IEnumerable<T> GetObjects<T>(MLEM.Misc.RectangleF area)
    where T : TinyLife.Objects.MapObject;
```
#### Type parameters
<a name='TinyLife_World_Map_GetObjects_T_(MLEM_Misc_RectangleF)_T'></a>
`T`  
The type that the objects need to have
  
#### Parameters
<a name='TinyLife_World_Map_GetObjects_T_(MLEM_Misc_RectangleF)_area'></a>
`area` [MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF')  
The area, in tile coordinates
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](Map#TinyLife_World_Map_GetObjects_T_(MLEM_Misc_RectangleF)_T 'TinyLife.World.Map.GetObjects&lt;T&gt;(MLEM.Misc.RectangleF).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of objects that match the criteria
  
<a name='TinyLife_World_Map_GetPathCost(TinyLife_Objects_Person_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)'></a>
## Map.GetPathCost(Person, Point, Point) Method
Returns the cost to pathfind from the given current position to the given next position.  
Note that, for this method to return a proper result, [nextPos](Map#TinyLife_World_Map_GetPathCost(TinyLife_Objects_Person_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_nextPos 'TinyLife.World.Map.GetPathCost(TinyLife.Objects.Person, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point).nextPos') has to be directly or diagonally adjacent to [currPos](Map#TinyLife_World_Map_GetPathCost(TinyLife_Objects_Person_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_currPos 'TinyLife.World.Map.GetPathCost(TinyLife.Objects.Person, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point).currPos').  
```csharp
public float GetPathCost(TinyLife.Objects.Person person, Microsoft.Xna.Framework.Point currPos, Microsoft.Xna.Framework.Point nextPos);
```
#### Parameters
<a name='TinyLife_World_Map_GetPathCost(TinyLife_Objects_Person_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to get the path cost for
  
<a name='TinyLife_World_Map_GetPathCost(TinyLife_Objects_Person_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_currPos'></a>
`currPos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The current position
  
<a name='TinyLife_World_Map_GetPathCost(TinyLife_Objects_Person_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_nextPos'></a>
`nextPos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The next, neighboring position
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The cost to path to this location
  
<a name='TinyLife_World_Map_GetPeople()'></a>
## Map.GetPeople() Method
Returns all of the [Person](Person 'TinyLife.Objects.Person') objects that are on this map  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.Objects.Person> GetPeople();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Person](Person 'TinyLife.Objects.Person')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
This map's people
  
<a name='TinyLife_World_Map_GetRandomTile(System_Random_Microsoft_Xna_Framework_Vector2_int_System_Predicate_Microsoft_Xna_Framework_Point_)'></a>
## Map.GetRandomTile(Random, Vector2, int, Predicate&lt;Point&gt;) Method
Returns a random tile in the given radius that matches the given predicate.  
If no tile is found, an empty [System.Nullable&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1') is returned.  
```csharp
public System.Nullable<Microsoft.Xna.Framework.Point> GetRandomTile(System.Random random, Microsoft.Xna.Framework.Vector2 pos, int radius=32, System.Predicate<Microsoft.Xna.Framework.Point> valid=null);
```
#### Parameters
<a name='TinyLife_World_Map_GetRandomTile(System_Random_Microsoft_Xna_Framework_Vector2_int_System_Predicate_Microsoft_Xna_Framework_Point_)_random'></a>
`random` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
The random to use
  
<a name='TinyLife_World_Map_GetRandomTile(System_Random_Microsoft_Xna_Framework_Vector2_int_System_Predicate_Microsoft_Xna_Framework_Point_)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the radius should be centered on
  
<a name='TinyLife_World_Map_GetRandomTile(System_Random_Microsoft_Xna_Framework_Vector2_int_System_Predicate_Microsoft_Xna_Framework_Point_)_radius'></a>
`radius` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The radius
  
<a name='TinyLife_World_Map_GetRandomTile(System_Random_Microsoft_Xna_Framework_Vector2_int_System_Predicate_Microsoft_Xna_Framework_Point_)_valid'></a>
`valid` [System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')  
A predicate that determines whether tile should be included
  
#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
A random tile that matches the given conditions
  
<a name='TinyLife_World_Map_GetRoads()'></a>
## Map.GetRoads() Method
Returns a set of all of the road markers on this map  
```csharp
public System.Collections.Generic.IEnumerable<Microsoft.Xna.Framework.Point> GetRoads();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of all road markers on this map
  
<a name='TinyLife_World_Map_GetRoof(Microsoft_Xna_Framework_Point)'></a>
## Map.GetRoof(Point) Method
Gets a [Roof](Roof 'TinyLife.World.Roof') whose area contains the given position  
```csharp
public TinyLife.World.Roof GetRoof(Microsoft.Xna.Framework.Point pos);
```
#### Parameters
<a name='TinyLife_World_Map_GetRoof(Microsoft_Xna_Framework_Point)_pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to find a roof at
  
#### Returns
[Roof](Roof 'TinyLife.World.Roof')  
The roof at that position, or null if there is none
  
<a name='TinyLife_World_Map_GetRoom(Microsoft_Xna_Framework_Point)'></a>
## Map.GetRoom(Point) Method
Returns the room that the given position is contained in  
```csharp
public TinyLife.World.Room GetRoom(Microsoft.Xna.Framework.Point pos);
```
#### Parameters
<a name='TinyLife_World_Map_GetRoom(Microsoft_Xna_Framework_Point)_pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to query
  
#### Returns
[Room](Room 'TinyLife.World.Room')  
The room at that location, or null if there is none
  
<a name='TinyLife_World_Map_GetSection(Microsoft_Xna_Framework_Point)'></a>
## Map.GetSection(Point) Method
Returns the [MapSection](MapSection 'TinyLife.World.MapSection') at the given tile position  
```csharp
public TinyLife.World.MapSection GetSection(Microsoft.Xna.Framework.Point pos);
```
#### Parameters
<a name='TinyLife_World_Map_GetSection(Microsoft_Xna_Framework_Point)_pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The tile position
  
#### Returns
[MapSection](MapSection 'TinyLife.World.MapSection')  
The section at that position
  
<a name='TinyLife_World_Map_GetSections(Microsoft_Xna_Framework_Point_int)'></a>
## Map.GetSections(Point, int) Method
Returns a set of sections that are contained in (or intersect with) the given area  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.World.MapSection> GetSections(Microsoft.Xna.Framework.Point point, int radiusIncrease);
```
#### Parameters
<a name='TinyLife_World_Map_GetSections(Microsoft_Xna_Framework_Point_int)_point'></a>
`point` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to find the section for, in tile coordinates
  
<a name='TinyLife_World_Map_GetSections(Microsoft_Xna_Framework_Point_int)_radiusIncrease'></a>
`radiusIncrease` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The radius, in sections, that the search area should be extended by
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[MapSection](MapSection 'TinyLife.World.MapSection')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of sections covered by this area
  
<a name='TinyLife_World_Map_GetSections(MLEM_Misc_RectangleF_int)'></a>
## Map.GetSections(RectangleF, int) Method
Returns a set of sections that are contained in (or intersect with) the given area  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.World.MapSection> GetSections(MLEM.Misc.RectangleF area, int radiusIncrease);
```
#### Parameters
<a name='TinyLife_World_Map_GetSections(MLEM_Misc_RectangleF_int)_area'></a>
`area` [MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF')  
The area to find sections in, in tile coordinates
  
<a name='TinyLife_World_Map_GetSections(MLEM_Misc_RectangleF_int)_radiusIncrease'></a>
`radiusIncrease` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The radius, in sections, that the search area should be extended by
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[MapSection](MapSection 'TinyLife.World.MapSection')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of sections covered by this area
  
<a name='TinyLife_World_Map_GetTile(Microsoft_Xna_Framework_Point)'></a>
## Map.GetTile(Point) Method
Returns the tile at the given position on this map  
```csharp
public TinyLife.World.Tile GetTile(Microsoft.Xna.Framework.Point pos);
```
#### Parameters
<a name='TinyLife_World_Map_GetTile(Microsoft_Xna_Framework_Point)_pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to query
  
#### Returns
[Tile](Tile 'TinyLife.World.Tile')  
The tile at that position
  
<a name='TinyLife_World_Map_GetWallBetween(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)'></a>
## Map.GetWallBetween(Point, Point) Method
Returns the wall between the [pos](Map#TinyLife_World_Map_GetWallBetween(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_pos 'TinyLife.World.Map.GetWallBetween(Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point).pos') and [secondPos](Map#TinyLife_World_Map_GetWallBetween(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_secondPos 'TinyLife.World.Map.GetWallBetween(Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point).secondPos').  
A wall is between two positions if its [Positions](Wall#TinyLife_World_Wall_Positions 'TinyLife.World.Wall.Positions') are exactly those two positions, ignoring their order.  
```csharp
public TinyLife.World.Wall GetWallBetween(Microsoft.Xna.Framework.Point pos, Microsoft.Xna.Framework.Point secondPos);
```
#### Parameters
<a name='TinyLife_World_Map_GetWallBetween(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The first position
  
<a name='TinyLife_World_Map_GetWallBetween(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point)_secondPos'></a>
`secondPos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The second position
  
#### Returns
[Wall](Wall 'TinyLife.World.Wall')  
The wall between the two positions, or null if there is none
  
<a name='TinyLife_World_Map_GetWalls(MLEM_Misc_RectangleF)'></a>
## Map.GetWalls(RectangleF) Method
Returns a set of walls in the given area.  
All [Wall](Wall 'TinyLife.World.Wall') objects for which at least one [Positions](Wall#TinyLife_World_Wall_Positions 'TinyLife.World.Wall.Positions') entry is contained in the area are returned.  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.World.Wall> GetWalls(MLEM.Misc.RectangleF area);
```
#### Parameters
<a name='TinyLife_World_Map_GetWalls(MLEM_Misc_RectangleF)_area'></a>
`area` [MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF')  
The area to query for walls
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Wall](Wall 'TinyLife.World.Wall')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of walls in the area
  
<a name='TinyLife_World_Map_IsCloseEnoughToPlaySound(Microsoft_Xna_Framework_Vector2)'></a>
## Map.IsCloseEnoughToPlaySound(Vector2) Method
Calculates and returns whether the passed in-world position is close enough to the camera for a sound to be played there.  
This method is used automatically by [PlaySound(SoundEffect, Vector2, float, float, bool, bool)](Map#TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Vector2_float_float_bool_bool) 'TinyLife.World.Map.PlaySound(Microsoft.Xna.Framework.Audio.SoundEffect, Microsoft.Xna.Framework.Vector2, float, float, bool, bool)') and its overloads.  
```csharp
public static bool IsCloseEnoughToPlaySound(Microsoft.Xna.Framework.Vector2 worldPos);
```
#### Parameters
<a name='TinyLife_World_Map_IsCloseEnoughToPlaySound(Microsoft_Xna_Framework_Vector2)_worldPos'></a>
`worldPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The in-world position that the sound should be played in
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the position is close enough to the camera to play a sound there
  
<a name='TinyLife_World_Map_IsFreeSpot(Microsoft_Xna_Framework_Point)'></a>
## Map.IsFreeSpot(Point) Method
Returns whether or not the given position on the given map is free for a [Person](Person 'TinyLife.Objects.Person') to stand in  
```csharp
public bool IsFreeSpot(Microsoft.Xna.Framework.Point pos);
```
#### Parameters
<a name='TinyLife_World_Map_IsFreeSpot(Microsoft_Xna_Framework_Point)_pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to query
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this position is free to stand on
  
<a name='TinyLife_World_Map_IsInBounds(Microsoft_Xna_Framework_Point)'></a>
## Map.IsInBounds(Point) Method
Returns whether the given position is in bounds of this map's [Size](Map#TinyLife_World_Map_Size 'TinyLife.World.Map.Size')
```csharp
public bool IsInBounds(Microsoft.Xna.Framework.Point pos);
```
#### Parameters
<a name='TinyLife_World_Map_IsInBounds(Microsoft_Xna_Framework_Point)_pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to query
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the position is in bounds, false otherwise
  
<a name='TinyLife_World_Map_IsInSectionBounds(Microsoft_Xna_Framework_Point)'></a>
## Map.IsInSectionBounds(Point) Method
Returns whether the given section position is in bounds of this map's [SizeInSections](Map#TinyLife_World_Map_SizeInSections 'TinyLife.World.Map.SizeInSections').  
```csharp
public bool IsInSectionBounds(Microsoft.Xna.Framework.Point section);
```
#### Parameters
<a name='TinyLife_World_Map_IsInSectionBounds(Microsoft_Xna_Framework_Point)_section'></a>
`section` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The section position to query
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the position is in bounds, false otherwise
  
<a name='TinyLife_World_Map_IsRoad(Microsoft_Xna_Framework_Point)'></a>
## Map.IsRoad(Point) Method
Returns whether the given position contains a road.  
This doesn't query road tiles, but it queries for road markers added by [AddRoad(Point)](Map#TinyLife_World_Map_AddRoad(Microsoft_Xna_Framework_Point) 'TinyLife.World.Map.AddRoad(Microsoft.Xna.Framework.Point)').  
```csharp
public bool IsRoad(Microsoft.Xna.Framework.Point pos);
```
#### Parameters
<a name='TinyLife_World_Map_IsRoad(Microsoft_Xna_Framework_Point)_pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='TinyLife_World_Map_LoadStaticMap(string)'></a>
## Map.LoadStaticMap(string) Method
Loads a static map with the given name from the game's content directory.  
Note that the map is not validated ([Validate(Action&lt;string&gt;)](Map#TinyLife_World_Map_Validate(System_Action_string_) 'TinyLife.World.Map.Validate(System.Action&lt;string&gt;)')).  
```csharp
public static TinyLife.World.Map LoadStaticMap(string name);
```
#### Parameters
<a name='TinyLife_World_Map_LoadStaticMap(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the static map
  
#### Returns
[Map](Map 'TinyLife.World.Map')  
The static map that was loaded
  
<a name='TinyLife_World_Map_MarkDirtyForPathfinding(Microsoft_Xna_Framework_Point)'></a>
## Map.MarkDirtyForPathfinding(Point) Method
Marks the given position dirty for pathfinding purposes.  
When a path is found again close to this position, its cost ([GetPathCost(Person, Point, Point)](Map#TinyLife_World_Map_GetPathCost(TinyLife_Objects_Person_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Point) 'TinyLife.World.Map.GetPathCost(TinyLife.Objects.Person, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point)')) will be re-calculated.  
This method is called by [Furniture](Furniture 'TinyLife.Objects.Furniture') when it is placed for removed.  
```csharp
public void MarkDirtyForPathfinding(Microsoft.Xna.Framework.Point pos);
```
#### Parameters
<a name='TinyLife_World_Map_MarkDirtyForPathfinding(Microsoft_Xna_Framework_Point)_pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to mark dirty
  
  
<a name='TinyLife_World_Map_MoveEverything(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Rectangle_bool)'></a>
## Map.MoveEverything(Point, Rectangle, bool) Method
Moves all of the objects, walls, tiles and roofs in the given [area](Map#TinyLife_World_Map_MoveEverything(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Rectangle_bool)_area 'TinyLife.World.Map.MoveEverything(Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Rectangle, bool).area') in the world, optionally moving the lots as well  
```csharp
public void MoveEverything(Microsoft.Xna.Framework.Point offset, Microsoft.Xna.Framework.Rectangle area, bool moveLots);
```
#### Parameters
<a name='TinyLife_World_Map_MoveEverything(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Rectangle_bool)_offset'></a>
`offset` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The offset to move things by
  
<a name='TinyLife_World_Map_MoveEverything(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Rectangle_bool)_area'></a>
`area` [Microsoft.Xna.Framework.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle 'Microsoft.Xna.Framework.Rectangle')  
The area to move
  
<a name='TinyLife_World_Map_MoveEverything(Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Rectangle_bool)_moveLots'></a>
`moveLots` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether lots should be moved as well. The content of lots will be moved regardless of this parameter
  
  
<a name='TinyLife_World_Map_OnCameraRotationChanged(MLEM_Misc_Direction2_MLEM_Misc_Direction2)'></a>
## Map.OnCameraRotationChanged(Direction2, Direction2) Method
A method that is called when [CameraRotation](Options#TinyLife_Options_CameraRotation 'TinyLife.Options.CameraRotation') is changed.  
When changing camera rotation manually, this method should be called along with the change.  
```csharp
public void OnCameraRotationChanged(MLEM.Misc.Direction2 oldRotation, MLEM.Misc.Direction2 newRotation);
```
#### Parameters
<a name='TinyLife_World_Map_OnCameraRotationChanged(MLEM_Misc_Direction2_MLEM_Misc_Direction2)_oldRotation'></a>
`oldRotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
  
<a name='TinyLife_World_Map_OnCameraRotationChanged(MLEM_Misc_Direction2_MLEM_Misc_Direction2)_newRotation'></a>
`newRotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
  
  
<a name='TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Audio_AudioEmitter_float_float_bool_bool)'></a>
## Map.PlaySound(SoundEffect, AudioEmitter, float, float, bool, bool) Method
Plays a sound at the given location (in world space) with the given [Microsoft.Xna.Framework.Audio.AudioEmitter](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.AudioEmitter 'Microsoft.Xna.Framework.Audio.AudioEmitter'), whose [Microsoft.Xna.Framework.Audio.AudioEmitter.Position](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.AudioEmitter.Position 'Microsoft.Xna.Framework.Audio.AudioEmitter.Position') can be updated by the caller using [ToSoundPos(Vector2)](Extensions#TinyLife_Utilities_Extensions_ToSoundPos(Microsoft_Xna_Framework_Vector2) 'TinyLife.Utilities.Extensions.ToSoundPos(Microsoft.Xna.Framework.Vector2)').  
If the sound should move in a static locatdion, use [PlaySound(SoundEffect, Vector2, float, float, bool, bool)](Map#TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Vector2_float_float_bool_bool) 'TinyLife.World.Map.PlaySound(Microsoft.Xna.Framework.Audio.SoundEffect, Microsoft.Xna.Framework.Vector2, float, float, bool, bool)') instead.  
Note that the returned [Microsoft.Xna.Framework.Audio.SoundEffectInstance](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.SoundEffectInstance 'Microsoft.Xna.Framework.Audio.SoundEffectInstance') does not need to be disposed when it is finished playing.  
```csharp
public Microsoft.Xna.Framework.Audio.SoundEffectInstance PlaySound(Microsoft.Xna.Framework.Audio.SoundEffect sound, Microsoft.Xna.Framework.Audio.AudioEmitter emitter, float volume=1f, float pitch=0f, bool loop=false, bool applyWorldSoundVolume=true);
```
#### Parameters
<a name='TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Audio_AudioEmitter_float_float_bool_bool)_sound'></a>
`sound` [Microsoft.Xna.Framework.Audio.SoundEffect](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.SoundEffect 'Microsoft.Xna.Framework.Audio.SoundEffect')  
The sound effect to play
  
<a name='TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Audio_AudioEmitter_float_float_bool_bool)_emitter'></a>
`emitter` [Microsoft.Xna.Framework.Audio.AudioEmitter](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.AudioEmitter 'Microsoft.Xna.Framework.Audio.AudioEmitter')  
The audio emitter, whose [Microsoft.Xna.Framework.Audio.AudioEmitter.Position](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.AudioEmitter.Position 'Microsoft.Xna.Framework.Audio.AudioEmitter.Position') should be set in screen space
  
<a name='TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Audio_AudioEmitter_float_float_bool_bool)_volume'></a>
`volume` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The sound's volume, between 0 and 1 (default)
  
<a name='TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Audio_AudioEmitter_float_float_bool_bool)_pitch'></a>
`pitch` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The sound's pitch, between -1, 0 (default) and 1
  
<a name='TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Audio_AudioEmitter_float_float_bool_bool)_loop'></a>
`loop` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the sound should loop
  
<a name='TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Audio_AudioEmitter_float_float_bool_bool)_applyWorldSoundVolume'></a>
`applyWorldSoundVolume` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the [WorldSoundVolume](Options#TinyLife_Options_WorldSoundVolume 'TinyLife.Options.WorldSoundVolume') should be applied to the passed [volume](Map#TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Audio_AudioEmitter_float_float_bool_bool)_volume 'TinyLife.World.Map.PlaySound(Microsoft.Xna.Framework.Audio.SoundEffect, Microsoft.Xna.Framework.Audio.AudioEmitter, float, float, bool, bool).volume')
  
#### Returns
[Microsoft.Xna.Framework.Audio.SoundEffectInstance](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.SoundEffectInstance 'Microsoft.Xna.Framework.Audio.SoundEffectInstance')  
The sound effect instance that is responsible for playing this sound, which can be stopped or paused
  
<a name='TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Vector2_float_float_bool_bool)'></a>
## Map.PlaySound(SoundEffect, Vector2, float, float, bool, bool) Method
Plays a sound at the given location (in world space) statically.  
If the sound should move while being played, use [PlaySound(SoundEffect, AudioEmitter, float, float, bool, bool)](Map#TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Audio_AudioEmitter_float_float_bool_bool) 'TinyLife.World.Map.PlaySound(Microsoft.Xna.Framework.Audio.SoundEffect, Microsoft.Xna.Framework.Audio.AudioEmitter, float, float, bool, bool)') instead.  
Note that the returned [Microsoft.Xna.Framework.Audio.SoundEffectInstance](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.SoundEffectInstance 'Microsoft.Xna.Framework.Audio.SoundEffectInstance') does not need to be disposed when it is finished playing.  
```csharp
public Microsoft.Xna.Framework.Audio.SoundEffectInstance PlaySound(Microsoft.Xna.Framework.Audio.SoundEffect sound, Microsoft.Xna.Framework.Vector2 pos, float volume=1f, float pitch=0f, bool loop=false, bool applyWorldSoundVolume=true);
```
#### Parameters
<a name='TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Vector2_float_float_bool_bool)_sound'></a>
`sound` [Microsoft.Xna.Framework.Audio.SoundEffect](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.SoundEffect 'Microsoft.Xna.Framework.Audio.SoundEffect')  
The sound effect to play
  
<a name='TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Vector2_float_float_bool_bool)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in world space, to play the sound at
  
<a name='TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Vector2_float_float_bool_bool)_volume'></a>
`volume` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The sound's volume, between 0 and 1 (default)
  
<a name='TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Vector2_float_float_bool_bool)_pitch'></a>
`pitch` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The sound's pitch, between -1, 0 (default) and 1
  
<a name='TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Vector2_float_float_bool_bool)_loop'></a>
`loop` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the sound should loop
  
<a name='TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Vector2_float_float_bool_bool)_applyWorldSoundVolume'></a>
`applyWorldSoundVolume` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the [WorldSoundVolume](Options#TinyLife_Options_WorldSoundVolume 'TinyLife.Options.WorldSoundVolume') should be applied to the passed [volume](Map#TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Vector2_float_float_bool_bool)_volume 'TinyLife.World.Map.PlaySound(Microsoft.Xna.Framework.Audio.SoundEffect, Microsoft.Xna.Framework.Vector2, float, float, bool, bool).volume')
  
#### Returns
[Microsoft.Xna.Framework.Audio.SoundEffectInstance](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.SoundEffectInstance 'Microsoft.Xna.Framework.Audio.SoundEffectInstance')  
The sound effect instance that is responsible for playing this sound, which can be stopped or paused
  
<a name='TinyLife_World_Map_RemoveHousehold(TinyLife_World_Household)'></a>
## Map.RemoveHousehold(Household) Method
Removes the given household from this map  
```csharp
public void RemoveHousehold(TinyLife.World.Household household);
```
#### Parameters
<a name='TinyLife_World_Map_RemoveHousehold(TinyLife_World_Household)_household'></a>
`household` [Household](Household 'TinyLife.World.Household')  
The household to remove
  
  
<a name='TinyLife_World_Map_RemoveLight(TinyLife_Objects_Light)'></a>
## Map.RemoveLight(Light) Method
Removes the given light from the world  
```csharp
public void RemoveLight(TinyLife.Objects.Light light);
```
#### Parameters
<a name='TinyLife_World_Map_RemoveLight(TinyLife_Objects_Light)_light'></a>
`light` [Light](Light 'TinyLife.Objects.Light')  
The light to remove
  
  
<a name='TinyLife_World_Map_RemoveLot(TinyLife_World_Lot)'></a>
## Map.RemoveLot(Lot) Method
Removes the given lot from this map's lots  
```csharp
public void RemoveLot(TinyLife.World.Lot lot);
```
#### Parameters
<a name='TinyLife_World_Map_RemoveLot(TinyLife_World_Lot)_lot'></a>
`lot` [Lot](Lot 'TinyLife.World.Lot')  
The lot to remove
  
  
<a name='TinyLife_World_Map_RemoveObject(TinyLife_Objects_MapObject)'></a>
## Map.RemoveObject(MapObject) Method
Removes the given object from this map and its underlying [MapSection](MapSection 'TinyLife.World.MapSection').  
This also calls [OnRemoved()](MapObject#TinyLife_Objects_MapObject_OnRemoved() 'TinyLife.Objects.MapObject.OnRemoved()').  
```csharp
public void RemoveObject(TinyLife.Objects.MapObject obj);
```
#### Parameters
<a name='TinyLife_World_Map_RemoveObject(TinyLife_Objects_MapObject)_obj'></a>
`obj` [MapObject](MapObject 'TinyLife.Objects.MapObject')  
The object to remove
  
  
<a name='TinyLife_World_Map_RemoveRoof(TinyLife_World_Roof)'></a>
## Map.RemoveRoof(Roof) Method
Removes the given [Roof](Roof 'TinyLife.World.Roof') from this map  
```csharp
public void RemoveRoof(TinyLife.World.Roof roof);
```
#### Parameters
<a name='TinyLife_World_Map_RemoveRoof(TinyLife_World_Roof)_roof'></a>
`roof` [Roof](Roof 'TinyLife.World.Roof')  
The roof to remove
  
  
<a name='TinyLife_World_Map_RemoveWall(TinyLife_World_Wall_bool)'></a>
## Map.RemoveWall(Wall, bool) Method
Removes the given wall from the map  
```csharp
public bool RemoveWall(TinyLife.World.Wall wall, bool initializeRooms=true);
```
#### Parameters
<a name='TinyLife_World_Map_RemoveWall(TinyLife_World_Wall_bool)_wall'></a>
`wall` [Wall](Wall 'TinyLife.World.Wall')  
The wall to remove
  
<a name='TinyLife_World_Map_RemoveWall(TinyLife_World_Wall_bool)_initializeRooms'></a>
`initializeRooms` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether added rooms should have concrete and roofing added to them. Defaults to true.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the wall was present on the map and could be removed
  
<a name='TinyLife_World_Map_SendMail(TinyLife_World_Mail)'></a>
## Map.SendMail(Mail) Method
Sends the specified [Mail](Mail 'TinyLife.World.Mail'), which enqueues it for delivery for the next morning.  
This effectively adds the mail safely to the [MailToSend](Map#TinyLife_World_Map_MailToSend 'TinyLife.World.Map.MailToSend') list.  
```csharp
public void SendMail(TinyLife.World.Mail mail);
```
#### Parameters
<a name='TinyLife_World_Map_SendMail(TinyLife_World_Mail)_mail'></a>
`mail` [Mail](Mail 'TinyLife.World.Mail')  
The mail to send the next morning
  
  
<a name='TinyLife_World_Map_SetTile(Microsoft_Xna_Framework_Point_TinyLife_World_Tile)'></a>
## Map.SetTile(Point, Tile) Method
Sets the tile at the given position to the given tile  
```csharp
public void SetTile(Microsoft.Xna.Framework.Point pos, TinyLife.World.Tile tile);
```
#### Parameters
<a name='TinyLife_World_Map_SetTile(Microsoft_Xna_Framework_Point_TinyLife_World_Tile)_pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position
  
<a name='TinyLife_World_Map_SetTile(Microsoft_Xna_Framework_Point_TinyLife_World_Tile)_tile'></a>
`tile` [Tile](Tile 'TinyLife.World.Tile')  
The tile
  
  
<a name='TinyLife_World_Map_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## Map.Update(GameTime, TimeSpan, GameSpeed) Method
Updates this map, its [MapSection](MapSection 'TinyLife.World.MapSection') objects and its [Household](Household 'TinyLife.World.Household')s.  
```csharp
public void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_World_Map_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_World_Map_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed in game
  
<a name='TinyLife_World_Map_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The speed that the game is set to
  
  
<a name='TinyLife_World_Map_Validate(System_Action_string_)'></a>
## Map.Validate(Action&lt;string&gt;) Method
This method is called when this object is loaded from disk.  
When called on a map, each [MapSection](MapSection 'TinyLife.World.MapSection') is validated, and roads and rooms are generated.  
```csharp
public void Validate(System.Action<string> setState);
```
#### Parameters
<a name='TinyLife_World_Map_Validate(System_Action_string_)_setState'></a>
`setState` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
  
  
<a name='TinyLife_World_Map_ValidateRooms(Microsoft_Xna_Framework_Point)'></a>
## Map.ValidateRooms(Point) Method
Removes all outdated rooms on this map after calling their [Validate()](Room#TinyLife_World_Room_Validate() 'TinyLife.World.Room.Validate()') methods.  
This is called by [AddWall(Wall, bool)](Map#TinyLife_World_Map_AddWall(TinyLife_World_Wall_bool) 'TinyLife.World.Map.AddWall(TinyLife.World.Wall, bool)') and a few other methods.  
```csharp
public void ValidateRooms(Microsoft.Xna.Framework.Point position);
```
#### Parameters
<a name='TinyLife_World_Map_ValidateRooms(Microsoft_Xna_Framework_Point)_position'></a>
`position` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position around which to validate rooms
  
  
### Events
<a name='TinyLife_World_Map_OnObjectAdded'></a>
## Map.OnObjectAdded Event
An event that is invoked when a [MapObject](MapObject 'TinyLife.Objects.MapObject') is added to this map using [AddObject(MapObject)](Map#TinyLife_World_Map_AddObject(TinyLife_Objects_MapObject) 'TinyLife.World.Map.AddObject(TinyLife.Objects.MapObject)')
```csharp
public event OnObjectAdded;
```
#### Event Type
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[MapObject](MapObject 'TinyLife.Objects.MapObject')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='TinyLife_World_Map_OnObjectRemoved'></a>
## Map.OnObjectRemoved Event
An event that is invoked when a [MapObject](MapObject 'TinyLife.Objects.MapObject') is removed from this map using [RemoveObject(MapObject)](Map#TinyLife_World_Map_RemoveObject(TinyLife_Objects_MapObject) 'TinyLife.World.Map.RemoveObject(TinyLife.Objects.MapObject)')
```csharp
public event OnObjectRemoved;
```
#### Event Type
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[MapObject](MapObject 'TinyLife.Objects.MapObject')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='TinyLife_World_Map_OnUpdate'></a>
## Map.OnUpdate Event
An event that is invoked when this map is updated in [Update(GameTime, TimeSpan, GameSpeed)](Map#TinyLife_World_Map_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.World.Map.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
```csharp
public event OnUpdate;
```
#### Event Type
[UpdateDelegate(GameTime, TimeSpan, GameSpeed, EventPhase)](UpdateDelegate(GameTime_TimeSpan_GameSpeed_EventPhase) 'TinyLife.World.UpdateDelegate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Mods.EventPhase)')
  
