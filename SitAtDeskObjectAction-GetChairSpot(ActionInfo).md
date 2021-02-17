#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[SitAtDeskObjectAction](./SitAtDeskObjectAction.md 'TinyLife.Actions.SitAtDeskObjectAction')
## SitAtDeskObjectAction.GetChairSpot(TinyLife.Actions.ActionInfo) Method
Helper method that returns the first valid action spot of the chair returned in [GetChair(TinyLife.Actions.ActionInfo)](./SitAtDeskObjectAction-GetChair(ActionInfo).md 'TinyLife.Actions.SitAtDeskObjectAction.GetChair(TinyLife.Actions.ActionInfo)')  
```csharp
public static TinyLife.Actions.ActionInfo GetChairSpot(TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife-Actions-SitAtDeskObjectAction-GetChairSpot(TinyLife-Actions-ActionInfo)-info'></a>
`info` [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')  
The action info  
  
#### Returns
[ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')  
An action info, or null if there is none or there is no chair  
