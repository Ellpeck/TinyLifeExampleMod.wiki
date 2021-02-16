# [CharacterCreator](./CharacterCreator.md)

Namespace: [TinyLife]() > [Uis]()

Assembly: Tiny Life.dll

## Summary
The character creator is displayed when a person (or household) is being edited in terms of their [Clothes](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes.md) and [PersonalityType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/PersonalityType.md)s.

## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CanSwitchPeople (  ) | Returns whether or not this character creator instance currently allows switching the selected character.  The return value is based on the selected person's [FullName](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) and [PersonalityTypes](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md). | 


## Static Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Active | The currently displayed [CharacterCreator](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Uis/CharacterCreator.md) instance, or null if the character editor is closed | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CreatePerson ( [`Map`](./../World/Map.md), [`Household`](./../World/Household.md) ) | Creates a new [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) instance on the given map with the given lot.  The person is placed at the top left corner of the lot.  A few settings, like their animation and portrait, are additionally set up. | 
| Open ( [`Person`](./../Objects/Person.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Opens a new [CharacterCreator](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Uis/CharacterCreator.md) for the given person (and their household). | 


