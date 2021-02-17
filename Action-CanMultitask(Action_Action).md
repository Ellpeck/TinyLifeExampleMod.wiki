#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.CanMultitask(TinyLife.Actions.Action, TinyLife.Actions.Action) Method
A utility method that can be used whether the two [Action](./Action.md 'TinyLife.Actions.Action') instances can currently be invoked together.  
Internally, this checks if both actions return true on [CanMultitask(TinyLife.Actions.Action)](./Action-CanMultitask(Action).md 'TinyLife.Actions.Action.CanMultitask(TinyLife.Actions.Action)').  
```csharp
public static bool CanMultitask(TinyLife.Actions.Action a1, TinyLife.Actions.Action a2);
```
#### Parameters
<a name='TinyLife-Actions-Action-CanMultitask(TinyLife-Actions-Action_TinyLife-Actions-Action)-a1'></a>
`a1` [Action](./Action.md 'TinyLife.Actions.Action')  
The first action  
  
<a name='TinyLife-Actions-Action-CanMultitask(TinyLife-Actions-Action_TinyLife-Actions-Action)-a2'></a>
`a2` [Action](./Action.md 'TinyLife.Actions.Action')  
The second action  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the two actions can be multi-tasked  
