#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType')
## ActionType.GetMatchingActions(TinyLife.Objects.ObjectCategory) Method
Returns a set of actions that match any the given [ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory') flag values.  
No check occurs that determines whether or not the action is valid in any given circumstance, other than the category.  
```csharp
public static System.Collections.Generic.IEnumerable<TinyLife.Actions.ActionType> GetMatchingActions(TinyLife.Objects.ObjectCategory contextFlags);
```
#### Parameters
<a name='TinyLife-Actions-ActionType-GetMatchingActions(TinyLife-Objects-ObjectCategory)-contextFlags'></a>
`contextFlags` [ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory')  
The categories that should be checked, can be a combined flag  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[ActionType](./ActionType.md 'TinyLife.Actions.ActionType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of action types that match the given flag  
