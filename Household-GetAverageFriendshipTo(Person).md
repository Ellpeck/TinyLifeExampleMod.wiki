#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World').[Household](Household 'TinyLife.World.Household')
## Household.GetAverageFriendshipTo(TinyLife.Objects.Person) Method
Returns the average friendship level that the given [Person](Person 'TinyLife.Objects.Person') has with members of this lot.  
This method returns an averaged value of the [FriendLevel](Relationship-FriendLevel 'TinyLife.Relationship.FriendLevel') that this person has towards each member of this lot.  
```csharp
public float GetAverageFriendshipTo(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife-World-Household-GetAverageFriendshipTo(TinyLife-Objects-Person)-person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to query  
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The average friendship level, out of [Max](Relationship-Max 'TinyLife.Relationship.Max')  
