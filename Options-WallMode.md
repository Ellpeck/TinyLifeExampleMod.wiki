#### [Tiny Life](./Home.md 'Home')
### [TinyLife](./TinyLife.md 'TinyLife').[Options](./Options.md 'TinyLife.Options')
## Options.WallMode Property
The currently selected [WallMode](./Options-WallMode.md 'TinyLife.Options.WallMode').  
Note that this value does not always return the wall mode that has been selected by the user:  
If [Mode](./GameImpl-Mode.md 'TinyLife.GameImpl.Mode') is [SelectHousehold](./GameImpl-GameMode.md#GameImpl-GameMode-SelectHousehold 'TinyLife.GameImpl.GameMode.SelectHousehold'), [Roofs](./WallDisplay.md#WallDisplay-Roofs 'TinyLife.WallDisplay.Roofs') is returned.  
If the [CurrentTool](./GameImpl-CurrentTool.md 'TinyLife.GameImpl.CurrentTool') overrides [ForceWallsUp()](./Tool-ForceWallsUp().md 'TinyLife.Tools.Tool.ForceWallsUp()'), that value is returned.  
```csharp
public TinyLife.WallDisplay WallMode { get; set; }
```
#### Property Value
[WallDisplay](./WallDisplay.md 'TinyLife.WallDisplay')  
