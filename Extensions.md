#### [Tiny Life](Home 'Home')
### [TinyLife.Utilities](TinyLife_Utilities 'TinyLife.Utilities')
## Extensions Class
A set of extensions for dealing with various things required by Tiny Life.  
```csharp
public static class Extensions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Extensions  
### Methods
<a name='TinyLife_Utilities_Extensions_AddHoverAnimation(MLEM_Ui_Elements_Button)'></a>
## Extensions.AddHoverAnimation(Button) Method
Adds a hover animation to the given [MLEM.Ui.Elements.Button](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Button 'MLEM.Ui.Elements.Button').  
The hover animation will automatically start playing when the mouse enters the button.  
```csharp
public static MLEM.Ui.Elements.Button AddHoverAnimation(this MLEM.Ui.Elements.Button button);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_AddHoverAnimation(MLEM_Ui_Elements_Button)_button'></a>
`button` [MLEM.Ui.Elements.Button](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Button 'MLEM.Ui.Elements.Button')  
The button to add the hover animation to
  
#### Returns
[MLEM.Ui.Elements.Button](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Button 'MLEM.Ui.Elements.Button')  
The button, for chaining
  
<a name='TinyLife_Utilities_Extensions_BothCompleted(TinyLife_Actions_Action_CompletionType_System_Func_TinyLife_Actions_Action_CompletionType_)'></a>
## Extensions.BothCompleted(CompletionType, Func&lt;CompletionType&gt;) Method
A helper method to return [Active](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Active 'TinyLife.Actions.Action.CompletionType.Active') if one of the completion types is [Active](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Active 'TinyLife.Actions.Action.CompletionType.Active').  
If this is not the case, the first completion type that is different is returned.  
```csharp
public static TinyLife.Actions.Action.CompletionType BothCompleted(this TinyLife.Actions.Action.CompletionType type, System.Func<TinyLife.Actions.Action.CompletionType> other);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_BothCompleted(TinyLife_Actions_Action_CompletionType_System_Func_TinyLife_Actions_Action_CompletionType_)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The first completion type
  
<a name='TinyLife_Utilities_Extensions_BothCompleted(TinyLife_Actions_Action_CompletionType_System_Func_TinyLife_Actions_Action_CompletionType_)_other'></a>
`other` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')  
A function to gather the second completion type
  
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
[Active](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Active 'TinyLife.Actions.Action.CompletionType.Active') if one of the completion types is [Active](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Active 'TinyLife.Actions.Action.CompletionType.Active'), or the [other](Extensions#TinyLife_Utilities_Extensions_BothCompleted(TinyLife_Actions_Action_CompletionType_System_Func_TinyLife_Actions_Action_CompletionType_)_other 'TinyLife.Utilities.Extensions.BothCompleted(TinyLife.Actions.Action.CompletionType, System.Func&lt;TinyLife.Actions.Action.CompletionType&gt;).other')'s completion type
  
<a name='TinyLife_Utilities_Extensions_BothValid(TinyLife_Actions_ActionType_CanExecuteResult_System_Func_TinyLife_Actions_ActionType_CanExecuteResult_)'></a>
## Extensions.BothValid(CanExecuteResult, Func&lt;CanExecuteResult&gt;) Method
A helper method to return [Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') only if both passed [CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult') values are [Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid').  
If this is not the case, the validity of the [result](Extensions#TinyLife_Utilities_Extensions_BothValid(TinyLife_Actions_ActionType_CanExecuteResult_System_Func_TinyLife_Actions_ActionType_CanExecuteResult_)_result 'TinyLife.Utilities.Extensions.BothValid(TinyLife.Actions.ActionType.CanExecuteResult, System.Func&lt;TinyLife.Actions.ActionType.CanExecuteResult&gt;).result') is returned if it is not [Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid'), and otherwise, the validity of the [other](Extensions#TinyLife_Utilities_Extensions_BothValid(TinyLife_Actions_ActionType_CanExecuteResult_System_Func_TinyLife_Actions_ActionType_CanExecuteResult_)_other 'TinyLife.Utilities.Extensions.BothValid(TinyLife.Actions.ActionType.CanExecuteResult, System.Func&lt;TinyLife.Actions.ActionType.CanExecuteResult&gt;).other') is returned.  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult BothValid(this TinyLife.Actions.ActionType.CanExecuteResult result, System.Func<TinyLife.Actions.ActionType.CanExecuteResult> other);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_BothValid(TinyLife_Actions_ActionType_CanExecuteResult_System_Func_TinyLife_Actions_ActionType_CanExecuteResult_)_result'></a>
`result` [CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
The first result
  
<a name='TinyLife_Utilities_Extensions_BothValid(TinyLife_Actions_ActionType_CanExecuteResult_System_Func_TinyLife_Actions_ActionType_CanExecuteResult_)_other'></a>
`other` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')  
The second result
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
The validity of both results
  
<a name='TinyLife_Utilities_Extensions_CloseLater(MLEM_Ui_Elements_Element)'></a>
## Extensions.CloseLater(Element) Method
Closes the given [MLEM.Ui.Elements.Element](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Element 'MLEM.Ui.Elements.Element'), removing it from its root, in the next frame.  
This is useful if the element is closed early in the update loop, and the user's click has not been fully processed yet.  
```csharp
public static void CloseLater(this MLEM.Ui.Elements.Element element);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_CloseLater(MLEM_Ui_Elements_Element)_element'></a>
`element` [MLEM.Ui.Elements.Element](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Element 'MLEM.Ui.Elements.Element')  
The element to close
  
  
<a name='TinyLife_Utilities_Extensions_DrawIsoArea(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Misc_RectangleF_Microsoft_Xna_Framework_Color_bool)'></a>
## Extensions.DrawIsoArea(SpriteBatch, RectangleF, Color, bool) Method
Draws an isometric rectangle with the given data  
```csharp
public static void DrawIsoArea(this Microsoft.Xna.Framework.Graphics.SpriteBatch batch, MLEM.Misc.RectangleF area, Microsoft.Xna.Framework.Color color, bool showSize=false);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_DrawIsoArea(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Misc_RectangleF_Microsoft_Xna_Framework_Color_bool)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to draw with
  
<a name='TinyLife_Utilities_Extensions_DrawIsoArea(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Misc_RectangleF_Microsoft_Xna_Framework_Color_bool)_area'></a>
`area` [MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF')  
The area, in world space, to draw a rectangle around
  
<a name='TinyLife_Utilities_Extensions_DrawIsoArea(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Misc_RectangleF_Microsoft_Xna_Framework_Color_bool)_color'></a>
`color` [Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')  
The color that the rectangle should have
  
<a name='TinyLife_Utilities_Extensions_DrawIsoArea(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Misc_RectangleF_Microsoft_Xna_Framework_Color_bool)_showSize'></a>
`showSize` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the rectangle's size in world tiles should be displayed on the screen as a string in the center of the drawn rectangle
  
  
<a name='TinyLife_Utilities_Extensions_GetChanceModifier(TinyLife_Skills_Quality)'></a>
## Extensions.GetChanceModifier(Quality) Method
Returns a chance modifier for the given [Quality](Quality 'TinyLife.Skills.Quality'), which is always greater than 0 and less than or equal to 1.  
This is useful for calculating the chance of something happening based on the quality of an object.  
The returned values are as follows:  
[Terrible](Quality#TinyLife_Skills_Quality_Terrible 'TinyLife.Skills.Quality.Terrible'): 0.05,  
[Good](Quality#TinyLife_Skills_Quality_Good 'TinyLife.Skills.Quality.Good'): 0.55,  
[Great](Quality#TinyLife_Skills_Quality_Great 'TinyLife.Skills.Quality.Great'): 0.75,  
[Perfect](Quality#TinyLife_Skills_Quality_Perfect 'TinyLife.Skills.Quality.Perfect'): 0.9,  
[Masterpiece](Quality#TinyLife_Skills_Quality_Masterpiece 'TinyLife.Skills.Quality.Masterpiece'): 1,  
Else: 0.4.  
```csharp
public static float GetChanceModifier(this TinyLife.Skills.Quality quality);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_GetChanceModifier(TinyLife_Skills_Quality)_quality'></a>
`quality` [Quality](Quality 'TinyLife.Skills.Quality')  
The quality to query
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The chance modifier for this quality
  
