#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects')
## MapObject Class
An instance of this class represents an object that can be, or is, part of a [Map](./MapObject-Map.md 'TinyLife.Objects.MapObject.Map').  
If this object's [Position](./MapObject-Position.md 'TinyLife.Objects.MapObject.Position') is set to -1, -1, that is usually an indicator that the object is currently not in the world.  
```csharp
public class MapObject : GenericDataHolder
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; MapObject  

Derived  
&#8627; [Car](./Car.md 'TinyLife.Objects.Car')  
&#8627; [Furniture](./Furniture.md 'TinyLife.Objects.Furniture')  
&#8627; [Person](./Person.md 'TinyLife.Objects.Person')  
### Constructors
- [MapObject(System.Guid, TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)](./MapObject-MapObject(Guid_Map_Vector2).md 'TinyLife.Objects.MapObject.MapObject(System.Guid, TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)')
### Fields
- [Categories](./MapObject-Categories.md 'TinyLife.Objects.MapObject.Categories')
- [Id](./MapObject-Id.md 'TinyLife.Objects.MapObject.Id')
- [PersonRotationOrder](./MapObject-PersonRotationOrder.md 'TinyLife.Objects.MapObject.PersonRotationOrder')
### Properties
- [CurrentLot](./MapObject-CurrentLot.md 'TinyLife.Objects.MapObject.CurrentLot')
- [IsInWorld](./MapObject-IsInWorld.md 'TinyLife.Objects.MapObject.IsInWorld')
- [Map](./MapObject-Map.md 'TinyLife.Objects.MapObject.Map')
- [Position](./MapObject-Position.md 'TinyLife.Objects.MapObject.Position')
### Methods
- [ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)](./MapObject-ActionUpdate(Action_GameTime_TimeSpan_GameSpeed_bool).md 'TinyLife.Objects.MapObject.ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)')
- [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)](./MapObject-Draw(GameTime_SpriteBatch_Vector2_Nullable-Color-).md 'TinyLife.Objects.MapObject.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)')
- [GetAiPriority(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)](./MapObject-GetAiPriority(Person_ObjectCategory).md 'TinyLife.Objects.MapObject.GetAiPriority(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)')
- [GetCategories(TinyLife.Objects.Person)](./MapObject-GetCategories(Person).md 'TinyLife.Objects.MapObject.GetCategories(TinyLife.Objects.Person)')
- [GetHoverInfo()](./MapObject-GetHoverInfo().md 'TinyLife.Objects.MapObject.GetHoverInfo()')
- [GetModCategory(string)](./MapObject-GetModCategory(string).md 'TinyLife.Objects.MapObject.GetModCategory(string)')
- [HasCategory(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)](./MapObject-HasCategory(Person_ObjectCategory).md 'TinyLife.Objects.MapObject.HasCategory(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)')
- [Intersects(MLEM.Misc.RectangleF)](./MapObject-Intersects(RectangleF).md 'TinyLife.Objects.MapObject.Intersects(MLEM.Misc.RectangleF)')
- [OnActionCompleted(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType, bool)](./MapObject-OnActionCompleted(Action_CompletionType_bool).md 'TinyLife.Objects.MapObject.OnActionCompleted(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType, bool)')
- [OnAdded()](./MapObject-OnAdded().md 'TinyLife.Objects.MapObject.OnAdded()')
- [OnRemoved()](./MapObject-OnRemoved().md 'TinyLife.Objects.MapObject.OnRemoved()')
- [SetMapAndValidate(TinyLife.World.Map)](./MapObject-SetMapAndValidate(Map).md 'TinyLife.Objects.MapObject.SetMapAndValidate(TinyLife.World.Map)')
- [Validate()](./MapObject-Validate().md 'TinyLife.Objects.MapObject.Validate()')
