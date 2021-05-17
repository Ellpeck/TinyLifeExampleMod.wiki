#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## FoodTypedItem Class
A furniture is an instance of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') which is placed in the world, or in a [Person](Person 'TinyLife.Objects.Person')'s hand.  
To register a custom furniture, use [Register(TypeSettings)](FurnitureType#TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  
```csharp
public class FoodTypedItem : TinyLife.Objects.Furniture,
TinyLife.Objects.IUpdatingObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; [Furniture](Furniture 'TinyLife.Objects.Furniture') &#129106; FoodTypedItem  

Derived  
&#8627; [Food](Food 'TinyLife.Objects.Food')  

Implements [IUpdatingObject](IUpdatingObject 'TinyLife.Objects.IUpdatingObject')  
### Constructors
<a name='TinyLife_Objects_FoodTypedItem_FoodTypedItem(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)'></a>
## FoodTypedItem.FoodTypedItem(Guid, FurnitureType, int[], Map, Vector2) Constructor
Creates a new furniture instance.  
By default, this is done using [Construct(int[], Map, Vector2, Nullable&lt;Guid&gt;)](FurnitureType#TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_) 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)').  
```csharp
public FoodTypedItem(System.Guid id, TinyLife.Objects.FurnitureType type, int[] colors, TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 pos);
```
#### Parameters
<a name='TinyLife_Objects_FoodTypedItem_FoodTypedItem(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The id to apply to the created furniture instance
  
<a name='TinyLife_Objects_FoodTypedItem_FoodTypedItem(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_type'></a>
`type` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The type to create an instance of
  
<a name='TinyLife_Objects_FoodTypedItem_FoodTypedItem(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to apply to the furniture
  
<a name='TinyLife_Objects_FoodTypedItem_FoodTypedItem(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to create the furniture on
  
<a name='TinyLife_Objects_FoodTypedItem_FoodTypedItem(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the furniture should have
  
  
### Fields
<a name='TinyLife_Objects_FoodTypedItem_Creator'></a>
## FoodTypedItem.Creator Field
The [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid') of the [Person](Person 'TinyLife.Objects.Person') that created this item  
```csharp
public Guid Creator;
```
#### Field Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')
  
<a name='TinyLife_Objects_FoodTypedItem_ExpirationTime'></a>
## FoodTypedItem.ExpirationTime Field
The (in-game) time that this object will expire on.  
Use [Expired](FoodTypedItem#TinyLife_Objects_FoodTypedItem_Expired 'TinyLife.Objects.FoodTypedItem.Expired') to see if this time has already passed.  
```csharp
public TimeSpan ExpirationTime;
```
#### Field Value
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')
  
<a name='TinyLife_Objects_FoodTypedItem_FoodType'></a>
## FoodTypedItem.FoodType Field
The [FoodType](FoodType 'TinyLife.Skills.FoodType') that this food-typed item has  
```csharp
public FoodType FoodType;
```
#### Field Value
[FoodType](FoodType 'TinyLife.Skills.FoodType')
  
<a name='TinyLife_Objects_FoodTypedItem_ServingSize'></a>
## FoodTypedItem.ServingSize Field
The amount of servings that this item currently has.  
If this is greater than 1, this item is likely a [TinyLife.Objects.FurnitureType.FoodPlatter](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.FoodPlatter 'TinyLife.Objects.FurnitureType.FoodPlatter').  
```csharp
public int ServingSize;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
### Properties
<a name='TinyLife_Objects_FoodTypedItem_Expired'></a>
## FoodTypedItem.Expired Property
Returns whether this object is expired.  
This property compares the current in-game time to [ExpirationTime](FoodTypedItem#TinyLife_Objects_FoodTypedItem_ExpirationTime 'TinyLife.Objects.FoodTypedItem.ExpirationTime').+  
```csharp
public bool Expired { get; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
### Methods
<a name='TinyLife_Objects_FoodTypedItem_GetHoverInfo()'></a>
## FoodTypedItem.GetHoverInfo() Method
Returns a [MLEM.Ui.Elements.Tooltip](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Tooltip 'MLEM.Ui.Elements.Tooltip') object that is displayed whenever the mouse is hovered over this object in the world.  
By default, this method returns null, which will cause no tooltip to be displayed.  
```csharp
public override MLEM.Ui.Elements.Tooltip GetHoverInfo();
```
#### Returns
[MLEM.Ui.Elements.Tooltip](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Tooltip 'MLEM.Ui.Elements.Tooltip')  
The tooltip to display
  
<a name='TinyLife_Objects_FoodTypedItem_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## FoodTypedItem.Update(GameTime, TimeSpan, GameSpeed) Method
The update method, which is called every update frame by the underlying [Map](Map 'TinyLife.World.Map')
```csharp
public void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Objects_FoodTypedItem_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_Objects_FoodTypedItem_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed since the last call
  
<a name='TinyLife_Objects_FoodTypedItem_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  

Implements [Update(GameTime, TimeSpan, GameSpeed)](IUpdatingObject#TinyLife_Objects_IUpdatingObject_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.IUpdatingObject.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')  
  
<a name='TinyLife_Objects_FoodTypedItem_Validate()'></a>
## FoodTypedItem.Validate() Method
This method is called when this object is loaded from disk.  
Returning false on this method causes the object to be removed from the map.  
By default, this method invokes [OnValidated](MapObject#TinyLife_Objects_MapObject_OnValidated 'TinyLife.Objects.MapObject.OnValidated') and [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public override bool Validate();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
