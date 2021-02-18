#### [Tiny Life](Home 'Home')
### [TinyLife](TinyLife 'TinyLife').[GameImpl](GameImpl 'TinyLife.GameImpl')
## GameImpl.CanBeExtremelyFast() Method
Returns whether the game allows changing the speed to [ExtremelyFast](GameSpeed#GameSpeed-ExtremelyFast 'TinyLife.GameSpeed.ExtremelyFast') at the current time.  
If this returns true, and [Speed](GameImpl-Speed 'TinyLife.GameImpl.Speed') is set to [VeryFast](GameSpeed#GameSpeed-VeryFast 'TinyLife.GameSpeed.VeryFast'), the [ExtremelyFast](GameSpeed#GameSpeed-ExtremelyFast 'TinyLife.GameSpeed.ExtremelyFast') speed is automatically engaged.  
```csharp
public bool CanBeExtremelyFast();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the game can become extremely fast  
