#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[Furniture](Furniture 'TinyLife.Objects.Furniture')
## Furniture.GetAiPriority(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory) Method
Returns an integer that represents a priority for the [PersonAi](PersonAi 'TinyLife.Objects.PersonAi')'s interaction with this object.  
A higher priority means that this object will be picked over other objects (with lower priority).  
The default return value is 0, meaning that no special priority is assigned to this object.  
For any [Furniture](Furniture 'TinyLife.Objects.Furniture') with the [Bed](ObjectCategory#ObjectCategory-Bed 'TinyLife.Objects.ObjectCategory.Bed') category that is the person's [LastBedSleptIn](Person-LastBedSleptIn 'TinyLife.Objects.Person.LastBedSleptIn'), 10 is returned.  
```csharp
public override int GetAiPriority(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory categories);
```
#### Parameters
<a name='TinyLife-Objects-Furniture-GetAiPriority(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory)-person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person whose AI is attempting to interact with this object  
  
<a name='TinyLife-Objects-Furniture-GetAiPriority(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory)-categories'></a>
`categories` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The categories that are relevant for the ai interaction  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
This object's priority  
