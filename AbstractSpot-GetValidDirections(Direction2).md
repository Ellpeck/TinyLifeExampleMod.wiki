#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[AbstractSpot](./AbstractSpot.md 'TinyLife.Objects.AbstractSpot')
## AbstractSpot.GetValidDirections(MLEM.Misc.Direction2) Method
Returns the [ValidDirections](./AbstractSpot-ValidDirections.md 'TinyLife.Objects.AbstractSpot.ValidDirections') of this spot, but rotated by the given [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2').  
```csharp
public System.Collections.Generic.IEnumerable<MLEM.Misc.Direction2> GetValidDirections(MLEM.Misc.Direction2 rotation);
```
#### Parameters
<a name='TinyLife-Objects-AbstractSpot-GetValidDirections(MLEM-Misc-Direction2)-rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The rotations that are valid for this spot  
