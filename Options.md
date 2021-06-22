#### [Tiny Life](Home 'Home')
### [TinyLife](TinyLife 'TinyLife')
## Options Class
The game's options, which are displayed in the [TinyLife.Uis.Menus.InitializeOptions(MLEM.Ui.UiSystem,System.Boolean,System.Boolean)](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Uis.Menus.InitializeOptions#TinyLife_Uis_Menus_InitializeOptions_MLEM_Ui_UiSystem,System_Boolean,System_Boolean_ 'TinyLife.Uis.Menus.InitializeOptions(MLEM.Ui.UiSystem,System.Boolean,System.Boolean)') menu and saved to disk  
```csharp
public class Options : MLEM.Misc.GenericDataHolder
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Options  
### Fields
<a name='TinyLife_Options_AutoSaveIntervalSeconds'></a>
## Options.AutoSaveIntervalSeconds Field
The auto-save interval in seconds.  
Note that this value should be set to 30, 60, 180, 300 or 600, as otherwise, the options menu will display it incorrectly.  
```csharp
public int AutoSaveIntervalSeconds;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Options_DisplayedHints'></a>
## Options.DisplayedHints Field
The [InGameHint](InGameHint 'TinyLife.Uis.InGameHint') objects that have already been displayed  
```csharp
public readonly HashSet<InGameHint> DisplayedHints;
```
#### Field Value
[System.Collections.Generic.HashSet&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')[InGameHint](InGameHint 'TinyLife.Uis.InGameHint')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.HashSet-1 'System.Collections.Generic.HashSet`1')
  
<a name='TinyLife_Options_Fullscreen'></a>
## Options.Fullscreen Field
Whether the game is currently in fullscreen mode  
```csharp
public bool Fullscreen;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Options_GameSpeeds'></a>
## Options.GameSpeeds Field
An array of all defined [GameSpeed](GameSpeed 'TinyLife.GameSpeed') values  
```csharp
public static readonly GameSpeed[] GameSpeeds;
```
#### Field Value
[GameSpeed](GameSpeed 'TinyLife.GameSpeed')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Options_KeyboardLighting'></a>
## Options.KeyboardLighting Field
Whether keyboard lighting should be enabled.  
This setting defaults to false, but can be enabled regardless of whether keyboard lighting is supported by the user's devices.  
```csharp
public bool KeyboardLighting;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Options_Language'></a>
## Options.Language Field
The currently selected language's language code.  
Determines the language used by [Localization](Localization 'TinyLife.Localization').  
```csharp
public string Language;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Options_SoundVolume'></a>
## Options.SoundVolume Field
The current sound volume as a percentage, ranging from 0 to 1  
```csharp
public float SoundVolume;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Options_UiScale'></a>
## Options.UiScale Field
A modifier that is applied to the game's [MLEM.Ui.UiSystem](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.UiSystem 'MLEM.Ui.UiSystem')'s [MLEM.Ui.UiSystem.GlobalScale](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.UiSystem.GlobalScale 'MLEM.Ui.UiSystem.GlobalScale')
```csharp
public float UiScale;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Options_VSync'></a>
## Options.VSync Field
Whether vertical synchronization is currently turned on  
```csharp
public bool VSync;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Options_WallDisplays'></a>
## Options.WallDisplays Field
An array of all defined [WallDisplay](WallDisplay 'TinyLife.WallDisplay') values  
```csharp
public static readonly WallDisplay[] WallDisplays;
```
#### Field Value
[WallDisplay](WallDisplay 'TinyLife.WallDisplay')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
### Properties
<a name='TinyLife_Options_Instance'></a>
## Options.Instance Property
The static singleton instance of [Options](Options 'TinyLife.Options')
```csharp
public static TinyLife.Options Instance { get; set; }
```
#### Property Value
[Options](Options 'TinyLife.Options')
  
<a name='TinyLife_Options_WallMode'></a>
## Options.WallMode Property
The currently selected [WallMode](Options#TinyLife_Options_WallMode 'TinyLife.Options.WallMode').  
Note that this value does not always return the wall mode that has been selected by the user:  
If [Mode](GameImpl#TinyLife_GameImpl_Mode 'TinyLife.GameImpl.Mode') is [SelectHousehold](GameImpl_GameMode#TinyLife_GameImpl_GameMode_SelectHousehold 'TinyLife.GameImpl.GameMode.SelectHousehold'), [Roofs](WallDisplay#TinyLife_WallDisplay_Roofs 'TinyLife.WallDisplay.Roofs') is returned.  
If the [CurrentTool](GameImpl#TinyLife_GameImpl_CurrentTool 'TinyLife.GameImpl.CurrentTool') overrides [ForceWallsUp()](Tool#TinyLife_Tools_Tool_ForceWallsUp() 'TinyLife.Tools.Tool.ForceWallsUp()'), that value is returned.  
```csharp
public TinyLife.WallDisplay WallMode { get; set; }
```
#### Property Value
[WallDisplay](WallDisplay 'TinyLife.WallDisplay')
  
### Methods
<a name='TinyLife_Options_Apply()'></a>
## Options.Apply() Method
Applies the currently selected options of this instance to the game  
```csharp
public void Apply();
```
  
<a name='TinyLife_Options_Save()'></a>
## Options.Save() Method
Saves the options to the default options file path  
```csharp
public void Save();
```
  
