#### [Tiny Life](Home 'Home')
### [TinyLife.Uis](TinyLife_Uis 'TinyLife.Uis')
## CharacterCreator Class
The character creator is displayed when a person (or household) is being edited in terms of their [Clothes](Clothes 'TinyLife.Objects.Clothes') and [PersonalityType](PersonalityType 'TinyLife.PersonalityType')s.  
```csharp
public class CharacterCreator
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CharacterCreator  
### Fields
<a name='TinyLife_Uis_CharacterCreator_MaxHouseholdSize'></a>
## CharacterCreator.MaxHouseholdSize Field
The maximum amount of people allowed in one household at a time.  
This is a constant that is set to 8.  
```csharp
public const int MaxHouseholdSize = 8;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Uis_CharacterCreator_MaxOutfitAmount'></a>
## CharacterCreator.MaxOutfitAmount Field
The maximum amount of outfits that any given person can have.  
This is a constant that is set to 10.  
```csharp
public const int MaxOutfitAmount = 10;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
### Properties
<a name='TinyLife_Uis_CharacterCreator_Active'></a>
## CharacterCreator.Active Property
The currently displayed [CharacterCreator](CharacterCreator 'TinyLife.Uis.CharacterCreator') instance, or null if the character editor is closed  
```csharp
public static TinyLife.Uis.CharacterCreator Active { get; set; }
```
#### Property Value
[CharacterCreator](CharacterCreator 'TinyLife.Uis.CharacterCreator')
  
### Methods
<a name='TinyLife_Uis_CharacterCreator_CanSwitchPeople()'></a>
## CharacterCreator.CanSwitchPeople() Method
Returns whether or not this character creator instance currently allows switching the selected character.  
The return value is based on the selected person's [FullName](Person#TinyLife_Objects_Person_FullName 'TinyLife.Objects.Person.FullName') and [PersonalityTypes](Person#TinyLife_Objects_Person_PersonalityTypes 'TinyLife.Objects.Person.PersonalityTypes').  
```csharp
public bool CanSwitchPeople();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether we can currently switch the active person
  
<a name='TinyLife_Uis_CharacterCreator_CreatePerson(TinyLife_World_Map_TinyLife_World_Household)'></a>
## CharacterCreator.CreatePerson(Map, Household) Method
Creates a new [Person](Person 'TinyLife.Objects.Person') instance on the given map with the given lot.  
The person is placed at the top left corner of the lot.  
A few settings, like their animation and portrait, are additionally set up.  
```csharp
public static TinyLife.Objects.Person CreatePerson(TinyLife.World.Map map, TinyLife.World.Household household);
```
#### Parameters
<a name='TinyLife_Uis_CharacterCreator_CreatePerson(TinyLife_World_Map_TinyLife_World_Household)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to place the person on
  
<a name='TinyLife_Uis_CharacterCreator_CreatePerson(TinyLife_World_Map_TinyLife_World_Household)_household'></a>
`household` [Household](Household 'TinyLife.World.Household')  
The household to add the person to
  
#### Returns
[Person](Person 'TinyLife.Objects.Person')  
The created person instance
  
<a name='TinyLife_Uis_CharacterCreator_Open(TinyLife_Objects_Person_bool)'></a>
## CharacterCreator.Open(Person, bool) Method
Opens a new [CharacterCreator](CharacterCreator 'TinyLife.Uis.CharacterCreator') for the given person (and their household).  
```csharp
public static void Open(TinyLife.Objects.Person person, bool full);
```
#### Parameters
<a name='TinyLife_Uis_CharacterCreator_Open(TinyLife_Objects_Person_bool)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to open in the character creator
  
<a name='TinyLife_Uis_CharacterCreator_Open(TinyLife_Objects_Person_bool)_full'></a>
`full` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If this value is true, editing the person's name, skin and eye color and personality is possible
  
  
