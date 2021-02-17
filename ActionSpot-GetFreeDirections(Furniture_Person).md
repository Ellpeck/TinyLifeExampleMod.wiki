#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[ActionSpot](./ActionSpot.md 'TinyLife.Objects.ActionSpot')
## ActionSpot.GetFreeDirections(TinyLife.Objects.Furniture, TinyLife.Objects.Person) Method
Returns a set of [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') values that this spot can be accessed from.  
Valid directions will have an empty space that a [Person](./Person.md 'TinyLife.Objects.Person') can stand in, but not necessarily walk to.  
The returned value is used by [GetFreeActionSpots(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)](./Furniture-GetFreeActionSpots(Person_ObjectCategory).md 'TinyLife.Objects.Furniture.GetFreeActionSpots(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)') and [GetFreeActionSpotInfo(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)](./Furniture-GetFreeActionSpotInfo(Person_ObjectCategory).md 'TinyLife.Objects.Furniture.GetFreeActionSpotInfo(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)') to find a location adjacent to this action spot that a [Person](./Person.md 'TinyLife.Objects.Person') can walk to.  
```csharp
public System.Collections.Generic.IEnumerable<MLEM.Misc.Direction2> GetFreeDirections(TinyLife.Objects.Furniture furniture, TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife-Objects-ActionSpot-GetFreeDirections(TinyLife-Objects-Furniture_TinyLife-Objects-Person)-furniture'></a>
`furniture` [Furniture](./Furniture.md 'TinyLife.Objects.Furniture')  
The furnituret that this action spot belongs to  
  
<a name='TinyLife-Objects-ActionSpot-GetFreeDirections(TinyLife-Objects-Furniture_TinyLife-Objects-Person)-person'></a>
`person` [Person](./Person.md 'TinyLife.Objects.Person')  
The person trying to use this action spot  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of directions that are considered free, or an empty set if there are none  
