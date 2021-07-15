#### [Tiny Life](Home 'Home')
### [TinyLife](TinyLife 'TinyLife')
## Options Class
The game's options, which are displayed in the [TinyLife.Uis.OptionsMenu.Initialize(MLEM.Ui.UiSystem,System.Boolean,System.Boolean)](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Uis.OptionsMenu.Initialize#TinyLife_Uis_OptionsMenu_Initialize_MLEM_Ui_UiSystem,System_Boolean,System_Boolean_ 'TinyLife.Uis.OptionsMenu.Initialize(MLEM.Ui.UiSystem,System.Boolean,System.Boolean)') menu and saved to disk  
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
  
<a name='TinyLife_Options_BrightnessIncrease'></a>
## Options.BrightnessIncrease Field
A percentage that the game's world's brightness is increased by, mainly intended for users with darker screens  
```csharp
public float BrightnessIncrease;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Options_CameraRotation'></a>
## Options.CameraRotation Field
The game's camera rotation.  
To use this value effectively, you can use [ToVisualY(Vector2)](Extensions#TinyLife_Utilities_Extensions_ToVisualY(Microsoft_Xna_Framework_Vector2) 'TinyLife.Utilities.Extensions.ToVisualY(Microsoft.Xna.Framework.Vector2)'), [ApplyCameraRotation(Vector2, bool, Nullable&lt;Direction2&gt;)](Map#TinyLife_World_Map_ApplyCameraRotation(Microsoft_Xna_Framework_Vector2_bool_System_Nullable_MLEM_Misc_Direction2_) 'TinyLife.World.Map.ApplyCameraRotation(Microsoft.Xna.Framework.Vector2, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)') and [ApplyInverseCameraRotation(Vector2, Nullable&lt;Direction2&gt;)](Map#TinyLife_World_Map_ApplyInverseCameraRotation(Microsoft_Xna_Framework_Vector2_System_Nullable_MLEM_Misc_Direction2_) 'TinyLife.World.Map.ApplyInverseCameraRotation(Microsoft.Xna.Framework.Vector2, System.Nullable&lt;MLEM.Misc.Direction2&gt;)').  
When changing this value, [OnCameraRotationChanged(Direction2, Direction2)](Map#TinyLife_World_Map_OnCameraRotationChanged(MLEM_Misc_Direction2_MLEM_Misc_Direction2) 'TinyLife.World.Map.OnCameraRotationChanged(MLEM.Misc.Direction2, MLEM.Misc.Direction2)') should be called for the game's [Map](GameImpl#TinyLife_GameImpl_Map 'TinyLife.GameImpl.Map').  
```csharp
public Direction2 CameraRotation;
```
#### Field Value
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')
  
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
  
<a name='TinyLife_Options_HideHangingObjects'></a>
## Options.HideHangingObjects Field
Whether hanging objects should be hidden in the world if walls are down.  
This property is automatically evaluated in [Draw(GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;)](Furniture#TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_) 'TinyLife.Objects.Furniture.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)').  
```csharp
public bool HideHangingObjects;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Options_Keybinds'></a>
## Options.Keybinds Field
An array that contains all of the fields of type [MLEM.Input.Keybind](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Input.Keybind 'MLEM.Input.Keybind') in the [Options](Options 'TinyLife.Options') class  
```csharp
public static readonly FieldInfo[] Keybinds;
```
#### Field Value
[System.Reflection.FieldInfo](https://docs.microsoft.com/en-us/dotnet/api/System.Reflection.FieldInfo 'System.Reflection.FieldInfo')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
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
  
<a name='TinyLife_Options_SpeechVolume'></a>
## Options.SpeechVolume Field
The volume of speech sounds, used by [Speak(SpeakStyle, float, float)](Person#TinyLife_Objects_Person_Speak(TinyLife_Objects_SpeakStyle_float_float) 'TinyLife.Objects.Person.Speak(TinyLife.Objects.SpeakStyle, float, float)').  
Note that the speech sound volume is still multiplied with the sound master volume [SoundVolume](Options#TinyLife_Options_SoundVolume 'TinyLife.Options.SoundVolume').  
```csharp
public float SpeechVolume;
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
  
<a name='TinyLife_Options_WorldSoundVolume'></a>
## Options.WorldSoundVolume Field
The volume of in-world sounds, used by [PlaySound(SoundEffect, Vector2, float, float, bool, bool)](Map#TinyLife_World_Map_PlaySound(Microsoft_Xna_Framework_Audio_SoundEffect_Microsoft_Xna_Framework_Vector2_float_float_bool_bool) 'TinyLife.World.Map.PlaySound(Microsoft.Xna.Framework.Audio.SoundEffect, Microsoft.Xna.Framework.Vector2, float, float, bool, bool)') and its overloads.  
Note that the world sound volume is still multiplied with the sound master volume [SoundVolume](Options#TinyLife_Options_SoundVolume 'TinyLife.Options.SoundVolume').  
```csharp
public float WorldSoundVolume;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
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
  
