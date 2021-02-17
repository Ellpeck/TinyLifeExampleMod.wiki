#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.FindPathAsync(Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point, MLEM.Pathfinding.AStar&lt;Microsoft.Xna.Framework.Point&gt;.GetCost, System.Nullable&lt;bool&gt;) Method
Finds a path asynchronously using the A* pathfinding algorithm.  
Note that the found path is not automatically embarked on.  
Usually, this method should not be used, but [GoHereAction](./GoHereAction.md 'TinyLife.Actions.GoHereAction') should be used instead.  
```csharp
public System.Threading.Tasks.Task<System.Collections.Generic.Stack<Microsoft.Xna.Framework.Point>> FindPathAsync(Microsoft.Xna.Framework.Point start, Microsoft.Xna.Framework.Point goal, MLEM.Pathfinding.AStar<Microsoft.Xna.Framework.Point>.GetCost costFunction=null, System.Nullable<bool> allowDiagonals=null);
```
#### Parameters
<a name='TinyLife-Objects-Person-FindPathAsync(Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point_MLEM-Pathfinding-AStar-Microsoft-Xna-Framework-Point--GetCost_System-Nullable-bool-)-start'></a>
`start` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The start tile position  
  
<a name='TinyLife-Objects-Person-FindPathAsync(Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point_MLEM-Pathfinding-AStar-Microsoft-Xna-Framework-Point--GetCost_System-Nullable-bool-)-goal'></a>
`goal` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The goal tile position  
  
<a name='TinyLife-Objects-Person-FindPathAsync(Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point_MLEM-Pathfinding-AStar-Microsoft-Xna-Framework-Point--GetCost_System-Nullable-bool-)-costFunction'></a>
`costFunction` [MLEM.Pathfinding.AStar.GetCost&lt;](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Pathfinding.AStar-1+GetCost 'MLEM.Pathfinding.AStar`1+GetCost')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Pathfinding.AStar-1+GetCost 'MLEM.Pathfinding.AStar`1+GetCost')  
The function to use for determining the cost of tiles  
  
<a name='TinyLife-Objects-Person-FindPathAsync(Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point_MLEM-Pathfinding-AStar-Microsoft-Xna-Framework-Point--GetCost_System-Nullable-bool-)-allowDiagonals'></a>
`allowDiagonals` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
Whether diagonal movement should be allowed  
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[System.Collections.Generic.Stack&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Stack-1 'System.Collections.Generic.Stack`1')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Stack-1 'System.Collections.Generic.Stack`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
A task that, when completed, returns the path found or an empty stack if there is none  
