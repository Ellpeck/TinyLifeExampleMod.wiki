#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## Wall Class
A wall is an element of a [Map](Map 'TinyLife.World.Map') that stops traversal and that has a [Wallpaper](Wallpaper 'TinyLife.World.Wallpaper') and optionally an [Opening](Wall#TinyLife_World_Wall_Opening 'TinyLife.World.Wall.Opening') attached to it.  
```csharp
public class Wall : MLEM.Misc.GenericDataHolder,
TinyLife.World.IPricedObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Wall  

Implements [IPricedObject](IPricedObject 'TinyLife.World.IPricedObject')  
### Constructors
<a name='TinyLife_World_Wall_Wall(Microsoft_Xna_Framework_Point__)'></a>
## Wall.Wall(Point[]) Constructor
Creates a new wall at the given position, with the implicitly given verticality  
```csharp
public Wall(params Microsoft.Xna.Framework.Point[] positions);
```
#### Parameters
<a name='TinyLife_World_Wall_Wall(Microsoft_Xna_Framework_Point__)_positions'></a>
`positions` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The positions that the wall should be placed between
  
  
### Fields
<a name='TinyLife_World_Wall_DisplayModes'></a>
## Wall.DisplayModes Field
All defined values of the [WallMode](WallMode 'TinyLife.World.WallMode') enumeration  
```csharp
public static readonly WallMode[] DisplayModes;
```
#### Field Value
[WallMode](WallMode 'TinyLife.World.WallMode')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_World_Wall_IsStatic'></a>
## Wall.IsStatic Field
A field that is true for objects that are part of the exported base map that the current map is created from  
```csharp
public bool IsStatic;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_World_Wall_Positions'></a>
## Wall.Positions Field
The two positions that this wall is placed in.  
The two positions refer to the tile coordinate of the tile on the front face of the wall, and the tile coordinate of the tile on the back face of the wall.  
```csharp
public readonly Point[] Positions;
```
#### Field Value
[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_World_Wall_Price'></a>
## Wall.Price Field
The price of building a single wall element  
```csharp
public const int Price = 125;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_World_Wall_Wallpapers'></a>
## Wall.Wallpapers Field
The two wallpapers attached to this [Wall](Wall 'TinyLife.World.Wall'), on either one of its sides  
```csharp
public readonly Wallpaper[] Wallpapers;
```
#### Field Value
[Wallpaper](Wallpaper 'TinyLife.World.Wallpaper')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
### Properties
<a name='TinyLife_World_Wall_Opening'></a>
## Wall.Opening Property
The [Opening](Wall#TinyLife_World_Wall_Opening 'TinyLife.World.Wall.Opening') attached to this wall, or null if there is none.  
Use [SetOpening(Map, Opening)](Wall#TinyLife_World_Wall_SetOpening(TinyLife_World_Map_TinyLife_World_Opening) 'TinyLife.World.Wall.SetOpening(TinyLife.World.Map, TinyLife.World.Opening)') to set this value.  
```csharp
public TinyLife.World.Opening Opening { get; set; }
```
#### Property Value
[Opening](Opening 'TinyLife.World.Opening')
  
<a name='TinyLife_World_Wall_Vertical'></a>
## Wall.Vertical Property
Stores whether this wall is vertical. A vertical wall is one where the [Positions](Wall#TinyLife_World_Wall_Positions 'TinyLife.World.Wall.Positions') have the same y, but different x coordinates.  
```csharp
public bool Vertical { get; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
### Methods
<a name='TinyLife_World_Wall_Draw(TinyLife_World_Map_Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)'></a>
## Wall.Draw(Map, GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;) Method
Draws this wall in the world, along with its [Wallpapers](Wall#TinyLife_World_Wall_Wallpapers 'TinyLife.World.Wall.Wallpapers') and [Opening](Wall#TinyLife_World_Wall_Opening 'TinyLife.World.Wall.Opening')
```csharp
public void Draw(TinyLife.World.Map map, Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 drawPos, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor);
```
#### Parameters
<a name='TinyLife_World_Wall_Draw(TinyLife_World_Map_Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to draw this wall on
  
<a name='TinyLife_World_Wall_Draw(TinyLife_World_Map_Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game time
  
<a name='TinyLife_World_Wall_Draw(TinyLife_World_Map_Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to draw with
  
<a name='TinyLife_World_Wall_Draw(TinyLife_World_Map_Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to draw the wall at, in draw space
  
<a name='TinyLife_World_Wall_Draw(TinyLife_World_Map_Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
A color that this object should be rendered with, instead of its default color
  
  
<a name='TinyLife_World_Wall_GetDepth(TinyLife_World_Map_float)'></a>
## Wall.GetDepth(Map, float) Method
Returns the depth that should be used for a wall placed at this wall's positions.  
This method is used for rendering [Wallpaper](Wallpaper 'TinyLife.World.Wallpaper') and [Opening](Wall#TinyLife_World_Wall_Opening 'TinyLife.World.Wall.Opening').  
```csharp
public float GetDepth(TinyLife.World.Map map, float offset=0f);
```
#### Parameters
<a name='TinyLife_World_Wall_GetDepth(TinyLife_World_Map_float)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map that this wall is on
  
<a name='TinyLife_World_Wall_GetDepth(TinyLife_World_Map_float)_offset'></a>
`offset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
An offset that will be added to the depth calculation
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
<a name='TinyLife_World_Wall_GetDisplayMode()'></a>
## Wall.GetDisplayMode() Method
Returns the [WallMode](WallMode 'TinyLife.World.WallMode') that this wall should be rendered with.  
If the [Opening](Wall#TinyLife_World_Wall_Opening 'TinyLife.World.Wall.Opening') is nonnull, its [WallMode](OpeningType#TinyLife_World_OpeningType_WallMode 'TinyLife.World.OpeningType.WallMode') is returned.  
```csharp
public TinyLife.World.WallMode GetDisplayMode();
```
#### Returns
[WallMode](WallMode 'TinyLife.World.WallMode')  
The wall mode
  
<a name='TinyLife_World_Wall_GetFreeActionSpotInfo(TinyLife_Objects_Person)'></a>
## Wall.GetFreeActionSpotInfo(Person) Method
Returns an [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo') that contains this wall and the first free position on either of its sides  
If an [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo') is already present in a situation, [ToFreeActionSpot(ObjectCategory)](ActionInfo#TinyLife_Actions_ActionInfo_ToFreeActionSpot(TinyLife_Objects_ObjectCategory) 'TinyLife.Actions.ActionInfo.ToFreeActionSpot(TinyLife.Objects.ObjectCategory)') should be used instead of this method.  
```csharp
public TinyLife.Actions.ActionInfo GetFreeActionSpotInfo(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_World_Wall_GetFreeActionSpotInfo(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to return the action spot info for
  
#### Returns
[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
A free action spot info, or null if there is no free spot
  
<a name='TinyLife_World_Wall_GetIndexForCamera()'></a>
## Wall.GetIndexForCamera() Method
Returns the side of the wall that should be rendered.  
For [Vertical](Wall#TinyLife_World_Wall_Vertical 'TinyLife.World.Wall.Vertical') walls, the position with the highest X value is returned.  
For non-[Vertical](Wall#TinyLife_World_Wall_Vertical 'TinyLife.World.Wall.Vertical') walls, the position with the highest Y value is returned.  
```csharp
public int GetIndexForCamera();
```
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The side of the wall that should be rendered
  
<a name='TinyLife_World_Wall_GetPositionForCamera()'></a>
## Wall.GetPositionForCamera() Method
Returns the position from the [Positions](Wall#TinyLife_World_Wall_Positions 'TinyLife.World.Wall.Positions') array that [GetIndexForCamera()](Wall#TinyLife_World_Wall_GetIndexForCamera() 'TinyLife.World.Wall.GetIndexForCamera()') suggests.  
This is the side of the wall that currently faces the game camera.  
```csharp
public Microsoft.Xna.Framework.Point GetPositionForCamera();
```
#### Returns
[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The wall position that is facing the camera
  
<a name='TinyLife_World_Wall_GetPrice()'></a>
## Wall.GetPrice() Method
Returns the price that this object can be bought or sold for.  
Note that, like in the case of the [Painting](Painting 'TinyLife.Objects.Painting'), the returned price isn't necessarily the full price that the object can be sold for. Instead, the price returned here should be the price that this object has when bought or sold from the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') or similar.  
```csharp
public float GetPrice();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The object's price

Implements [GetPrice()](IPricedObject#TinyLife_World_IPricedObject_GetPrice() 'TinyLife.World.IPricedObject.GetPrice()')  
  
<a name='TinyLife_World_Wall_IsDown()'></a>
## Wall.IsDown() Method
Returns whether this wall should be rendered with a lower height than its actual height.  
If this value returns true, [Draw(Map, GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;)](Wall#TinyLife_World_Wall_Draw(TinyLife_World_Map_Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_) 'TinyLife.World.Wall.Draw(TinyLife.World.Map, Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)') only draws the first 5 or so pixels of the wall to allow for a simple view of what is behind the wall.  
This value is based on the lot visibility, the [WallMode](Options#TinyLife_Options_WallMode 'TinyLife.Options.WallMode') and more.  
```csharp
public bool IsDown();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the wall should be rendered down
  
<a name='TinyLife_World_Wall_IsVerticalForCamera()'></a>
## Wall.IsVerticalForCamera() Method
Returns whether the wall is considered [Vertical](Wall#TinyLife_World_Wall_Vertical 'TinyLife.World.Wall.Vertical') based on the game's current [CameraRotation](Options#TinyLife_Options_CameraRotation 'TinyLife.Options.CameraRotation').  
If the camera rotation is offset by 90 or -90 degrees from the default, wall verticalities are visually inversed.  
```csharp
public bool IsVerticalForCamera();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='TinyLife_World_Wall_SetOpening(TinyLife_World_Map_TinyLife_World_Opening)'></a>
## Wall.SetOpening(Map, Opening) Method
Changes the [Opening](Wall#TinyLife_World_Wall_Opening 'TinyLife.World.Wall.Opening') in this wall to the specified one  
```csharp
public void SetOpening(TinyLife.World.Map map, TinyLife.World.Opening opening);
```
#### Parameters
<a name='TinyLife_World_Wall_SetOpening(TinyLife_World_Map_TinyLife_World_Opening)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map that this wall is on
  
<a name='TinyLife_World_Wall_SetOpening(TinyLife_World_Map_TinyLife_World_Opening)_opening'></a>
`opening` [Opening](Opening 'TinyLife.World.Opening')  
The opening to set, or null to remove the current one
  
  
<a name='TinyLife_World_Wall_Validate()'></a>
## Wall.Validate() Method
This method is called when this object is loaded from disk.  
```csharp
public bool Validate();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
