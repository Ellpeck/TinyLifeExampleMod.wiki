#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects')
## Car Class
An instance of this class represents an object that can be, or is, part of a [Map](MapObject-Map 'TinyLife.Objects.MapObject.Map').  
If this object's [Position](MapObject-Position 'TinyLife.Objects.MapObject.Position') is set to -1, -1, that is usually an indicator that the object is currently not in the world.  
```csharp
public class Car : TinyLife.Objects.MapObject,
TinyLife.Objects.IUpdatingObject
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; Car  

Implements [IUpdatingObject](IUpdatingObject 'TinyLife.Objects.IUpdatingObject')  
### Constructors
- [Car(System.Guid, TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)](Car-Car(Guid_Map_Vector2) 'TinyLife.Objects.Car.Car(System.Guid, TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)')
### Fields
- [Driver](Car-Driver 'TinyLife.Objects.Car.Driver')
- [Rotation](Car-Rotation 'TinyLife.Objects.Car.Rotation')
### Methods
- [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)](Car-Draw(GameTime_SpriteBatch_Vector2_Nullable-Color-) 'TinyLife.Objects.Car.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](Car-Update(GameTime_TimeSpan_GameSpeed) 'TinyLife.Objects.Car.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [Validate()](Car-Validate() 'TinyLife.Objects.Car.Validate()')
