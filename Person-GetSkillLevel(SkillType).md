#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[Person](Person 'TinyLife.Objects.Person')
## Person.GetSkillLevel(TinyLife.Skills.SkillType) Method
Returns the level of the [Skill](Skill 'TinyLife.Skills.Skill') of the given type that this person has.  
If this person does not have the given skill, 0 is returned.  
```csharp
public int GetSkillLevel(TinyLife.Skills.SkillType type);
```
#### Parameters
<a name='TinyLife-Objects-Person-GetSkillLevel(TinyLife-Skills-SkillType)-type'></a>
`type` [SkillType](SkillType 'TinyLife.Skills.SkillType')  
The type of skill to query  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The person's skill level  
