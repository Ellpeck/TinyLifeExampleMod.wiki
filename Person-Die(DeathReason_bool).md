#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.Die(TinyLife.Objects.Person.DeathReason, bool) Method
Causes this person to die, removing it from the world and optionally spawning a [TinyLife.Objects.FurnitureType.Gravestone](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.Gravestone 'TinyLife.Objects.FurnitureType.Gravestone').  
Note thta this method's content is executed at the end of the current [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./Person-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Objects.Person.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame, and not right away.  
```csharp
public void Die(TinyLife.Objects.Person.DeathReason reason, bool createGravestone=true);
```
#### Parameters
<a name='TinyLife-Objects-Person-Die(TinyLife-Objects-Person-DeathReason_bool)-reason'></a>
`reason` [Person.DeathReason](./Person-DeathReason.md 'TinyLife.Objects.Person.DeathReason')  
The reason for this person's death  
  
<a name='TinyLife-Objects-Person-Die(TinyLife-Objects-Person-DeathReason_bool)-createGravestone'></a>
`createGravestone` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not to create a gravestone  
  
