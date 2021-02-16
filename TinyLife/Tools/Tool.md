# [Tool](./Tool.md)

Namespace: [TinyLife]() > [Tools]()

Assembly: Tiny Life.dll

## Summary
A tool is a type of game mode that is currently active.  Tools are split up into the [PlayModeTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool.md) and [BuildTools](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool.md), the latter of which holds all tools that can be found in the build menu.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Tool ( [`TextureRegion`](./Tool.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Creates a new tool with the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| DisplayAsTab | Whether or not this tool should be displayed as a tab (like the [RemoveTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool.md)) or a button in the build menu | 
| Texture | The texture region that should be used to display this tool in the build menu | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CanSaveOrSwitchModes (  ) | Whether or not the game [CanSaveOrSwitchModes](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl/CanSaveOrSwitchModes.md) currently, while this tool is selected | 
| Closed (  ) | Called when this build tool is closed.  By default, this method removes its elements from the ui. | 
| Draw ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch) ) | This method is called every draw frame for the [CurrentTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md).  Note that this method is only called if the mouse is not hovering over any ui elements. | 
| ForceWallsUp (  ) | Returns whether the [WallDisplay](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/WallDisplay.md) should be forcibly changed by this tool.  If it shouldn't be changed, null should be returned. Otherwise, the required [WallDisplay](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/WallDisplay.md) should be returned. | 
| GetMouseCursor (  ) | Returns the [CursorType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Uis/CursorType.md) that this tool should currently display.  By default, [Default](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Uis/CursorType.md) is returned. | 
| Opened (  ) | Called when this build tool is opened.  By default, this method initializes several settings and calls [Panel)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool/InitBuildModeUi(MLEM/Ui/Elements/Panel,MLEM/Ui/Elements/Panel).md). | 
| ShouldHighlightSelectedObject (  ) | Whether or not the [SelectedObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool.md) should currently have a white highlight around it.  This method defaults to return true if [IsMouseOnUi](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl/IsMouseOnUi.md) is false. | 
| Update ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime) ) | This method is called every update frame for the [CurrentTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md). | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| BuildTools | A set of [Tool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool.md) instances that can be activated using the build mode menu.  All tools in this list are automatically added to the menu. | 
| MoveTool | The [MoveTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool.md) singleton | 
| PlayModeTool | The [PlayModeTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool.md) singleton, which is activated when build mode is inactive. | 
| RemoveTool | The [RemoveTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool.md) singleton, which is activated using the Remove tab in the build menu or by holding the control key. | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| BuildModeButton ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`GenericCallback`](./Tool.md), [`DrawCallback`](./Tool.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`TextureRegion`](./Tool.md), [`LnCategory`](./../LnCategory.md), [`IEnumerable`](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1)\<[`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String)> ) |  | 
| ColorSelection ( [`ColorScheme`](./../Utilities/ColorScheme.md), [`Action`](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1)\<[`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)> ) | Creates a new [Group](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Ui/Elements/Group.md) that resembles a set of color selection buttons.  This is used by [CharacterCreator](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Uis/CharacterCreator.md), as well as tools like the [FurnitureTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/FurnitureTool.md). | 
| IsOnLot ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Returns whether or not the passed position is on the currently edited lot ([CurrentLot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md)) | 


