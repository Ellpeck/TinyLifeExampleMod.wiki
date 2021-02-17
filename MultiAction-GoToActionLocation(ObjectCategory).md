#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[MultiAction](./MultiAction.md 'TinyLife.Actions.MultiAction')
## MultiAction.GoToActionLocation(TinyLife.Objects.ObjectCategory) Method
A helper method intended to be used with [CreateFirstActions()](./MultiAction-CreateFirstActions().md 'TinyLife.Actions.MultiAction.CreateFirstActions()') that only returns an instance of [TinyLife.Actions.ActionType.GoHere](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.GoHere 'TinyLife.Actions.ActionType.GoHere') for a [ToFreeActionSpot(TinyLife.Objects.ObjectCategory)](./ActionInfo-ToFreeActionSpot(ObjectCategory).md 'TinyLife.Actions.ActionInfo.ToFreeActionSpot(TinyLife.Objects.ObjectCategory)')  
```csharp
protected System.Collections.Generic.IEnumerable<TinyLife.Actions.Action> GoToActionLocation(TinyLife.Objects.ObjectCategory context=TinyLife.Objects.ObjectCategory.Nothing);
```
#### Parameters
<a name='TinyLife-Actions-MultiAction-GoToActionLocation(TinyLife-Objects-ObjectCategory)-context'></a>
`context` [ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory')  
The context that the action spot to go to needs to have. Defaults to [Nothing](./ObjectCategory.md#ObjectCategory-Nothing 'TinyLife.Objects.ObjectCategory.Nothing').  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Action](./Action.md 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set containinng a "go here" action if there is a free action spot, or an empty set if there is not  
