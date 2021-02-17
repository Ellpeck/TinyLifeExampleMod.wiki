#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[MapObject](./MapObject.md 'TinyLife.Objects.MapObject')
## MapObject.Intersects(MLEM.Misc.RectangleF) Method
Returns whether this map object intersects with the given rectangle.  
This is used for [GetObjects&lt;T&gt;(MLEM.Misc.RectangleF)](./Map-GetObjects-T-(RectangleF).md 'TinyLife.World.Map.GetObjects&lt;T&gt;(MLEM.Misc.RectangleF)')  
```csharp
public virtual bool Intersects(MLEM.Misc.RectangleF rectangle);
```
#### Parameters
<a name='TinyLife-Objects-MapObject-Intersects(MLEM-Misc-RectangleF)-rectangle'></a>
`rectangle` [MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF')  
The area that should be checked for  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if this object intersects with the given rectangle  
