#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.HasSkillLevel(TinyLife.Skills.SkillType, int) Method
Returns whether this person has a [Skill](./Skill.md 'TinyLife.Skills.Skill') of the given type and whether its value is high enough.  
```csharp
public bool HasSkillLevel(TinyLife.Skills.SkillType type, int level);
```
#### Parameters
<a name='TinyLife-Objects-Person-HasSkillLevel(TinyLife-Skills-SkillType_int)-type'></a>
`type` [SkillType](./SkillType.md 'TinyLife.Skills.SkillType')  
The type of skill to query  
  
<a name='TinyLife-Objects-Person-HasSkillLevel(TinyLife-Skills-SkillType_int)-level'></a>
`level` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The level that the skill has to be  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the person has this skill level, false otherwise  
