#### [Tiny Life](Home 'Home')
### [TinyLife](TinyLife 'TinyLife')
## PerSaveOptions Class
The game's per-save options, which are displayed in the [TinyLife.Uis.Menus.InitializeOptions(MLEM.Ui.UiSystem,System.Boolean,System.Boolean)](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Uis.Menus.InitializeOptions#TinyLife_Uis_Menus_InitializeOptions_MLEM_Ui_UiSystem,System_Boolean,System_Boolean_ 'TinyLife.Uis.Menus.InitializeOptions(MLEM.Ui.UiSystem,System.Boolean,System.Boolean)') menu and saved to disk.  
Note that [Instance](PerSaveOptions#TinyLife_PerSaveOptions_Instance 'TinyLife.PerSaveOptions.Instance') is null if there is no [Map](GameImpl#TinyLife_GameImpl_Map 'TinyLife.GameImpl.Map') loaded.  
```csharp
public class PerSaveOptions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; PerSaveOptions  
### Fields
<a name='TinyLife_PerSaveOptions_DisableAiHousehold'></a>
## PerSaveOptions.DisableAiHousehold Field
Whether the AI of everyone in the [CurrentHousehold](GameImpl#TinyLife_GameImpl_CurrentHousehold 'TinyLife.GameImpl.CurrentHousehold') should be disabled or not  
```csharp
public bool DisableAiHousehold;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_PerSaveOptions_DisableAiSelected'></a>
## PerSaveOptions.DisableAiSelected Field
Whether the AI of the [SelectedPerson](PlayModeTool#TinyLife_Tools_PlayModeTool_SelectedPerson 'TinyLife.Tools.PlayModeTool.SelectedPerson') should be disabled or not  
```csharp
public bool DisableAiSelected;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
### Properties
<a name='TinyLife_PerSaveOptions_Instance'></a>
## PerSaveOptions.Instance Property
The static singleton instance of [PerSaveOptions](PerSaveOptions 'TinyLife.PerSaveOptions').  
Note that this value is null if there is no [Map](GameImpl#TinyLife_GameImpl_Map 'TinyLife.GameImpl.Map') loaded.  
```csharp
public static TinyLife.PerSaveOptions Instance { get; set; }
```
#### Property Value
[PerSaveOptions](PerSaveOptions 'TinyLife.PerSaveOptions')
  
### Methods
<a name='TinyLife_PerSaveOptions_Load(string)'></a>
## PerSaveOptions.Load(string) Method
Loads the options from the default options file path and stores them in [Instance](PerSaveOptions#TinyLife_PerSaveOptions_Instance 'TinyLife.PerSaveOptions.Instance').  
If there are no options in the default options file, a new instance is created.  
```csharp
public static void Load(string save);
```
#### Parameters
<a name='TinyLife_PerSaveOptions_Load(string)_save'></a>
`save` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
<a name='TinyLife_PerSaveOptions_Save(string)'></a>
## PerSaveOptions.Save(string) Method
Applies the currently selected options of this instance to the game  
```csharp
public void Save(string save);
```
#### Parameters
<a name='TinyLife_PerSaveOptions_Save(string)_save'></a>
`save` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
