#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.Validate(TinyLife.Objects.Person) Method
Validates this action's data.  
This is called when a map is loaded from disk.  
When returning false on this method, the action is removed from the [Person](./Action-Person.md 'TinyLife.Actions.Action.Person').  
```csharp
public virtual bool Validate(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife-Actions-Action-Validate(TinyLife-Objects-Person)-person'></a>
`person` [Person](./Person.md 'TinyLife.Objects.Person')  
The person that this action belongs to  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the action is still valid (or if it has invalid data)  
