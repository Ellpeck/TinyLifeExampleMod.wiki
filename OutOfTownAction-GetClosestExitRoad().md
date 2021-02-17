#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[OutOfTownAction](./OutOfTownAction.md 'TinyLife.Actions.OutOfTownAction')
## OutOfTownAction.GetClosestExitRoad() Method
Returns the point of the road that is at the edge of the map and the [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') that the map border is in, and is also closest to the [Person](./Person.md 'TinyLife.Objects.Person').  
Since every map is expected to have at least one exit road, no checking is done to ensure that one exists.  
```csharp
protected (Microsoft.Xna.Framework.Point,MLEM.Misc.Direction2) GetClosestExitRoad();
```
#### Returns
[System.ValueTuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
The closest exit road  
