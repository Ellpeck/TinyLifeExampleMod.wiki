#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture')
## BreakableFurniture.ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool) Method
This method is called when an [Action](Action 'TinyLife.Actions.Action') that this object is involved in updates, which is every [Microsoft.Xna.Framework.Game.Update(Microsoft.Xna.Framework.GameTime)](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Game.Update#Microsoft_Xna_Framework_Game_Update_Microsoft_Xna_Framework_GameTime_ 'Microsoft.Xna.Framework.Game.Update(Microsoft.Xna.Framework.GameTime)') frame.  
This object counts as involved in the action if its [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')'s [GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory)](ActionInfo-GetInvolvedObjects-T-(ObjectCategory) 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory)') includes this object  
```csharp
public override void ActionUpdate(TinyLife.Actions.Action action, Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed, bool isAuxiliary);
```
#### Parameters
<a name='TinyLife-Objects-BreakableFurniture-ActionUpdate(TinyLife-Actions-Action_Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_bool)-action'></a>
`action` [Action](Action 'TinyLife.Actions.Action')  
The action  
  
<a name='TinyLife-Objects-BreakableFurniture-ActionUpdate(TinyLife-Actions-Action_Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_bool)-time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time  
  
<a name='TinyLife-Objects-BreakableFurniture-ActionUpdate(TinyLife-Actions-Action_Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_bool)-passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time  
  
<a name='TinyLife-Objects-BreakableFurniture-ActionUpdate(TinyLife-Actions-Action_Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_bool)-speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed setting  
  
<a name='TinyLife-Objects-BreakableFurniture-ActionUpdate(TinyLife-Actions-Action_Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_bool)-isAuxiliary'></a>
`isAuxiliary` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this object counts as an auxiliary object. If this value is false, the object is th e[ActionObject](ActionInfo-ActionObject 'TinyLife.Actions.ActionInfo.ActionObject')  
  
