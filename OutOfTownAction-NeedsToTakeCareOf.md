#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[OutOfTownAction](./OutOfTownAction.md 'TinyLife.Actions.OutOfTownAction')
## OutOfTownAction.NeedsToTakeCareOf Field
The needs that should automatically be taken care of while the person is out of town.  
A need gets taken care of in [AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./OutOfTownAction-AndThenUpdate(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Actions.OutOfTownAction.AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') if it is below 35%.  
Note that this value is not saved to disk, and should be provided by a subclass constructor.  
```csharp
protected readonly NeedType[] NeedsToTakeCareOf;
```
#### Field Value
[NeedType](./NeedType.md 'TinyLife.NeedType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
