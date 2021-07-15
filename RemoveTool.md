#### [Tiny Life](Home 'Home')
### [TinyLife.Tools](TinyLife_Tools 'TinyLife.Tools')
## RemoveTool Class
A tool is a type of game mode that is currently active.  
Tools are split up into the [PlayModeTool](Tool#TinyLife_Tools_Tool_PlayModeTool 'TinyLife.Tools.Tool.PlayModeTool') and [BuildTools](Tool#TinyLife_Tools_Tool_BuildTools 'TinyLife.Tools.Tool.BuildTools'), the latter of which holds all tools that can be found in the build menu.  
```csharp
public class RemoveTool : TinyLife.Tools.Tool
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Tool](Tool 'TinyLife.Tools.Tool') &#129106; RemoveTool  
### Constructors
<a name='TinyLife_Tools_RemoveTool_RemoveTool()'></a>
## RemoveTool.RemoveTool() Constructor
Initializes a new instance of the [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') class.
```csharp
public RemoveTool();
```
  
### Methods
<a name='TinyLife_Tools_RemoveTool_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)'></a>
## RemoveTool.Draw(GameTime, SpriteBatch) Method
This method is called every draw frame for the [CurrentTool](GameImpl#TinyLife_GameImpl_CurrentTool 'TinyLife.GameImpl.CurrentTool').  
Note that this method is only called if the mouse is not hovering over any ui elements.  
```csharp
public override void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch);
```
#### Parameters
<a name='TinyLife_Tools_RemoveTool_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_Tools_RemoveTool_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch used for drawing
  
  
<a name='TinyLife_Tools_RemoveTool_GetMouseCursor()'></a>
## RemoveTool.GetMouseCursor() Method
Returns the [CursorType](CursorType 'TinyLife.Uis.CursorType') that this tool should currently display.  
By default, [Default](CursorType#TinyLife_Uis_CursorType_Default 'TinyLife.Uis.CursorType.Default') is returned.  
```csharp
public override TinyLife.Uis.CursorType GetMouseCursor();
```
#### Returns
[CursorType](CursorType 'TinyLife.Uis.CursorType')  
The cursor type
  
<a name='TinyLife_Tools_RemoveTool_PlayDestroySound()'></a>
## RemoveTool.PlayDestroySound() Method
Plays the destroy sound  
```csharp
public static void PlayDestroySound();
```
  
<a name='TinyLife_Tools_RemoveTool_RemoveFurniture(TinyLife_Objects_Furniture)'></a>
## RemoveTool.RemoveFurniture(Furniture) Method
Removes the given furniture from the world, additionally removing all of its [GetChildren&lt;T&gt;()](Furniture#TinyLife_Objects_Furniture_GetChildren_T_() 'TinyLife.Objects.Furniture.GetChildren&lt;T&gt;()') and adding the required amount of [Money](Tool#TinyLife_Tools_Tool_Money 'TinyLife.Tools.Tool.Money')
```csharp
public static void RemoveFurniture(TinyLife.Objects.Furniture furniture);
```
#### Parameters
<a name='TinyLife_Tools_RemoveTool_RemoveFurniture(TinyLife_Objects_Furniture)_furniture'></a>
`furniture` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The furniture item to remove
  
  
<a name='TinyLife_Tools_RemoveTool_RemoveRoof(TinyLife_World_Roof)'></a>
## RemoveTool.RemoveRoof(Roof) Method
Removes the given roof from the world, additionally removing any [CeilingHanging](ObjectCategory#TinyLife_Objects_ObjectCategory_CeilingHanging 'TinyLife.Objects.ObjectCategory.CeilingHanging') furniture below it and returning the money for the objects  
```csharp
public static void RemoveRoof(TinyLife.World.Roof roof);
```
#### Parameters
<a name='TinyLife_Tools_RemoveTool_RemoveRoof(TinyLife_World_Roof)_roof'></a>
`roof` [Roof](Roof 'TinyLife.World.Roof')  
The roof to remove
  
  
<a name='TinyLife_Tools_RemoveTool_RemoveWall(TinyLife_World_Wall)'></a>
## RemoveTool.RemoveWall(Wall) Method
Removes the given wall from the world, additionally removing any hanging [Furniture](Furniture 'TinyLife.Objects.Furniture') and adding the required amount of [Money](Tool#TinyLife_Tools_Tool_Money 'TinyLife.Tools.Tool.Money')
```csharp
public static void RemoveWall(TinyLife.World.Wall wall);
```
#### Parameters
<a name='TinyLife_Tools_RemoveTool_RemoveWall(TinyLife_World_Wall)_wall'></a>
`wall` [Wall](Wall 'TinyLife.World.Wall')  
The wall to remove
  
  
<a name='TinyLife_Tools_RemoveTool_ShouldHighlightSelectedObject()'></a>
## RemoveTool.ShouldHighlightSelectedObject() Method
Whether or not the [SelectedObject](Tool#TinyLife_Tools_Tool_SelectedObject 'TinyLife.Tools.Tool.SelectedObject') should currently have a white highlight around it.  
This method defaults to return true if [IsMouseOnUi()](GameImpl#TinyLife_GameImpl_IsMouseOnUi() 'TinyLife.GameImpl.IsMouseOnUi()') is false.  
```csharp
public override bool ShouldHighlightSelectedObject();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the selected object should be highlighted
  
<a name='TinyLife_Tools_RemoveTool_Update(Microsoft_Xna_Framework_GameTime)'></a>
## RemoveTool.Update(GameTime) Method
This method is called every update frame for the [CurrentTool](GameImpl#TinyLife_GameImpl_CurrentTool 'TinyLife.GameImpl.CurrentTool').  
```csharp
public override void Update(Microsoft.Xna.Framework.GameTime time);
```
#### Parameters
<a name='TinyLife_Tools_RemoveTool_Update(Microsoft_Xna_Framework_GameTime)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
  
