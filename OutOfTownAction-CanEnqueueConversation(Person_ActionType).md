#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[OutOfTownAction](OutOfTownAction 'TinyLife.Actions.OutOfTownAction')
## OutOfTownAction.CanEnqueueConversation(TinyLife.Objects.Person, TinyLife.Actions.ActionType) Method
Returns true if the given [person](#TinyLife-Actions-OutOfTownAction-CanEnqueueConversation(TinyLife-Objects-Person_TinyLife-Actions-ActionType)-person 'TinyLife.Actions.OutOfTownAction.CanEnqueueConversation(TinyLife.Objects.Person, TinyLife.Actions.ActionType).person') can (automatically) enqueue a social action with the [Person](Action-Person 'TinyLife.Actions.Action.Person') that is executing this action.  
Note that enqueueing a social action manually is still possible even if this method returns false.  
By default, only [TinyLife.Actions.SleepAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.SleepAction 'TinyLife.Actions.SleepAction') returns false on this method.  
```csharp
protected override bool CanEnqueueConversation(TinyLife.Objects.Person person, TinyLife.Actions.ActionType type);
```
#### Parameters
<a name='TinyLife-Actions-OutOfTownAction-CanEnqueueConversation(TinyLife-Objects-Person_TinyLife-Actions-ActionType)-person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that wants to converse with us  
  
<a name='TinyLife-Actions-OutOfTownAction-CanEnqueueConversation(TinyLife-Objects-Person_TinyLife-Actions-ActionType)-type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type of action that should be enqueued  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not enqueueing a social action is possible  
