#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.Skills Field
This person's [Skill](./Skill.md 'TinyLife.Skills.Skill') data.  
To access this collection efficiently, use [TinyLife.Objects.Person.GetSkill(TinyLife.Skills.SkillType)](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.Person.GetSkill#TinyLife_Objects_Person_GetSkill_TinyLife_Skills_SkillType_ 'TinyLife.Objects.Person.GetSkill(TinyLife.Skills.SkillType)'), [GetSkillLevel(TinyLife.Skills.SkillType)](./Person-GetSkillLevel(SkillType).md 'TinyLife.Objects.Person.GetSkillLevel(TinyLife.Skills.SkillType)') and [GainSkill(TinyLife.Skills.SkillType, float, TinyLife.GameSpeed)](./Person-GainSkill(SkillType_float_GameSpeed).md 'TinyLife.Objects.Person.GainSkill(TinyLife.Skills.SkillType, float, TinyLife.GameSpeed)').  
```csharp
public readonly Dictionary<string,Skill> Skills;
```
#### Field Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[Skill](./Skill.md 'TinyLife.Skills.Skill')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')  
