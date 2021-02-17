#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.Initialize() Method
This method is called when the action is first started by a [Person](./Action-Person.md 'TinyLife.Actions.Action.Person').  
Note that it is not called when the action gets added to the [ActionQueue](./Person-ActionQueue.md 'TinyLife.Objects.Person.ActionQueue'), but when it is moved to [CurrentActions](./Person-CurrentActions.md 'TinyLife.Objects.Person.CurrentActions').  
```csharp
public abstract void Initialize();
```
