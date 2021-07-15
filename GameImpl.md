#### [Tiny Life](Home 'Home')
### [TinyLife](TinyLife 'TinyLife')
## GameImpl Class
The main class for Tiny Life, which houses a set of important game-wide properties.  
```csharp
public class GameImpl : MLEM.Startup.MlemGame
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Microsoft.Xna.Framework.Game](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Game 'Microsoft.Xna.Framework.Game') &#129106; [MLEM.Startup.MlemGame](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Startup.MlemGame 'MLEM.Startup.MlemGame') &#129106; GameImpl  
### Fields
<a name='TinyLife_GameImpl_CurrentTime'></a>
## GameImpl.CurrentTime Field
The current in-game total time since the start of the game.  
```csharp
public TimeSpan CurrentTime;
```
#### Field Value
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')
  
<a name='TinyLife_GameImpl_FollowingPerson'></a>
## GameImpl.FollowingPerson Field
The [Person](Person 'TinyLife.Objects.Person') that the camera is currently locked onto  
```csharp
public Person FollowingPerson;
```
#### Field Value
[Person](Person 'TinyLife.Objects.Person')
  
<a name='TinyLife_GameImpl_Version'></a>
## GameImpl.Version Field
The game's version, gathered from the assembly  
```csharp
public static readonly string Version;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
### Properties
<a name='TinyLife_GameImpl_Camera'></a>
## GameImpl.Camera Property
The game's in-world camera, created in [LoadContent()](GameImpl#TinyLife_GameImpl_LoadContent() 'TinyLife.GameImpl.LoadContent()')
```csharp
public MLEM.Cameras.Camera Camera { get; set; }
```
#### Property Value
[MLEM.Cameras.Camera](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Cameras.Camera 'MLEM.Cameras.Camera')
  
<a name='TinyLife_GameImpl_CurrentHousehold'></a>
## GameImpl.CurrentHousehold Property
The household that is currently being played, or ```csharp
null```
 if in the main menu, editing a lot or on the map select screen  
```csharp
public TinyLife.World.Household CurrentHousehold { get; set; }
```
#### Property Value
[Household](Household 'TinyLife.World.Household')
  
<a name='TinyLife_GameImpl_CurrentLot'></a>
## GameImpl.CurrentLot Property
The lot that is currently being played on or edited, or ```csharp
null```
 if in the main menu or on the map select screen  
```csharp
public TinyLife.World.Lot CurrentLot { get; set; }
```
#### Property Value
[Lot](Lot 'TinyLife.World.Lot')
  
