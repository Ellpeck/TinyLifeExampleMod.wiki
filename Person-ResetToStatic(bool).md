#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.ResetToStatic(bool) Method
Resets this person to a static version of itself.  
This action clears [AllActions](./Person-AllActions.md 'TinyLife.Objects.Person.AllActions'), clears the [LastVisitedLot](./Person-LastVisitedLot.md 'TinyLife.Objects.Person.LastVisitedLot'), resets all [Relationships](./Person-Relationships.md 'TinyLife.Objects.Person.Relationships') and restores all [Needs](./Person-Needs.md 'TinyLife.Objects.Person.Needs') to their default value.  
This method is used by map and household ex- and imports.  
```csharp
public void ResetToStatic(bool resetRelationships);
```
#### Parameters
<a name='TinyLife-Objects-Person-ResetToStatic(bool)-resetRelationships'></a>
`resetRelationships` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not relationships should be reset or not  
  
