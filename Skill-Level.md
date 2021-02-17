#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Skills](./TinyLife-Skills.md 'TinyLife.Skills').[Skill](./Skill.md 'TinyLife.Skills.Skill')
## Skill.Level Property
The current level of this skill. Note that this value never goes beyond [MaxLevel](./SkillType-MaxLevel.md 'TinyLife.Skills.SkillType.MaxLevel').  
To modify this value, use [Gain(TinyLife.Objects.Person, float)](./Skill-Gain(Person_float).md 'TinyLife.Skills.Skill.Gain(TinyLife.Objects.Person, float)') or [GainSkill(TinyLife.Skills.SkillType, float, TinyLife.GameSpeed)](./Person-GainSkill(SkillType_float_GameSpeed).md 'TinyLife.Objects.Person.GainSkill(TinyLife.Skills.SkillType, float, TinyLife.GameSpeed)').  
```csharp
public int Level { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
