#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.OnCompleted(TinyLife.Actions.Action.CompletionType) Method
This method is called when this action [IsCompleted()](./Action-IsCompleted().md 'TinyLife.Actions.Action.IsCompleted()'), or if it is canceled from an outside source.  
Note that, if this method is called as a result of [IsCompleted()](./Action-IsCompleted().md 'TinyLife.Actions.Action.IsCompleted()'), the [Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType') passed will be the same.  
```csharp
public virtual void OnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife-Actions-Action-OnCompleted(TinyLife-Actions-Action-CompletionType)-type'></a>
`type` [Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')  
The type that this action completed with  
  
