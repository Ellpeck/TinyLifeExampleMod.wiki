#### [Tiny Life](Home 'Home')
### [TinyLife.Tools](TinyLife-Tools 'TinyLife.Tools').[FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool')
## FurnitureTool.ForceWallsUp() Method
Returns whether the [WallDisplay](WallDisplay 'TinyLife.WallDisplay') should be forcibly changed by this tool.  
If it shouldn't be changed, null should be returned. Otherwise, the required [WallDisplay](WallDisplay 'TinyLife.WallDisplay') should be returned.  
```csharp
public override System.Nullable<TinyLife.WallDisplay> ForceWallsUp();
```
#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[WallDisplay](WallDisplay 'TinyLife.WallDisplay')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The required wall display, or null if the default should be used  
