#### [Tiny Life](Home 'Home')
## TinyLife Namespace
### Classes

***
[GameImpl](GameImpl 'TinyLife.GameImpl')

The main class for Tiny Life, which houses a set of important game-wide properties.  

***
[Localization](Localization 'TinyLife.Localization')

A class that houses the currently loaded language as well as allows for switching the currently selected language  

***
[Need](Need 'TinyLife.Need')

A need is a desire that a [Person](Person 'TinyLife.Objects.Person') can have to a given extent, defined by [Value](Need#TinyLife_Need_Value 'TinyLife.Need.Value').  
Each need is instantiated through its associated [NeedType](NeedType 'TinyLife.NeedType').  

***
[NeedType](NeedType 'TinyLife.NeedType')

A need is a desire that a [Person](Person 'TinyLife.Objects.Person') can have to a given extent.  
To register a custom need type, use [Register(NeedType)](NeedType#TinyLife_NeedType_Register(TinyLife_NeedType) 'TinyLife.NeedType.Register(TinyLife.NeedType)').  

***
[Options](Options 'TinyLife.Options')

The game's options, which are displayed in the [TinyLife.Uis.Menus.InitializeOptions(MLEM.Ui.UiSystem,System.Boolean,System.Boolean)](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Uis.Menus.InitializeOptions#TinyLife_Uis_Menus_InitializeOptions_MLEM_Ui_UiSystem,System_Boolean,System_Boolean_ 'TinyLife.Uis.Menus.InitializeOptions(MLEM.Ui.UiSystem,System.Boolean,System.Boolean)') menu and saved to disk  

***
[PerSaveOptions](PerSaveOptions 'TinyLife.PerSaveOptions')

The game's per-save options, which are displayed in the [TinyLife.Uis.Menus.InitializeOptions(MLEM.Ui.UiSystem,System.Boolean,System.Boolean)](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Uis.Menus.InitializeOptions#TinyLife_Uis_Menus_InitializeOptions_MLEM_Ui_UiSystem,System_Boolean,System_Boolean_ 'TinyLife.Uis.Menus.InitializeOptions(MLEM.Ui.UiSystem,System.Boolean,System.Boolean)') menu and saved to disk.  
Note that [Instance](PerSaveOptions#TinyLife_PerSaveOptions_Instance 'TinyLife.PerSaveOptions.Instance') is null if there is no [Map](GameImpl#TinyLife_GameImpl_Map 'TinyLife.GameImpl.Map') loaded.  

***
[PersonalityType](PersonalityType 'TinyLife.PersonalityType')

A personality type is a trait that a [Person](Person 'TinyLife.Objects.Person') can have.  
Each personality type is meant to influence the person's behavior and abilities slightly in a certain way.  

***
[Relationship](Relationship 'TinyLife.Relationship')

A relationship is a connection between two [Person](Person 'TinyLife.Objects.Person') objects.  
It should be noted that a relationship is not always the same between a person and the linked [OtherPerson](Relationship#TinyLife_Relationship_OtherPerson 'TinyLife.Relationship.OtherPerson').  
What this means is that A can have a good relationship to B, but B can have a less good relationship to A.  
### Enums

***
[GameImpl.GameMode](GameImpl_GameMode 'TinyLife.GameImpl.GameMode')

An enumeration that contains values representing the different game modes the game can be in  

***
[GameSpeed](GameSpeed 'TinyLife.GameSpeed')

An enumeration of all possible game speeds.  
The value of each value is the amount that the game's speed is multiplied with.  

***
[GenealogyType](GenealogyType 'TinyLife.GenealogyType')

An enumeration that represents the type that a [Relationship](Relationship 'TinyLife.Relationship')'s genealogy can have.  
Note that these typs are deliberately gender-neutral.  

***
[LnCategory](LnCategory 'TinyLife.LnCategory')

An enumeration that contains a set of localization categories.  
These categories are represented in a localization file as JSON objects with the given names.  

***
[RelationshipType](RelationshipType 'TinyLife.RelationshipType')

An enumeration type that represents the type that a [Relationship](Relationship 'TinyLife.Relationship') can have  

***
[WallDisplay](WallDisplay 'TinyLife.WallDisplay')

The possible modes that a [Wall](Wall 'TinyLife.World.Wall') and [Roof](Roof 'TinyLife.World.Roof') can display in.  
The ordering of this enumeration is based on how much of the walls (and roofs) can be seen.  
