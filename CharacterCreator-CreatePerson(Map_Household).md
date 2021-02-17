#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Uis](./TinyLife-Uis.md 'TinyLife.Uis').[CharacterCreator](./CharacterCreator.md 'TinyLife.Uis.CharacterCreator')
## CharacterCreator.CreatePerson(TinyLife.World.Map, TinyLife.World.Household) Method
Creates a new [Person](./Person.md 'TinyLife.Objects.Person') instance on the given map with the given lot.  
The person is placed at the top left corner of the lot.  
A few settings, like their animation and portrait, are additionally set up.  
```csharp
public static TinyLife.Objects.Person CreatePerson(TinyLife.World.Map map, TinyLife.World.Household household);
```
#### Parameters
<a name='TinyLife-Uis-CharacterCreator-CreatePerson(TinyLife-World-Map_TinyLife-World-Household)-map'></a>
`map` [Map](./Map.md 'TinyLife.World.Map')  
The map to place the person on  
  
<a name='TinyLife-Uis-CharacterCreator-CreatePerson(TinyLife-World-Map_TinyLife-World-Household)-household'></a>
`household` [Household](./Household.md 'TinyLife.World.Household')  
The household to add the person to  
  
#### Returns
[Person](./Person.md 'TinyLife.Objects.Person')  
The created person instance  
