#### [Tiny Life](Home 'Home')
### [TinyLife.Uis](TinyLife-Uis 'TinyLife.Uis').[CharacterCreator](CharacterCreator 'TinyLife.Uis.CharacterCreator')
## CharacterCreator.CreatePerson(TinyLife.World.Map, TinyLife.World.Household) Method
Creates a new [Person](Person 'TinyLife.Objects.Person') instance on the given map with the given lot.  
The person is placed at the top left corner of the lot.  
A few settings, like their animation and portrait, are additionally set up.  
```csharp
public static TinyLife.Objects.Person CreatePerson(TinyLife.World.Map map, TinyLife.World.Household household);
```
#### Parameters
<a name='TinyLife-Uis-CharacterCreator-CreatePerson(TinyLife-World-Map_TinyLife-World-Household)-map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to place the person on  
  
<a name='TinyLife-Uis-CharacterCreator-CreatePerson(TinyLife-World-Map_TinyLife-World-Household)-household'></a>
`household` [Household](Household 'TinyLife.World.Household')  
The household to add the person to  
  
#### Returns
[Person](Person 'TinyLife.Objects.Person')  
The created person instance  
