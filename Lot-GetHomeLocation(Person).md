#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Lot](./Lot.md 'TinyLife.World.Lot')
## Lot.GetHomeLocation(TinyLife.Objects.Person) Method
Returns the home location of the given [Person](./Person.md 'TinyLife.Objects.Person') on this lot.  
The home position is the position of the front door on a residential lot ([IsResidential](./LotType-IsResidential.md 'TinyLife.World.LotType.IsResidential')) or the closest border position to the passed [Person](./Person.md 'TinyLife.Objects.Person') otherwise.  
```csharp
public Microsoft.Xna.Framework.Vector2 GetHomeLocation(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife-World-Lot-GetHomeLocation(TinyLife-Objects-Person)-person'></a>
`person` [Person](./Person.md 'TinyLife.Objects.Person')  
The person whose home location to retrieve  
  
#### Returns
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The person's home location on this lot  
