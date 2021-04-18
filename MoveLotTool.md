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
<a name='TinyLife_Tools_MoveLotTool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel)'></a>
## MoveLotTool.InitBuildModeUi(Panel, Panel) Method
Override this method to add custom content to the passed ui elements.  
By default, this method does nothing.  
```csharp
protected override void InitBuildModeUi(MLEM.Ui.Elements.Panel content, MLEM.Ui.Elements.Panel zoom);
```
#### Parameters
<a name='TinyLife_Tools_MoveLotTool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel)_content'></a>
`content` [MLEM.Ui.Elements.Panel](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Panel 'MLEM.Ui.Elements.Panel')  
The main content panel. Add custom [BuildModeButton(string, GenericCallback, DrawCallback, float, TextureRegion, LnCategory, IEnumerable&lt;string&gt;)](Tool#TinyLife_Tools_Tool_BuildModeButton(string_MLEM_Ui_Elements_Element_GenericCallback_MLEM_Ui_Elements_Element_DrawCallback_float_MLEM_Textures_TextureRegion_TinyLife_LnCategory_System_Collections_Generic_IEnumerable_string_) 'TinyLife.Tools.Tool.BuildModeButton(string, MLEM.Ui.Elements.Element.GenericCallback, MLEM.Ui.Elements.Element.DrawCallback, float, MLEM.Textures.TextureRegion, TinyLife.LnCategory, System.Collections.Generic.IEnumerable&lt;string&gt;)') instances here.
  
<a name='TinyLife_Tools_MoveLotTool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel)_zoom'></a>
`zoom` [MLEM.Ui.Elements.Panel](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Panel 'MLEM.Ui.Elements.Panel')  
The zoom panel that contains [ColorSelection(ColorScheme, Action&lt;int&gt;)](Tool#TinyLife_Tools_Tool_ColorSelection(TinyLife_Utilities_ColorScheme_System_Action_int_) 'TinyLife.Tools.Tool.ColorSelection(TinyLife.Utilities.ColorScheme, System.Action&lt;int&gt;)') and object previews
  
  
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
  
