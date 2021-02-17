#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType').[ActionType.AiSettings](./ActionType-AiSettings.md 'TinyLife.Actions.ActionType.AiSettings')
## ActionType.AiSettings.PassivePriority Field
A function that returns the passive priority of this action type.  
By default, the passive priority is 0, meaning this action will never be executed randomly.  
The higher the passive priority, the more likely it is that this action will be invoked randomly by a person.  
```csharp
public Func<Person,int> PassivePriority;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](./Person.md 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
