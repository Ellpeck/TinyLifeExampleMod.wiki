#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions')
## ComputerAction Class
A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  
```csharp
public abstract class ComputerAction : TinyLife.Actions.SitAtDeskObjectAction
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; [SitAtDeskObjectAction](SitAtDeskObjectAction 'TinyLife.Actions.SitAtDeskObjectAction') &#129106; ComputerAction  
### Methods
- [AndThenInitialize()](ComputerAction-AndThenInitialize() 'TinyLife.Actions.ComputerAction.AndThenInitialize()')
- [AndThenOnCompleted(TinyLife.Actions.Action.CompletionType)](ComputerAction-AndThenOnCompleted(CompletionType) 'TinyLife.Actions.ComputerAction.AndThenOnCompleted(TinyLife.Actions.Action.CompletionType)')
- [AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](ComputerAction-AndThenUpdate(GameTime_TimeSpan_GameSpeed) 'TinyLife.Actions.ComputerAction.AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
