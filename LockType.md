#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## LockType Enum
A flags enumeration that determines which groups of people a [SwingingDoor](SwingingDoor 'TinyLife.World.SwingingDoor') is locked for.  
Use [IsLockedFor(LockType, Person, Lot)](Extensions#TinyLife_Utilities_Extensions_IsLockedFor(TinyLife_World_LockType_TinyLife_Objects_Person_TinyLife_World_Lot) 'TinyLife.Utilities.Extensions.IsLockedFor(TinyLife.World.LockType, TinyLife.Objects.Person, TinyLife.World.Lot)') to determine whether a combined lock type flag is locked for a given person.  
```csharp
public enum LockType

```
#### Fields
<a name='TinyLife_World_LockType_Employees'></a>
`Employees` 4  
A lock type that represents a lock for all employees, which are people that have a [LotEmployment](Person#TinyLife_Objects_Person_LotEmployment 'TinyLife.Objects.Person.LotEmployment')
  
<a name='TinyLife_World_LockType_Household'></a>
`Household` 1  
A lock type that represents a lock for all household members  
  
<a name='TinyLife_World_LockType_HouseholdFriends'></a>
`HouseholdFriends` 2  
A lock type that represents a lock for all friends of the household, which is anyone that has a relationship type of [Friends](RelationshipType#TinyLife_RelationshipType_Friends 'TinyLife.RelationshipType.Friends') or greater with any of the household members  
  
<a name='TinyLife_World_LockType_Others'></a>
`Others` 8  
A lock type that represents a lock for everyone that doesn't match any of the other [LockType](LockType 'TinyLife.World.LockType') categories  
  
