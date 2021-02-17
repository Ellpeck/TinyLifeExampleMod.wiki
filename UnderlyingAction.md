#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions')
## UnderlyingAction Class
An UnderlyingAction is a class that can instantiate a single [Action](./UnderlyingAction-Action.md 'TinyLife.Actions.UnderlyingAction.Action') that will be executed as part of the action it is used in.  
Note that, when using this class, [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./UnderlyingAction-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Actions.UnderlyingAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') and [Validate(TinyLife.Objects.Person)](./UnderlyingAction-Validate(Person).md 'TinyLife.Actions.UnderlyingAction.Validate(TinyLife.Objects.Person)') have to be called in the appropriate places.  
```csharp
public class UnderlyingAction
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; UnderlyingAction  
### Properties
- [Action](./UnderlyingAction-Action.md 'TinyLife.Actions.UnderlyingAction.Action')
### Methods
- [Initialize(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)](./UnderlyingAction-Initialize(ActionType_ActionInfo).md 'TinyLife.Actions.UnderlyingAction.Initialize(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./UnderlyingAction-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Actions.UnderlyingAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [Validate(TinyLife.Objects.Person)](./UnderlyingAction-Validate(Person).md 'TinyLife.Actions.UnderlyingAction.Validate(TinyLife.Objects.Person)')
