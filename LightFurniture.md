#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## LightFurniture Class
Light furniture is a furniture that additionally spawns and handles a set of [Light](Light 'TinyLife.Objects.Light') instances.  
To use this class effectively, set [CreateLights](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_CreateLights 'TinyLife.Objects.FurnitureType.TypeSettings.CreateLights') to determine the lights that should be spawned from the furniture.  
```csharp
public class LightFurniture : TinyLife.Objects.Furniture,
TinyLife.Objects.IUpdatingObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; [Furniture](Furniture 'TinyLife.Objects.Furniture') &#129106; LightFurniture  

Implements [IUpdatingObject](IUpdatingObject 'TinyLife.Objects.IUpdatingObject')  
### Constructors
<a name='TinyLife_Objects_LightFurniture_LightFurniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)'></a>
## LightFurniture.LightFurniture(Guid, FurnitureType, int[], Map, Vector2) Constructor
Creates a new furniture instance.  
By default, this is done using [Construct(int[], Map, Vector2, Nullable&lt;Guid&gt;)](FurnitureType#TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_) 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)').  
```csharp
public LightFurniture(System.Guid id, TinyLife.Objects.FurnitureType type, int[] colors, TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 pos);
```
#### Parameters
<a name='TinyLife_Objects_LightFurniture_LightFurniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The id to apply to the created furniture instance
  
<a name='TinyLife_Objects_LightFurniture_LightFurniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_type'></a>
`type` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The type to create an instance of
  
<a name='TinyLife_Objects_LightFurniture_LightFurniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to apply to the furniture
  
<a name='TinyLife_Objects_LightFurniture_LightFurniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to create the furniture on
  
<a name='TinyLife_Objects_LightFurniture_LightFurniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the furniture should have
  
  
### Fields
<a name='TinyLife_Objects_LightFurniture_IsDisabled'></a>
## LightFurniture.IsDisabled Field
Whether this light is currently disabled.  
Note that a light also gets disabled if [AreUtilitiesDisabled](Furniture#TinyLife_Objects_Furniture_AreUtilitiesDisabled 'TinyLife.Objects.Furniture.AreUtilitiesDisabled'), but this field will not be set to true in that case.  
```csharp
public bool IsDisabled;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
### Properties
<a name='TinyLife_Objects_LightFurniture_Lights'></a>
## LightFurniture.Lights Property
The lights that are currently in the world, based on this light furniture  
```csharp
public TinyLife.Objects.Light[] Lights { get; set; }
```
#### Property Value
[Light](Light 'TinyLife.Objects.Light')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
### Methods
<a name='TinyLife_Objects_LightFurniture_OnAdded()'></a>
## LightFurniture.OnAdded() Method
This method is called when this object is added to a [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map').  
By default, it does nothing.  
```csharp
public override void OnAdded();
```
  
<a name='TinyLife_Objects_LightFurniture_OnRemoved()'></a>
## LightFurniture.OnRemoved() Method
This method is called when this object is removed from a [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map').  
By default, it does nothing.  
```csharp
public override void OnRemoved();
```
  
<a name='TinyLife_Objects_LightFurniture_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## LightFurniture.Update(GameTime, TimeSpan, GameSpeed) Method
The update method, which is called every update frame by the underlying [Map](Map 'TinyLife.World.Map')
```csharp
public void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Objects_LightFurniture_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_Objects_LightFurniture_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed since the last call
  
<a name='TinyLife_Objects_LightFurniture_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  

Implements [Update(GameTime, TimeSpan, GameSpeed)](IUpdatingObject#TinyLife_Objects_IUpdatingObject_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.IUpdatingObject.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')  
  
<a name='TinyLife_Objects_LightFurniture_Validate()'></a>
## LightFurniture.Validate() Method
This method is called when this object is loaded from disk.  
Returning false on this method causes the object to be removed from the map.  
By default, this method invokes [OnValidated](MapObject#TinyLife_Objects_MapObject_OnValidated 'TinyLife.Objects.MapObject.OnValidated') and [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public override bool Validate();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
