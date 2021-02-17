#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.GetRelationshipType(TinyLife.Objects.Person) Method
Returns the [RelationshipType](./RelationshipType.md 'TinyLife.RelationshipType') that this person has to the given [Person](./Person.md 'TinyLife.Objects.Person').  
This is a helper method that returns the relationship type of [GetRelationship(TinyLife.Objects.Person, bool)](./Person-GetRelationship(Person_bool).md 'TinyLife.Objects.Person.GetRelationship(TinyLife.Objects.Person, bool)'), or [Acquaintances](./RelationshipType.md#RelationshipType-Acquaintances 'TinyLife.RelationshipType.Acquaintances') if there is no relationship.  
```csharp
public TinyLife.RelationshipType GetRelationshipType(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife-Objects-Person-GetRelationshipType(TinyLife-Objects-Person)-person'></a>
`person` [Person](./Person.md 'TinyLife.Objects.Person')  
  
  
#### Returns
[RelationshipType](./RelationshipType.md 'TinyLife.RelationshipType')  
  
