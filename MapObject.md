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
<a name='TinyLife_Objects_MapObject_Id'></a>
## MapObject.Id Field
The [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid') of this object instance  
```csharp
public Guid Id;
```
#### Field Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')
  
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
Whether this object counts as an auxiliary object. If this value is false, the object is th e[ActionObject](ActionInfo#TinyLife_Actions_ActionInfo_ActionObject 'TinyLife.Actions.ActionInfo.ActionObject')
  
  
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
Note that the returned category is not [System.Enum.IsDefined(System.Type,System.Object)](https://docs.microsoft.com/en-us/dotnet/api/System.Enum.IsDefined#System_Enum_IsDefined_System_Type,System_Object_ 'System.Enum.IsDefined(System.Type,System.Object)'), and thus, does not have a name.  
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
This object counts as involved in the action if its [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')'s [GetInvolvedObjects&lt;T&gt;(ObjectCategory)](ActionInfo#TinyLife_Actions_ActionInfo_GetInvolvedObjects_T_(TinyLife_Objects_ObjectCategory) 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory)') includes this object  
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
Whether this object counts as an auxiliary object. If this value is false, the object is th e[ActionObject](ActionInfo#TinyLife_Actions_ActionInfo_ActionObject 'TinyLife.Actions.ActionInfo.ActionObject')
  
  
<a name='TinyLife_Objects_MapObject_OnAdded()'></a>
## MapObject.OnAdded() Method
This method is called when this object is added to a [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map').  
By default, it does nothing.  
```csharp
public virtual void OnAdded();
```
  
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
By default, this method does nothing.  
```csharp
public virtual bool Validate();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
### Events
<a name='TinyLife_Objects_MapObject_OnDraw'></a>
## MapObject.OnDraw Event
An event that is invoked when this object is drawn, right after [Draw(GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;)](MapObject#TinyLife_Objects_MapObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_) 'TinyLife.Objects.MapObject.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)') is called  
```csharp
public event OnDraw;
```
#### Event Type
[DrawDelegate(GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;)](DrawDelegate(GameTime_SpriteBatch_Vector2_Nullable_Color_) 'TinyLife.World.DrawDelegate(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)')
  
<a name='TinyLife_Objects_MapObject_OnUpdate'></a>
## MapObject.OnUpdate Event
An event that is invoked when this object is updated, right after [Microsoft.Xna.Framework.IUpdateable.Update(Microsoft.Xna.Framework.GameTime)](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.IUpdateable.Update#Microsoft_Xna_Framework_IUpdateable_Update_Microsoft_Xna_Framework_GameTime_ 'Microsoft.Xna.Framework.IUpdateable.Update(Microsoft.Xna.Framework.GameTime)') is called.  
Note that, if this object does not extend [Microsoft.Xna.Framework.IUpdateable](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.IUpdateable 'Microsoft.Xna.Framework.IUpdateable'), this event is not invoked.  
```csharp
public event OnUpdate;
```
#### Event Type
[UpdateDelegate(GameTime, TimeSpan, GameSpeed, EventPhase)](UpdateDelegate(GameTime_TimeSpan_GameSpeed_EventPhase) 'TinyLife.World.UpdateDelegate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Mods.EventPhase)')
  
