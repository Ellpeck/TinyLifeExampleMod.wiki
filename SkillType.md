#### [Tiny Life](Home 'Home')
### [TinyLife.Skills](TinyLife_Skills 'TinyLife.Skills')
## SkillType Class
A skill is an ability that a [Person](Person 'TinyLife.Objects.Person') can have which influences their behavior in some way.  
The SkillType class contains underlying data for a [Skill](Skill 'TinyLife.Skills.Skill') instance, like its name and maximum level.  
```csharp
public class SkillType
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; SkillType  
### Constructors
<a name='TinyLife_Skills_SkillType_SkillType(string_MLEM_Textures_TextureRegion_int_TinyLife_Skills_SkillCategory)'></a>
## SkillType.SkillType(string, TextureRegion, int, SkillCategory) Constructor
Creates a new skill type with the given settings  
```csharp
public SkillType(string name, MLEM.Textures.TextureRegion texture, int maxLevel, TinyLife.Skills.SkillCategory categories);
```
#### Parameters
<a name='TinyLife_Skills_SkillType_SkillType(string_MLEM_Textures_TextureRegion_int_TinyLife_Skills_SkillCategory)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The skill's name
  
<a name='TinyLife_Skills_SkillType_SkillType(string_MLEM_Textures_TextureRegion_int_TinyLife_Skills_SkillCategory)_texture'></a>
`texture` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The skill's icon
  
<a name='TinyLife_Skills_SkillType_SkillType(string_MLEM_Textures_TextureRegion_int_TinyLife_Skills_SkillCategory)_maxLevel'></a>
`maxLevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The skill's maximum level. Should be 5 or 10 for consistency.
  
<a name='TinyLife_Skills_SkillType_SkillType(string_MLEM_Textures_TextureRegion_int_TinyLife_Skills_SkillCategory)_categories'></a>
`categories` [SkillCategory](SkillCategory 'TinyLife.Skills.SkillCategory')  
A combined flag of categories that this skill has
  
  
### Fields
<a name='TinyLife_Skills_SkillType_Categories'></a>
## SkillType.Categories Field
The [SkillCategory](SkillCategory 'TinyLife.Skills.SkillCategory') combined flag that this skill type has.  
The skill categories it has are used to determine skill gain from things like the [TinyLife.PersonalityType.Creative](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.PersonalityType.Creative 'TinyLife.PersonalityType.Creative') personality type.  
```csharp
public readonly SkillCategory Categories;
```
#### Field Value
[SkillCategory](SkillCategory 'TinyLife.Skills.SkillCategory')
  
<a name='TinyLife_Skills_SkillType_MaxLevel'></a>
## SkillType.MaxLevel Field
The maximum level that this skill can reach.  
Most skills should default to 5 or 10 for consistency.  
```csharp
public readonly int MaxLevel;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Skills_SkillType_Name'></a>
## SkillType.Name Field
The name of this skill type  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Skills_SkillType_Texture'></a>
## SkillType.Texture Field
The texture region of this skill type's icon  
```csharp
public readonly TextureRegion Texture;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_Skills_SkillType_Types'></a>
## SkillType.Types Field
A registry of all skill types that exist in the game and mods.  
Use [Register(SkillType)](SkillType#TinyLife_Skills_SkillType_Register(TinyLife_Skills_SkillType) 'TinyLife.Skills.SkillType.Register(TinyLife.Skills.SkillType)') to register custom skill types.  
```csharp
public static readonly IDictionary<string,SkillType> Types;
```
#### Field Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[SkillType](SkillType 'TinyLife.Skills.SkillType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
  
### Methods
<a name='TinyLife_Skills_SkillType_GetRandomQuality(TinyLife_Objects_Person_System_Random_bool_bool)'></a>
## SkillType.GetRandomQuality(Person, Random, bool, bool) Method
Returns a semi-randomly generated [Quality](Quality 'TinyLife.Skills.Quality') for the given [Person](Person 'TinyLife.Objects.Person') based on their level of this skill.  
The higher the skill level is, the more likely it is for higher qualities to be returned.  
```csharp
public TinyLife.Skills.Quality GetRandomQuality(TinyLife.Objects.Person person, System.Random random, bool modifyEmotions=true, bool alwaysAllowAverage=false);
```
#### Parameters
<a name='TinyLife_Skills_SkillType_GetRandomQuality(TinyLife_Objects_Person_System_Random_bool_bool)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that has this skill
  
<a name='TinyLife_Skills_SkillType_GetRandomQuality(TinyLife_Objects_Person_System_Random_bool_bool)_random'></a>
`random` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
The random that should be used for calculation
  
<a name='TinyLife_Skills_SkillType_GetRandomQuality(TinyLife_Objects_Person_System_Random_bool_bool)_modifyEmotions'></a>
`modifyEmotions` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the given person should receive emotions based on the quality, defaults to true
  
<a name='TinyLife_Skills_SkillType_GetRandomQuality(TinyLife_Objects_Person_System_Random_bool_bool)_alwaysAllowAverage'></a>
`alwaysAllowAverage` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not [Average](Quality#TinyLife_Skills_Quality_Average 'TinyLife.Skills.Quality.Average') should always be part of the random choice, defaults to false
  
#### Returns
[Quality](Quality 'TinyLife.Skills.Quality')  
A random quality based on the person's skill level
  
<a name='TinyLife_Skills_SkillType_Register(TinyLife_Skills_SkillType)'></a>
## SkillType.Register(SkillType) Method
Registers a new [SkillType](SkillType 'TinyLife.Skills.SkillType') to the [Types](SkillType#TinyLife_Skills_SkillType_Types 'TinyLife.Skills.SkillType.Types') registry  
```csharp
public static TinyLife.Skills.SkillType Register(TinyLife.Skills.SkillType type);
```
#### Parameters
<a name='TinyLife_Skills_SkillType_Register(TinyLife_Skills_SkillType)_type'></a>
`type` [SkillType](SkillType 'TinyLife.Skills.SkillType')  
The type to register
  
#### Returns
[SkillType](SkillType 'TinyLife.Skills.SkillType')  
The registered type, for chaining
  
