#### [Tiny Life](Home 'Home')
## TinyLife Namespace

| Classes | |
| :--- | :--- |
| [GameImpl](GameImpl 'TinyLife.GameImpl') | The main class for Tiny Life, which houses a set of important game-wide properties.<br/> |
| [Localization](Localization 'TinyLife.Localization') | A class that houses the currently loaded language as well as allows for switching the currently selected language<br/> |
| [Need](Need 'TinyLife.Need') | A need is a desire that a [Person](Person 'TinyLife.Objects.Person') can have to a given extent, defined by [Value](Need#TinyLife_Need_Value 'TinyLife.Need.Value').<br/>Each need is instantiated through its associated [NeedType](NeedType 'TinyLife.NeedType').<br/> |
| [NeedType](NeedType 'TinyLife.NeedType') | A need is a desire that a [Person](Person 'TinyLife.Objects.Person') can have to a given extent.<br/>To register a custom need type, use [Register(NeedType)](NeedType#TinyLife_NeedType_Register(TinyLife_NeedType) 'TinyLife.NeedType.Register(TinyLife.NeedType)').<br/> |
| [Options](Options 'TinyLife.Options') | The game's options, which are displayed in the [TinyLife.Uis.OptionsMenu.Initialize(MLEM.Ui.UiSystem,System.Boolean,System.Boolean)](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Uis.OptionsMenu.Initialize#TinyLife_Uis_OptionsMenu_Initialize_MLEM_Ui_UiSystem,System_Boolean,System_Boolean_ 'TinyLife.Uis.OptionsMenu.Initialize(MLEM.Ui.UiSystem,System.Boolean,System.Boolean)') menu and saved to disk<br/> |
| [PerSaveOptions](PerSaveOptions 'TinyLife.PerSaveOptions') | The game's per-save options, which are displayed in the [TinyLife.Uis.OptionsMenu.Initialize(MLEM.Ui.UiSystem,System.Boolean,System.Boolean)](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Uis.OptionsMenu.Initialize#TinyLife_Uis_OptionsMenu_Initialize_MLEM_Ui_UiSystem,System_Boolean,System_Boolean_ 'TinyLife.Uis.OptionsMenu.Initialize(MLEM.Ui.UiSystem,System.Boolean,System.Boolean)') menu and saved to disk.<br/>Note that [Instance](PerSaveOptions#TinyLife_PerSaveOptions_Instance 'TinyLife.PerSaveOptions.Instance') is null if there is no [Map](GameImpl#TinyLife_GameImpl_Map 'TinyLife.GameImpl.Map') loaded.<br/> |
| [PersonalityType](PersonalityType 'TinyLife.PersonalityType') | A personality type is a trait that a [Person](Person 'TinyLife.Objects.Person') can have.<br/>Each personality type is meant to influence the person's behavior and abilities slightly in a certain way.<br/> |
| [Relationship](Relationship 'TinyLife.Relationship') | A relationship is a connection between two [Person](Person 'TinyLife.Objects.Person') objects.<br/>It should be noted that a relationship is not always the same between a person and the linked [OtherPerson](Relationship#TinyLife_Relationship_OtherPerson 'TinyLife.Relationship.OtherPerson').<br/>What this means is that A can have a good relationship to B, but B can have a less good relationship to A.<br/> |

| Enums | |
| :--- | :--- |
| [GameImpl.GameMode](GameImpl_GameMode 'TinyLife.GameImpl.GameMode') | An enumeration that contains values representing the different game modes the game can be in<br/> |
| [GameSpeed](GameSpeed 'TinyLife.GameSpeed') | An enumeration of all possible game speeds.<br/>The value of each value is the amount that the game's speed is multiplied with.<br/> |
| [GenealogyType](GenealogyType 'TinyLife.GenealogyType') | An enumeration that represents the type that a [Relationship](Relationship 'TinyLife.Relationship')'s genealogy can have.<br/>Note that these typs are deliberately gender-neutral.<br/> |
| [LnCategory](LnCategory 'TinyLife.LnCategory') | An enumeration that contains a set of localization categories.<br/>These categories are represented in a localization file as JSON objects with the given names.<br/> |
| [RelationshipType](RelationshipType 'TinyLife.RelationshipType') | An enumeration type that represents the type that a [Relationship](Relationship 'TinyLife.Relationship') can have.<br/>These are ordered by their "goodness", with closer and more familiar relationship types having higher values.<br/> |
| [Set](Set 'TinyLife.Set') | An enumeration that represents all of the sets of the game.<br/>Sets are groups of themed game content whose art were created by an artist from the community.<br/> |
| [WallDisplay](WallDisplay 'TinyLife.WallDisplay') | The possible modes that a [Wall](Wall 'TinyLife.World.Wall') and [Roof](Roof 'TinyLife.World.Roof') can display in.<br/>The ordering of this enumeration is based on how much of the walls (and roofs) can be seen.<br/> |
