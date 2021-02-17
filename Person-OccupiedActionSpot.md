#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.OccupiedActionSpot Property
The [ActionSpot](./ActionSpot.md 'TinyLife.Objects.ActionSpot') of the [OccupiedFurniture](./Person-OccupiedFurniture.md 'TinyLife.Objects.Person.OccupiedFurniture') that this person is currently occupying.  
Note that this value is not saved to disk, and is reset to null every [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./Person-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame.  
To edit this value, use [OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)](./Person-OccupyActionSpot(Furniture_ActionSpot_bool_Nullable-Direction2-).md 'TinyLife.Objects.Person.OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)').  
```csharp
public TinyLife.Objects.ActionSpot OccupiedActionSpot { get; set; }
```
#### Property Value
[ActionSpot](./ActionSpot.md 'TinyLife.Objects.ActionSpot')  
