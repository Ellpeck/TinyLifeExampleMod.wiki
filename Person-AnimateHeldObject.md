#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.AnimateHeldObject Field
Whether or not the [GetHeldObject&lt;T&gt;()](./Person-GetHeldObject-T-().md 'TinyLife.Objects.Person.GetHeldObject&lt;T&gt;()') should be animated with this person's movement animation.  
Note that this value is not saved to disk, and is reset to true every [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./Person-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame.  
```csharp
public bool AnimateHeldObject;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
