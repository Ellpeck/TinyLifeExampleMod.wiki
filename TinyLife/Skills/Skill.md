# [Skill](./Skill.md)

Namespace: [TinyLife]() > [Skills]()

Assembly: Tiny Life.dll

## Summary
A skill is an ability that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can have which influences their behavior in some way.  Skill instances are created from their corresponding [SkillType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillType.md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Skill ( [`SkillType`](./SkillType.md) ) | Creates a new skill instance from the given [SkillType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillType.md). | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Type | The underlying [SkillType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillType.md) that this skill instance originates from | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Level | The current level of this skill. Note that this value never goes beyond [MaxLevel](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillType.md).  To modify this value, use [Single)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Skill/Gain(TinyLife/Objects/Person,System/Single).md) or [GameSpeed)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person/GainSkill(TinyLife/Skills/SkillType,System/Single,TinyLife/GameSpeed).md). | 
| PointPercentage | The percentage of [PointsToNextLevel](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Skill.md) out of the required [GetRequiredPointsToNextLevel](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Skill/GetRequiredPointsToNextLevel.md).  Obviously, this value goes between 0 and 1. | 
| PointsToNextLevel | The amount of skill points that are required until the next [Level](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Skill.md) is reached.  To modify this value, use [Single)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Skill/Gain(TinyLife/Objects/Person,System/Single).md) or [GameSpeed)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person/GainSkill(TinyLife/Skills/SkillType,System/Single,TinyLife/GameSpeed).md). | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Gain ( [`Person`](./../Objects/Person.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) | Causes the given person to gain a certain amount of points of this skill.  Note that [GameSpeed)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person/GainSkill(TinyLife/Skills/SkillType,System/Single,TinyLife/GameSpeed).md) is preferred to this method. | 
| GetRequiredPointsToNextLevel (  ) | Returns the amount of skill points that is required to reach the next level.  This value is depenedent on the current [Level](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Skill.md), meaning higher skill levels are harder to reach. | 


