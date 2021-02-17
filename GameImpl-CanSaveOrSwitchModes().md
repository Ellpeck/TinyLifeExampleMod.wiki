#### [Tiny Life](./Home.md 'Home')
### [TinyLife](./TinyLife.md 'TinyLife').[GameImpl](./GameImpl.md 'TinyLife.GameImpl')
## GameImpl.CanSaveOrSwitchModes() Method
Returns whether the game can currently save or if [SwitchGameMode(TinyLife.GameImpl.GameMode)](./GameImpl-SwitchGameMode(GameMode).md 'TinyLife.GameImpl.SwitchGameMode(TinyLife.GameImpl.GameMode)') is allowed to be used right now.  
The return value is influenced by [CanSaveOrSwitchModes()](./Tool-CanSaveOrSwitchModes().md 'TinyLife.Tools.Tool.CanSaveOrSwitchModes()') and [AreRequirementsMet()](./Lot-AreRequirementsMet().md 'TinyLife.World.Lot.AreRequirementsMet()').  
```csharp
public bool CanSaveOrSwitchModes();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether we can save or switch modes right now  