<a name='TinyLife_GameImpl_CurrentTool'></a>
## GameImpl.CurrentTool Property
The [Tool](Tool 'TinyLife.Tools.Tool') that is currently selected. Should always be set to either [PlayModeTool](Tool#TinyLife_Tools_Tool_PlayModeTool 'TinyLife.Tools.Tool.PlayModeTool') or any of [BuildTools](Tool#TinyLife_Tools_Tool_BuildTools 'TinyLife.Tools.Tool.BuildTools').  
```csharp
public TinyLife.Tools.Tool CurrentTool { get; set; }
```
#### Property Value
[Tool](Tool 'TinyLife.Tools.Tool')
  
<a name='TinyLife_GameImpl_GraphicsMetrics'></a>
## GameImpl.GraphicsMetrics Property
The game's graphics metrics, gathered at the end of every [DoDraw(GameTime)](GameImpl#TinyLife_GameImpl_DoDraw(Microsoft_Xna_Framework_GameTime) 'TinyLife.GameImpl.DoDraw(Microsoft.Xna.Framework.GameTime)') call  
```csharp
public Microsoft.Xna.Framework.Graphics.GraphicsMetrics GraphicsMetrics { get; set; }
```
#### Property Value
[Microsoft.Xna.Framework.Graphics.GraphicsMetrics](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.GraphicsMetrics 'Microsoft.Xna.Framework.Graphics.GraphicsMetrics')
  
<a name='TinyLife_GameImpl_Instance'></a>
## GameImpl.Instance Property
The game's singleton instance  
```csharp
public static TinyLife.GameImpl Instance { get; set; }
```
#### Property Value
[GameImpl](GameImpl 'TinyLife.GameImpl')
  
<a name='TinyLife_GameImpl_Listener'></a>
## GameImpl.Listener Property
The game's [Microsoft.Xna.Framework.Audio.AudioListener](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.AudioListener 'Microsoft.Xna.Framework.Audio.AudioListener') that is automatically moved to the [Camera](GameImpl#TinyLife_GameImpl_Camera 'TinyLife.GameImpl.Camera')'s position  
```csharp
public Microsoft.Xna.Framework.Audio.AudioListener Listener { get; set; }
```
#### Property Value
[Microsoft.Xna.Framework.Audio.AudioListener](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.AudioListener 'Microsoft.Xna.Framework.Audio.AudioListener')
  
<a name='TinyLife_GameImpl_Map'></a>
## GameImpl.Map Property
The map that the game is currently on, or ```csharp
null```
 if in the main menu  
```csharp
public TinyLife.World.Map Map { get; set; }
```
#### Property Value
[Map](Map 'TinyLife.World.Map')
  
<a name='TinyLife_GameImpl_Mode'></a>
## GameImpl.Mode Property
The [GameMode](GameImpl_GameMode 'TinyLife.GameImpl.GameMode') that is currently active  
```csharp
public TinyLife.GameImpl.GameMode Mode { get; set; }
```
#### Property Value
[GameMode](GameImpl_GameMode 'TinyLife.GameImpl.GameMode')
  
<a name='TinyLife_GameImpl_Money'></a>
## GameImpl.Money Property
The money that the [CurrentHousehold](GameImpl#TinyLife_GameImpl_CurrentHousehold 'TinyLife.GameImpl.CurrentHousehold') has, or [System.Single.MaxValue](https://docs.microsoft.com/en-us/dotnet/api/System.Single.MaxValue 'System.Single.MaxValue') if there is no active household  
```csharp
public float Money { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_GameImpl_SaveName'></a>
## GameImpl.SaveName Property
The name of the save file that is currently being played, or ```csharp
null```
 if in the main menu  
```csharp
public string SaveName { get; set; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_GameImpl_Speed'></a>
## GameImpl.Speed Property
The current [GameSpeed](GameSpeed 'TinyLife.GameSpeed').  
Note that, if the current speed is [VeryFast](GameSpeed#TinyLife_GameSpeed_VeryFast 'TinyLife.GameSpeed.VeryFast') and the game [CanBeExtremelyFast()](GameImpl#TinyLife_GameImpl_CanBeExtremelyFast() 'TinyLife.GameImpl.CanBeExtremelyFast()'), [ExtremelyFast](GameSpeed#TinyLife_GameSpeed_ExtremelyFast 'TinyLife.GameSpeed.ExtremelyFast') is returned.  
```csharp
public TinyLife.GameSpeed Speed { get; set; }
```
#### Property Value
[GameSpeed](GameSpeed 'TinyLife.GameSpeed')
  
<a name='TinyLife_GameImpl_Weekday'></a>
## GameImpl.Weekday Property
The current in-game weekday, based on [CurrentTime](GameImpl#TinyLife_GameImpl_CurrentTime 'TinyLife.GameImpl.CurrentTime')
```csharp
public System.DayOfWeek Weekday { get; }
```
#### Property Value
[System.DayOfWeek](https://docs.microsoft.com/en-us/dotnet/api/System.DayOfWeek 'System.DayOfWeek')
  
### Methods
<a name='TinyLife_GameImpl_CanBeExtremelyFast()'></a>
## GameImpl.CanBeExtremelyFast() Method
Returns whether the game allows changing the speed to [ExtremelyFast](GameSpeed#TinyLife_GameSpeed_ExtremelyFast 'TinyLife.GameSpeed.ExtremelyFast') at the current time.  
If this returns true, and [Speed](GameImpl#TinyLife_GameImpl_Speed 'TinyLife.GameImpl.Speed') is set to [VeryFast](GameSpeed#TinyLife_GameSpeed_VeryFast 'TinyLife.GameSpeed.VeryFast'), the [ExtremelyFast](GameSpeed#TinyLife_GameSpeed_ExtremelyFast 'TinyLife.GameSpeed.ExtremelyFast') speed is automatically engaged.  
```csharp
public bool CanBeExtremelyFast();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the game can become extremely fast
  
<a name='TinyLife_GameImpl_CanSaveOrSwitchModes()'></a>
## GameImpl.CanSaveOrSwitchModes() Method
Returns whether the game can currently save or if [SwitchGameMode(GameMode)](GameImpl#TinyLife_GameImpl_SwitchGameMode(TinyLife_GameImpl_GameMode) 'TinyLife.GameImpl.SwitchGameMode(TinyLife.GameImpl.GameMode)') is allowed to be used right now.  
The return value is influenced by [CanSaveOrSwitchModes()](Tool#TinyLife_Tools_Tool_CanSaveOrSwitchModes() 'TinyLife.Tools.Tool.CanSaveOrSwitchModes()') and [AreRequirementsMet()](Lot#TinyLife_World_Lot_AreRequirementsMet() 'TinyLife.World.Lot.AreRequirementsMet()').  
```csharp
public bool CanSaveOrSwitchModes();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether we can save or switch modes right now
  
<a name='TinyLife_GameImpl_DoDraw(Microsoft_Xna_Framework_GameTime)'></a>
## GameImpl.DoDraw(GameTime) Method
This method is called in [MLEM.Startup.MlemGame.Draw(Microsoft.Xna.Framework.GameTime)](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Startup.MlemGame.Draw#MLEM_Startup_MlemGame_Draw_Microsoft_Xna_Framework_GameTime_ 'MLEM.Startup.MlemGame.Draw(Microsoft.Xna.Framework.GameTime)').  
It is the version that should be overridden by implementors to draw game content.  
```csharp
protected override void DoDraw(Microsoft.Xna.Framework.GameTime gameTime);
```
#### Parameters
<a name='TinyLife_GameImpl_DoDraw(Microsoft_Xna_Framework_GameTime)_gameTime'></a>
`gameTime` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
  
<a name='TinyLife_GameImpl_DoUpdate(Microsoft_Xna_Framework_GameTime)'></a>
## GameImpl.DoUpdate(GameTime) Method
This method is called in [MLEM.Startup.MlemGame.Update(Microsoft.Xna.Framework.GameTime)](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Startup.MlemGame.Update#MLEM_Startup_MlemGame_Update_Microsoft_Xna_Framework_GameTime_ 'MLEM.Startup.MlemGame.Update(Microsoft.Xna.Framework.GameTime)').  
It is the version that should be overridden by implementors to update game content.  
```csharp
protected override void DoUpdate(Microsoft.Xna.Framework.GameTime gameTime);
```
#### Parameters
<a name='TinyLife_GameImpl_DoUpdate(Microsoft_Xna_Framework_GameTime)_gameTime'></a>
`gameTime` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
  
<a name='TinyLife_GameImpl_FadeKeyboardLighting(Microsoft_Xna_Framework_Color)'></a>
## GameImpl.FadeKeyboardLighting(Color) Method
Fades the keyboard lighting at a constant speed to make it result in the passed color.  
This method only has an effect if [KeyboardLighting](Options#TinyLife_Options_KeyboardLighting 'TinyLife.Options.KeyboardLighting') is enabled, and if the user has a lighting-capable keyboard.  
```csharp
public void FadeKeyboardLighting(Microsoft.Xna.Framework.Color newColor);
```
#### Parameters
<a name='TinyLife_GameImpl_FadeKeyboardLighting(Microsoft_Xna_Framework_Color)_newColor'></a>
`newColor` [Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')  
The color to fade to; transparency is ignored
  
  
<a name='TinyLife_GameImpl_IsMouseOnUi()'></a>
## GameImpl.IsMouseOnUi() Method
Returns true if the mouse is currently on top of any ui element in the [MLEM.Ui.UiSystem](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.UiSystem 'MLEM.Ui.UiSystem')
```csharp
public bool IsMouseOnUi();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the mouse is currently on top of any element
  
<a name='TinyLife_GameImpl_LoadContent()'></a>
## GameImpl.LoadContent() Method
Override this to load graphical resources required by the game.  
```csharp
protected override void LoadContent();
```
  
<a name='TinyLife_GameImpl_OnExiting(object_System_EventArgs)'></a>
## GameImpl.OnExiting(object, EventArgs) Method
Called when the game is exiting. Raises the [Microsoft.Xna.Framework.Game.Exiting](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Game.Exiting 'Microsoft.Xna.Framework.Game.Exiting') event.  
```csharp
protected override void OnExiting(object sender, System.EventArgs args);
```
#### Parameters
<a name='TinyLife_GameImpl_OnExiting(object_System_EventArgs)_sender'></a>
`sender` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
This [Microsoft.Xna.Framework.Game](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Game 'Microsoft.Xna.Framework.Game').
  
<a name='TinyLife_GameImpl_OnExiting(object_System_EventArgs)_args'></a>
`args` [System.EventArgs](https://docs.microsoft.com/en-us/dotnet/api/System.EventArgs 'System.EventArgs')  
The arguments to the [Microsoft.Xna.Framework.Game.Exiting](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Game.Exiting 'Microsoft.Xna.Framework.Game.Exiting') event.
  
  
<a name='TinyLife_GameImpl_SwitchGameMode(TinyLife_GameImpl_GameMode)'></a>
## GameImpl.SwitchGameMode(GameMode) Method
Switches the game mode to the given mode, and sets up all of the required data.  
Note that some game modes require certain data to be set prior to calling this method.  
```csharp
public void SwitchGameMode(TinyLife.GameImpl.GameMode mode);
```
#### Parameters
<a name='TinyLife_GameImpl_SwitchGameMode(TinyLife_GameImpl_GameMode)_mode'></a>
`mode` [GameMode](GameImpl_GameMode 'TinyLife.GameImpl.GameMode')  
The game mode to switch to
  
  
