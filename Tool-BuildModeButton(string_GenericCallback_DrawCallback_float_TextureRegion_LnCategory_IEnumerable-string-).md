#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Tools](./TinyLife-Tools.md 'TinyLife.Tools').[Tool](./Tool.md 'TinyLife.Tools.Tool')
## Tool.BuildModeButton(string, MLEM.Ui.Elements.Element.GenericCallback, MLEM.Ui.Elements.Element.DrawCallback, float, MLEM.Textures.TextureRegion, TinyLife.LnCategory, System.Collections.Generic.IEnumerable&lt;string&gt;) Method
Creates a new [MLEM.Ui.Elements.Button](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Button 'MLEM.Ui.Elements.Button') in the style of each build mode content button, like the ones that display the furniture that can be bought.  
```csharp
public static MLEM.Ui.Elements.Button BuildModeButton(string name, MLEM.Ui.Elements.Element.GenericCallback onPressed, MLEM.Ui.Elements.Element.DrawCallback onDrawn, float price, MLEM.Textures.TextureRegion icon, TinyLife.LnCategory category=TinyLife.LnCategory.BuildMode, System.Collections.Generic.IEnumerable<string> description=null);
```
#### Parameters
<a name='TinyLife-Tools-Tool-BuildModeButton(string_MLEM-Ui-Elements-Element-GenericCallback_MLEM-Ui-Elements-Element-DrawCallback_float_MLEM-Textures-TextureRegion_TinyLife-LnCategory_System-Collections-Generic-IEnumerable-string-)-name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name that should be displayed when hovering the button. This should be unlocalized.  
  
<a name='TinyLife-Tools-Tool-BuildModeButton(string_MLEM-Ui-Elements-Element-GenericCallback_MLEM-Ui-Elements-Element-DrawCallback_float_MLEM-Textures-TextureRegion_TinyLife-LnCategory_System-Collections-Generic-IEnumerable-string-)-onPressed'></a>
`onPressed` [MLEM.Ui.Elements.Element.GenericCallback](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Element.GenericCallback 'MLEM.Ui.Elements.Element.GenericCallback')  
A fucntion that is called when the created button is pressed  
  
<a name='TinyLife-Tools-Tool-BuildModeButton(string_MLEM-Ui-Elements-Element-GenericCallback_MLEM-Ui-Elements-Element-DrawCallback_float_MLEM-Textures-TextureRegion_TinyLife-LnCategory_System-Collections-Generic-IEnumerable-string-)-onDrawn'></a>
`onDrawn` [MLEM.Ui.Elements.Element.DrawCallback](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Element.DrawCallback 'MLEM.Ui.Elements.Element.DrawCallback')  
A function that is called when the created button is drawn  
  
<a name='TinyLife-Tools-Tool-BuildModeButton(string_MLEM-Ui-Elements-Element-GenericCallback_MLEM-Ui-Elements-Element-DrawCallback_float_MLEM-Textures-TextureRegion_TinyLife-LnCategory_System-Collections-Generic-IEnumerable-string-)-price'></a>
`price` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The price that should be displayed for this object  
  
<a name='TinyLife-Tools-Tool-BuildModeButton(string_MLEM-Ui-Elements-Element-GenericCallback_MLEM-Ui-Elements-Element-DrawCallback_float_MLEM-Textures-TextureRegion_TinyLife-LnCategory_System-Collections-Generic-IEnumerable-string-)-icon'></a>
`icon` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The build mode category icon of this object  
  
<a name='TinyLife-Tools-Tool-BuildModeButton(string_MLEM-Ui-Elements-Element-GenericCallback_MLEM-Ui-Elements-Element-DrawCallback_float_MLEM-Textures-TextureRegion_TinyLife-LnCategory_System-Collections-Generic-IEnumerable-string-)-category'></a>
`category` [LnCategory](./LnCategory.md 'TinyLife.LnCategory')  
The localization category that should be used to localize [name](#TinyLife-Tools-Tool-BuildModeButton(string_MLEM-Ui-Elements-Element-GenericCallback_MLEM-Ui-Elements-Element-DrawCallback_float_MLEM-Textures-TextureRegion_TinyLife-LnCategory_System-Collections-Generic-IEnumerable-string-)-name 'TinyLife.Tools.Tool.BuildModeButton(string, MLEM.Ui.Elements.Element.GenericCallback, MLEM.Ui.Elements.Element.DrawCallback, float, MLEM.Textures.TextureRegion, TinyLife.LnCategory, System.Collections.Generic.IEnumerable&lt;string&gt;).name'), defaults to [BuildMode](./LnCategory.md#LnCategory-BuildMode 'TinyLife.LnCategory.BuildMode')  
  
<a name='TinyLife-Tools-Tool-BuildModeButton(string_MLEM-Ui-Elements-Element-GenericCallback_MLEM-Ui-Elements-Element-DrawCallback_float_MLEM-Textures-TextureRegion_TinyLife-LnCategory_System-Collections-Generic-IEnumerable-string-)-description'></a>
`description` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
An optional set of text lines that will be inserted into the tooltip's description part  
  
#### Returns
[MLEM.Ui.Elements.Button](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Button 'MLEM.Ui.Elements.Button')  
A new button with the passed settings  
