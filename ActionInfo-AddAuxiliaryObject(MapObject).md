#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')
## ActionInfo.AddAuxiliaryObject(TinyLife.Objects.MapObject) Method
Adds an additional object that, along with the [ActionObject](./ActionInfo-ActionObject.md 'TinyLife.Actions.ActionInfo.ActionObject'), is involved in this action.  
Adding an auxiliary object causes [GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory)](./ActionInfo-GetInvolvedObjects-T-(ObjectCategory).md 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory)') to consider it, as well as [ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)](./MapObject-ActionUpdate(Action_GameTime_TimeSpan_GameSpeed_bool).md 'TinyLife.Objects.MapObject.ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)') to be called for it.  
```csharp
public void AddAuxiliaryObject(TinyLife.Objects.MapObject o);
```
#### Parameters
<a name='TinyLife-Actions-ActionInfo-AddAuxiliaryObject(TinyLife-Objects-MapObject)-o'></a>
`o` [MapObject](./MapObject.md 'TinyLife.Objects.MapObject')  
The object to add  
  
