#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[MultiAction](./MultiAction.md 'TinyLife.Actions.MultiAction')
## MultiAction.AndThenOnCompleted(TinyLife.Actions.Action.CompletionType) Method
MultiAction version of [OnCompleted(TinyLife.Actions.Action.CompletionType)](./MultiAction-OnCompleted(CompletionType).md 'TinyLife.Actions.MultiAction.OnCompleted(TinyLife.Actions.Action.CompletionType)').  
This method gets called when the main action completes.  
This is also called before [CreateNextActions(TinyLife.Actions.Action.CompletionType)](./MultiAction-CreateNextActions(CompletionType).md 'TinyLife.Actions.MultiAction.CreateNextActions(TinyLife.Actions.Action.CompletionType)') is called.  
```csharp
protected virtual void AndThenOnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife-Actions-MultiAction-AndThenOnCompleted(TinyLife-Actions-Action-CompletionType)-type'></a>
`type` [Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')  
The completion of the main action  
  
