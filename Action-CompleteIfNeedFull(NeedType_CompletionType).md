#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[Action](Action 'TinyLife.Actions.Action')
## Action.CompleteIfNeedFull(TinyLife.NeedType, TinyLife.Actions.Action.CompletionType) Method
A helper method that returns [Completed](Action-CompletionType#Action-CompletionType-Completed 'TinyLife.Actions.Action.CompletionType.Completed') if the given [Need](Need 'TinyLife.Need')'s value is at [Max](Need-Max 'TinyLife.Need.Max').  
```csharp
protected TinyLife.Actions.Action.CompletionType CompleteIfNeedFull(TinyLife.NeedType type, TinyLife.Actions.Action.CompletionType els=TinyLife.Actions.Action.CompletionType.Active);
```
#### Parameters
<a name='TinyLife-Actions-Action-CompleteIfNeedFull(TinyLife-NeedType_TinyLife-Actions-Action-CompletionType)-type'></a>
`type` [NeedType](NeedType 'TinyLife.NeedType')  
The need that should be completed  
  
<a name='TinyLife-Actions-Action-CompleteIfNeedFull(TinyLife-NeedType_TinyLife-Actions-Action-CompletionType)-els'></a>
`els` [Action.CompletionType](Action-CompletionType 'TinyLife.Actions.Action.CompletionType')  
The action type that is returned if the need is not completed. [Active](Action-CompletionType#Action-CompletionType-Active 'TinyLife.Actions.Action.CompletionType.Active') by default.  
  
#### Returns
[Action.CompletionType](Action-CompletionType 'TinyLife.Actions.Action.CompletionType')  
The appropriate completion type  
