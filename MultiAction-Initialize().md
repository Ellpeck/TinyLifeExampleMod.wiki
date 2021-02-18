#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[MultiAction](MultiAction 'TinyLife.Actions.MultiAction')
## MultiAction.Initialize() Method
This method is called when the action is first started by a [Person](Action-Person 'TinyLife.Actions.Action.Person').  
Note that it is not called when the action gets added to the [ActionQueue](Person-ActionQueue 'TinyLife.Objects.Person.ActionQueue'), but when it is moved to [CurrentActions](Person-CurrentActions 'TinyLife.Objects.Person.CurrentActions').  
```csharp
public sealed override void Initialize();
```
