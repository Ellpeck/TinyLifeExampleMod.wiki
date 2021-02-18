#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[TellPeopleToLeaveRoomAction](TellPeopleToLeaveRoomAction 'TinyLife.Actions.TellPeopleToLeaveRoomAction')
## TellPeopleToLeaveRoomAction.OnCompleted(TinyLife.Actions.Action.CompletionType) Method
This method is called when this action [IsCompleted()](Action-IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), or if it is canceled from an outside source.  
Note that, if this method is called as a result of [IsCompleted()](Action-IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), the [Action.CompletionType](Action-CompletionType 'TinyLife.Actions.Action.CompletionType') passed will be the same.  
```csharp
public override void OnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife-Actions-TellPeopleToLeaveRoomAction-OnCompleted(TinyLife-Actions-Action-CompletionType)-type'></a>
`type` [Action.CompletionType](Action-CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type that this action completed with  
  
