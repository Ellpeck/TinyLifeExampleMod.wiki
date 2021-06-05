#### [Tiny Life](Home 'Home')
### [TinyLife.Skills](TinyLife_Skills 'TinyLife.Skills')
## Skill Class
A skill is an ability that a [Person](Person 'TinyLife.Objects.Person') can have which influences their behavior in some way.  
Skill instances are created from their corresponding [SkillType](SkillType 'TinyLife.Skills.SkillType').  
```csharp
public class Skill
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Skill  
### Constructors
<a name='TinyLife_Skills_Skill_Skill(TinyLife_Skills_SkillType)'></a>
## Skill.Skill(SkillType) Constructor
Creates a new skill instance from the given [SkillType](SkillType 'TinyLife.Skills.SkillType').  
```csharp
public Skill(TinyLife.Skills.SkillType type);
```
#### Parameters
<a name='TinyLife_Skills_Skill_Skill(TinyLife_Skills_SkillType)_type'></a>
`type` [SkillType](SkillType 'TinyLife.Skills.SkillType')  
The type of skill to construct
  
  
### Fields
<a name='TinyLife_Skills_Skill_Type'></a>
## Skill.Type Field
The underlying [SkillType](SkillType 'TinyLife.Skills.SkillType') that this skill instance originates from  
```csharp
public readonly SkillType Type;
```
#### Field Value
[SkillType](SkillType 'TinyLife.Skills.SkillType')
  
### Properties
<a name='TinyLife_Skills_Skill_Level'></a>
## Skill.Level Property
The current level of this skill. Note that this value never goes beyond [MaxLevel](SkillType#TinyLife_Skills_SkillType_MaxLevel 'TinyLife.Skills.SkillType.MaxLevel').  
To modify this value, use [Gain(Person, float)](Skill#TinyLife_Skills_Skill_Gain(TinyLife_Objects_Person_float) 'TinyLife.Skills.Skill.Gain(TinyLife.Objects.Person, float)') or [GainSkill(SkillType, float, GameSpeed)](Person#TinyLife_Objects_Person_GainSkill(TinyLife_Skills_SkillType_float_TinyLife_GameSpeed) 'TinyLife.Objects.Person.GainSkill(TinyLife.Skills.SkillType, float, TinyLife.GameSpeed)').  
```csharp
public int Level { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Skills_Skill_LevelPercentage'></a>
## Skill.LevelPercentage Property
The percentage of [Level](Skill#TinyLife_Skills_Skill_Level 'TinyLife.Skills.Skill.Level') out of the total [MaxLevel](SkillType#TinyLife_Skills_SkillType_MaxLevel 'TinyLife.Skills.SkillType.MaxLevel') that this skill can get to.  
This value is always between 0 and 1.  
```csharp
public float LevelPercentage { get; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Skills_Skill_PointPercentage'></a>
## Skill.PointPercentage Property
The percentage of [PointsToNextLevel](Skill#TinyLife_Skills_Skill_PointsToNextLevel 'TinyLife.Skills.Skill.PointsToNextLevel') out of the required [GetRequiredPointsToNextLevel()](Skill#TinyLife_Skills_Skill_GetRequiredPointsToNextLevel() 'TinyLife.Skills.Skill.GetRequiredPointsToNextLevel()').  
This value is always between 0 and 1.  
```csharp
public float PointPercentage { get; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Skills_Skill_PointsToNextLevel'></a>
## Skill.PointsToNextLevel Property
The amount of skill points that are required until the next [Level](Skill#TinyLife_Skills_Skill_Level 'TinyLife.Skills.Skill.Level') is reached.  
To modify this value, use [Gain(Person, float)](Skill#TinyLife_Skills_Skill_Gain(TinyLife_Objects_Person_float) 'TinyLife.Skills.Skill.Gain(TinyLife.Objects.Person, float)') or [GainSkill(SkillType, float, GameSpeed)](Person#TinyLife_Objects_Person_GainSkill(TinyLife_Skills_SkillType_float_TinyLife_GameSpeed) 'TinyLife.Objects.Person.GainSkill(TinyLife.Skills.SkillType, float, TinyLife.GameSpeed)').  
```csharp
public float PointsToNextLevel { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
### Methods
<a name='TinyLife_Skills_Skill_Gain(TinyLife_Objects_Person_float)'></a>
## Skill.Gain(Person, float) Method
Causes the given person to gain a certain amount of points of this skill.  
Note that [GainSkill(SkillType, float, GameSpeed)](Person#TinyLife_Objects_Person_GainSkill(TinyLife_Skills_SkillType_float_TinyLife_GameSpeed) 'TinyLife.Objects.Person.GainSkill(TinyLife.Skills.SkillType, float, TinyLife.GameSpeed)') is preferred to this method.  
```csharp
public void Gain(TinyLife.Objects.Person person, float amount);
```
#### Parameters
<a name='TinyLife_Skills_Skill_Gain(TinyLife_Objects_Person_float)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that has this skill
  
<a name='TinyLife_Skills_Skill_Gain(TinyLife_Objects_Person_float)_amount'></a>
`amount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount to gain the skill by
  
  
<a name='TinyLife_Skills_Skill_GetRequiredPointsToNextLevel()'></a>
## Skill.GetRequiredPointsToNextLevel() Method
Returns the amount of skill points that is required to reach the next level.  
This value is depenedent on the current [Level](Skill#TinyLife_Skills_Skill_Level 'TinyLife.Skills.Skill.Level'), meaning higher skill levels are harder to reach.  
```csharp
public int GetRequiredPointsToNextLevel();
```
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The points required for the next level
  
