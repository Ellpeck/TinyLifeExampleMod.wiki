#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.GetRelationship(TinyLife.Objects.Person, bool) Method
Returns the current relationship level for the given [Person](./Person.md 'TinyLife.Objects.Person').  
Note that this returns this person's [Relationships](./Person-Relationships.md 'TinyLife.Objects.Person.Relationships') entry, which might have different values from the passed [Person](./Person.md 'TinyLife.Objects.Person')'s.  
```csharp
public TinyLife.Relationship GetRelationship(TinyLife.Objects.Person person, bool initialize);
```
#### Parameters
<a name='TinyLife-Objects-Person-GetRelationship(TinyLife-Objects-Person_bool)-person'></a>
`person` [Person](./Person.md 'TinyLife.Objects.Person')  
The person to get relationship values for  
  
<a name='TinyLife-Objects-Person-GetRelationship(TinyLife-Objects-Person_bool)-initialize'></a>
`initialize` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether a new relationship should be added to the relationships menu if no relationship exists yet  
  
#### Returns
[Relationship](./Relationship.md 'TinyLife.Relationship')  
The relationship, or null if there is none and [initialize](#TinyLife-Objects-Person-GetRelationship(TinyLife-Objects-Person_bool)-initialize 'TinyLife.Objects.Person.GetRelationship(TinyLife.Objects.Person, bool).initialize') is false  
