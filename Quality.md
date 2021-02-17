#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Skills](./TinyLife-Skills.md 'TinyLife.Skills')
## Quality Enum
An enumeration for qualitites of objects like [TinyLife.Objects.FurnitureType.CustomPainting](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.CustomPainting 'TinyLife.Objects.FurnitureType.CustomPainting').  
To receive a random quality based on a person's [Skill](./Skill.md 'TinyLife.Skills.Skill') level, use [GetRandomQuality(TinyLife.Objects.Person, System.Random, bool, bool)](./SkillType-GetRandomQuality(Person_Random_bool_bool).md 'TinyLife.Skills.SkillType.GetRandomQuality(TinyLife.Objects.Person, System.Random, bool, bool)').  
```csharp
public enum Quality
```
### Fields
<a name='Quality-Terrible'></a>
`Terrible` 0  
A quality for objects that are terrible  
  
<a name='Quality-Average'></a>
`Average` 1  
A quality for objects that have an average quality  
  
<a name='Quality-Good'></a>
`Good` 2  
A quality for objects that have good quality  
  
<a name='Quality-Great'></a>
`Great` 3  
A quality for objects that have great quality  
  
<a name='Quality-Perfect'></a>
`Perfect` 4  
A quality for objects that are considered perfect  
  
<a name='Quality-Masterpiece'></a>
`Masterpiece` 5  
A quality for objects that are masterpieces.  
When an object with this quality is created, a [Notifications](./Notifications.md 'TinyLife.Uis.Notifications') notification should be displayed to the user  
  
