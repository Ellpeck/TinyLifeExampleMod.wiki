#### [Tiny Life](Home 'Home')
### [TinyLife.Skills](TinyLife_Skills 'TinyLife.Skills')
## Quality Enum
An enumeration for qualitites of objects like [TinyLife.Objects.FurnitureType.CustomPainting](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.CustomPainting 'TinyLife.Objects.FurnitureType.CustomPainting').  
To receive a random quality based on a person's [Skill](Skill 'TinyLife.Skills.Skill') level, use [GetRandomQuality(Person, Random, bool, bool)](SkillType#TinyLife_Skills_SkillType_GetRandomQuality(TinyLife_Objects_Person_System_Random_bool_bool) 'TinyLife.Skills.SkillType.GetRandomQuality(TinyLife.Objects.Person, System.Random, bool, bool)').  
```csharp
public enum Quality

```
#### Fields
<a name='TinyLife_Skills_Quality_Average'></a>
`Average` 1  
A quality for objects that have an average quality  
  
<a name='TinyLife_Skills_Quality_Good'></a>
`Good` 2  
A quality for objects that have good quality  
  
<a name='TinyLife_Skills_Quality_Great'></a>
`Great` 3  
A quality for objects that have great quality  
  
<a name='TinyLife_Skills_Quality_Masterpiece'></a>
`Masterpiece` 5  
A quality for objects that are masterpieces.  
When an object with this quality is created, a [Notifications](Notifications 'TinyLife.Uis.Notifications') notification should be displayed to the user  
  
<a name='TinyLife_Skills_Quality_Perfect'></a>
`Perfect` 4  
A quality for objects that are considered perfect  
  
<a name='TinyLife_Skills_Quality_Terrible'></a>
`Terrible` 0  
A quality for objects that are terrible  
  
