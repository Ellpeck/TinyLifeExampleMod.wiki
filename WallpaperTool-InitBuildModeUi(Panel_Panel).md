#### [Tiny Life](Home 'Home')
### [TinyLife.Tools](TinyLife-Tools 'TinyLife.Tools').[WallpaperTool](WallpaperTool 'TinyLife.Tools.WallpaperTool')
## WallpaperTool.InitBuildModeUi(MLEM.Ui.Elements.Panel, MLEM.Ui.Elements.Panel) Method
Override this method to add custom content to the passed ui elements.  
By default, this method does nothing.  
```csharp
protected override void InitBuildModeUi(MLEM.Ui.Elements.Panel content, MLEM.Ui.Elements.Panel zoom);
```
#### Parameters
<a name='TinyLife-Tools-WallpaperTool-InitBuildModeUi(MLEM-Ui-Elements-Panel_MLEM-Ui-Elements-Panel)-content'></a>
`content` [MLEM.Ui.Elements.Panel](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Panel 'MLEM.Ui.Elements.Panel')  
The main content panel. Add custom [BuildModeButton(string, MLEM.Ui.Elements.Element.GenericCallback, MLEM.Ui.Elements.Element.DrawCallback, float, MLEM.Textures.TextureRegion, TinyLife.LnCategory, System.Collections.Generic.IEnumerable&lt;string&gt;)](Tool-BuildModeButton(string_GenericCallback_DrawCallback_float_TextureRegion_LnCategory_IEnumerable-string-) 'TinyLife.Tools.Tool.BuildModeButton(string, MLEM.Ui.Elements.Element.GenericCallback, MLEM.Ui.Elements.Element.DrawCallback, float, MLEM.Textures.TextureRegion, TinyLife.LnCategory, System.Collections.Generic.IEnumerable&lt;string&gt;)') instances here.  
  
<a name='TinyLife-Tools-WallpaperTool-InitBuildModeUi(MLEM-Ui-Elements-Panel_MLEM-Ui-Elements-Panel)-zoom'></a>
`zoom` [MLEM.Ui.Elements.Panel](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Panel 'MLEM.Ui.Elements.Panel')  
The zoom panel that contains [ColorSelection(TinyLife.Utilities.ColorScheme, System.Action&lt;int&gt;)](Tool-ColorSelection(ColorScheme_Action-int-) 'TinyLife.Tools.Tool.ColorSelection(TinyLife.Utilities.ColorScheme, System.Action&lt;int&gt;)') and object previews  
  
