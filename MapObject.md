#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects')
## MapObject Class
An instance of this class represents an object that can be, or is, part of a [Map](MapObject-Map 'TinyLife.Objects.MapObject.Map').  
If this object's [Position](MapObject-Position 'TinyLife.Objects.MapObject.Position') is set to -1, -1, that is usually an indicator that the object is currently not in the world.  
```csharp
public class MapObject : MLEM.Misc.GenericDataHolder
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; MapObject  

Derived  
&#8627; [Car](Car 'TinyLife.Objects.Car')  
&#8627; [Furniture](Furniture 'TinyLife.Objects.Furniture')  
&#8627; [Person](Person 'TinyLife.Objects.Person')  
### Constructors
- [MapObject(System.Guid, TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)](MapObject-MapObject(Guid_Map_Vector2) 'TinyLife.Objects.MapObject.MapObject(System.Guid, TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)')
### Fields
- [Categories](MapObject-Categories 'TinyLife.Objects.MapObject.Categories')
- [Id](MapObject-Id 'TinyLife.Objects.MapObject.Id')
- [PersonRotationOrder](MapObject-PersonRotationOrder 'TinyLife.Objects.MapObject.PersonRotationOrder')
### Properties
- [CurrentLot](MapObject-CurrentLot 'TinyLife.Objects.MapObject.CurrentLot')
- [IsInWorld](MapObject-IsInWorld 'TinyLife.Objects.MapObject.IsInWorld')
- [Map](MapObject-Map 'TinyLife.Objects.MapObject.Map')
- [Position](MapObject-Position 'TinyLife.Objects.MapObject.Position')
### Methods
- [ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)](MapObject-ActionUpdate(Action_GameTime_TimeSpan_GameSpeed_bool) 'TinyLife.Objects.MapObject.ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)')
- [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)](MapObject-Draw(GameTime_SpriteBatch_Vector2_Nullable-Color-) 'TinyLife.Objects.MapObject.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)')
- [GetAiPriority(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)](MapObject-GetAiPriority(Person_ObjectCategory) 'TinyLife.Objects.MapObject.GetAiPriority(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)')
- [GetCategories(TinyLife.Objects.Person)](MapObject-GetCategories(Person) 'TinyLife.Objects.MapObject.GetCategories(TinyLife.Objects.Person)')
- [GetHoverInfo()](MapObject-GetHoverInfo() 'TinyLife.Objects.MapObject.GetHoverInfo()')
- [GetModCategory(string)](MapObject-GetModCategory(string) 'TinyLife.Objects.MapObject.GetModCategory(string)')
- [HasCategory(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)](MapObject-HasCategory(Person_ObjectCategory) 'TinyLife.Objects.MapObject.HasCategory(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)')
- [Intersects(MLEM.Misc.RectangleF)](MapObject-Intersects(RectangleF) 'TinyLife.Objects.MapObject.Intersects(MLEM.Misc.RectangleF)')
- [OnActionCompleted(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType, bool)](MapObject-OnActionCompleted(Action_CompletionType_bool) 'TinyLife.Objects.MapObject.OnActionCompleted(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType, bool)')
- [OnAdded()](MapObject-OnAdded() 'TinyLife.Objects.MapObject.OnAdded()')
- [OnRemoved()](MapObject-OnRemoved() 'TinyLife.Objects.MapObject.OnRemoved()')
- [SetMapAndValidate(TinyLife.World.Map)](MapObject-SetMapAndValidate(Map) 'TinyLife.Objects.MapObject.SetMapAndValidate(TinyLife.World.Map)')
- [Validate()](MapObject-Validate() 'TinyLife.Objects.MapObject.Validate()')
