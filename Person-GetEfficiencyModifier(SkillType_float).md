#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.GetEfficiencyModifier(TinyLife.Skills.SkillType, float) Method
Returns a multiplier (which will be close to 1) of how "efficiently" this person currently works and moves.  
This value is influenced by the level of the passed [skill](#TinyLife-Objects-Person-GetEfficiencyModifier(TinyLife-Skills-SkillType_float)-skill 'TinyLife.Objects.Person.GetEfficiencyModifier(TinyLife.Skills.SkillType, float).skill') as well as this person's [Emotion](./Person-Emotion.md 'TinyLife.Objects.Person.Emotion') and [PersonalityTypes](./Person-PersonalityTypes.md 'TinyLife.Objects.Person.PersonalityTypes').  
```csharp
public float GetEfficiencyModifier(TinyLife.Skills.SkillType skill=null, float levelModifier=0.1f);
```
#### Parameters
<a name='TinyLife-Objects-Person-GetEfficiencyModifier(TinyLife-Skills-SkillType_float)-skill'></a>
`skill` [SkillType](./SkillType.md 'TinyLife.Skills.SkillType')  
A skill that optionally influences the efficiency  
  
<a name='TinyLife-Objects-Person-GetEfficiencyModifier(TinyLife-Skills-SkillType_float)-levelModifier'></a>
`levelModifier` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount that each [skill](#TinyLife-Objects-Person-GetEfficiencyModifier(TinyLife-Skills-SkillType_float)-skill 'TinyLife.Objects.Person.GetEfficiencyModifier(TinyLife.Skills.SkillType, float).skill') level should influence the efficiency by. Defaults to 0.1.  
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The person's efficiency, which is a value close to or equal to 1  
