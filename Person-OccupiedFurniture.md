#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.OccupiedFurniture Property
The [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') that this person is currently occupying.  
Note that this value is not saved to disk, and is reset to null every [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./Person-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame.  
To edit this value, use [OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)](./Person-OccupyActionSpot(Furniture_ActionSpot_bool_Nullable-Direction2-).md 'TinyLife.Objects.Person.OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)').  
```csharp
public TinyLife.Objects.Furniture OccupiedFurniture { get; set; }
```
#### Property Value
[Furniture](./Furniture.md 'TinyLife.Objects.Furniture')  
