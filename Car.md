#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## Car Class
An instance of this class represents an object that can be, or is, part of a [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map').  
If this object's [Position](MapObject#TinyLife_Objects_MapObject_Position 'TinyLife.Objects.MapObject.Position') is set to -1, -1, that is usually an indicator that the object is currently not in the world.  
```csharp
public class Car : TinyLife.Objects.MapObject,
TinyLife.Objects.IUpdatingObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; Car  

Implements [IUpdatingObject](IUpdatingObject 'TinyLife.Objects.IUpdatingObject')  
### Constructors
<a name='TinyLife_Objects_Car_Car(System_Guid_TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)'></a>
## Car.Car(Guid, Map, Vector2) Constructor
Creates a new map object with the given settings  
```csharp
public Car(System.Guid id, TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 position);
```
#### Parameters
<a name='TinyLife_Objects_Car_Car(System_Guid_TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The object's id
  
<a name='TinyLife_Objects_Car_Car(System_Guid_TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map the object should be on
  
<a name='TinyLife_Objects_Car_Car(System_Guid_TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the object should have
  
  
### Fields
<a name='TinyLife_Objects_Car_Driver'></a>
## Car.Driver Field
The id of the person driving the car  
```csharp
public Guid Driver;
```
#### Field Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')
  
<a name='TinyLife_Objects_Car_Rotation'></a>
## Car.Rotation Field
The rotation that this car has  
```csharp
public Direction2 Rotation;
```
#### Field Value
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')
  
### Methods
<a name='TinyLife_Objects_Car_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)'></a>
## Car.Draw(GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;) Method
Draws this object on the current [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map'), at the current [Position](MapObject#TinyLife_Objects_MapObject_Position 'TinyLife.Objects.MapObject.Position').  
```csharp
public override void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 drawPos, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor);
```
#### Parameters
<a name='TinyLife_Objects_Car_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current time
  
<a name='TinyLife_Objects_Car_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_Objects_Car_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in draw space, to draw this furniture at
  
<a name='TinyLife_Objects_Car_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The color that should be used instead of this object's actual color. If null, the object's regular color should be used.
  
  
<a name='TinyLife_Objects_Car_OnCameraRotationChanged(MLEM_Misc_Direction2_MLEM_Misc_Direction2)'></a>
## Car.OnCameraRotationChanged(Direction2, Direction2) Method
This method is invoked when the game's camera rotation changes.  
Additionally, the old and new rotations are passed.  
```csharp
public override void OnCameraRotationChanged(MLEM.Misc.Direction2 oldRotation, MLEM.Misc.Direction2 newRotation);
```
#### Parameters
<a name='TinyLife_Objects_Car_OnCameraRotationChanged(MLEM_Misc_Direction2_MLEM_Misc_Direction2)_oldRotation'></a>
`oldRotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The old camera rotation
  
<a name='TinyLife_Objects_Car_OnCameraRotationChanged(MLEM_Misc_Direction2_MLEM_Misc_Direction2)_newRotation'></a>
`newRotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The new camera rotation
  
  
<a name='TinyLife_Objects_Car_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## Car.Update(GameTime, TimeSpan, GameSpeed) Method
The update method, which is called every update frame by the underlying [Map](Map 'TinyLife.World.Map')
```csharp
public void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Objects_Car_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_Objects_Car_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed since the last call
  
<a name='TinyLife_Objects_Car_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  

Implements [Update(GameTime, TimeSpan, GameSpeed)](IUpdatingObject#TinyLife_Objects_IUpdatingObject_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Objects.IUpdatingObject.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')  
  
<a name='TinyLife_Objects_Car_Validate()'></a>
## Car.Validate() Method
This method is called when this object is loaded from disk.  
Returning false on this method causes the object to be removed from the map.  
By default, this method invokes [OnValidated](MapObject#TinyLife_Objects_MapObject_OnValidated 'TinyLife.Objects.MapObject.OnValidated') and [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public override bool Validate();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
