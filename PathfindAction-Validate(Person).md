#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[PathfindAction](PathfindAction 'TinyLife.Actions.PathfindAction')
## PathfindAction.Validate(TinyLife.Objects.Person) Method
Validates this action's data.  
This is called when a map is loaded from disk.  
When returning false on this method, the action is removed from the [Person](Action-Person 'TinyLife.Actions.Action.Person').  
```csharp
public override bool Validate(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife-Actions-PathfindAction-Validate(TinyLife-Objects-Person)-person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that this action belongs to  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the action is still valid (or if it has invalid data)  
