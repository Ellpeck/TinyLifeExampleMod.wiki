#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Furniture](./Furniture.md 'TinyLife.Objects.Furniture')
## Furniture.GetFreeActionSpot(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory) Method
Returns the first free action spot from [GetFreeActionSpots(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)](./Furniture-GetFreeActionSpots(Person_ObjectCategory).md 'TinyLife.Objects.Furniture.GetFreeActionSpots(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)').  
```csharp
public (TinyLife.Objects.ActionSpot,MLEM.Misc.Direction2) GetFreeActionSpot(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory context=TinyLife.Objects.ObjectCategory.Nothing);
```
#### Parameters
<a name='TinyLife-Objects-Furniture-GetFreeActionSpot(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory)-person'></a>
`person` [Person](./Person.md 'TinyLife.Objects.Person')  
The person to query free action spots for  
  
<a name='TinyLife-Objects-Furniture-GetFreeActionSpot(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory)-context'></a>
`context` [ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory')  
The object category that this action spot needs to have  
  
#### Returns
[System.ValueTuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[ActionSpot](./ActionSpot.md 'TinyLife.Objects.ActionSpot')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
A free action spot and the direction it's free in, or an empty tuple if there is no free action spot  
