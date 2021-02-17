#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[TalkAction](./TalkAction.md 'TinyLife.Actions.TalkAction').[TalkAction.TalkSettings](./TalkAction-TalkSettings.md 'TinyLife.Actions.TalkAction.TalkSettings')
## TalkAction.TalkSettings.Evaluate(TinyLife.Actions.SocialAction) Method
Evaluates these [TalkAction.TalkSettings](./TalkAction-TalkSettings.md 'TinyLife.Actions.TalkAction.TalkSettings') after a [TalkAction](./TalkAction.md 'TinyLife.Actions.TalkAction') has completed.  
This method causes friendship and romance to be added to the involved people's [Relationship](./Relationship.md 'TinyLife.Relationship'), adds the [GainedSkill](./TalkAction-TalkSettings-GainedSkill.md 'TinyLife.Actions.TalkAction.TalkSettings.GainedSkill') etc.  
This method is automatically called in [TalkAction](./TalkAction.md 'TinyLife.Actions.TalkAction').  
```csharp
public void Evaluate(TinyLife.Actions.SocialAction action);
```
#### Parameters
<a name='TinyLife-Actions-TalkAction-TalkSettings-Evaluate(TinyLife-Actions-SocialAction)-action'></a>
`action` [SocialAction](./SocialAction.md 'TinyLife.Actions.SocialAction')  
The action  
  
