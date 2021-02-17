#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.Sit(TinyLife.Objects.Furniture, TinyLife.GameSpeed) Method
A helper method that causes the [Person](./Action-Person.md 'TinyLife.Actions.Action.Person') to sit on the given object.  
This method causes the action spot to be occupied and the person's [CurrentPose](./Person-CurrentPose.md 'TinyLife.Objects.Person.CurrentPose') to be changed to [Sitting](./Person-Pose.md#Person-Pose-Sitting 'TinyLife.Objects.Person.Pose.Sitting').  
Additionally, the [TinyLife.NeedType.Energy](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.NeedType.Energy 'TinyLife.NeedType.Energy') need is restored a little bit.  
Note that this method has to be called every [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./Action-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Actions.Action.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame for the person to stay sat down.  
```csharp
protected bool Sit(TinyLife.Objects.Furniture chair, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife-Actions-Action-Sit(TinyLife-Objects-Furniture_TinyLife-GameSpeed)-chair'></a>
`chair` [Furniture](./Furniture.md 'TinyLife.Objects.Furniture')  
The chair to sit on  
  
<a name='TinyLife-Actions-Action-Sit(TinyLife-Objects-Furniture_TinyLife-GameSpeed)-speed'></a>
`speed` [GameSpeed](./GameSpeed.md 'TinyLife.GameSpeed')  
The current game speed  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the chair can be sat on  
