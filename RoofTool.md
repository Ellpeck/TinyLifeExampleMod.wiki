#### [Tiny Life](Home 'Home')
### [TinyLife.Tools](TinyLife_Tools 'TinyLife.Tools')
## RoofTool Class
A tool is a type of game mode that is currently active.  
Tools are split up into the [PlayModeTool](Tool#TinyLife_Tools_Tool_PlayModeTool 'TinyLife.Tools.Tool.PlayModeTool') and [BuildTools](Tool#TinyLife_Tools_Tool_BuildTools 'TinyLife.Tools.Tool.BuildTools'), the latter of which holds all tools that can be found in the build menu.  
```csharp
public class RoofTool : TinyLife.Tools.Tool
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Tool](Tool 'TinyLife.Tools.Tool') &#129106; RoofTool  
### Constructors
<a name='TinyLife_Tools_RoofTool_RoofTool()'></a>
## RoofTool.RoofTool() Constructor
Initializes a new instance of the [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') class.
```csharp
public RoofTool();
```
  
### Methods
<a name='TinyLife_Tools_RoofTool_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)'></a>
## RoofTool.Draw(GameTime, SpriteBatch) Method
This method is called every draw frame for the [CurrentTool](GameImpl#TinyLife_GameImpl_CurrentTool 'TinyLife.GameImpl.CurrentTool').  
Note that this method is only called if the mouse is not hovering over any ui elements.  
```csharp
public override void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch);
```
#### Parameters
<a name='TinyLife_Tools_RoofTool_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_Tools_RoofTool_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch used for drawing
  
  
<a name='TinyLife_Tools_RoofTool_ForceWallsUp()'></a>
## RoofTool.ForceWallsUp() Method
Returns whether the [WallDisplay](WallDisplay 'TinyLife.WallDisplay') should be forcibly changed by this tool.  
If it shouldn't be changed, null should be returned. Otherwise, the required [WallDisplay](WallDisplay 'TinyLife.WallDisplay') should be returned.  
```csharp
public override System.Nullable<TinyLife.WallDisplay> ForceWallsUp();
```
#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[WallDisplay](WallDisplay 'TinyLife.WallDisplay')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The required wall display, or null if the default should be used
  
<a name='TinyLife_Tools_RoofTool_GetMouseCursor()'></a>
## RoofTool.GetMouseCursor() Method
Returns the [CursorType](CursorType 'TinyLife.Uis.CursorType') that this tool should currently display.  
By default, [Default](CursorType#TinyLife_Uis_CursorType_Default 'TinyLife.Uis.CursorType.Default') is returned.  
```csharp
public override TinyLife.Uis.CursorType GetMouseCursor();
```
#### Returns
[CursorType](CursorType 'TinyLife.Uis.CursorType')  
The cursor type
  
<a name='TinyLife_Tools_RoofTool_GetMouseOffsetForCameraRotation()'></a>
## RoofTool.GetMouseOffsetForCameraRotation() Method
Returns the mouse offset, in world space, that the [RoofTool](RoofTool 'TinyLife.Tools.RoofTool') uses to select the roof that is currently hovered over  
```csharp
public static Microsoft.Xna.Framework.Vector2 GetMouseOffsetForCameraRotation();
```
#### Returns
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The mouse offset for the roof tool
  
<a name='TinyLife_Tools_RoofTool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel)'></a>
## RoofTool.InitBuildModeUi(Panel, Panel) Method
Override this method to add custom content to the passed ui elements.  
By default, this method does nothing.  
```csharp
protected override void InitBuildModeUi(MLEM.Ui.Elements.Panel content, MLEM.Ui.Elements.Panel zoom);
```
#### Parameters
<a name='TinyLife_Tools_RoofTool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel)_content'></a>
`content` [MLEM.Ui.Elements.Panel](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Panel 'MLEM.Ui.Elements.Panel')  
The main content panel. Add custom [BuildModeButton(string, GenericCallback, DrawCallback, float, TextureRegion, LnCategory, IEnumerable&lt;string&gt;)](Tool#TinyLife_Tools_Tool_BuildModeButton(string_MLEM_Ui_Elements_Element_GenericCallback_MLEM_Ui_Elements_Element_DrawCallback_float_MLEM_Textures_TextureRegion_TinyLife_LnCategory_System_Collections_Generic_IEnumerable_string_) 'TinyLife.Tools.Tool.BuildModeButton(string, MLEM.Ui.Elements.Element.GenericCallback, MLEM.Ui.Elements.Element.DrawCallback, float, MLEM.Textures.TextureRegion, TinyLife.LnCategory, System.Collections.Generic.IEnumerable&lt;string&gt;)') instances here.
  
<a name='TinyLife_Tools_RoofTool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel)_zoom'></a>
`zoom` [MLEM.Ui.Elements.Panel](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Panel 'MLEM.Ui.Elements.Panel')  
The zoom panel that contains [ColorSelection(ColorScheme, Action&lt;int&gt;)](Tool#TinyLife_Tools_Tool_ColorSelection(TinyLife_Utilities_ColorScheme_System_Action_int_) 'TinyLife.Tools.Tool.ColorSelection(TinyLife.Utilities.ColorScheme, System.Action&lt;int&gt;)') and object previews
  
  
<a name='TinyLife_Tools_RoofTool_ShouldHighlightSelectedObject()'></a>
## RoofTool.ShouldHighlightSelectedObject() Method
Whether or not the [SelectedObject](Tool#TinyLife_Tools_Tool_SelectedObject 'TinyLife.Tools.Tool.SelectedObject') should currently have a white highlight around it.  
This method defaults to return true if [IsMouseOnUi()](GameImpl#TinyLife_GameImpl_IsMouseOnUi() 'TinyLife.GameImpl.IsMouseOnUi()') is false.  
```csharp
public override bool ShouldHighlightSelectedObject();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the selected object should be highlighted
  
<a name='TinyLife_Tools_RoofTool_Update(Microsoft_Xna_Framework_GameTime)'></a>
## RoofTool.Update(GameTime) Method
This method is called every update frame for the [CurrentTool](GameImpl#TinyLife_GameImpl_CurrentTool 'TinyLife.GameImpl.CurrentTool').  
```csharp
public override void Update(Microsoft.Xna.Framework.GameTime time);
```
#### Parameters
<a name='TinyLife_Tools_RoofTool_Update(Microsoft_Xna_Framework_GameTime)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
  
