#### [Tiny Life](Home 'Home')
### [TinyLife](TinyLife 'TinyLife').[GameImpl](GameImpl 'TinyLife.GameImpl')
## GameImpl.CanSaveOrSwitchModes() Method
Returns whether the game can currently save or if [SwitchGameMode(TinyLife.GameImpl.GameMode)](GameImpl-SwitchGameMode(GameMode) 'TinyLife.GameImpl.SwitchGameMode(TinyLife.GameImpl.GameMode)') is allowed to be used right now.  
The return value is influenced by [CanSaveOrSwitchModes()](Tool-CanSaveOrSwitchModes() 'TinyLife.Tools.Tool.CanSaveOrSwitchModes()') and [AreRequirementsMet()](Lot-AreRequirementsMet() 'TinyLife.World.Lot.AreRequirementsMet()').  
```csharp
public bool CanSaveOrSwitchModes();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether we can save or switch modes right now  
