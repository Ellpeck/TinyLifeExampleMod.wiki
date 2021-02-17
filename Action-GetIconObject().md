#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.GetIconObject() Method
Returns the map object that is displayed in the action queue in the top left of the screen.  
Note that this value is ignored if this action's type has a [Texture](./ActionType-TypeSettings-Texture.md 'TinyLife.Actions.ActionType.TypeSettings.Texture').  
By default, the [GetActionObject&lt;T&gt;()](./ActionInfo-GetActionObject-T-().md 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()') is returned.  
```csharp
public virtual TinyLife.Objects.MapObject GetIconObject();
```
#### Returns
[MapObject](./MapObject.md 'TinyLife.Objects.MapObject')  
The icon object  
