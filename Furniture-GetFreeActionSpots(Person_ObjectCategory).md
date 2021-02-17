#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Furniture](./Furniture.md 'TinyLife.Objects.Furniture')
## Furniture.GetFreeActionSpots(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory) Method
Returns a list of [ActionSpot](./ActionSpot.md 'TinyLife.Objects.ActionSpot') instances that are part of this furniture, which are considered free.  
Free, in this instance, is any spot that has the given category and is not currently occupied by another person.  
```csharp
public System.Collections.Generic.IEnumerable<(TinyLife.Objects.ActionSpot,MLEM.Misc.Direction2)> GetFreeActionSpots(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory context);
```
#### Parameters
<a name='TinyLife-Objects-Furniture-GetFreeActionSpots(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory)-person'></a>
`person` [Person](./Person.md 'TinyLife.Objects.Person')  
The person to query free action spots for  
  
<a name='TinyLife-Objects-Furniture-GetFreeActionSpots(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory)-context'></a>
`context` [ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory')  
The object category that this action spot needs to have  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.ValueTuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[ActionSpot](./ActionSpot.md 'TinyLife.Objects.ActionSpot')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of action spots and the directions which they're free in  
