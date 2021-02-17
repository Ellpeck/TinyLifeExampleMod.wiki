#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[PathfindAction](./PathfindAction.md 'TinyLife.Actions.PathfindAction')
## PathfindAction.FindPath(Microsoft.Xna.Framework.Point) Method
A method called by [Initialize()](./PathfindAction-Initialize().md 'TinyLife.Actions.PathfindAction.Initialize()') to start finding a path to the given goal location.  
```csharp
protected abstract System.Threading.Tasks.Task<System.Collections.Generic.Stack<Microsoft.Xna.Framework.Point>> FindPath(Microsoft.Xna.Framework.Point goal);
```
#### Parameters
<a name='TinyLife-Actions-PathfindAction-FindPath(Microsoft-Xna-Framework-Point)-goal'></a>
`goal` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The goal location  
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[System.Collections.Generic.Stack&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Stack-1 'System.Collections.Generic.Stack`1')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Stack-1 'System.Collections.Generic.Stack`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
A task that, when finished, returns a path  
