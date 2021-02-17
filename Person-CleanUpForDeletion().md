#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.CleanUpForDeletion() Method
Cleans this person's data up to ready this person for deletion.  
This removes the person from its [Household](./Person-Household.md 'TinyLife.Objects.Person.Household') and removes all [Relationships](./Person-Relationships.md 'TinyLife.Objects.Person.Relationships') from other people that are associated with this person.  
```csharp
public void CleanUpForDeletion();
```
