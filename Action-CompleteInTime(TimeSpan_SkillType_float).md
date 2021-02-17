#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.CompleteInTime(System.TimeSpan, TinyLife.Skills.SkillType, float) Method
A helper method that returns [Completed](./Action-CompletionType.md#Action-CompletionType-Completed 'TinyLife.Actions.Action.CompletionType.Completed') if the given [time](#TinyLife-Actions-Action-CompleteInTime(System-TimeSpan_TinyLife-Skills-SkillType_float)-time 'TinyLife.Actions.Action.CompleteInTime(System.TimeSpan, TinyLife.Skills.SkillType, float).time') has passed.  
This method makes use of [GetEfficiencyModifier(TinyLife.Skills.SkillType, float)](./Person-GetEfficiencyModifier(SkillType_float).md 'TinyLife.Objects.Person.GetEfficiencyModifier(TinyLife.Skills.SkillType, float)') to return true faster or slower based on the person's current mood and skill levels.  
```csharp
protected TinyLife.Actions.Action.CompletionType CompleteInTime(System.TimeSpan time, TinyLife.Skills.SkillType skill=null, float levelModifier=0.1f);
```
#### Parameters
<a name='TinyLife-Actions-Action-CompleteInTime(System-TimeSpan_TinyLife-Skills-SkillType_float)-time'></a>
`time` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The (total!) amount of time after which this action should be completed  
  
<a name='TinyLife-Actions-Action-CompleteInTime(System-TimeSpan_TinyLife-Skills-SkillType_float)-skill'></a>
`skill` [SkillType](./SkillType.md 'TinyLife.Skills.SkillType')  
A skill that optionally influences the completion time  
  
<a name='TinyLife-Actions-Action-CompleteInTime(System-TimeSpan_TinyLife-Skills-SkillType_float)-levelModifier'></a>
`levelModifier` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount that each [skill](#TinyLife-Actions-Action-CompleteInTime(System-TimeSpan_TinyLife-Skills-SkillType_float)-skill 'TinyLife.Actions.Action.CompleteInTime(System.TimeSpan, TinyLife.Skills.SkillType, float).skill') level should influence the returned time by. Defaults to 0.1.  
  
#### Returns
[Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')  
  
