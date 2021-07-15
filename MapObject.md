#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## MapObject Class
An instance of this class represents an object that can be, or is, part of a [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map').  
If this object's [Position](MapObject#TinyLife_Objects_MapObject_Position 'TinyLife.Objects.MapObject.Position') is set to -1, -1, that is usually an indicator that the object is currently not in the world.  
```csharp
public class MapObject : MLEM.Misc.GenericDataHolder
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; MapObject  

Derived  
&#8627; [Car](Car 'TinyLife.Objects.Car')  
&#8627; [Furniture](Furniture 'TinyLife.Objects.Furniture')  
&#8627; [Person](Person 'TinyLife.Objects.Person')  
### Constructors
<a name='TinyLife_Objects_MapObject_MapObject(System_Guid_TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)'></a>
## MapObject.MapObject(Guid, Map, Vector2) Constructor
Creates a new map object with the given settings  
```csharp
public MapObject(System.Guid id, TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 position);
```
#### Parameters
<a name='TinyLife_Objects_MapObject_MapObject(System_Guid_TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The object's id
  
<a name='TinyLife_Objects_MapObject_MapObject(System_Guid_TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map the object should be on
  
<a name='TinyLife_Objects_MapObject_MapObject(System_Guid_TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the object should have
  
  
### Fields
<a name='TinyLife_Objects_MapObject_IsStatic'></a>
## MapObject.IsStatic Field
A field that is true for objects that are part of the exported base map that the current map is created from  
```csharp
public bool IsStatic;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_MapObject_PersonRotationOrder'></a>
## MapObject.PersonRotationOrder Field
The order of [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') that the texture atlas for [Person](Person 'TinyLife.Objects.Person') has for its textures, from left to right  
```csharp
public static readonly Direction2[] PersonRotationOrder;
```
#### Field Value
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
### Properties
<a name='TinyLife_Objects_MapObject_CurrentLot'></a>
## MapObject.CurrentLot Property
A property that returns the [CurrentLot](MapObject#TinyLife_Objects_MapObject_CurrentLot 'TinyLife.Objects.MapObject.CurrentLot') that this object is currently on  
```csharp
public TinyLife.World.Lot CurrentLot { get; }
```
#### Property Value
[Lot](Lot 'TinyLife.World.Lot')
  
<a name='TinyLife_Objects_MapObject_Id'></a>
## MapObject.Id Property
The [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid') of this object instance  
```csharp
public System.Guid Id { get; set; }
```
#### Property Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')
  
<a name='TinyLife_Objects_MapObject_IsInWorld'></a>
## MapObject.IsInWorld Property
A property that returns true if this object is currently present on a [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map')
```csharp
public bool IsInWorld { get; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_MapObject_Map'></a>
## MapObject.Map Property
The map that this object is currently on.  
If this is null, the object is not currently on a map.  
```csharp
public TinyLife.World.Map Map { get; set; }
```
#### Property Value
[Map](Map 'TinyLife.World.Map')
  
<a name='TinyLife_Objects_MapObject_Position'></a>
## MapObject.Position Property
The position on the [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map') of this object.  
If this is set to -1, -1, that is usually an indicator that the object is currently not in the world.  
```csharp
public virtual Microsoft.Xna.Framework.Vector2 Position { get; set; }
```
#### Property Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
### Methods
<a name='TinyLife_Objects_MapObject_ActionUpdate(TinyLife_Actions_Action_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_bool)'></a>
## MapObject.ActionUpdate(Action, GameTime, TimeSpan, GameSpeed, bool) Method
This method is called when an [Action](Action 'TinyLife.Actions.Action') that this object is involved in updates, which is every [Microsoft.Xna.Framework.Game.Update(Microsoft.Xna.Framework.GameTime)](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Game.Update#Microsoft_Xna_Framework_Game_Update_Microsoft_Xna_Framework_GameTime_ 'Microsoft.Xna.Framework.Game.Update(Microsoft.Xna.Framework.GameTime)') frame.  
This object counts as involved in the action if its [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')'s [GetInvolvedObjects&lt;T&gt;(ObjectCategory)](ActionInfo#TinyLife_Actions_ActionInfo_GetInvolvedObjects_T_(TinyLife_Objects_ObjectCategory) 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory)') includes this object  
By default, this method does nothing.  
```csharp
public virtual void ActionUpdate(TinyLife.Actions.Action action, Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed, bool isAuxiliary);
```
#### Parameters
<a name='TinyLife_Objects_MapObject_ActionUpdate(TinyLife_Actions_Action_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_bool)_action'></a>
`action` [Action](Action 'TinyLife.Actions.Action')  
The action
  
<a name='TinyLife_Objects_MapObject_ActionUpdate(TinyLife_Actions_Action_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_bool)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Objects_MapObject_ActionUpdate(TinyLife_Actions_Action_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_bool)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Objects_MapObject_ActionUpdate(TinyLife_Actions_Action_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_bool)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed setting
  
<a name='TinyLife_Objects_MapObject_ActionUpdate(TinyLife_Actions_Action_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_bool)_isAuxiliary'></a>
`isAuxiliary` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this object counts as an auxiliary object. If this value is false, the object is th e[GetActionObject&lt;T&gt;()](ActionInfo#TinyLife_Actions_ActionInfo_GetActionObject_T_() 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()')
  
  
<a name='TinyLife_Objects_MapObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)'></a>
## MapObject.Draw(GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;) Method
Draws this object on the current [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map'), at the current [Position](MapObject#TinyLife_Objects_MapObject_Position 'TinyLife.Objects.MapObject.Position').  
```csharp
public virtual void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 drawPos, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor);
```
#### Parameters
<a name='TinyLife_Objects_MapObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current time
  
<a name='TinyLife_Objects_MapObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_Objects_MapObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in draw space, to draw this furniture at
  
<a name='TinyLife_Objects_MapObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The color that should be used instead of this object's actual color. If null, the object's regular color should be used.
  
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)'></a>
## MapObject.DrawColumns(Map, Vector2, SpriteBatch, Vector2, TextureRegion, Color, float, Point, bool, Furniture, AbstractSpot, Direction2, float, bool, bool, bool, bool, bool) Method
Draws the given texture region in columns, which allows for depth calculation in isometric view to be possible.  
Bigger objects, including all furniture, are drawn in this matter.  
```csharp
public static void DrawColumns(TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 position, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 drawPos, MLEM.Textures.TextureRegion texture, Microsoft.Xna.Framework.Color color, float scale, Microsoft.Xna.Framework.Point size, bool pivot=true, TinyLife.Objects.Furniture parent=null, TinyLife.Objects.AbstractSpot parentSpot=null, MLEM.Misc.Direction2 rotation=MLEM.Misc.Direction2.None, float depthOffset=0f, bool mirror=false, bool wallHanging=false, bool groundItem=false, bool ceilingHanging=false, bool editDrawPos=true);
```
#### Parameters
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map that the object is on
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the object is on, in world space
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to draw with
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to draw at, in draw space
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_texture'></a>
`texture` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The texture region to draw
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_color'></a>
`color` [Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')  
The color to draw with
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw at
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_size'></a>
`size` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The size, in tiles, that this object has
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_pivot'></a>
`pivot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
The texture's pivot point, in texture-space pixels
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_parent'></a>
`parent` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The object's parent object
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_parentSpot'></a>
`parentSpot` [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot')  
The object's parent spot
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation that this object has, used for some calculations
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
A value that is added to the calculated object's depth
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_mirror'></a>
`mirror` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not to mirror the texture
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_wallHanging'></a>
`wallHanging` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this object is hanging on a wall
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_groundItem'></a>
`groundItem` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this item is considered a ground item (that doesn't have any collisions)
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_ceilingHanging'></a>
`ceilingHanging` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this object is hanging on the ceiling. If it is, its [drawPos](MapObject#TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_drawPos 'TinyLife.Objects.MapObject.DrawColumns(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Textures.TextureRegion, Microsoft.Xna.Framework.Color, float, Microsoft.Xna.Framework.Point, bool, TinyLife.Objects.Furniture, TinyLife.Objects.AbstractSpot, MLEM.Misc.Direction2, float, bool, bool, bool, bool, bool).drawPos') is offset by the height of walls
  
<a name='TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_editDrawPos'></a>
`editDrawPos` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this object's [drawPos](MapObject#TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_drawPos 'TinyLife.Objects.MapObject.DrawColumns(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Textures.TextureRegion, Microsoft.Xna.Framework.Color, float, Microsoft.Xna.Framework.Point, bool, TinyLife.Objects.Furniture, TinyLife.Objects.AbstractSpot, MLEM.Misc.Direction2, float, bool, bool, bool, bool, bool).drawPos') should be changed based on this object's circumstances, especially based on its [parentSpot](MapObject#TinyLife_Objects_MapObject_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_MLEM_Misc_Direction2_float_bool_bool_bool_bool_bool)_parentSpot 'TinyLife.Objects.MapObject.DrawColumns(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Textures.TextureRegion, Microsoft.Xna.Framework.Color, float, Microsoft.Xna.Framework.Point, bool, TinyLife.Objects.Furniture, TinyLife.Objects.AbstractSpot, MLEM.Misc.Direction2, float, bool, bool, bool, bool, bool).parentSpot')
  
  
<a name='TinyLife_Objects_MapObject_GetAiPriority(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)'></a>
## MapObject.GetAiPriority(Person, ObjectCategory) Method
Returns an integer that represents a priority for the [PersonAi](PersonAi 'TinyLife.Objects.PersonAi')'s interaction with this object.  
A higher priority means that this object will be picked over other objects (with lower priority).  
The default return value is 0, meaning that no special priority is assigned to this object.  
For any [Furniture](Furniture 'TinyLife.Objects.Furniture') with the [Bed](ObjectCategory#TinyLife_Objects_ObjectCategory_Bed 'TinyLife.Objects.ObjectCategory.Bed') category that is the person's [LastBedSleptIn](Person#TinyLife_Objects_Person_LastBedSleptIn 'TinyLife.Objects.Person.LastBedSleptIn'), 10 is returned.  
```csharp
public virtual int GetAiPriority(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory categories);
```
#### Parameters
<a name='TinyLife_Objects_MapObject_GetAiPriority(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person whose AI is attempting to interact with this object
  
<a name='TinyLife_Objects_MapObject_GetAiPriority(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_categories'></a>
`categories` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The categories that are relevant for the ai interaction
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
This object's priority
  
<a name='TinyLife_Objects_MapObject_GetCategories(TinyLife_Objects_Person)'></a>
## MapObject.GetCategories(Person) Method
Returns a set of [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory') flags that this object has, based on the given [Person](Person 'TinyLife.Objects.Person').  
```csharp
public virtual TinyLife.Objects.ObjectCategory GetCategories(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Objects_MapObject_GetCategories(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to query categories for
  
#### Returns
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
A set of categories that this object has
  
<a name='TinyLife_Objects_MapObject_GetFreeActionSpotInfo(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)'></a>
## MapObject.GetFreeActionSpotInfo(Person, ObjectCategory) Method
Returns the first free action spot, packed into an [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo').  
```csharp
public virtual TinyLife.Actions.ActionInfo GetFreeActionSpotInfo(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory context=null);
```
#### Parameters
<a name='TinyLife_Objects_MapObject_GetFreeActionSpotInfo(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to query free action spots for
  
<a name='TinyLife_Objects_MapObject_GetFreeActionSpotInfo(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_context'></a>
`context` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The object category that this action spot needs to have
  
#### Returns
[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The first free action spot as an [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')
  
<a name='TinyLife_Objects_MapObject_GetHoverInfo()'></a>
## MapObject.GetHoverInfo() Method
Returns a [MLEM.Ui.Elements.Tooltip](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Tooltip 'MLEM.Ui.Elements.Tooltip') object that is displayed whenever the mouse is hovered over this object in the world.  
By default, this method returns null, which will cause no tooltip to be displayed.  
```csharp
public virtual MLEM.Ui.Elements.Tooltip GetHoverInfo();
```
#### Returns
[MLEM.Ui.Elements.Tooltip](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Tooltip 'MLEM.Ui.Elements.Tooltip')  
The tooltip to display
  
<a name='TinyLife_Objects_MapObject_GetModCategory(string)'></a>
## MapObject.GetModCategory(string) Method
Adds and returns a custom [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory') with the given name.  
The returned category is guaranteed to be unique and mapped to the given name. Additionally, it can be used in combined flags, as it is not a combined flag itself.  
```csharp
public static TinyLife.Objects.ObjectCategory GetModCategory(string name);
```
#### Parameters
<a name='TinyLife_Objects_MapObject_GetModCategory(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name that the category should have
  
#### Returns
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
A new object category
  
<a name='TinyLife_Objects_MapObject_GetVisibility()'></a>
## MapObject.GetVisibility() Method
Returns the visibility settings of this object.  
By default, [WhenVisible](Visibility#TinyLife_Objects_Visibility_WhenVisible 'TinyLife.Objects.Visibility.WhenVisible') is returned.  
For [Furniture](Furniture 'TinyLife.Objects.Furniture'), its [Visibility](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_Visibility 'TinyLife.Objects.FurnitureType.TypeSettings.Visibility') is returned instead.  
```csharp
public virtual TinyLife.Objects.Visibility GetVisibility();
```
#### Returns
[Visibility](Visibility 'TinyLife.Objects.Visibility')  
This object's visibility settings
  
<a name='TinyLife_Objects_MapObject_HasCategory(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)'></a>
## MapObject.HasCategory(Person, ObjectCategory) Method
A shorthand that checks whether [GetCategories(Person)](MapObject#TinyLife_Objects_MapObject_GetCategories(TinyLife_Objects_Person) 'TinyLife.Objects.MapObject.GetCategories(TinyLife.Objects.Person)') overlaps with the given [category](MapObject#TinyLife_Objects_MapObject_HasCategory(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_category 'TinyLife.Objects.MapObject.HasCategory(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory).category') flags  
```csharp
public bool HasCategory(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory category);
```
#### Parameters
<a name='TinyLife_Objects_MapObject_HasCategory(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to query categories for
  
<a name='TinyLife_Objects_MapObject_HasCategory(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_category'></a>
`category` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
A set of categories, one of which this object needs to match
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this object contains at least one of the given categories
  
<a name='TinyLife_Objects_MapObject_Intersects(MLEM_Misc_RectangleF)'></a>
## MapObject.Intersects(RectangleF) Method
Returns whether this map object intersects with the given rectangle.  
This is used for [GetObjects&lt;T&gt;(RectangleF)](Map#TinyLife_World_Map_GetObjects_T_(MLEM_Misc_RectangleF) 'TinyLife.World.Map.GetObjects&lt;T&gt;(MLEM.Misc.RectangleF)')
```csharp
public virtual bool Intersects(MLEM.Misc.RectangleF rectangle);
```
#### Parameters
<a name='TinyLife_Objects_MapObject_Intersects(MLEM_Misc_RectangleF)_rectangle'></a>
`rectangle` [MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF')  
The area that should be checked for
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if this object intersects with the given rectangle
  
<a name='TinyLife_Objects_MapObject_OnActionCompleted(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType_bool)'></a>
## MapObject.OnActionCompleted(Action, CompletionType, bool) Method
This method is called when an [Action](Action 'TinyLife.Actions.Action') that this object is involved in is completed.  
This object counts as involved in the action if its [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')'s [GetInvolvedObjects&lt;T&gt;(ObjectCategory)](ActionInfo#TinyLife_Actions_ActionInfo_GetInvolvedObjects_T_(TinyLife_Objects_ObjectCategory) 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory)') includes this object.  
By default, this method does nothing.  
```csharp
public virtual void OnActionCompleted(TinyLife.Actions.Action action, TinyLife.Actions.Action.CompletionType type, bool isAuxiliary);
```
#### Parameters
<a name='TinyLife_Objects_MapObject_OnActionCompleted(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType_bool)_action'></a>
`action` [Action](Action 'TinyLife.Actions.Action')  
The action
  
<a name='TinyLife_Objects_MapObject_OnActionCompleted(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType_bool)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type of the action's completion
  
<a name='TinyLife_Objects_MapObject_OnActionCompleted(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType_bool)_isAuxiliary'></a>
`isAuxiliary` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this object counts as an auxiliary object. If this value is false, the object is th e[GetActionObject&lt;T&gt;()](ActionInfo#TinyLife_Actions_ActionInfo_GetActionObject_T_() 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()')
  
  
<a name='TinyLife_Objects_MapObject_OnAdded()'></a>
## MapObject.OnAdded() Method
This method is called when this object is added to a [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map').  
By default, it does nothing.  
```csharp
public virtual void OnAdded();
```
  
<a name='TinyLife_Objects_MapObject_OnCameraRotationChanged(MLEM_Misc_Direction2_MLEM_Misc_Direction2)'></a>
## MapObject.OnCameraRotationChanged(Direction2, Direction2) Method
This method is invoked when the game's camera rotation changes.  
Additionally, the old and new rotations are passed.  
```csharp
public virtual void OnCameraRotationChanged(MLEM.Misc.Direction2 oldRotation, MLEM.Misc.Direction2 newRotation);
```
#### Parameters
<a name='TinyLife_Objects_MapObject_OnCameraRotationChanged(MLEM_Misc_Direction2_MLEM_Misc_Direction2)_oldRotation'></a>
`oldRotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The old camera rotation
  
<a name='TinyLife_Objects_MapObject_OnCameraRotationChanged(MLEM_Misc_Direction2_MLEM_Misc_Direction2)_newRotation'></a>
`newRotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The new camera rotation
  
  
<a name='TinyLife_Objects_MapObject_OnRemoved()'></a>
## MapObject.OnRemoved() Method
This method is called when this object is removed from a [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map').  
By default, it does nothing.  
```csharp
public virtual void OnRemoved();
```
  
<a name='TinyLife_Objects_MapObject_SetMapAndValidate(TinyLife_World_Map)'></a>
## MapObject.SetMapAndValidate(Map) Method
This method is the same as [Validate()](MapObject#TinyLife_Objects_MapObject_Validate() 'TinyLife.Objects.MapObject.Validate()'), but it also sets the [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map').  
```csharp
public bool SetMapAndValidate(TinyLife.World.Map map);
```
#### Parameters
<a name='TinyLife_Objects_MapObject_SetMapAndValidate(TinyLife_World_Map)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to set
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
<a name='TinyLife_Objects_MapObject_Validate()'></a>
## MapObject.Validate() Method
This method is called when this object is loaded from disk.  
Returning false on this method causes the object to be removed from the map.  
By default, this method invokes [OnValidated](MapObject#TinyLife_Objects_MapObject_OnValidated 'TinyLife.Objects.MapObject.OnValidated') and [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public virtual bool Validate();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
### Events
<a name='TinyLife_Objects_MapObject_OnCreated'></a>
## MapObject.OnCreated Event
An event that is invoked when a map object is created.  
This event is invoked in the [MapObject](MapObject 'TinyLife.Objects.MapObject') constructor.  
```csharp
public static event OnCreated;
```
#### Event Type
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[MapObject](MapObject 'TinyLife.Objects.MapObject')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='TinyLife_Objects_MapObject_OnDraw'></a>
## MapObject.OnDraw Event
An event that is invoked when this object is drawn, right after [Draw(GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;)](MapObject#TinyLife_Objects_MapObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_) 'TinyLife.Objects.MapObject.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)') is called.  
This event can be subscribed to using [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public event OnDraw;
```
#### Event Type
[DrawDelegate(GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;)](DrawDelegate(GameTime_SpriteBatch_Vector2_Nullable_Color_) 'TinyLife.World.DrawDelegate(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)')
  
<a name='TinyLife_Objects_MapObject_OnEventsAttachable'></a>
## MapObject.OnEventsAttachable Event
An event that is invoked when non-static events for an object are ready to be attached to.  
This event is invoked in the [MapObject](MapObject 'TinyLife.Objects.MapObject') constructor, and in the [Validate()](MapObject#TinyLife_Objects_MapObject_Validate() 'TinyLife.Objects.MapObject.Validate()') method.  
```csharp
public static event OnEventsAttachable;
```
#### Event Type
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[MapObject](MapObject 'TinyLife.Objects.MapObject')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='TinyLife_Objects_MapObject_OnUpdate'></a>
## MapObject.OnUpdate Event
An event that is invoked when this object is updated, right after [Microsoft.Xna.Framework.IUpdateable.Update(Microsoft.Xna.Framework.GameTime)](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.IUpdateable.Update#Microsoft_Xna_Framework_IUpdateable_Update_Microsoft_Xna_Framework_GameTime_ 'Microsoft.Xna.Framework.IUpdateable.Update(Microsoft.Xna.Framework.GameTime)') is called.  
Note that, if this object does not extend [Microsoft.Xna.Framework.IUpdateable](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.IUpdateable 'Microsoft.Xna.Framework.IUpdateable'), this event is not invoked.  
This event can be subscribed to using [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public event OnUpdate;
```
#### Event Type
[UpdateDelegate(GameTime, TimeSpan, GameSpeed, EventPhase)](UpdateDelegate(GameTime_TimeSpan_GameSpeed_EventPhase) 'TinyLife.World.UpdateDelegate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Mods.EventPhase)')
  
<a name='TinyLife_Objects_MapObject_OnValidated'></a>
## MapObject.OnValidated Event
An event that is invoked when a map object is validated.  
This event si invoked in [Validate()](MapObject#TinyLife_Objects_MapObject_Validate() 'TinyLife.Objects.MapObject.Validate()'), which is usually called after subclass validation.  
```csharp
public static event OnValidated;
```
#### Event Type
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[MapObject](MapObject 'TinyLife.Objects.MapObject')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
