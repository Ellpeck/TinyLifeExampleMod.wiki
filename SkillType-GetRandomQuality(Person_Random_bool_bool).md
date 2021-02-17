#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Skills](./TinyLife-Skills.md 'TinyLife.Skills').[SkillType](./SkillType.md 'TinyLife.Skills.SkillType')
## SkillType.GetRandomQuality(TinyLife.Objects.Person, System.Random, bool, bool) Method
Returns a semi-randomly generated [Quality](./Quality.md 'TinyLife.Skills.Quality') for the given [Person](./Person.md 'TinyLife.Objects.Person') based on their level of this skill.  
The higher the skill level is, the more likely it is for higher qualities to be returned.  
```csharp
public TinyLife.Skills.Quality GetRandomQuality(TinyLife.Objects.Person person, System.Random random, bool modifyEmotions=true, bool alwaysAllowAverage=false);
```
#### Parameters
<a name='TinyLife-Skills-SkillType-GetRandomQuality(TinyLife-Objects-Person_System-Random_bool_bool)-person'></a>
`person` [Person](./Person.md 'TinyLife.Objects.Person')  
The person that has this skill  
  
<a name='TinyLife-Skills-SkillType-GetRandomQuality(TinyLife-Objects-Person_System-Random_bool_bool)-random'></a>
`random` [System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')  
The random that should be used for calculation  
  
<a name='TinyLife-Skills-SkillType-GetRandomQuality(TinyLife-Objects-Person_System-Random_bool_bool)-modifyEmotions'></a>
`modifyEmotions` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the given person should receive emotions based on the quality, defaults to true  
  
<a name='TinyLife-Skills-SkillType-GetRandomQuality(TinyLife-Objects-Person_System-Random_bool_bool)-alwaysAllowAverage'></a>
`alwaysAllowAverage` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not [Average](./Quality.md#Quality-Average 'TinyLife.Skills.Quality.Average') should always be part of the random choice, defaults to false  
  
#### Returns
[Quality](./Quality.md 'TinyLife.Skills.Quality')  
A random quality based on the person's skill level  
