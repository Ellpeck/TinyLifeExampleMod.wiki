#### [Tiny Life](Home 'Home')
### [TinyLife.Skills](TinyLife_Skills 'TinyLife.Skills')
## SkillCategory Enum
A flag enumeration that determines the categories that a [SkillType](SkillType 'TinyLife.Skills.SkillType') has  
```csharp
public enum SkillCategory

```
#### Fields
<a name='TinyLife_Skills_SkillCategory_Creative'></a>
`Creative` 1  
A skill category for skills that require creativity.  
Skills in this category are boosted by the [TinyLife.PersonalityType.Creative](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.PersonalityType.Creative 'TinyLife.PersonalityType.Creative') personality type.  
  
<a name='TinyLife_Skills_SkillCategory_Logical'></a>
`Logical` 2  
A skill category for skills that require logical thinking  
  
<a name='TinyLife_Skills_SkillCategory_None'></a>
`None` 0  
A skill category for skills that fit into none of the other categories  
  
<a name='TinyLife_Skills_SkillCategory_Physical'></a>
`Physical` 8  
A skill category for skills that are physical in nature.  
Skilled in this category are boosted by the [TinyLife.Skills.SkillType.Fitness](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Skills.SkillType.Fitness 'TinyLife.Skills.SkillType.Fitness') skill and are affected negatively by the [TinyLife.Emotions.EmotionType.Stunned](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Stunned 'TinyLife.Emotions.EmotionType.Stunned') emotion.  
  
<a name='TinyLife_Skills_SkillCategory_Social'></a>
`Social` 4  
A skill category for skills that are related to social interaction.  
Skills in this category are boosted by the [TinyLife.PersonalityType.Likeable](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.PersonalityType.Likeable 'TinyLife.PersonalityType.Likeable') and [TinyLife.PersonalityType.Mean](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.PersonalityType.Mean 'TinyLife.PersonalityType.Mean') personality types.  
  
