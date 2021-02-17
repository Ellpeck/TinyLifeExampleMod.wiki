#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Tools](./TinyLife-Tools.md 'TinyLife.Tools').[Tool](./Tool.md 'TinyLife.Tools.Tool')
## Tool.ForceWallsUp() Method
Returns whether the [WallDisplay](./WallDisplay.md 'TinyLife.WallDisplay') should be forcibly changed by this tool.  
If it shouldn't be changed, null should be returned. Otherwise, the required [WallDisplay](./WallDisplay.md 'TinyLife.WallDisplay') should be returned.  
```csharp
public virtual System.Nullable<TinyLife.WallDisplay> ForceWallsUp();
```
#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[WallDisplay](./WallDisplay.md 'TinyLife.WallDisplay')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The required wall display, or null if the default should be used  
