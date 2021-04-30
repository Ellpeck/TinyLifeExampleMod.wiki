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
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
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
```csharp
public static float GetPriceModifier(this TinyLife.Skills.Quality quality);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_GetPriceModifier(TinyLife_Skills_Quality)_quality'></a>
`quality` [Quality](Quality 'TinyLife.Skills.Quality')  
The object's quality
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The price modifier for the object
  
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
  
<a name='TinyLife_Utilities_Extensions_RotateBy(MLEM_Misc_Direction2_MLEM_Misc_Direction2_MLEM_Misc_Direction2)'></a>
## Extensions.RotateBy(Direction2, Direction2, Direction2) Method
Rotates the given direction by a given reference direction.  
```csharp
public static MLEM.Misc.Direction2 RotateBy(this MLEM.Misc.Direction2 dir, MLEM.Misc.Direction2 reference, MLEM.Misc.Direction2 start=MLEM.Misc.Direction2.Up);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_RotateBy(MLEM_Misc_Direction2_MLEM_Misc_Direction2_MLEM_Misc_Direction2)_dir'></a>
`dir` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The direction to rotate
  
<a name='TinyLife_Utilities_Extensions_RotateBy(MLEM_Misc_Direction2_MLEM_Misc_Direction2_MLEM_Misc_Direction2)_reference'></a>
`reference` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The direction to rotate by
  
<a name='TinyLife_Utilities_Extensions_RotateBy(MLEM_Misc_Direction2_MLEM_Misc_Direction2_MLEM_Misc_Direction2)_start'></a>
`start` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The direction to use as the default direction, Up by default
  
#### Returns
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The direction, rotated by the reference direction
  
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
  
<a name='TinyLife_Utilities_Extensions_ToScreenPos(Microsoft_Xna_Framework_Vector2_bool)'></a>
## Extensions.ToScreenPos(Vector2, bool) Method
Converts the given world-space position into a draw-space position  
```csharp
public static Microsoft.Xna.Framework.Vector2 ToScreenPos(this Microsoft.Xna.Framework.Vector2 position, bool center=false);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_ToScreenPos(Microsoft_Xna_Framework_Vector2_bool)_position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to convert
  
<a name='TinyLife_Utilities_Extensions_ToScreenPos(Microsoft_Xna_Framework_Vector2_bool)_center'></a>
`center` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If this is true, the position will be offset by half a tile, centering it on the screen
  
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
  
<a name='TinyLife_Utilities_Extensions_ToWorldPos(Microsoft_Xna_Framework_Vector2)'></a>
## Extensions.ToWorldPos(Vector2) Method
Converts the given draw-space position into a world-space position  
```csharp
public static Microsoft.Xna.Framework.Vector2 ToWorldPos(this Microsoft.Xna.Framework.Vector2 position);
```
#### Parameters
<a name='TinyLife_Utilities_Extensions_ToWorldPos(Microsoft_Xna_Framework_Vector2)_position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to convert
  
#### Returns
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The world-space position
  
