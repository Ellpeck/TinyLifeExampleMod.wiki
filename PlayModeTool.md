#### [Tiny Life](Home 'Home')
### [TinyLife.Tools](TinyLife_Tools 'TinyLife.Tools')
## PlayModeTool Class
A tool is a type of game mode that is currently active.  
Tools are split up into the [PlayModeTool](Tool#TinyLife_Tools_Tool_PlayModeTool 'TinyLife.Tools.Tool.PlayModeTool') and [BuildTools](Tool#TinyLife_Tools_Tool_BuildTools 'TinyLife.Tools.Tool.BuildTools'), the latter of which holds all tools that can be found in the build menu.  
```csharp
public class PlayModeTool : TinyLife.Tools.Tool
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Tool](Tool 'TinyLife.Tools.Tool') &#129106; PlayModeTool  
### Constructors
<a name='TinyLife_Tools_PlayModeTool_PlayModeTool()'></a>
## PlayModeTool.PlayModeTool() Constructor
Initializes a new instance of the [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') class.
```csharp
public PlayModeTool();
```
  
### Properties
<a name='TinyLife_Tools_PlayModeTool_SelectedPerson'></a>
## PlayModeTool.SelectedPerson Property
Stores the [Person](Person 'TinyLife.Objects.Person') that is currently selected  
```csharp
public TinyLife.Objects.Person SelectedPerson { get; set; }
```
#### Property Value
[Person](Person 'TinyLife.Objects.Person')
  
<a name='TinyLife_Tools_PlayModeTool_SelectedStat'></a>
## PlayModeTool.SelectedStat Property
The [StatType](PlayModeTool_StatType 'TinyLife.Tools.PlayModeTool.StatType') that is currently se  
```csharp
public TinyLife.Tools.PlayModeTool.StatType SelectedStat { get; set; }
```
#### Property Value
[StatType](PlayModeTool_StatType 'TinyLife.Tools.PlayModeTool.StatType')
  
### Methods
<a name='TinyLife_Tools_PlayModeTool_Closed()'></a>
## PlayModeTool.Closed() Method
Called when this build tool is closed.  
By default, this method removes its elements from the ui.  
```csharp
public override void Closed();
```
  
<a name='TinyLife_Tools_PlayModeTool_Opened()'></a>
## PlayModeTool.Opened() Method
Called when this build tool is opened.  
By default, this method initializes several settings and calls [InitBuildModeUi(Panel, Panel)](Tool#TinyLife_Tools_Tool_InitBuildModeUi(MLEM_Ui_Elements_Panel_MLEM_Ui_Elements_Panel) 'TinyLife.Tools.Tool.InitBuildModeUi(MLEM.Ui.Elements.Panel, MLEM.Ui.Elements.Panel)').  
```csharp
public override void Opened();
```
  
<a name='TinyLife_Tools_PlayModeTool_Update(Microsoft_Xna_Framework_GameTime)'></a>
## PlayModeTool.Update(GameTime) Method
This method is called every update frame for the [CurrentTool](GameImpl#TinyLife_GameImpl_CurrentTool 'TinyLife.GameImpl.CurrentTool').  
```csharp
public override void Update(Microsoft.Xna.Framework.GameTime time);
```
#### Parameters
<a name='TinyLife_Tools_PlayModeTool_Update(Microsoft_Xna_Framework_GameTime)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
  
