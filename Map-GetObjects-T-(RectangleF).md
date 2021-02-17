#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Map](./Map.md 'TinyLife.World.Map')
## Map.GetObjects&lt;T&gt;(MLEM.Misc.RectangleF) Method
Returns a set of objects that are present in the given area.  
```csharp
public System.Collections.Generic.IEnumerable<T> GetObjects<T>(MLEM.Misc.RectangleF area);
```
#### Type parameters
<a name='TinyLife-World-Map-GetObjects-T-(MLEM-Misc-RectangleF)-T'></a>
`T`  
The type that the objects need to have  
  
#### Parameters
<a name='TinyLife-World-Map-GetObjects-T-(MLEM-Misc-RectangleF)-area'></a>
`area` [MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF')  
The area, in tile coordinates  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](#TinyLife-World-Map-GetObjects-T-(MLEM-Misc-RectangleF)-T 'TinyLife.World.Map.GetObjects&lt;T&gt;(MLEM.Misc.RectangleF).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of objects that match the criteria  
