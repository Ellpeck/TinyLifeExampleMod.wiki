#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.ChangeFriendship(TinyLife.Objects.Person, float) Method
Changes the [FriendLevel](./Relationship-FriendLevel.md 'TinyLife.Relationship.FriendLevel')[Relationship](./Relationship.md 'TinyLife.Relationship') wit the given person by the given amount.  
Additionally, a friendship [Particle](./Particle.md 'TinyLife.Objects.Particle') is displayed and a [Notifications](./Notifications.md 'TinyLife.Uis.Notifications') is displayed if the friendship type changes.  
```csharp
public void ChangeFriendship(TinyLife.Objects.Person person, float amount);
```
#### Parameters
<a name='TinyLife-Objects-Person-ChangeFriendship(TinyLife-Objects-Person_float)-person'></a>
`person` [Person](./Person.md 'TinyLife.Objects.Person')  
The person to change friendship with  
  
<a name='TinyLife-Objects-Person-ChangeFriendship(TinyLife-Objects-Person_float)-amount'></a>
`amount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount to change friendship by, can be negative  
  
