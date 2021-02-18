#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[Person](Person 'TinyLife.Objects.Person')
## Person.ResetToStatic(bool) Method
Resets this person to a static version of itself.  
This action clears [AllActions](Person-AllActions 'TinyLife.Objects.Person.AllActions'), clears the [LastVisitedLot](Person-LastVisitedLot 'TinyLife.Objects.Person.LastVisitedLot'), resets all [Relationships](Person-Relationships 'TinyLife.Objects.Person.Relationships') and restores all [Needs](Person-Needs 'TinyLife.Objects.Person.Needs') to their default value.  
This method is used by map and household ex- and imports.  
```csharp
public void ResetToStatic(bool resetRelationships);
```
#### Parameters
<a name='TinyLife-Objects-Person-ResetToStatic(bool)-resetRelationships'></a>
`resetRelationships` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not relationships should be reset or not  
  