<a name='TinyLife_Utilities_Extensions_GetDecorativeRating(TinyLife_Skills_Quality)'></a>
## Extensions.GetDecorativeRating(Quality) Method
Returns the decorative rating of an object with the given [Quality](Quality 'TinyLife.Skills.Quality').  
The returned values are as follows:  
[Terrible](Quality#TinyLife_Skills_Quality_Terrible 'TinyLife.Skills.Quality.Terrible'): -2,  
[Good](Quality#TinyLife_Skills_Quality_Good 'TinyLife.Skills.Quality.Good'): 1,  
[Great](Quality#TinyLife_Skills_Quality_Great 'TinyLife.Skills.Quality.Great'): 1,  
[Perfect](Quality#TinyLife_Skills_Quality_Perfect 'TinyLife.Skills.Quality.Perfect'): 2,  
[Masterpiece](Quality#TinyLife_Skills_Quality_Masterpiece 'TinyLife.Skills.Quality.Masterpiece'): 3,  
Else: 0.  
```csharp
public static int GetDecorativeRating(this TinyLife.Skills.Quality quality);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_GetDecorativeRating(TinyLife_Skills_Quality)_quality'></a>
`quality` [Quality](Quality 'TinyLife.Skills.Quality')  
The quality to query
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The decorative rating for this quality
  
<a name='TinyLife_Utilities_Extensions_GetDefaultTab(TinyLife_Objects_ObjectCategory)'></a>
## Extensions.GetDefaultTab(ObjectCategory) Method
Returns the default [Tab](FurnitureTool_Tab 'TinyLife.Tools.FurnitureTool.Tab') flags that the given [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory') flag combination should be sorted into  
```csharp
public static TinyLife.Tools.FurnitureTool.Tab GetDefaultTab(this TinyLife.Objects.ObjectCategory categories);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_GetDefaultTab(TinyLife_Objects_ObjectCategory)_categories'></a>
`categories` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The categories that an object has
  
#### Returns
[Tab](FurnitureTool_Tab 'TinyLife.Tools.FurnitureTool.Tab')  
The tabs most fitting for the object
  
<a name='TinyLife_Utilities_Extensions_GetOpposite(TinyLife_GenealogyType)'></a>
## Extensions.GetOpposite(GenealogyType) Method
Returns the opposite of the given [GenealogyType](GenealogyType 'TinyLife.GenealogyType').  
The "opposite" is the relationship that the other partner of this [GenealogyType](GenealogyType 'TinyLife.GenealogyType') will have.  
For example, the opposite of [Parent](GenealogyType#TinyLife_GenealogyType_Parent 'TinyLife.GenealogyType.Parent') is [Child](GenealogyType#TinyLife_GenealogyType_Child 'TinyLife.GenealogyType.Child') and vice versa.  
```csharp
public static TinyLife.GenealogyType GetOpposite(this TinyLife.GenealogyType type);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_GetOpposite(TinyLife_GenealogyType)_type'></a>
`type` [GenealogyType](GenealogyType 'TinyLife.GenealogyType')  
The genealogy type
  
#### Returns
[GenealogyType](GenealogyType 'TinyLife.GenealogyType')  
The genealogy type's opposite
  
<a name='TinyLife_Utilities_Extensions_GetPriceModifier(TinyLife_Skills_Quality)'></a>
## Extensions.GetPriceModifier(Quality) Method
Returns a multiplier that an object's price should be multiplied with based on the given [Quality](Quality 'TinyLife.Skills.Quality').  
The returned values are as follows:  
[Terrible](Quality#TinyLife_Skills_Quality_Terrible 'TinyLife.Skills.Quality.Terrible'): 0.5,  
[Good](Quality#TinyLife_Skills_Quality_Good 'TinyLife.Skills.Quality.Good'): 1.5,  
[Great](Quality#TinyLife_Skills_Quality_Great 'TinyLife.Skills.Quality.Great'): 2,  
[Perfect](Quality#TinyLife_Skills_Quality_Perfect 'TinyLife.Skills.Quality.Perfect'): 3,  
[Masterpiece](Quality#TinyLife_Skills_Quality_Masterpiece 'TinyLife.Skills.Quality.Masterpiece'): 5,  
Else: 1.  
```csharp
public static float GetPriceModifier(this TinyLife.Skills.Quality quality);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_GetPriceModifier(TinyLife_Skills_Quality)_quality'></a>
`quality` [Quality](Quality 'TinyLife.Skills.Quality')  
The quality to query
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The price modifier for the object
  
<a name='TinyLife_Utilities_Extensions_GetTimeSpan(MLEM_Misc_IGenericDataHolder_string)'></a>
## Extensions.GetTimeSpan(IGenericDataHolder, string) Method
Gets a time span from the object's generic data.  
The time span is stored as a [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double'), which represents the amount of milliseconds that it contains.  
```csharp
public static System.TimeSpan GetTimeSpan(this MLEM.Misc.IGenericDataHolder holder, string name);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_GetTimeSpan(MLEM_Misc_IGenericDataHolder_string)_holder'></a>
`holder` [MLEM.Misc.IGenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.IGenericDataHolder 'MLEM.Misc.IGenericDataHolder')  
The object holder
  
<a name='TinyLife_Utilities_Extensions_GetTimeSpan(MLEM_Misc_IGenericDataHolder_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the time span to get
  
#### Returns
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The time span
#### See Also
- [MLEM.Misc.GenericDataHolder.GetData&lt;&gt;.String)](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder.GetData--1#MLEM_Misc_GenericDataHolder_GetData__1_System_String_ 'MLEM.Misc.GenericDataHolder.GetData``1(System.String)')
  
<a name='TinyLife_Utilities_Extensions_IsHorizontal(MLEM_Misc_Direction2)'></a>
## Extensions.IsHorizontal(Direction2) Method
Returns whether the passed direction is considered horizontal.  
A horizontal direction is [MLEM.Misc.Direction2.Left](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2.Left 'MLEM.Misc.Direction2.Left') and [MLEM.Misc.Direction2.Right](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2.Right 'MLEM.Misc.Direction2.Right'). All other directions return false.  
```csharp
public static bool IsHorizontal(this MLEM.Misc.Direction2 dir);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_IsHorizontal(MLEM_Misc_Direction2)_dir'></a>
`dir` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The direction to check horizontalness for
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the direction is horizontal
  
<a name='TinyLife_Utilities_Extensions_IsLockedFor(TinyLife_World_LockType_TinyLife_Objects_Person_TinyLife_World_Lot)'></a>
## Extensions.IsLockedFor(LockType, Person, Lot) Method
Returns whether the given [LockType](LockType 'TinyLife.World.LockType') is considered "locked" for the given [Person](Person 'TinyLife.Objects.Person') on the given [Lot](Lot 'TinyLife.World.Lot')
```csharp
public static bool IsLockedFor(this TinyLife.World.LockType type, TinyLife.Objects.Person person, TinyLife.World.Lot lot);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_IsLockedFor(TinyLife_World_LockType_TinyLife_Objects_Person_TinyLife_World_Lot)_type'></a>
`type` [LockType](LockType 'TinyLife.World.LockType')  
The lock type to query
  
<a name='TinyLife_Utilities_Extensions_IsLockedFor(TinyLife_World_LockType_TinyLife_Objects_Person_TinyLife_World_Lot)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to query
  
<a name='TinyLife_Utilities_Extensions_IsLockedFor(TinyLife_World_LockType_TinyLife_Objects_Person_TinyLife_World_Lot)_lot'></a>
`lot` [Lot](Lot 'TinyLife.World.Lot')  
The lot that the object locked with the given [type](Extensions#TinyLife_Utilities_Extensions_IsLockedFor(TinyLife_World_LockType_TinyLife_Objects_Person_TinyLife_World_Lot)_type 'TinyLife.Utilities.Extensions.IsLockedFor(TinyLife.World.LockType, TinyLife.Objects.Person, TinyLife.World.Lot).type') is on
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the lock type is considered locked for the person
  
<a name='TinyLife_Utilities_Extensions_IsVertical(MLEM_Misc_Direction2)'></a>
## Extensions.IsVertical(Direction2) Method
Returns whether the passed direction is considered vertical.  
A vertical direction is [MLEM.Misc.Direction2.Up](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2.Up 'MLEM.Misc.Direction2.Up') and [MLEM.Misc.Direction2.Down](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2.Down 'MLEM.Misc.Direction2.Down'). All other directions return false.  
```csharp
public static bool IsVertical(this MLEM.Misc.Direction2 dir);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_IsVertical(MLEM_Misc_Direction2)_dir'></a>
`dir` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The direction to check verticalness for
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the direction is vertical
  
<a name='TinyLife_Utilities_Extensions_JsonCopy_T_(T)'></a>
## Extensions.JsonCopy&lt;T&gt;(T) Method
Copies the given object using the [TinyLife.SaveHandler.Serializer](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.SaveHandler.Serializer 'TinyLife.SaveHandler.Serializer').  
```csharp
public static T JsonCopy<T>(this T obj);
```
#### Type parameters
<a name='TinyLife_Utilities_Extensions_JsonCopy_T_(T)_T'></a>
`T`  
The type of the object
  
#### Parameters
<a name='TinyLife_Utilities_Extensions_JsonCopy_T_(T)_obj'></a>
`obj` [T](Extensions#TinyLife_Utilities_Extensions_JsonCopy_T_(T)_T 'TinyLife.Utilities.Extensions.JsonCopy&lt;T&gt;(T).T')  
The object to copy
  
#### Returns
[T](Extensions#TinyLife_Utilities_Extensions_JsonCopy_T_(T)_T 'TinyLife.Utilities.Extensions.JsonCopy&lt;T&gt;(T).T')  
A copy of the object
  
<a name='TinyLife_Utilities_Extensions_OneCompleted(TinyLife_Actions_Action_CompletionType_System_Func_TinyLife_Actions_Action_CompletionType_)'></a>
## Extensions.OneCompleted(CompletionType, Func&lt;CompletionType&gt;) Method
A helper method to return [Active](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Active 'TinyLife.Actions.Action.CompletionType.Active') if both of the completion types are [Active](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Active 'TinyLife.Actions.Action.CompletionType.Active').  
If this is not the case, the first completion type that is different is returned.  
```csharp
public static TinyLife.Actions.Action.CompletionType OneCompleted(this TinyLife.Actions.Action.CompletionType type, System.Func<TinyLife.Actions.Action.CompletionType> other);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_OneCompleted(TinyLife_Actions_Action_CompletionType_System_Func_TinyLife_Actions_Action_CompletionType_)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The first completion type
  
<a name='TinyLife_Utilities_Extensions_OneCompleted(TinyLife_Actions_Action_CompletionType_System_Func_TinyLife_Actions_Action_CompletionType_)_other'></a>
`other` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')  
A function to gather the second completion type
  
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The first non-active completion type, or [Active](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Active 'TinyLife.Actions.Action.CompletionType.Active') if there is none
  
<a name='TinyLife_Utilities_Extensions_SetTimeSpan(MLEM_Misc_IGenericDataHolder_string_System_TimeSpan)'></a>
## Extensions.SetTimeSpan(IGenericDataHolder, string, TimeSpan) Method
Sets a time span to the object's generic data.  
The time span is stored as a [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double'), which represents the amount of milliseconds that it contains.  
```csharp
public static void SetTimeSpan(this MLEM.Misc.IGenericDataHolder holder, string name, System.TimeSpan value);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_SetTimeSpan(MLEM_Misc_IGenericDataHolder_string_System_TimeSpan)_holder'></a>
`holder` [MLEM.Misc.IGenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.IGenericDataHolder 'MLEM.Misc.IGenericDataHolder')  
The object holder
  
<a name='TinyLife_Utilities_Extensions_SetTimeSpan(MLEM_Misc_IGenericDataHolder_string_System_TimeSpan)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the time span to get
  
<a name='TinyLife_Utilities_Extensions_SetTimeSpan(MLEM_Misc_IGenericDataHolder_string_System_TimeSpan)_value'></a>
`value` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The time span to set
  
#### See Also
- [MLEM.Misc.GenericDataHolder.SetData(System.String,System.Object)](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder.SetData#MLEM_Misc_GenericDataHolder_SetData_System_String,System_Object_ 'MLEM.Misc.GenericDataHolder.SetData(System.String,System.Object)')
  
<a name='TinyLife_Utilities_Extensions_ToLocalizedString(TinyLife_Skills_Quality)'></a>
## Extensions.ToLocalizedString(Quality) Method
Returns a localized string for the given [Quality](Quality 'TinyLife.Skills.Quality').  
```csharp
public static string ToLocalizedString(this TinyLife.Skills.Quality quality);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_ToLocalizedString(TinyLife_Skills_Quality)_quality'></a>
`quality` [Quality](Quality 'TinyLife.Skills.Quality')  
The quality
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A localized string representing the quality
  
<a name='TinyLife_Utilities_Extensions_ToScreenPos(Microsoft_Xna_Framework_Vector2_bool_bool_bool)'></a>
## Extensions.ToScreenPos(Vector2, bool, bool, bool) Method
Converts the given world-space position into a draw-space position  
```csharp
public static Microsoft.Xna.Framework.Vector2 ToScreenPos(this Microsoft.Xna.Framework.Vector2 position, bool center=false, bool applyCameraRotation=true, bool borderOffset=false);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_ToScreenPos(Microsoft_Xna_Framework_Vector2_bool_bool_bool)_position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to convert
  
<a name='TinyLife_Utilities_Extensions_ToScreenPos(Microsoft_Xna_Framework_Vector2_bool_bool_bool)_center'></a>
`center` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If this is true, the position will be offset by half a tile, centering it on the screen
  
<a name='TinyLife_Utilities_Extensions_ToScreenPos(Microsoft_Xna_Framework_Vector2_bool_bool_bool)_applyCameraRotation'></a>
`applyCameraRotation` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the game's current [CameraRotation](Options#TinyLife_Options_CameraRotation 'TinyLife.Options.CameraRotation') should be applied using [ApplyCameraRotation(Vector2, bool, Nullable&lt;Direction2&gt;)](Map#TinyLife_World_Map_ApplyCameraRotation(Microsoft_Xna_Framework_Vector2_bool_System_Nullable_MLEM_Misc_Direction2_) 'TinyLife.World.Map.ApplyCameraRotation(Microsoft.Xna.Framework.Vector2, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)')
  
<a name='TinyLife_Utilities_Extensions_ToScreenPos(Microsoft_Xna_Framework_Vector2_bool_bool_bool)_borderOffset'></a>
`borderOffset` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the map border offset should be applied to the camera rotation using [ApplyCameraRotation(Vector2, bool, Nullable&lt;Direction2&gt;)](Map#TinyLife_World_Map_ApplyCameraRotation(Microsoft_Xna_Framework_Vector2_bool_System_Nullable_MLEM_Misc_Direction2_) 'TinyLife.World.Map.ApplyCameraRotation(Microsoft.Xna.Framework.Vector2, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)'). This value only has an effect if [applyCameraRotation](Extensions#TinyLife_Utilities_Extensions_ToScreenPos(Microsoft_Xna_Framework_Vector2_bool_bool_bool)_applyCameraRotation 'TinyLife.Utilities.Extensions.ToScreenPos(Microsoft.Xna.Framework.Vector2, bool, bool, bool).applyCameraRotation') is true
  
#### Returns
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The draw-space position
  
<a name='TinyLife_Utilities_Extensions_ToSellingPriceString(float)'></a>
## Extensions.ToSellingPriceString(float) Method
Returns a string of the structure "$0.##" that displays the given value as a price in dollars.  
```csharp
public static string ToSellingPriceString(this float value);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_ToSellingPriceString(float)_value'></a>
`value` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The price
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The price as a string
  
<a name='TinyLife_Utilities_Extensions_ToSimpleLocalizedString(System_TimeSpan)'></a>
## Extensions.ToSimpleLocalizedString(TimeSpan) Method
Returns a string, localized using [Localization](Localization 'TinyLife.Localization'), that represents the largest value of the time span.  
If the time span includes multiple days, a string representing just days is returned. Otherwise, the full hours are returned, and otherwise, the full minutes are returned.  
```csharp
public static string ToSimpleLocalizedString(this System.TimeSpan time);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_ToSimpleLocalizedString(System_TimeSpan)_time'></a>
`time` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The time to localize
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
A simple localized string for the time span
  
<a name='TinyLife_Utilities_Extensions_ToSoundPos(Microsoft_Xna_Framework_Vector2)'></a>
## Extensions.ToSoundPos(Vector2) Method
Converts the given in-world position to a position that can be used for an [Microsoft.Xna.Framework.Audio.AudioEmitter](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.AudioEmitter 'Microsoft.Xna.Framework.Audio.AudioEmitter')
```csharp
public static Microsoft.Xna.Framework.Vector3 ToSoundPos(this Microsoft.Xna.Framework.Vector2 worldPos);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_ToSoundPos(Microsoft_Xna_Framework_Vector2)_worldPos'></a>
`worldPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The world position to convert
  
#### Returns
[Microsoft.Xna.Framework.Vector3](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector3 'Microsoft.Xna.Framework.Vector3')  
The sound-space position
  
<a name='TinyLife_Utilities_Extensions_ToVisualY(Microsoft_Xna_Framework_Vector2)'></a>
## Extensions.ToVisualY(Vector2) Method
Returns the given offset, but translated based on the game's current [CameraRotation](Options#TinyLife_Options_CameraRotation 'TinyLife.Options.CameraRotation').  
For any vector that is passed to this method, the translation that it represents will not be based on cardinal directions, but on directions related to the screen's orientation.  
```csharp
public static Microsoft.Xna.Framework.Vector2 ToVisualY(this Microsoft.Xna.Framework.Vector2 pos);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_ToVisualY(Microsoft_Xna_Framework_Vector2)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to turn into a visual y position
  
#### Returns
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The given position translated into virtual y space
  
<a name='TinyLife_Utilities_Extensions_ToWallSide(MLEM_Misc_Direction2)'></a>
## Extensions.ToWallSide(Direction2) Method
Returns an integer that represents the given [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') as a side of a [Wall](Wall 'TinyLife.World.Wall').  
Specifically, [MLEM.Misc.Direction2.Up](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2.Up 'MLEM.Misc.Direction2.Up') and [MLEM.Misc.Direction2.Left](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2.Left 'MLEM.Misc.Direction2.Left') return 0, any other directions return 1.  
```csharp
public static int ToWallSide(this MLEM.Misc.Direction2 dir);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_ToWallSide(MLEM_Misc_Direction2)_dir'></a>
`dir` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The direction to convert into a wall side
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The corresponding wall side
  
<a name='TinyLife_Utilities_Extensions_ToWorking(TinyLife_Objects_Person_Pose)'></a>
## Extensions.ToWorking(Pose) Method
Converts the given [Pose](Person_Pose 'TinyLife.Objects.Person.Pose') to a version in which a person is looking as if they were working on something.  
For all standing poses, this returns [WorkingStanding](Person_Pose#TinyLife_Objects_Person_Pose_WorkingStanding 'TinyLife.Objects.Person.Pose.WorkingStanding'), and for all sitting poses, [WorkingSitting](Person_Pose#TinyLife_Objects_Person_Pose_WorkingSitting 'TinyLife.Objects.Person.Pose.WorkingSitting') is returned.  
```csharp
public static TinyLife.Objects.Person.Pose ToWorking(this TinyLife.Objects.Person.Pose pose);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_ToWorking(TinyLife_Objects_Person_Pose)_pose'></a>
`pose` [Pose](Person_Pose 'TinyLife.Objects.Person.Pose')  
The pose to convert to a working pose
  
#### Returns
[Pose](Person_Pose 'TinyLife.Objects.Person.Pose')  
The working version of the given pose
#### Exceptions
[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
If the given pose does not have a working version
  
<a name='TinyLife_Utilities_Extensions_ToWorldPos(Microsoft_Xna_Framework_Vector2_bool)'></a>
## Extensions.ToWorldPos(Vector2, bool) Method
Converts the given draw-space position into a world-space position  
```csharp
public static Microsoft.Xna.Framework.Vector2 ToWorldPos(this Microsoft.Xna.Framework.Vector2 position, bool applyCameraRotation=true);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_ToWorldPos(Microsoft_Xna_Framework_Vector2_bool)_position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to convert
  
<a name='TinyLife_Utilities_Extensions_ToWorldPos(Microsoft_Xna_Framework_Vector2_bool)_applyCameraRotation'></a>
`applyCameraRotation` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the game's current [CameraRotation](Options#TinyLife_Options_CameraRotation 'TinyLife.Options.CameraRotation') should be applied using [ApplyInverseCameraRotation(Vector2, Nullable&lt;Direction2&gt;)](Map#TinyLife_World_Map_ApplyInverseCameraRotation(Microsoft_Xna_Framework_Vector2_System_Nullable_MLEM_Misc_Direction2_) 'TinyLife.World.Map.ApplyInverseCameraRotation(Microsoft.Xna.Framework.Vector2, System.Nullable&lt;MLEM.Misc.Direction2&gt;)')
  
#### Returns
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The world-space position
  
