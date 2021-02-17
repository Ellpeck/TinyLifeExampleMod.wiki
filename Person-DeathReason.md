#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.DeathReason Enum
An enum that represents a set of possible reasons for a [Person](./Person.md 'TinyLife.Objects.Person')'s death  
```csharp
public enum Person.DeathReason
```
### Fields
<a name='Person-DeathReason-Starvation'></a>
`Starvation` 0  
A death reason that represents that a person died from hunger.  
This value is used by [TinyLife.Actions.StarveAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.StarveAction 'TinyLife.Actions.StarveAction').  
  
<a name='Person-DeathReason-InexplicableReasons'></a>
`InexplicableReasons` 1  
A death reason that represents that a person died from an unknown reason.  
This is only used by the "Die" cheat.  
  
<a name='Person-DeathReason-Electrocution'></a>
`Electrocution` 2  
A death reason that represents that a person died from electric shock.  
This value is used by [TinyLife.Actions.RepairAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.RepairAction 'TinyLife.Actions.RepairAction').  
  
