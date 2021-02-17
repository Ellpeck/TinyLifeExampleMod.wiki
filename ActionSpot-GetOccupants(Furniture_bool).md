#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[ActionSpot](./ActionSpot.md 'TinyLife.Objects.ActionSpot')
## ActionSpot.GetOccupants(TinyLife.Objects.Furniture, bool) Method
Returns a set of the [Person](./Person.md 'TinyLife.Objects.Person') instances that are currently occupying this action spot.  
Note that an action spot is also marked as occupied if the person is currently on their way to it.  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.Objects.Person> GetOccupants(TinyLife.Objects.Furniture furniture, bool includeGroup=false);
```
#### Parameters
<a name='TinyLife-Objects-ActionSpot-GetOccupants(TinyLife-Objects-Furniture_bool)-furniture'></a>
`furniture` [Furniture](./Furniture.md 'TinyLife.Objects.Furniture')  
The furnituret that this action spot belongs to  
  
<a name='TinyLife-Objects-ActionSpot-GetOccupants(TinyLife-Objects-Furniture_bool)-includeGroup'></a>
`includeGroup` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether to include other action spots that have at least one of the same [Group](./AbstractSpot-Group.md 'TinyLife.Objects.AbstractSpot.Group')  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Person](./Person.md 'TinyLife.Objects.Person')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of people interacting with this action spot  
