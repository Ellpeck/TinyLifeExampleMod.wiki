#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Tools](./TinyLife-Tools.md 'TinyLife.Tools')
## Tool Class
A tool is a type of game mode that is currently active.  
Tools are split up into the [PlayModeTool](./Tool-PlayModeTool.md 'TinyLife.Tools.Tool.PlayModeTool') and [BuildTools](./Tool-BuildTools.md 'TinyLife.Tools.Tool.BuildTools'), the latter of which holds all tools that can be found in the build menu.  
```csharp
public class Tool
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Tool  

Derived  
&#8627; [FurnitureTool](./FurnitureTool.md 'TinyLife.Tools.FurnitureTool')  
&#8627; [LotTool](./LotTool.md 'TinyLife.Tools.LotTool')  
&#8627; [MoveLotTool](./MoveLotTool.md 'TinyLife.Tools.MoveLotTool')  
&#8627; [MoveTool](./MoveTool.md 'TinyLife.Tools.MoveTool')  
&#8627; [OpeningTool](./OpeningTool.md 'TinyLife.Tools.OpeningTool')  
&#8627; [PlayModeTool](./PlayModeTool.md 'TinyLife.Tools.PlayModeTool')  
&#8627; [RemoveTool](./RemoveTool.md 'TinyLife.Tools.RemoveTool')  
&#8627; [RoofTool](./RoofTool.md 'TinyLife.Tools.RoofTool')  
&#8627; [TileTool](./TileTool.md 'TinyLife.Tools.TileTool')  
&#8627; [WallpaperTool](./WallpaperTool.md 'TinyLife.Tools.WallpaperTool')  
&#8627; [WallTool](./WallTool.md 'TinyLife.Tools.WallTool')  
### Constructors
- [Tool(MLEM.Textures.TextureRegion, bool)](./Tool-Tool(TextureRegion_bool).md 'TinyLife.Tools.Tool.Tool(MLEM.Textures.TextureRegion, bool)')
### Fields
- [BuildTools](./Tool-BuildTools.md 'TinyLife.Tools.Tool.BuildTools')
- [DisplayAsTab](./Tool-DisplayAsTab.md 'TinyLife.Tools.Tool.DisplayAsTab')
- [MousePos](./Tool-MousePos.md 'TinyLife.Tools.Tool.MousePos')
- [MoveTool](./Tool-MoveTool.md 'TinyLife.Tools.Tool.MoveTool')
- [PlayModeTool](./Tool-PlayModeTool.md 'TinyLife.Tools.Tool.PlayModeTool')
- [RemoveTool](./Tool-RemoveTool.md 'TinyLife.Tools.Tool.RemoveTool')
- [Texture](./Tool-Texture.md 'TinyLife.Tools.Tool.Texture')
### Properties
- [Input](./Tool-Input.md 'TinyLife.Tools.Tool.Input')
- [Map](./Tool-Map.md 'TinyLife.Tools.Tool.Map')
- [Money](./Tool-Money.md 'TinyLife.Tools.Tool.Money')
- [SelectedObject](./Tool-SelectedObject.md 'TinyLife.Tools.Tool.SelectedObject')
### Methods
- [BuildModeButton(string, MLEM.Ui.Elements.Element.GenericCallback, MLEM.Ui.Elements.Element.DrawCallback, float, MLEM.Textures.TextureRegion, TinyLife.LnCategory, System.Collections.Generic.IEnumerable&lt;string&gt;)](./Tool-BuildModeButton(string_GenericCallback_DrawCallback_float_TextureRegion_LnCategory_IEnumerable-string-).md 'TinyLife.Tools.Tool.BuildModeButton(string, MLEM.Ui.Elements.Element.GenericCallback, MLEM.Ui.Elements.Element.DrawCallback, float, MLEM.Textures.TextureRegion, TinyLife.LnCategory, System.Collections.Generic.IEnumerable&lt;string&gt;)')
- [CanSaveOrSwitchModes()](./Tool-CanSaveOrSwitchModes().md 'TinyLife.Tools.Tool.CanSaveOrSwitchModes()')
- [Closed()](./Tool-Closed().md 'TinyLife.Tools.Tool.Closed()')
- [ColorSelection(TinyLife.Utilities.ColorScheme, System.Action&lt;int&gt;)](./Tool-ColorSelection(ColorScheme_Action-int-).md 'TinyLife.Tools.Tool.ColorSelection(TinyLife.Utilities.ColorScheme, System.Action&lt;int&gt;)')
- [Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch)](./Tool-Draw(GameTime_SpriteBatch).md 'TinyLife.Tools.Tool.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch)')
- [ForceWallsUp()](./Tool-ForceWallsUp().md 'TinyLife.Tools.Tool.ForceWallsUp()')
- [GetClosestWallDirection(Microsoft.Xna.Framework.Point)](./Tool-GetClosestWallDirection(Point).md 'TinyLife.Tools.Tool.GetClosestWallDirection(Microsoft.Xna.Framework.Point)')
- [GetMouseCursor()](./Tool-GetMouseCursor().md 'TinyLife.Tools.Tool.GetMouseCursor()')
- [InitBuildModeUi(MLEM.Ui.Elements.Panel, MLEM.Ui.Elements.Panel)](./Tool-InitBuildModeUi(Panel_Panel).md 'TinyLife.Tools.Tool.InitBuildModeUi(MLEM.Ui.Elements.Panel, MLEM.Ui.Elements.Panel)')
- [IsOnLot(Microsoft.Xna.Framework.Point)](./Tool-IsOnLot(Point).md 'TinyLife.Tools.Tool.IsOnLot(Microsoft.Xna.Framework.Point)')
- [Opened()](./Tool-Opened().md 'TinyLife.Tools.Tool.Opened()')
- [ShouldHighlightSelectedObject()](./Tool-ShouldHighlightSelectedObject().md 'TinyLife.Tools.Tool.ShouldHighlightSelectedObject()')
- [Update(Microsoft.Xna.Framework.GameTime)](./Tool-Update(GameTime).md 'TinyLife.Tools.Tool.Update(Microsoft.Xna.Framework.GameTime)')
