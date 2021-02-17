#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.CompleteIfNeedFull(TinyLife.NeedType, TinyLife.Actions.Action.CompletionType) Method
A helper method that returns [Completed](./Action-CompletionType.md#Action-CompletionType-Completed 'TinyLife.Actions.Action.CompletionType.Completed') if the given [Need](./Need.md 'TinyLife.Need')'s value is at [Max](./Need-Max.md 'TinyLife.Need.Max').  
```csharp
protected TinyLife.Actions.Action.CompletionType CompleteIfNeedFull(TinyLife.NeedType type, TinyLife.Actions.Action.CompletionType els=TinyLife.Actions.Action.CompletionType.Active);
```
#### Parameters
<a name='TinyLife-Actions-Action-CompleteIfNeedFull(TinyLife-NeedType_TinyLife-Actions-Action-CompletionType)-type'></a>
`type` [NeedType](./NeedType.md 'TinyLife.NeedType')  
The need that should be completed  
  
<a name='TinyLife-Actions-Action-CompleteIfNeedFull(TinyLife-NeedType_TinyLife-Actions-Action-CompletionType)-els'></a>
`els` [Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')  
The action type that is returned if the need is not completed. [Active](./Action-CompletionType.md#Action-CompletionType-Active 'TinyLife.Actions.Action.CompletionType.Active') by default.  
  
#### Returns
[Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')  
The appropriate completion type  
