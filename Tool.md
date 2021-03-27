#### [Tiny Life](Home 'Home')
### [TinyLife.Tools](TinyLife-Tools 'TinyLife.Tools')
## Tool Class
A tool is a type of game mode that is currently active.  
Tools are split up into the [PlayModeTool](Tool-PlayModeTool 'TinyLife.Tools.Tool.PlayModeTool') and [BuildTools](Tool-BuildTools 'TinyLife.Tools.Tool.BuildTools'), the latter of which holds all tools that can be found in the build menu.  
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
- [Tool(MLEM.Textures.TextureRegion, bool)](Tool-Tool(TextureRegion_bool) 'TinyLife.Tools.Tool.Tool(MLEM.Textures.TextureRegion, bool)')
### Fields
- [BuildTools](Tool-BuildTools 'TinyLife.Tools.Tool.BuildTools')
- [DisplayAsTab](Tool-DisplayAsTab 'TinyLife.Tools.Tool.DisplayAsTab')
- [MousePos](Tool-MousePos 'TinyLife.Tools.Tool.MousePos')
- [MoveTool](Tool-MoveTool 'TinyLife.Tools.Tool.MoveTool')
- [PlayModeTool](Tool-PlayModeTool 'TinyLife.Tools.Tool.PlayModeTool')
- [RemoveTool](Tool-RemoveTool 'TinyLife.Tools.Tool.RemoveTool')
- [Texture](Tool-Texture 'TinyLife.Tools.Tool.Texture')
### Properties
- [Input](Tool-Input 'TinyLife.Tools.Tool.Input')
- [Map](Tool-Map 'TinyLife.Tools.Tool.Map')
- [Money](Tool-Money 'TinyLife.Tools.Tool.Money')
- [SelectedObject](Tool-SelectedObject 'TinyLife.Tools.Tool.SelectedObject')
### Methods
- [BuildModeButton(string, MLEM.Ui.Elements.Element.GenericCallback, MLEM.Ui.Elements.Element.DrawCallback, float, MLEM.Textures.TextureRegion, TinyLife.LnCategory, System.Collections.Generic.IEnumerable&lt;string&gt;)](Tool-BuildModeButton(string_GenericCallback_DrawCallback_float_TextureRegion_LnCategory_IEnumerable-string-) 'TinyLife.Tools.Tool.BuildModeButton(string, MLEM.Ui.Elements.Element.GenericCallback, MLEM.Ui.Elements.Element.DrawCallback, float, MLEM.Textures.TextureRegion, TinyLife.LnCategory, System.Collections.Generic.IEnumerable&lt;string&gt;)')
- [CanSaveOrSwitchModes()](Tool-CanSaveOrSwitchModes() 'TinyLife.Tools.Tool.CanSaveOrSwitchModes()')
- [Closed()](Tool-Closed() 'TinyLife.Tools.Tool.Closed()')
- [ColorSelection(TinyLife.Utilities.ColorScheme, System.Action&lt;int&gt;)](Tool-ColorSelection(ColorScheme_Action-int-) 'TinyLife.Tools.Tool.ColorSelection(TinyLife.Utilities.ColorScheme, System.Action&lt;int&gt;)')
- [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch)](Tool-Draw(GameTime_SpriteBatch) 'TinyLife.Tools.Tool.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch)')
- [ForceWallsUp()](Tool-ForceWallsUp() 'TinyLife.Tools.Tool.ForceWallsUp()')
- [GetClosestWallDirection(Microsoft.Xna.Framework.Point)](Tool-GetClosestWallDirection(Point) 'TinyLife.Tools.Tool.GetClosestWallDirection(Microsoft.Xna.Framework.Point)')
- [GetMouseCursor()](Tool-GetMouseCursor() 'TinyLife.Tools.Tool.GetMouseCursor()')
- [InitBuildModeUi(MLEM.Ui.Elements.Panel, MLEM.Ui.Elements.Panel)](Tool-InitBuildModeUi(Panel_Panel) 'TinyLife.Tools.Tool.InitBuildModeUi(MLEM.Ui.Elements.Panel, MLEM.Ui.Elements.Panel)')
- [IsOnLot(Microsoft.Xna.Framework.Point)](Tool-IsOnLot(Point) 'TinyLife.Tools.Tool.IsOnLot(Microsoft.Xna.Framework.Point)')
- [Opened()](Tool-Opened() 'TinyLife.Tools.Tool.Opened()')
- [ShouldHighlightSelectedObject()](Tool-ShouldHighlightSelectedObject() 'TinyLife.Tools.Tool.ShouldHighlightSelectedObject()')
- [Update(Microsoft.Xna.Framework.GameTime)](Tool-Update(GameTime) 'TinyLife.Tools.Tool.Update(Microsoft.Xna.Framework.GameTime)')
