#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Skills](./TinyLife-Skills.md 'TinyLife.Skills')
## SkillType Class
A skill is an ability that a [Person](./Person.md 'TinyLife.Objects.Person') can have which influences their behavior in some way.  
The SkillType class contains underlying data for a [Skill](./Skill.md 'TinyLife.Skills.Skill') instance, like its name and maximum level.  
```csharp
public class SkillType
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; SkillType  
### Constructors
- [SkillType(string, MLEM.Textures.TextureRegion, int, TinyLife.Skills.SkillCategory)](./SkillType-SkillType(string_TextureRegion_int_SkillCategory).md 'TinyLife.Skills.SkillType.SkillType(string, MLEM.Textures.TextureRegion, int, TinyLife.Skills.SkillCategory)')
### Fields
- [Categories](./SkillType-Categories.md 'TinyLife.Skills.SkillType.Categories')
- [MaxLevel](./SkillType-MaxLevel.md 'TinyLife.Skills.SkillType.MaxLevel')
- [Name](./SkillType-Name.md 'TinyLife.Skills.SkillType.Name')
- [Texture](./SkillType-Texture.md 'TinyLife.Skills.SkillType.Texture')
- [Types](./SkillType-Types.md 'TinyLife.Skills.SkillType.Types')
### Methods
- [GetRandomQuality(TinyLife.Objects.Person, System.Random, bool, bool)](./SkillType-GetRandomQuality(Person_Random_bool_bool).md 'TinyLife.Skills.SkillType.GetRandomQuality(TinyLife.Objects.Person, System.Random, bool, bool)')
- [Register(TinyLife.Skills.SkillType)](./SkillType-Register(SkillType).md 'TinyLife.Skills.SkillType.Register(TinyLife.Skills.SkillType)')
