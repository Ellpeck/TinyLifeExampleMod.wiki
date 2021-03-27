#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World').[LotEmployment](LotEmployment 'TinyLife.World.LotEmployment').[LotEmployment.Instance](LotEmployment-Instance 'TinyLife.World.LotEmployment.Instance')
## LotEmployment.Instance.Validate(TinyLife.Objects.Person) Method
This method is called when this object is loaded from disk.  
Returning false on this method causes the object to be removed from the map.  
```csharp
public bool Validate(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife-World-LotEmployment-Instance-Validate(TinyLife-Objects-Person)-person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to validate this lot employment for  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise  
