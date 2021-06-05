#### [Tiny Life](Home 'Home')
### [TinyLife.Tools](TinyLife_Tools 'TinyLife.Tools')
## MoveTool Class
A tool is a type of game mode that is currently active.  
Tools are split up into the [PlayModeTool](Tool#TinyLife_Tools_Tool_PlayModeTool 'TinyLife.Tools.Tool.PlayModeTool') and [BuildTools](Tool#TinyLife_Tools_Tool_BuildTools 'TinyLife.Tools.Tool.BuildTools'), the latter of which holds all tools that can be found in the build menu.  
```csharp
public class MoveTool : TinyLife.Tools.Tool
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Tool](Tool 'TinyLife.Tools.Tool') &#129106; MoveTool  
### Constructors
<a name='TinyLife_Tools_MoveTool_MoveTool()'></a>
## MoveTool.MoveTool() Constructor
Initializes a new instance of the [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') class.
```csharp
public MoveTool();
```
  
### Methods
<a name='TinyLife_Tools_MoveTool_CanSaveOrSwitchModes()'></a>
## MoveTool.CanSaveOrSwitchModes() Method
Whether or not the game [CanSaveOrSwitchModes()](GameImpl#TinyLife_GameImpl_CanSaveOrSwitchModes() 'TinyLife.GameImpl.CanSaveOrSwitchModes()') currently, while this tool is selected  
```csharp
public override bool CanSaveOrSwitchModes();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the game can be saved or mode switched right now
  
<a name='TinyLife_Tools_MoveTool_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)'></a>
## MoveTool.Draw(GameTime, SpriteBatch) Method
This method is called every draw frame for the [CurrentTool](GameImpl#TinyLife_GameImpl_CurrentTool 'TinyLife.GameImpl.CurrentTool').  
Note that this method is only called if the mouse is not hovering over any ui elements.  
```csharp
public override void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch);
```
#### Parameters
<a name='TinyLife_Tools_MoveTool_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_Tools_MoveTool_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch used for drawing
  
  
<a name='TinyLife_Tools_MoveTool_ForceWallsUp()'></a>
## MoveTool.ForceWallsUp() Method
Returns whether the [WallDisplay](WallDisplay 'TinyLife.WallDisplay') should be forcibly changed by this tool.  
If it shouldn't be changed, null should be returned. Otherwise, the required [WallDisplay](WallDisplay 'TinyLife.WallDisplay') should be returned.  
```csharp
public override System.Nullable<TinyLife.WallDisplay> ForceWallsUp();
```
#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[WallDisplay](WallDisplay 'TinyLife.WallDisplay')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The required wall display, or null if the default should be used
  
<a name='TinyLife_Tools_MoveTool_GetMouseCursor()'></a>
## MoveTool.GetMouseCursor() Method
Returns the [CursorType](CursorType 'TinyLife.Uis.CursorType') that this tool should currently display.  
By default, [Default](CursorType#TinyLife_Uis_CursorType_Default 'TinyLife.Uis.CursorType.Default') is returned.  
```csharp
public override TinyLife.Uis.CursorType GetMouseCursor();
```
#### Returns
[CursorType](CursorType 'TinyLife.Uis.CursorType')  
The cursor type
  
<a name='TinyLife_Tools_MoveTool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel)'></a>
## MoveTool.InitBuildModeUi(Panel, Panel) Method
Override this method to add custom content to the passed ui elements.  
By default, this method does nothing.  
```csharp
protected override void InitBuildModeUi(MLEM.Ui.Elements.Panel content, MLEM.Ui.Elements.Panel zoom);
```
#### Parameters
<a name='TinyLife_Tools_MoveTool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel)_content'></a>
`content` [MLEM.Ui.Elements.Panel](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Panel 'MLEM.Ui.Elements.Panel')  
The main content panel. Add custom [BuildModeButton(string, GenericCallback, DrawCallback, float, TextureRegion, LnCategory, IEnumerable&lt;string&gt;)](Tool#TinyLife_Tools_Tool_BuildModeButton(string_MLEM_Ui_Elements_Element_GenericCallback_MLEM_Ui_Elements_Element_DrawCallback_float_MLEM_Textures_TextureRegion_TinyLife_LnCategory_System_Collections_Generic_IEnumerable_string_) 'TinyLife.Tools.Tool.BuildModeButton(string, MLEM.Ui.Elements.Element.GenericCallback, MLEM.Ui.Elements.Element.DrawCallback, float, MLEM.Textures.TextureRegion, TinyLife.LnCategory, System.Collections.Generic.IEnumerable&lt;string&gt;)') instances here.
  
<a name='TinyLife_Tools_MoveTool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel)_zoom'></a>
`zoom` [MLEM.Ui.Elements.Panel](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Panel 'MLEM.Ui.Elements.Panel')  
The zoom panel that contains [ColorSelection(ColorScheme, Action&lt;int&gt;)](Tool#TinyLife_Tools_Tool_ColorSelection(TinyLife_Utilities_ColorScheme_System_Action_int_) 'TinyLife.Tools.Tool.ColorSelection(TinyLife.Utilities.ColorScheme, System.Action&lt;int&gt;)') and object previews
  
  
<a name='TinyLife_Tools_MoveTool_Opened()'></a>
## MoveTool.Opened() Method
Called when this build tool is opened.  
By default, this method initializes several settings and calls [InitBuildModeUi(Panel, Panel)](Tool#TinyLife_Tools_Tool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel) 'TinyLife.Tools.Tool.InitBuildModeUi(MLEM.Ui.Elements.Panel, MLEM.Ui.Elements.Panel)').  
```csharp
public override void Opened();
```
  
<a name='TinyLife_Tools_MoveTool_ShouldHighlightSelectedObject()'></a>
## MoveTool.ShouldHighlightSelectedObject() Method
Whether or not the [SelectedObject](Tool#TinyLife_Tools_Tool_SelectedObject 'TinyLife.Tools.Tool.SelectedObject') should currently have a white highlight around it.  
This method defaults to return true if [IsMouseOnUi()](GameImpl#TinyLife_GameImpl_IsMouseOnUi() 'TinyLife.GameImpl.IsMouseOnUi()') is false.  
```csharp
public override bool ShouldHighlightSelectedObject();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the selected object should be highlighted
  
<a name='TinyLife_Tools_MoveTool_Update(Microsoft_Xna_Framework_GameTime)'></a>
## MoveTool.Update(GameTime) Method
This method is called every update frame for the [CurrentTool](GameImpl#TinyLife_GameImpl_CurrentTool 'TinyLife.GameImpl.CurrentTool').  
```csharp
public override void Update(Microsoft.Xna.Framework.GameTime time);
```
#### Parameters
<a name='TinyLife_Tools_MoveTool_Update(Microsoft_Xna_Framework_GameTime)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
  
