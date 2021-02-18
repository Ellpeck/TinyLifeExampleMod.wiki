#### [Tiny Life](Home 'Home')
### [TinyLife](TinyLife 'TinyLife').[Options](Options 'TinyLife.Options')
## Options.WallMode Property
The currently selected [WallMode](Options-WallMode 'TinyLife.Options.WallMode').  
Note that this value does not always return the wall mode that has been selected by the user:  
If [Mode](GameImpl-Mode 'TinyLife.GameImpl.Mode') is [SelectHousehold](GameImpl-GameMode#GameImpl-GameMode-SelectHousehold 'TinyLife.GameImpl.GameMode.SelectHousehold'), [Roofs](WallDisplay#WallDisplay-Roofs 'TinyLife.WallDisplay.Roofs') is returned.  
If the [CurrentTool](GameImpl-CurrentTool 'TinyLife.GameImpl.CurrentTool') overrides [ForceWallsUp()](Tool-ForceWallsUp() 'TinyLife.Tools.Tool.ForceWallsUp()'), that value is returned.  
```csharp
public TinyLife.WallDisplay WallMode { get; set; }
```
#### Property Value
[WallDisplay](WallDisplay 'TinyLife.WallDisplay')  
