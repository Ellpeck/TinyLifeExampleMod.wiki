#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Uis](./TinyLife-Uis.md 'TinyLife.Uis').[CharacterCreator](./CharacterCreator.md 'TinyLife.Uis.CharacterCreator')
## CharacterCreator.CanSwitchPeople() Method
Returns whether or not this character creator instance currently allows switching the selected character.  
The return value is based on the selected person's [FullName](./Person-FullName.md 'TinyLife.Objects.Person.FullName') and [PersonalityTypes](./Person-PersonalityTypes.md 'TinyLife.Objects.Person.PersonalityTypes').  
```csharp
public bool CanSwitchPeople();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether we can currently switch the active person  
