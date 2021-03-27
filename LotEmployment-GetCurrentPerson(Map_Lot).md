#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World').[LotEmployment](LotEmployment 'TinyLife.World.LotEmployment')
## LotEmployment.GetCurrentPerson(TinyLife.World.Map, TinyLife.World.Lot) Method
Returns the [Person](Person 'TinyLife.Objects.Person') that is currently in charge of this lot employment  
To check for [MapWideEmployments](LotEmployment-MapWideEmployments 'TinyLife.World.LotEmployment.MapWideEmployments'), a null lot can be passed.  
```csharp
public TinyLife.Objects.Person GetCurrentPerson(TinyLife.World.Map map, TinyLife.World.Lot lot);
```
#### Parameters
<a name='TinyLife-World-LotEmployment-GetCurrentPerson(TinyLife-World-Map_TinyLife-World-Lot)-map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map  
  
<a name='TinyLife-World-LotEmployment-GetCurrentPerson(TinyLife-World-Map_TinyLife-World-Lot)-lot'></a>
`lot` [Lot](Lot 'TinyLife.World.Lot')  
The lot, or null for a [MapWideEmployments](LotEmployment-MapWideEmployments 'TinyLife.World.LotEmployment.MapWideEmployments') entry  
  
#### Returns
[Person](Person 'TinyLife.Objects.Person')  
The person that currently works in this lot employment, or null if there is none  
