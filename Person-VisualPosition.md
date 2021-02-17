#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.VisualPosition Property
The visual position of this person, which is influenced by their [Position](./MapObject-Position.md 'TinyLife.Objects.MapObject.Position') and a visual override that can be set using [OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)](./Person-OccupyActionSpot(Furniture_ActionSpot_bool_Nullable-Direction2-).md 'TinyLife.Objects.Person.OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)').  
Note that, if changed using [OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)](./Person-OccupyActionSpot(Furniture_ActionSpot_bool_Nullable-Direction2-).md 'TinyLife.Objects.Person.OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)'), this value is not saved to disk, and is reset to [Position](./MapObject-Position.md 'TinyLife.Objects.MapObject.Position') every [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./Person-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame.  
Also note that the visual position does not affect collision detection or most interactions.  
```csharp
public Microsoft.Xna.Framework.Vector2 VisualPosition { get; }
```
#### Property Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
