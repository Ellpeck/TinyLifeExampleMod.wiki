#### [Tiny Life](Home 'Home')
### [TinyLife.Tools](TinyLife_Tools 'TinyLife.Tools')
## FurniturePlacer Class
A helper class that represents a tool part which allows the placement and movement of furniture objects.  
This class is used by [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') and [MoveTool](MoveTool 'TinyLife.Tools.MoveTool').  
```csharp
public class FurniturePlacer
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; FurniturePlacer  
### Constructors
<a name='TinyLife_Tools_FurniturePlacer_FurniturePlacer(System_Action_TinyLife_Objects_Furniture_)'></a>
## FurniturePlacer.FurniturePlacer(Action&lt;Furniture&gt;) Constructor
Creates a new furniture placer with the given settings  
```csharp
public FurniturePlacer(System.Action<TinyLife.Objects.Furniture> onPlaced=null);
```
#### Parameters
<a name='TinyLife_Tools_FurniturePlacer_FurniturePlacer(System_Action_TinyLife_Objects_Furniture_)_onPlaced'></a>
`onPlaced` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[Furniture](Furniture 'TinyLife.Objects.Furniture')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
An action that is invoked when the given furniture is placed by this placer
  
  
### Properties
<a name='TinyLife_Tools_FurniturePlacer_SelectedColors'></a>
## FurniturePlacer.SelectedColors Property
The color indices that are currently selected for the [SelectedFurniture](FurniturePlacer#TinyLife_Tools_FurniturePlacer_SelectedFurniture 'TinyLife.Tools.FurniturePlacer.SelectedFurniture')
```csharp
public int[] SelectedColors { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Tools_FurniturePlacer_SelectedFurniture'></a>
## FurniturePlacer.SelectedFurniture Property
The [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') that is currently selected for placement  
```csharp
public TinyLife.Objects.FurnitureType SelectedFurniture { get; set; }
```
#### Property Value
[FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')
  
<a name='TinyLife_Tools_FurniturePlacer_SelectedPreview'></a>
## FurniturePlacer.SelectedPreview Property
An instance of the [SelectedFurniture](FurniturePlacer#TinyLife_Tools_FurniturePlacer_SelectedFurniture 'TinyLife.Tools.FurniturePlacer.SelectedFurniture')
```csharp
public TinyLife.Objects.Furniture SelectedPreview { get; set; }
```
#### Property Value
[Furniture](Furniture 'TinyLife.Objects.Furniture')
  
### Methods
<a name='TinyLife_Tools_FurniturePlacer_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)'></a>
## FurniturePlacer.Draw(GameTime, SpriteBatch) Method
Draws the [SelectedPreview](FurniturePlacer#TinyLife_Tools_FurniturePlacer_SelectedPreview 'TinyLife.Tools.FurniturePlacer.SelectedPreview') of this furniture placer  
```csharp
public void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch);
```
#### Parameters
<a name='TinyLife_Tools_FurniturePlacer_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_Tools_FurniturePlacer_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
  
<a name='TinyLife_Tools_FurniturePlacer_ForceWallsUp()'></a>
## FurniturePlacer.ForceWallsUp() Method
Returns whether the [WallDisplay](WallDisplay 'TinyLife.WallDisplay') should be forcibly changed by this tool.  
If it shouldn't be changed, null should be returned. Otherwise, the required [WallDisplay](WallDisplay 'TinyLife.WallDisplay') should be returned.  
```csharp
public System.Nullable<TinyLife.WallDisplay> ForceWallsUp();
```
#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[WallDisplay](WallDisplay 'TinyLife.WallDisplay')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The required wall display, or null if the default should be used
  
<a name='TinyLife_Tools_FurniturePlacer_GetMouseCursor()'></a>
## FurniturePlacer.GetMouseCursor() Method
Returns the [CursorType](CursorType 'TinyLife.Uis.CursorType') that this tool should currently display.  
By default, [Default](CursorType#TinyLife_Uis_CursorType_Default 'TinyLife.Uis.CursorType.Default') is returned.  
```csharp
public TinyLife.Uis.CursorType GetMouseCursor();
```
#### Returns
[CursorType](CursorType 'TinyLife.Uis.CursorType')  
The cursor type
  
<a name='TinyLife_Tools_FurniturePlacer_HighlightSelectedObject()'></a>
## FurniturePlacer.HighlightSelectedObject() Method
Whether or not the [SelectedObject](Tool#TinyLife_Tools_Tool_SelectedObject 'TinyLife.Tools.Tool.SelectedObject') should currently have a white highlight around it.  
This method defaults to return true if [IsMouseOnUi()](GameImpl#TinyLife_GameImpl_IsMouseOnUi() 'TinyLife.GameImpl.IsMouseOnUi()') is false.  
```csharp
public bool HighlightSelectedObject();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the selected object should be highlighted
  
<a name='TinyLife_Tools_FurniturePlacer_SelectFurniture(TinyLife_Objects_FurnitureType_TinyLife_Objects_Furniture_System_Action_TinyLife_Objects_Furniture__MLEM_Misc_Direction2_int___bool)'></a>
## FurniturePlacer.SelectFurniture(FurnitureType, Furniture, Action&lt;Furniture&gt;, Direction2, int[], bool) Method
Selects the given [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType').  
If [exact](FurniturePlacer#TinyLife_Tools_FurniturePlacer_SelectFurniture(TinyLife_Objects_FurnitureType_TinyLife_Objects_Furniture_System_Action_TinyLife_Objects_Furniture__MLEM_Misc_Direction2_int___bool)_exact 'TinyLife.Tools.FurniturePlacer.SelectFurniture(TinyLife.Objects.FurnitureType, TinyLife.Objects.Furniture, System.Action&lt;TinyLife.Objects.Furniture&gt;, MLEM.Misc.Direction2, int[], bool).exact') is enabled, the [preview](FurniturePlacer#TinyLife_Tools_FurniturePlacer_SelectFurniture(TinyLife_Objects_FurnitureType_TinyLife_Objects_Furniture_System_Action_TinyLife_Objects_Furniture__MLEM_Misc_Direction2_int___bool)_preview 'TinyLife.Tools.FurniturePlacer.SelectFurniture(TinyLife.Objects.FurnitureType, TinyLife.Objects.Furniture, System.Action&lt;TinyLife.Objects.Furniture&gt;, MLEM.Misc.Direction2, int[], bool).preview') is the exact furniture instance that will be placed. If it is false, a new instance of the given [furniture](FurniturePlacer#TinyLife_Tools_FurniturePlacer_SelectFurniture(TinyLife_Objects_FurnitureType_TinyLife_Objects_Furniture_System_Action_TinyLife_Objects_Furniture__MLEM_Misc_Direction2_int___bool)_furniture 'TinyLife.Tools.FurniturePlacer.SelectFurniture(TinyLife.Objects.FurnitureType, TinyLife.Objects.Furniture, System.Action&lt;TinyLife.Objects.Furniture&gt;, MLEM.Misc.Direction2, int[], bool).furniture') will be created upon placement.  
```csharp
public void SelectFurniture(TinyLife.Objects.FurnitureType furniture, TinyLife.Objects.Furniture preview, System.Action<TinyLife.Objects.Furniture> variation, MLEM.Misc.Direction2 rotation, int[] colors, bool exact=false);
```
#### Parameters
<a name='TinyLife_Tools_FurniturePlacer_SelectFurniture(TinyLife_Objects_FurnitureType_TinyLife_Objects_Furniture_System_Action_TinyLife_Objects_Furniture__MLEM_Misc_Direction2_int___bool)_furniture'></a>
`furniture` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The furniture type to select
  
<a name='TinyLife_Tools_FurniturePlacer_SelectFurniture(TinyLife_Objects_FurnitureType_TinyLife_Objects_Furniture_System_Action_TinyLife_Objects_Furniture__MLEM_Misc_Direction2_int___bool)_preview'></a>
`preview` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
An instance of the given [furniture](FurniturePlacer#TinyLife_Tools_FurniturePlacer_SelectFurniture(TinyLife_Objects_FurnitureType_TinyLife_Objects_Furniture_System_Action_TinyLife_Objects_Furniture__MLEM_Misc_Direction2_int___bool)_furniture 'TinyLife.Tools.FurniturePlacer.SelectFurniture(TinyLife.Objects.FurnitureType, TinyLife.Objects.Furniture, System.Action&lt;TinyLife.Objects.Furniture&gt;, MLEM.Misc.Direction2, int[], bool).furniture')
  
<a name='TinyLife_Tools_FurniturePlacer_SelectFurniture(TinyLife_Objects_FurnitureType_TinyLife_Objects_Furniture_System_Action_TinyLife_Objects_Furniture__MLEM_Misc_Direction2_int___bool)_variation'></a>
`variation` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[Furniture](Furniture 'TinyLife.Objects.Furniture')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
A function that represents a furniture variation to place
  
<a name='TinyLife_Tools_FurniturePlacer_SelectFurniture(TinyLife_Objects_FurnitureType_TinyLife_Objects_Furniture_System_Action_TinyLife_Objects_Furniture__MLEM_Misc_Direction2_int___bool)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation to select
  
<a name='TinyLife_Tools_FurniturePlacer_SelectFurniture(TinyLife_Objects_FurnitureType_TinyLife_Objects_Furniture_System_Action_TinyLife_Objects_Furniture__MLEM_Misc_Direction2_int___bool)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to select
  
<a name='TinyLife_Tools_FurniturePlacer_SelectFurniture(TinyLife_Objects_FurnitureType_TinyLife_Objects_Furniture_System_Action_TinyLife_Objects_Furniture__MLEM_Misc_Direction2_int___bool)_exact'></a>
`exact` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the [preview](FurniturePlacer#TinyLife_Tools_FurniturePlacer_SelectFurniture(TinyLife_Objects_FurnitureType_TinyLife_Objects_Furniture_System_Action_TinyLife_Objects_Furniture__MLEM_Misc_Direction2_int___bool)_preview 'TinyLife.Tools.FurniturePlacer.SelectFurniture(TinyLife.Objects.FurnitureType, TinyLife.Objects.Furniture, System.Action&lt;TinyLife.Objects.Furniture&gt;, MLEM.Misc.Direction2, int[], bool).preview') is the exact instance that should be placed
  
  
<a name='TinyLife_Tools_FurniturePlacer_Update()'></a>
## FurniturePlacer.Update() Method
Updates this furniture placer.  
This should be called in [Update(GameTime)](Tool#TinyLife_Tools_Tool_Update(Microsoft_Xna_Framework_GameTime) 'TinyLife.Tools.Tool.Update(Microsoft.Xna.Framework.GameTime)') each frame.  
```csharp
public void Update();
```
  
