# [Options](./Options.md)

Namespace: [TinyLife]()

Assembly: Tiny Life.dll

## Summary
The game's options, which are displayed in the [Boolean)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Uis/Menus/InitializeOptions(MLEM/Ui/UiSystem,System/Boolean,System/Boolean).md) menu and saved to disk

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Options (  ) |  | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AutoSaveIntervalSeconds | The auto-save interval in seconds.  Note that this value should be set to 30, 60, 180, 300 or 600, as otherwise, the options menu will display it incorrectly. | 
| Fullscreen | Whether the game is currently in fullscreen mode | 
| Language | The currently selected language's language code.  Determines the language used by [Localization](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Localization.md). | 
| SoundVolume | The current sound volume as a percentage, ranging from 0 to 1 | 
| UiScale | A modifier that is applied to the game's [UiSystem](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Ui/UiSystem.md)'s [GlobalScale](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Ui/UiSystem.md) | 
| VSync | Whether vertical synchronization is currently turned on | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| WallMode | The currently selected [WallMode](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Options.md).  Note that this value does not always return the wall mode that has been selected by the user:  If [Mode](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md) is [SelectHousehold](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl/GameMode.md), [Roofs](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/WallDisplay.md) is returned.  If the [CurrentTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md) overrides [ForceWallsUp](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool/ForceWallsUp.md), that value is returned. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Apply (  ) | Applies the currently selected options of this instance to the game | 
| Save (  ) | Saves the options to the default options file path | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| GameSpeeds | An array of all defined [GameSpeed](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameSpeed.md) values | 
| WallDisplays | An array of all defined [WallDisplay](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/WallDisplay.md) values | 


## Static Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Instance | The static singleton instance of [Options](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Options.md) | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Load (  ) | Loads the options from the default options file path and stores them in [Instance](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Options.md).  If there are no options in the default options file, a new instance is created. | 


