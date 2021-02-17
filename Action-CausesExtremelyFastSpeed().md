#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.CausesExtremelyFastSpeed() Method
Returns true if this action, while it [IsCurrent](./Action-IsCurrent.md 'TinyLife.Actions.Action.IsCurrent'), should cause the [ExtremelyFast](./GameSpeed.md#GameSpeed-ExtremelyFast 'TinyLife.GameSpeed.ExtremelyFast') speed to be available.  
By default, this method returns false.  
```csharp
public virtual bool CausesExtremelyFastSpeed();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the extremely fast speed should be available  
