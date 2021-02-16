# [GameImpl](./GameImpl.md)

Namespace: [TinyLife]()

Assembly: Tiny Life.dll

Implements [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable)

## Summary
The main class for Tiny Life, which houses a set of important game-wide properties.

## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CurrentTime | The current in-game total time since the start of the game. | 
| FollowingPerson | The [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) that the camera is currently locked onto | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Camera | The game's in-world camera, created in [LoadContent](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl/LoadContent.md) | 
| CurrentHousehold | The household that is currently being played, or <code>null</code> if in the main menu, editing a lot or on the map select screen | 
| CurrentLot | The lot that is currently being played on or edited, or <code>null</code> if in the main menu or on the map select screen | 
| CurrentTool | The [Tool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool.md) that is currently selected. Should always be set to either [PlayModeTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool.md) or any of [BuildTools](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool.md). | 
| GraphicsMetrics | The game's graphics metrics, gathered at the end of every [GameTime)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl/DoDraw(Microsoft/Xna/Framework/GameTime).md) call | 
| Listener | The game's [AudioListener](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Audio/AudioListener.md) that is automatically moved to the [Camera](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md)'s position | 
| Map | The map that the game is currently on, or <code>null</code> if in the main menu | 
| Mode | The [GameMode](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl/GameMode.md) that is currently active | 
| Money | The money that the [CurrentHousehold](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md) has, or [MaxValue](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/Single.md) if there is no active household | 
| SaveName | The name of the save file that is currently being played, or <code>null</code> if in the main menu | 
| Speed | The current [GameSpeed](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameSpeed.md).  Note that, if the current speed is [VeryFast](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameSpeed.md) and the game [CanBeExtremelyFast](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl/CanBeExtremelyFast.md), [ExtremelyFast](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameSpeed.md) is returned. | 
| Weekday | The current in-game weekday, based on [CurrentTime](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md) | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CanBeExtremelyFast (  ) | Returns whether the game allows changing the speed to [ExtremelyFast](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameSpeed.md) at the current time.  If this returns true, and [Speed](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md) is set to [VeryFast](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameSpeed.md), the [ExtremelyFast](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameSpeed.md) speed is automatically engaged. | 
| CanSaveOrSwitchModes (  ) | Returns whether the game can currently save or if [GameMode)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl/SwitchGameMode(TinyLife/GameImpl/GameMode).md) is allowed to be used right now.  The return value is influenced by [CanSaveOrSwitchModes](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool/CanSaveOrSwitchModes.md) and [AreRequirementsMet](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot/AreRequirementsMet.md). | 
| IsMouseOnUi (  ) | Returns true if the mouse is currently on top of any ui element in the [UiSystem](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Ui/UiSystem.md) | 
| SwitchGameMode ( [`GameMode`](./GameImpl.md) ) |  | 


## Static Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Instance | The game's singleton instance | 


