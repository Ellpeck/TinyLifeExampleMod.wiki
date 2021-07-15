#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## IUpdatingObject Interface
This is an interface that can be added to [MapObject](MapObject 'TinyLife.Objects.MapObject') classes to make them automatically update each update frame.  
This is used by things like [Person](Person 'TinyLife.Objects.Person'), which needs to update for movement etc.  
```csharp
public interface IUpdatingObject
```

Derived  
&#8627; [BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture')  
&#8627; [Car](Car 'TinyLife.Objects.Car')  
&#8627; [FoodTypedItem](FoodTypedItem 'TinyLife.Objects.FoodTypedItem')  
&#8627; [LightFurniture](LightFurniture 'TinyLife.Objects.LightFurniture')  
&#8627; [Person](Person 'TinyLife.Objects.Person')  
&#8627; [Puddle](Puddle 'TinyLife.Objects.Puddle')  
### Methods
<a name='TinyLife_Objects_IUpdatingObject_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## IUpdatingObject.Update(GameTime, TimeSpan, GameSpeed) Method
The update method, which is called every update frame by the underlying [Map](Map 'TinyLife.World.Map')
```csharp
void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Objects_IUpdatingObject_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_Objects_IUpdatingObject_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed since the last call
  
<a name='TinyLife_Objects_IUpdatingObject_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  
  
