#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[GetAndSitDownAction](GetAndSitDownAction 'TinyLife.Actions.GetAndSitDownAction')
## GetAndSitDownAction.GetIconObject() Method
Returns the map object that is displayed in the action queue in the top left of the screen.  
Note that this value is ignored if this action's type has a [Texture](ActionType-TypeSettings-Texture 'TinyLife.Actions.ActionType.TypeSettings.Texture').  
By default, the [GetActionObject&lt;T&gt;()](ActionInfo-GetActionObject-T-() 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()') is returned.  
```csharp
public override TinyLife.Objects.MapObject GetIconObject();
```
#### Returns
[MapObject](MapObject 'TinyLife.Objects.MapObject')  
The icon object  
