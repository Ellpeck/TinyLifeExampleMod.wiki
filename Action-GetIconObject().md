#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[Action](Action 'TinyLife.Actions.Action')
## Action.GetIconObject() Method
Returns the map object that is displayed in the action queue in the top left of the screen.  
Note that this value is ignored if this action's type has a [Texture](ActionType-TypeSettings-Texture 'TinyLife.Actions.ActionType.TypeSettings.Texture').  
By default, the [GetActionObject&lt;T&gt;()](ActionInfo-GetActionObject-T-() 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()') is returned.  
```csharp
public virtual TinyLife.Objects.MapObject GetIconObject();
```
#### Returns
[MapObject](MapObject 'TinyLife.Objects.MapObject')  
The icon object  
