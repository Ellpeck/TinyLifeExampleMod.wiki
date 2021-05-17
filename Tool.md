#### [Tiny Life](Home 'Home')
### [TinyLife.Tools](TinyLife_Tools 'TinyLife.Tools')
## Tool Class
A tool is a type of game mode that is currently active.  
Tools are split up into the [PlayModeTool](Tool#TinyLife_Tools_Tool_PlayModeTool 'TinyLife.Tools.Tool.PlayModeTool') and [BuildTools](Tool#TinyLife_Tools_Tool_BuildTools 'TinyLife.Tools.Tool.BuildTools'), the latter of which holds all tools that can be found in the build menu.  
```csharp
public class Tool
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Tool  

Derived  
&#8627; [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool')  
&#8627; [LotTool](LotTool 'TinyLife.Tools.LotTool')  
&#8627; [MoveLotTool](MoveLotTool 'TinyLife.Tools.MoveLotTool')  
&#8627; [MoveTool](MoveTool 'TinyLife.Tools.MoveTool')  
&#8627; [OpeningTool](OpeningTool 'TinyLife.Tools.OpeningTool')  
&#8627; [PlayModeTool](PlayModeTool 'TinyLife.Tools.PlayModeTool')  
&#8627; [RemoveTool](RemoveTool 'TinyLife.Tools.RemoveTool')  
&#8627; [RoofTool](RoofTool 'TinyLife.Tools.RoofTool')  
&#8627; [TileTool](TileTool 'TinyLife.Tools.TileTool')  
&#8627; [WallpaperTool](WallpaperTool 'TinyLife.Tools.WallpaperTool')  
&#8627; [WallTool](WallTool 'TinyLife.Tools.WallTool')  
### Constructors
<a name='TinyLife_Tools_Tool_Tool(MLEM_Textures_TextureRegion_bool)'></a>
## Tool.Tool(TextureRegion, bool) Constructor
Creates a new tool with the given settings  
```csharp
public Tool(MLEM.Textures.TextureRegion texture, bool displayAsTab=false);
```
#### Parameters
<a name='TinyLife_Tools_Tool_Tool(MLEM_Textures_TextureRegion_bool)_texture'></a>
`texture` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The texture of the tool icon
  
<a name='TinyLife_Tools_Tool_Tool(MLEM_Textures_TextureRegion_bool)_displayAsTab'></a>
`displayAsTab` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Wheteher or not this tool should display as a tab. Defaults to false.
  
  
### Fields
<a name='TinyLife_Tools_Tool_BuildTools'></a>
## Tool.BuildTools Field
A set of [Tool](Tool 'TinyLife.Tools.Tool') instances that can be activated using the build mode menu.  
All tools in this list are automatically added to the menu.  
```csharp
public static readonly List<Tool> BuildTools;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Tool](Tool 'TinyLife.Tools.Tool')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='TinyLife_Tools_Tool_DisplayAsTab'></a>
## Tool.DisplayAsTab Field
Whether or not this tool should be displayed as a tab (like the [RemoveTool](Tool#TinyLife_Tools_Tool_RemoveTool 'TinyLife.Tools.Tool.RemoveTool')) or a button in the build menu  
```csharp
public readonly bool DisplayAsTab;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Tools_Tool_MousePos'></a>
## Tool.MousePos Field
The position of the mouse in world coordinates.  
This position is set every [Update(GameTime)](Tool#TinyLife_Tools_Tool_Update(Microsoft_Xna_Framework_GameTime) 'TinyLife.Tools.Tool.Update(Microsoft.Xna.Framework.GameTime)') call.  
```csharp
protected Vector2 MousePos;
```
#### Field Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
<a name='TinyLife_Tools_Tool_MoveTool'></a>
## Tool.MoveTool Field
The [MoveTool](Tool#TinyLife_Tools_Tool_MoveTool 'TinyLife.Tools.Tool.MoveTool') singleton  
```csharp
public static readonly MoveTool MoveTool;
```
#### Field Value
[MoveTool](MoveTool 'TinyLife.Tools.MoveTool')
  
<a name='TinyLife_Tools_Tool_PlayModeTool'></a>
## Tool.PlayModeTool Field
The [PlayModeTool](Tool#TinyLife_Tools_Tool_PlayModeTool 'TinyLife.Tools.Tool.PlayModeTool') singleton, which is activated when build mode is inactive.  
```csharp
public static readonly PlayModeTool PlayModeTool;
```
#### Field Value
[PlayModeTool](PlayModeTool 'TinyLife.Tools.PlayModeTool')
  
<a name='TinyLife_Tools_Tool_RemoveTool'></a>
## Tool.RemoveTool Field
The [RemoveTool](Tool#TinyLife_Tools_Tool_RemoveTool 'TinyLife.Tools.Tool.RemoveTool') singleton, which is activated using the Remove tab in the build menu or by holding the control key.  
```csharp
public static readonly RemoveTool RemoveTool;
```
#### Field Value
[RemoveTool](RemoveTool 'TinyLife.Tools.RemoveTool')
  
<a name='TinyLife_Tools_Tool_Texture'></a>
## Tool.Texture Field
The texture region that should be used to display this tool in the build menu  
```csharp
public readonly TextureRegion Texture;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
### Properties
<a name='TinyLife_Tools_Tool_Input'></a>
## Tool.Input Property
This game's input handler. This can easily be accessed through [MLEM.Startup.MlemGame.Input](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Startup.MlemGame.Input 'MLEM.Startup.MlemGame.Input').  
```csharp
protected static MLEM.Input.InputHandler Input { get; }
```
#### Property Value
[MLEM.Input.InputHandler](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Input.InputHandler 'MLEM.Input.InputHandler')
  
<a name='TinyLife_Tools_Tool_Map'></a>
## Tool.Map Property
The map that the game is currently on, or ```csharp
null```
 if in the main menu  
```csharp
protected static TinyLife.World.Map Map { get; }
```
#### Property Value
[Map](Map 'TinyLife.World.Map')
  
<a name='TinyLife_Tools_Tool_Money'></a>
## Tool.Money Property
The money that this household has, rounded by two digits after the decimal point  
```csharp
protected static float Money { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Tools_Tool_SelectedObject'></a>
## Tool.SelectedObject Property
The [MapObject](MapObject 'TinyLife.Objects.MapObject') that is currently below the mouse, or null if there is none.  
This object selection mechanic uses pixel-perfect collision based on the object's rendered texture.  
```csharp
public static TinyLife.Objects.MapObject SelectedObject { get; }
```
#### Property Value
[MapObject](MapObject 'TinyLife.Objects.MapObject')
  
<a name='TinyLife_Tools_Tool_SelectedWall'></a>
## Tool.SelectedWall Property
The [Wall](Wall 'TinyLife.World.Wall') that is currently below the mouse, or null if there is none.  
This object selection mechanic uses pixel-perfect collision based on the wall's rendered texture.  
```csharp
public static TinyLife.World.Wall SelectedWall { get; }
```
#### Property Value
[Wall](Wall 'TinyLife.World.Wall')
  
### Methods
<a name='TinyLife_Tools_Tool_BuildModeButton(string_MLEM_Ui_Elements_Element_GenericCallback_MLEM_Ui_Elements_Element_DrawCallback_float_MLEM_Textures_TextureRegion_TinyLife_LnCategory_System_Collections_Generic_IEnumerable_string_)'></a>
## Tool.BuildModeButton(string, GenericCallback, DrawCallback, float, TextureRegion, LnCategory, IEnumerable&lt;string&gt;) Method
Creates a new [MLEM.Ui.Elements.Button](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Button 'MLEM.Ui.Elements.Button') in the style of each build mode content button, like the ones that display the furniture that can be bought.  
```csharp
public static MLEM.Ui.Elements.Button BuildModeButton(string name, MLEM.Ui.Elements.Element.GenericCallback onPressed, MLEM.Ui.Elements.Element.DrawCallback onDrawn, float price, MLEM.Textures.TextureRegion icon, TinyLife.LnCategory category=TinyLife.LnCategory.BuildMode, System.Collections.Generic.IEnumerable<string> description=null);
```
#### Parameters
<a name='TinyLife_Tools_Tool_BuildModeButton(string_MLEM_Ui_Elements_Element_GenericCallback_MLEM_Ui_Elements_Element_DrawCallback_float_MLEM_Textures_TextureRegion_TinyLife_LnCategory_System_Collections_Generic_IEnumerable_string_)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name that should be displayed when hovering the button. This should be unlocalized.
  
<a name='TinyLife_Tools_Tool_BuildModeButton(string_MLEM_Ui_Elements_Element_GenericCallback_MLEM_Ui_Elements_Element_DrawCallback_float_MLEM_Textures_TextureRegion_TinyLife_LnCategory_System_Collections_Generic_IEnumerable_string_)_onPressed'></a>
`onPressed` [MLEM.Ui.Elements.Element.GenericCallback](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Element.GenericCallback 'MLEM.Ui.Elements.Element.GenericCallback')  
A fucntion that is called when the created button is pressed
  
<a name='TinyLife_Tools_Tool_BuildModeButton(string_MLEM_Ui_Elements_Element_GenericCallback_MLEM_Ui_Elements_Element_DrawCallback_float_MLEM_Textures_TextureRegion_TinyLife_LnCategory_System_Collections_Generic_IEnumerable_string_)_onDrawn'></a>
`onDrawn` [MLEM.Ui.Elements.Element.DrawCallback](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Element.DrawCallback 'MLEM.Ui.Elements.Element.DrawCallback')  
A function that is called when the created button is drawn
  
<a name='TinyLife_Tools_Tool_BuildModeButton(string_MLEM_Ui_Elements_Element_GenericCallback_MLEM_Ui_Elements_Element_DrawCallback_float_MLEM_Textures_TextureRegion_TinyLife_LnCategory_System_Collections_Generic_IEnumerable_string_)_price'></a>
`price` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The price that should be displayed for this object
  
<a name='TinyLife_Tools_Tool_BuildModeButton(string_MLEM_Ui_Elements_Element_GenericCallback_MLEM_Ui_Elements_Element_DrawCallback_float_MLEM_Textures_TextureRegion_TinyLife_LnCategory_System_Collections_Generic_IEnumerable_string_)_icon'></a>
`icon` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The build mode category icon of this object
  
<a name='TinyLife_Tools_Tool_BuildModeButton(string_MLEM_Ui_Elements_Element_GenericCallback_MLEM_Ui_Elements_Element_DrawCallback_float_MLEM_Textures_TextureRegion_TinyLife_LnCategory_System_Collections_Generic_IEnumerable_string_)_category'></a>
`category` [LnCategory](LnCategory 'TinyLife.LnCategory')  
The localization category that should be used to localize [name](Tool#TinyLife_Tools_Tool_BuildModeButton(string_MLEM_Ui_Elements_Element_GenericCallback_MLEM_Ui_Elements_Element_DrawCallback_float_MLEM_Textures_TextureRegion_TinyLife_LnCategory_System_Collections_Generic_IEnumerable_string_)_name 'TinyLife.Tools.Tool.BuildModeButton(string, MLEM.Ui.Elements.Element.GenericCallback, MLEM.Ui.Elements.Element.DrawCallback, float, MLEM.Textures.TextureRegion, TinyLife.LnCategory, System.Collections.Generic.IEnumerable&lt;string&gt;).name'), defaults to [BuildMode](LnCategory#TinyLife_LnCategory_BuildMode 'TinyLife.LnCategory.BuildMode')
  
<a name='TinyLife_Tools_Tool_BuildModeButton(string_MLEM_Ui_Elements_Element_GenericCallback_MLEM_Ui_Elements_Element_DrawCallback_float_MLEM_Textures_TextureRegion_TinyLife_LnCategory_System_Collections_Generic_IEnumerable_string_)_description'></a>
`description` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
An optional set of text lines that will be inserted into the tooltip's description part
  
#### Returns
[MLEM.Ui.Elements.Button](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Button 'MLEM.Ui.Elements.Button')  
A new button with the passed settings
  
<a name='TinyLife_Tools_Tool_CanSaveOrSwitchModes()'></a>
## Tool.CanSaveOrSwitchModes() Method
Whether or not the game [CanSaveOrSwitchModes()](GameImpl#TinyLife_GameImpl_CanSaveOrSwitchModes() 'TinyLife.GameImpl.CanSaveOrSwitchModes()') currently, while this tool is selected  
```csharp
public virtual bool CanSaveOrSwitchModes();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the game can be saved or mode switched right now
  
<a name='TinyLife_Tools_Tool_Closed()'></a>
## Tool.Closed() Method
Called when this build tool is closed.  
By default, this method removes its elements from the ui.  
```csharp
public virtual void Closed();
```
  
<a name='TinyLife_Tools_Tool_ColorSelection(TinyLife_Utilities_ColorScheme_System_Action_int_)'></a>
## Tool.ColorSelection(ColorScheme, Action&lt;int&gt;) Method
Creates a new [MLEM.Ui.Elements.Group](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Group 'MLEM.Ui.Elements.Group') that resembles a set of color selection buttons.  
This is used by [CharacterCreator](CharacterCreator 'TinyLife.Uis.CharacterCreator'), as well as tools like the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool').  
```csharp
public static MLEM.Ui.Elements.Group ColorSelection(TinyLife.Utilities.ColorScheme colors, System.Action<int> onPressed);
```
#### Parameters
<a name='TinyLife_Tools_Tool_ColorSelection(TinyLife_Utilities_ColorScheme_System_Action_int_)_colors'></a>
`colors` [ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')  
The color scheme to create buttons for
  
<a name='TinyLife_Tools_Tool_ColorSelection(TinyLife_Utilities_ColorScheme_System_Action_int_)_onPressed'></a>
`onPressed` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
A function that returns the index of the button (and color) that has been pressed
  
#### Returns
[MLEM.Ui.Elements.Group](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Group 'MLEM.Ui.Elements.Group')  
A group of buttons with the given settings
  
<a name='TinyLife_Tools_Tool_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)'></a>
## Tool.Draw(GameTime, SpriteBatch) Method
This method is called every draw frame for the [CurrentTool](GameImpl#TinyLife_GameImpl_CurrentTool 'TinyLife.GameImpl.CurrentTool').  
Note that this method is only called if the mouse is not hovering over any ui elements.  
```csharp
public virtual void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch);
```
#### Parameters
<a name='TinyLife_Tools_Tool_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_Tools_Tool_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch used for drawing
  
  
<a name='TinyLife_Tools_Tool_ForceWallsUp()'></a>
## Tool.ForceWallsUp() Method
Returns whether the [WallDisplay](WallDisplay 'TinyLife.WallDisplay') should be forcibly changed by this tool.  
If it shouldn't be changed, null should be returned. Otherwise, the required [WallDisplay](WallDisplay 'TinyLife.WallDisplay') should be returned.  
```csharp
public virtual System.Nullable<TinyLife.WallDisplay> ForceWallsUp();
```
#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[WallDisplay](WallDisplay 'TinyLife.WallDisplay')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The required wall display, or null if the default should be used
  
<a name='TinyLife_Tools_Tool_GetClosestWallDirection(Microsoft_Xna_Framework_Point)'></a>
## Tool.GetClosestWallDirection(Point) Method
Returns the direction of the wall that the mouse position is currently closest to.  
```csharp
protected MLEM.Misc.Direction2 GetClosestWallDirection(Microsoft.Xna.Framework.Point hoveredPos);
```
#### Parameters
<a name='TinyLife_Tools_Tool_GetClosestWallDirection(Microsoft_Xna_Framework_Point)_hoveredPos'></a>
`hoveredPos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position that the mouse is on, in world space
  
#### Returns
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The closest wall direction, or [MLEM.Misc.Direction2.Up](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2.Up 'MLEM.Misc.Direction2.Up') if there is none
  
<a name='TinyLife_Tools_Tool_GetMouseCursor()'></a>
## Tool.GetMouseCursor() Method
Returns the [CursorType](CursorType 'TinyLife.Uis.CursorType') that this tool should currently display.  
By default, [Default](CursorType#TinyLife_Uis_CursorType_Default 'TinyLife.Uis.CursorType.Default') is returned.  
```csharp
public virtual TinyLife.Uis.CursorType GetMouseCursor();
```
#### Returns
[CursorType](CursorType 'TinyLife.Uis.CursorType')  
The cursor type
  
<a name='TinyLife_Tools_Tool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel)'></a>
## Tool.InitBuildModeUi(Panel, Panel) Method
Override this method to add custom content to the passed ui elements.  
By default, this method does nothing.  
```csharp
protected virtual void InitBuildModeUi(MLEM.Ui.Elements.Panel content, MLEM.Ui.Elements.Panel zoom);
```
#### Parameters
<a name='TinyLife_Tools_Tool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel)_content'></a>
`content` [MLEM.Ui.Elements.Panel](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Panel 'MLEM.Ui.Elements.Panel')  
The main content panel. Add custom [BuildModeButton(string, GenericCallback, DrawCallback, float, TextureRegion, LnCategory, IEnumerable&lt;string&gt;)](Tool#TinyLife_Tools_Tool_BuildModeButton(string_MLEM_Ui_Elements_Element_GenericCallback_MLEM_Ui_Elements_Element_DrawCallback_float_MLEM_Textures_TextureRegion_TinyLife_LnCategory_System_Collections_Generic_IEnumerable_string_) 'TinyLife.Tools.Tool.BuildModeButton(string, MLEM.Ui.Elements.Element.GenericCallback, MLEM.Ui.Elements.Element.DrawCallback, float, MLEM.Textures.TextureRegion, TinyLife.LnCategory, System.Collections.Generic.IEnumerable&lt;string&gt;)') instances here.
  
<a name='TinyLife_Tools_Tool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel)_zoom'></a>
`zoom` [MLEM.Ui.Elements.Panel](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Panel 'MLEM.Ui.Elements.Panel')  
The zoom panel that contains [ColorSelection(ColorScheme, Action&lt;int&gt;)](Tool#TinyLife_Tools_Tool_ColorSelection(TinyLife_Utilities_ColorScheme_System_Action_int_) 'TinyLife.Tools.Tool.ColorSelection(TinyLife.Utilities.ColorScheme, System.Action&lt;int&gt;)') and object previews
  
  
<a name='TinyLife_Tools_Tool_IsOnLot(Microsoft_Xna_Framework_Point)'></a>
## Tool.IsOnLot(Point) Method
Returns whether or not the passed position is on the currently edited lot ([CurrentLot](GameImpl#TinyLife_GameImpl_CurrentLot 'TinyLife.GameImpl.CurrentLot'))  
```csharp
public static bool IsOnLot(Microsoft.Xna.Framework.Point pos);
```
#### Parameters
<a name='TinyLife_Tools_Tool_IsOnLot(Microsoft_Xna_Framework_Point)_pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to check
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the position is on the current lot
  
<a name='TinyLife_Tools_Tool_Opened()'></a>
## Tool.Opened() Method
Called when this build tool is opened.  
By default, this method initializes several settings and calls [InitBuildModeUi(Panel, Panel)](Tool#TinyLife_Tools_Tool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel) 'TinyLife.Tools.Tool.InitBuildModeUi(MLEM.Ui.Elements.Panel, MLEM.Ui.Elements.Panel)').  
```csharp
public virtual void Opened();
```
  
<a name='TinyLife_Tools_Tool_ShouldHighlightSelectedObject()'></a>
## Tool.ShouldHighlightSelectedObject() Method
Whether or not the [SelectedObject](Tool#TinyLife_Tools_Tool_SelectedObject 'TinyLife.Tools.Tool.SelectedObject') should currently have a white highlight around it.  
This method defaults to return true if [IsMouseOnUi()](GameImpl#TinyLife_GameImpl_IsMouseOnUi() 'TinyLife.GameImpl.IsMouseOnUi()') is false.  
```csharp
public virtual bool ShouldHighlightSelectedObject();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the selected object should be highlighted
  
<a name='TinyLife_Tools_Tool_Update(Microsoft_Xna_Framework_GameTime)'></a>
## Tool.Update(GameTime) Method
This method is called every update frame for the [CurrentTool](GameImpl#TinyLife_GameImpl_CurrentTool 'TinyLife.GameImpl.CurrentTool').  
```csharp
public virtual void Update(Microsoft.Xna.Framework.GameTime time);
```
#### Parameters
<a name='TinyLife_Tools_Tool_Update(Microsoft_Xna_Framework_GameTime)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
  
