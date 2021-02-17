#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects')
## IUpdatingObject Interface
This is an interface that can be added to [MapObject](./MapObject.md 'TinyLife.Objects.MapObject') classes to make them automatically update each update frame.  
This is used by things like [Person](./Person.md 'TinyLife.Objects.Person'), which needs to update for movement etc.  
```csharp
public interface IUpdatingObject
```
Derived  
&#8627; [BreakableFurniture](./BreakableFurniture.md 'TinyLife.Objects.BreakableFurniture')  
&#8627; [Car](./Car.md 'TinyLife.Objects.Car')  
&#8627; [Person](./Person.md 'TinyLife.Objects.Person')  
### Methods
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./IUpdatingObject-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Objects.IUpdatingObject.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
