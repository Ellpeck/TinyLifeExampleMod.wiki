#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Tools](./TinyLife-Tools.md 'TinyLife.Tools').[Tool](./Tool.md 'TinyLife.Tools.Tool')
## Tool.SelectedObject Property
The [MapObject](./MapObject.md 'TinyLife.Objects.MapObject') that is currently below the mouse, or null if there is none.  
This object selection mechanic uses pixel-perfect collision based on the object's rendered texture.  
```csharp
protected static TinyLife.Objects.MapObject SelectedObject { get; }
```
#### Property Value
[MapObject](./MapObject.md 'TinyLife.Objects.MapObject')  
