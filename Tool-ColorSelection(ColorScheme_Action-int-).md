#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Tools](./TinyLife-Tools.md 'TinyLife.Tools').[Tool](./Tool.md 'TinyLife.Tools.Tool')
## Tool.ColorSelection(TinyLife.Utilities.ColorScheme, System.Action&lt;int&gt;) Method
Creates a new [MLEM.Ui.Elements.Group](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Group 'MLEM.Ui.Elements.Group') that resembles a set of color selection buttons.  
This is used by [CharacterCreator](./CharacterCreator.md 'TinyLife.Uis.CharacterCreator'), as well as tools like the [FurnitureTool](./FurnitureTool.md 'TinyLife.Tools.FurnitureTool').  
```csharp
public static MLEM.Ui.Elements.Group ColorSelection(TinyLife.Utilities.ColorScheme colors, System.Action<int> onPressed);
```
#### Parameters
<a name='TinyLife-Tools-Tool-ColorSelection(TinyLife-Utilities-ColorScheme_System-Action-int-)-colors'></a>
`colors` [ColorScheme](./ColorScheme.md 'TinyLife.Utilities.ColorScheme')  
The color scheme to create buttons for  
  
<a name='TinyLife-Tools-Tool-ColorSelection(TinyLife-Utilities-ColorScheme_System-Action-int-)-onPressed'></a>
`onPressed` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
A function that returns the index of the button (and color) that has been pressed  
  
#### Returns
[MLEM.Ui.Elements.Group](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Group 'MLEM.Ui.Elements.Group')  
A group of buttons with the given settings  
