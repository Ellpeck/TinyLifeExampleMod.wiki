#### [Tiny Life](Home 'Home')
### [TinyLife](TinyLife 'TinyLife')
## PersonalityType Class
A personality type is a trait that a [Person](Person 'TinyLife.Objects.Person') can have.  
Each personality type is meant to influence the person's behavior and abilities slightly in a certain way.  
```csharp
public class PersonalityType
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; PersonalityType  
### Constructors
<a name='TinyLife_PersonalityType_PersonalityType(string_MLEM_Textures_TextureRegion_TinyLife_PersonalityType__)'></a>
## PersonalityType.PersonalityType(string, TextureRegion, PersonalityType[]) Constructor
Creates a new personality type with the given name  
```csharp
public PersonalityType(string name, MLEM.Textures.TextureRegion texture, params TinyLife.PersonalityType[] disallowedOthers);
```
#### Parameters
<a name='TinyLife_PersonalityType_PersonalityType(string_MLEM_Textures_TextureRegion_TinyLife_PersonalityType__)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of this personality type
  
<a name='TinyLife_PersonalityType_PersonalityType(string_MLEM_Textures_TextureRegion_TinyLife_PersonalityType__)_texture'></a>
`texture` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The icon texture for this personality type
  
<a name='TinyLife_PersonalityType_PersonalityType(string_MLEM_Textures_TextureRegion_TinyLife_PersonalityType__)_disallowedOthers'></a>
`disallowedOthers` [PersonalityType](PersonalityType 'TinyLife.PersonalityType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
A set of personality types that cannot be applied together with this one
  
  
### Fields
<a name='TinyLife_PersonalityType_AmountPerPerson'></a>
## PersonalityType.AmountPerPerson Field
The amount of personality types that each [Person](Person 'TinyLife.Objects.Person') can have  
```csharp
public const int AmountPerPerson = 2;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_PersonalityType_DisallowedOthers'></a>
## PersonalityType.DisallowedOthers Field
A set of personality types that cannot be applied together with this one  
```csharp
public readonly PersonalityType[] DisallowedOthers;
```
#### Field Value
[PersonalityType](PersonalityType 'TinyLife.PersonalityType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_PersonalityType_Name'></a>
## PersonalityType.Name Field
The name of this personality type.  
As this is used for [Types](PersonalityType#TinyLife_PersonalityType_Types 'TinyLife.PersonalityType.Types'), this name needs to be unique across all installed mods.  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_PersonalityType_Texture'></a>
## PersonalityType.Texture Field
The icon texture for this personality type  
```csharp
public readonly TextureRegion Texture;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_PersonalityType_Types'></a>
## PersonalityType.Types Field
A registry of all of the personality types in the game.  
Use [Register(PersonalityType)](PersonalityType#TinyLife_PersonalityType_Register(TinyLife_PersonalityType) 'TinyLife.PersonalityType.Register(TinyLife.PersonalityType)') to register custom personality types.  
```csharp
public static readonly IDictionary<string,PersonalityType> Types;
```
#### Field Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[PersonalityType](PersonalityType 'TinyLife.PersonalityType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
  
### Properties
<a name='TinyLife_PersonalityType_BoostedSkills'></a>
## PersonalityType.BoostedSkills Property
A flag of [SkillCategory](SkillCategory 'TinyLife.Skills.SkillCategory') values that represent the skills that are boosted by this personality type.  
This value only has an effect if [BoostedSkillsModifier](PersonalityType#TinyLife_PersonalityType_BoostedSkillsModifier 'TinyLife.PersonalityType.BoostedSkillsModifier') is set as well.  
```csharp
public TinyLife.Skills.SkillCategory BoostedSkills { get; set; }
```
#### Property Value
[SkillCategory](SkillCategory 'TinyLife.Skills.SkillCategory')
  
<a name='TinyLife_PersonalityType_BoostedSkillsModifier'></a>
## PersonalityType.BoostedSkillsModifier Property
The amount that the [BoostedSkills](PersonalityType#TinyLife_PersonalityType_BoostedSkills 'TinyLife.PersonalityType.BoostedSkills') are boosted by.  
If this value is set to 0.1, for example, any skill gain will be multiplied by 1 + 0.1 (= 1.1).  
```csharp
public float BoostedSkillsModifier { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
### Methods
<a name='TinyLife_PersonalityType_Register(TinyLife_PersonalityType)'></a>
## PersonalityType.Register(PersonalityType) Method
Registers this personality type to the [Types](PersonalityType#TinyLife_PersonalityType_Types 'TinyLife.PersonalityType.Types') registry  
```csharp
public static TinyLife.PersonalityType Register(TinyLife.PersonalityType type);
```
#### Parameters
<a name='TinyLife_PersonalityType_Register(TinyLife_PersonalityType)_type'></a>
`type` [PersonalityType](PersonalityType 'TinyLife.PersonalityType')  
The personality type to register
  
#### Returns
[PersonalityType](PersonalityType 'TinyLife.PersonalityType')  
The personality type, for chaining
  
