# [PerSaveOptions](./PerSaveOptions.md)

Namespace: [TinyLife]()

Assembly: Tiny Life.dll

## Summary
The game's per-save options, which are displayed in the [Boolean)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Uis/Menus/InitializeOptions(MLEM/Ui/UiSystem,System/Boolean,System/Boolean).md) menu and saved to disk.  Note that [Instance](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/PerSaveOptions.md) is null if there is no [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md) loaded.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| PerSaveOptions (  ) |  | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| DisableAiHousehold | Whether the AI of everyone in the [CurrentHousehold](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md) should be disabled or not | 
| DisableAiSelected | Whether the AI of the [SelectedPerson](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/PlayModeTool.md) should be disabled or not | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Save ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String) ) |  | 


## Static Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Instance | The static singleton instance of [PerSaveOptions](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/PerSaveOptions.md).  Note that this value is null if there is no [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md) loaded. | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Load ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String) ) |  | 


