#### [Tiny Life](Home 'Home')
### [TinyLife.Tools](TinyLife_Tools 'TinyLife.Tools')
## MoveLotTool Class
A tool is a type of game mode that is currently active.  
Tools are split up into the [PlayModeTool](Tool#TinyLife_Tools_Tool_PlayModeTool 'TinyLife.Tools.Tool.PlayModeTool') and [BuildTools](Tool#TinyLife_Tools_Tool_BuildTools 'TinyLife.Tools.Tool.BuildTools'), the latter of which holds all tools that can be found in the build menu.  
```csharp
public class MoveLotTool : TinyLife.Tools.Tool
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Tool](Tool 'TinyLife.Tools.Tool') &#129106; MoveLotTool  
### Constructors
<a name='TinyLife_Tools_MoveLotTool_MoveLotTool()'></a>
## MoveLotTool.MoveLotTool() Constructor
Initializes a new instance of the [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') class.
```csharp
public MoveLotTool();
```
  
### Methods
<a name='TinyLife_Tools_MoveLotTool_CanSaveOrSwitchModes()'></a>
## MoveLotTool.CanSaveOrSwitchModes() Method
Whether or not the game [CanSaveOrSwitchModes()](GameImpl#TinyLife_GameImpl_CanSaveOrSwitchModes() 'TinyLife.GameImpl.CanSaveOrSwitchModes()') currently, while this tool is selected  
```csharp
public override bool CanSaveOrSwitchModes();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the game can be saved or mode switched right now
  
<a name='TinyLife_Tools_MoveLotTool_Closed()'></a>
## MoveLotTool.Closed() Method
Called when this build tool is closed.  
By default, this method removes its elements from the ui.  
```csharp
public override void Closed();
```
  
<a name='TinyLife_Tools_MoveLotTool_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)'></a>
## MoveLotTool.Draw(GameTime, SpriteBatch) Method
This method is called every draw frame for the [CurrentTool](GameImpl#TinyLife_GameImpl_CurrentTool 'TinyLife.GameImpl.CurrentTool').  
Note that this method is only called if the mouse is not hovering over any ui elements.  
```csharp
public override void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch);
```
#### Parameters
<a name='TinyLife_Tools_MoveLotTool_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_Tools_MoveLotTool_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch used for drawing
  
  
<a name='TinyLife_Tools_MoveLotTool_GetMouseCursor()'></a>
## MoveLotTool.GetMouseCursor() Method
Returns the [CursorType](CursorType 'TinyLife.Uis.CursorType') that this tool should currently display.  
By default, [Default](CursorType#TinyLife_Uis_CursorType_Default 'TinyLife.Uis.CursorType.Default') is returned.  
```csharp
public override TinyLife.Uis.CursorType GetMouseCursor();
```
#### Returns
[CursorType](CursorType 'TinyLife.Uis.CursorType')  
The cursor type
  
<a name='TinyLife_Tools_MoveLotTool_Opened()'></a>
## MoveLotTool.Opened() Method
Called when this build tool is opened.  
By default, this method initializes several settings and calls [InitBuildModeUi(Panel, Panel)](Tool#TinyLife_Tools_Tool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel) 'TinyLife.Tools.Tool.InitBuildModeUi(MLEM.Ui.Elements.Panel, MLEM.Ui.Elements.Panel)').  
```csharp
public override void Opened();
```
  
<a name='TinyLife_Tools_MoveLotTool_ShouldHighlightSelectedObject()'></a>
## MoveLotTool.ShouldHighlightSelectedObject() Method
Whether or not the [SelectedObject](Tool#TinyLife_Tools_Tool_SelectedObject 'TinyLife.Tools.Tool.SelectedObject') should currently have a white highlight around it.  
This method defaults to return true if [IsMouseOnUi()](GameImpl#TinyLife_GameImpl_IsMouseOnUi() 'TinyLife.GameImpl.IsMouseOnUi()') is false.  
```csharp
public override bool ShouldHighlightSelectedObject();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the selected object should be highlighted
  
<a name='TinyLife_Tools_MoveLotTool_Update(Microsoft_Xna_Framework_GameTime)'></a>
## MoveLotTool.Update(GameTime) Method
This method is called every update frame for the [CurrentTool](GameImpl#TinyLife_GameImpl_CurrentTool 'TinyLife.GameImpl.CurrentTool').  
```csharp
public override void Update(Microsoft.Xna.Framework.GameTime time);
```
#### Parameters
<a name='TinyLife_Tools_MoveLotTool_Update(Microsoft_Xna_Framework_GameTime)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
  
