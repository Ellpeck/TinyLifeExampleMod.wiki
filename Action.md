#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## Action Class
An action is something that a [Person](Person 'TinyLife.Objects.Person') does.  
An action is always derived from an underlying [ActionType](ActionType 'TinyLife.Actions.ActionType') that contains various action settings.  
Actions can be queued up for a person ([ActionQueue](Person#TinyLife_Objects_Person_ActionQueue 'TinyLife.Objects.Person.ActionQueue')) or currently active ([CurrentActions](Person#TinyLife_Objects_Person_CurrentActions 'TinyLife.Objects.Person.CurrentActions')).  
To create a more complex action, it is best to extend [MultiAction](MultiAction 'TinyLife.Actions.MultiAction').  
You can find a multitude of action-related events in [Person](Person 'TinyLife.Objects.Person'), like [OnActionsCompleted](Person#TinyLife_Objects_Person_OnActionsCompleted 'TinyLife.Objects.Person.OnActionsCompleted').  
```csharp
public abstract class Action : MLEM.Misc.GenericDataHolder
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Action  

Derived  
&#8627; [DieAction](DieAction 'TinyLife.Actions.DieAction')  
&#8627; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction')  
&#8627; [PathfindAction](PathfindAction 'TinyLife.Actions.PathfindAction')  
&#8627; [SocialAction](SocialAction 'TinyLife.Actions.SocialAction')  
### Constructors
<a name='TinyLife_Actions_Action_Action(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)'></a>
## Action.Action(ActionType, ActionInfo) Constructor
Creates a new action from the given [ActionType](ActionType 'TinyLife.Actions.ActionType')
```csharp
public Action(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife_Actions_Action_Action(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type to create this action from
  
<a name='TinyLife_Actions_Action_Action(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The information for this action
  
  
### Fields
<a name='TinyLife_Actions_Action_ForceFail'></a>
## Action.ForceFail Field
This value can be set to true to force [IsCompleted()](Action#TinyLife_Actions_Action_IsCompleted() 'TinyLife.Actions.Action.IsCompleted()') to return [Failed](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Failed 'TinyLife.Actions.Action.CompletionType.Failed').  
This is useful if there is an erroring calculation in your [Update(GameTime, TimeSpan, GameSpeed)](Action#TinyLife_Actions_Action_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.Action.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') code etc.  
```csharp
protected bool ForceFail;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Actions_Action_Info'></a>
## Action.Info Field
The [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo') for this action that contains the clicked (or otherwise targeted) objects and more  
```csharp
public readonly ActionInfo Info;
```
#### Field Value
[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')
  
<a name='TinyLife_Actions_Action_Random'></a>
## Action.Random Field
A [Random](Action#TinyLife_Actions_Action_Random 'TinyLife.Actions.Action.Random') instance that can be used by actions.  
This value has the default seed.  
```csharp
public static readonly Random Random;
```
#### Field Value
[System.Random](https://docs.microsoft.com/en-us/dotnet/api/System.Random 'System.Random')
  
<a name='TinyLife_Actions_Action_Type'></a>
## Action.Type Field
The [ActionType](ActionType 'TinyLife.Actions.ActionType') that this action instance derives from  
```csharp
public readonly ActionType Type;
```
#### Field Value
[ActionType](ActionType 'TinyLife.Actions.ActionType')
  
### Properties
<a name='TinyLife_Actions_Action_ElapsedTime'></a>
## Action.ElapsedTime Property
The amount of in-game time that has elapsed since this action has started  
```csharp
public System.TimeSpan ElapsedTime { get; set; }
```
#### Property Value
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')
  
<a name='TinyLife_Actions_Action_IsUnderlying'></a>
## Action.IsUnderlying Property
Stores whether this action is an underlying action of either a [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') or a [UnderlyingAction](UnderlyingAction 'TinyLife.Actions.UnderlyingAction')
```csharp
public bool IsUnderlying { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Actions_Action_Map'></a>
## Action.Map Property
The [Map](Action#TinyLife_Actions_Action_Map 'TinyLife.Actions.Action.Map') that this action occurs on  
```csharp
public TinyLife.World.Map Map { get; }
```
#### Property Value
[Map](Map 'TinyLife.World.Map')
  
<a name='TinyLife_Actions_Action_Person'></a>
## Action.Person Property
The [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person') that this action is being executed by  
```csharp
public TinyLife.Objects.Person Person { get; }
```
#### Property Value
[Person](Person 'TinyLife.Objects.Person')
  
<a name='TinyLife_Actions_Action_StartedAutomatically'></a>
## Action.StartedAutomatically Property
If this value is true, this action was started using [PersonAi](PersonAi 'TinyLife.Objects.PersonAi') or through another action rather than by the player  
```csharp
public bool StartedAutomatically { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
### Methods
<a name='TinyLife_Actions_Action_ApplyVariety(TinyLife_Actions_ActionVariety)'></a>
## Action.ApplyVariety(ActionVariety) Method
Applies the [ActionVariety](ActionVariety 'TinyLife.Actions.ActionVariety') given ot this action.  
Based on the action and the variety, a number of things can be done.  
Note that only varieties supplied in [Varieties](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_Varieties 'TinyLife.Actions.ActionType.TypeSettings.Varieties') will be passed into this method.  
```csharp
public virtual void ApplyVariety(TinyLife.Actions.ActionVariety variety);
```
#### Parameters
<a name='TinyLife_Actions_Action_ApplyVariety(TinyLife_Actions_ActionVariety)_variety'></a>
`variety` [ActionVariety](ActionVariety 'TinyLife.Actions.ActionVariety')  
The variety to apply
  
  
<a name='TinyLife_Actions_Action_CanCancel(TinyLife_Actions_Action)'></a>
## Action.CanCancel(Action) Method
Returns whether or not this action can be canceled by the given outside source.  
Note that the outside source can be null, and if it is, it means that the player canceled the action manually.  
By default, actions can only be canceled if the [cancelSource](Action#TinyLife_Actions_Action_CanCancel(TinyLife_Actions_Action)_cancelSource 'TinyLife.Actions.Action.CanCancel(TinyLife.Actions.Action).cancelSource') is null.  
```csharp
public virtual bool CanCancel(TinyLife.Actions.Action cancelSource);
```
#### Parameters
<a name='TinyLife_Actions_Action_CanCancel(TinyLife_Actions_Action)_cancelSource'></a>
`cancelSource` [Action](Action 'TinyLife.Actions.Action')  
The source of the cancelation, or null if the player canceled it
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the action can be canceled
  
<a name='TinyLife_Actions_Action_CanEnqueueConversation(TinyLife_Objects_Person_TinyLife_Actions_ActionType)'></a>
## Action.CanEnqueueConversation(Person, ActionType) Method
Returns true if the given [person](Action#TinyLife_Actions_Action_CanEnqueueConversation(TinyLife_Objects_Person_TinyLife_Actions_ActionType)_person 'TinyLife.Actions.Action.CanEnqueueConversation(TinyLife.Objects.Person, TinyLife.Actions.ActionType).person') can (automatically) enqueue a social action with the [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person') that is executing this action.  
Note that enqueueing a social action manually is still possible even if this method returns false.  
By default, only [TinyLife.Actions.SleepAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.SleepAction 'TinyLife.Actions.SleepAction') returns false on this method.  
```csharp
protected virtual bool CanEnqueueConversation(TinyLife.Objects.Person person, TinyLife.Actions.ActionType type);
```
#### Parameters
<a name='TinyLife_Actions_Action_CanEnqueueConversation(TinyLife_Objects_Person_TinyLife_Actions_ActionType)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that wants to converse with us
  
<a name='TinyLife_Actions_Action_CanEnqueueConversation(TinyLife_Objects_Person_TinyLife_Actions_ActionType)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type of action that should be enqueued
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not enqueueing a social action is possible
  
<a name='TinyLife_Actions_Action_CanMultitask(TinyLife_Actions_Action_TinyLife_Actions_Action)'></a>
## Action.CanMultitask(Action, Action) Method
A utility method that can be used whether the two [Action](Action 'TinyLife.Actions.Action') instances can currently be invoked together.  
Internally, this checks if both actions return true on [CanMultitask(Action)](Action#TinyLife_Actions_Action_CanMultitask(TinyLife_Actions_Action) 'TinyLife.Actions.Action.CanMultitask(TinyLife.Actions.Action)').  
```csharp
public static bool CanMultitask(TinyLife.Actions.Action a1, TinyLife.Actions.Action a2);
```
#### Parameters
<a name='TinyLife_Actions_Action_CanMultitask(TinyLife_Actions_Action_TinyLife_Actions_Action)_a1'></a>
`a1` [Action](Action 'TinyLife.Actions.Action')  
The first action
  
<a name='TinyLife_Actions_Action_CanMultitask(TinyLife_Actions_Action_TinyLife_Actions_Action)_a2'></a>
`a2` [Action](Action 'TinyLife.Actions.Action')  
The second action
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the two actions can be multi-tasked
  
<a name='TinyLife_Actions_Action_CanMultitask(TinyLife_Actions_Action)'></a>
## Action.CanMultitask(Action) Method
Return true on this method if this action can be multi-tasked along with the passed [Action](Action 'TinyLife.Actions.Action').  
To actually check this property, [CanMultitask(Action, Action)](Action#TinyLife_Actions_Action_CanMultitask(TinyLife_Actions_Action_TinyLife_Actions_Action) 'TinyLife.Actions.Action.CanMultitask(TinyLife.Actions.Action, TinyLife.Actions.Action)') should be used as it compares both objects.  
A multi-tasking is an action that is currently active along with another action.  
By default, multi-tasking is disallowed for any action.  
```csharp
public virtual bool CanMultitask(TinyLife.Actions.Action other);
```
#### Parameters
<a name='TinyLife_Actions_Action_CanMultitask(TinyLife_Actions_Action)_other'></a>
`other` [Action](Action 'TinyLife.Actions.Action')  
The action to multi-task with
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action can be multi-tasked
  
<a name='TinyLife_Actions_Action_CausesExtremelyFastSpeed()'></a>
## Action.CausesExtremelyFastSpeed() Method
Returns true if this action, while it is currently active, should cause the [ExtremelyFast](GameSpeed#TinyLife_GameSpeed_ExtremelyFast 'TinyLife.GameSpeed.ExtremelyFast') speed to be available.  
By default, this method returns false.  
```csharp
public virtual bool CausesExtremelyFastSpeed();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the extremely fast speed should be available
  
<a name='TinyLife_Actions_Action_CompleteIfNeedFull(TinyLife_NeedType_TinyLife_Actions_Action_CompletionType)'></a>
## Action.CompleteIfNeedFull(NeedType, CompletionType) Method
A helper method that returns [Completed](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Completed 'TinyLife.Actions.Action.CompletionType.Completed') if the given [Need](Need 'TinyLife.Need')'s value is at [Max](Need#TinyLife_Need_Max 'TinyLife.Need.Max').  
```csharp
protected TinyLife.Actions.Action.CompletionType CompleteIfNeedFull(TinyLife.NeedType type, TinyLife.Actions.Action.CompletionType els=TinyLife.Actions.Action.CompletionType.Active);
```
#### Parameters
<a name='TinyLife_Actions_Action_CompleteIfNeedFull(TinyLife_NeedType_TinyLife_Actions_Action_CompletionType)_type'></a>
`type` [NeedType](NeedType 'TinyLife.NeedType')  
The need that should be completed
  
<a name='TinyLife_Actions_Action_CompleteIfNeedFull(TinyLife_NeedType_TinyLife_Actions_Action_CompletionType)_els'></a>
`els` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The action type that is returned if the need is not completed. [Active](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Active 'TinyLife.Actions.Action.CompletionType.Active') by default.
  
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The appropriate completion type
  
<a name='TinyLife_Actions_Action_CompleteInTime(System_TimeSpan_bool_TinyLife_Skills_SkillType_float_bool)'></a>
## Action.CompleteInTime(TimeSpan, bool, SkillType, float, bool) Method
A helper method that returns [Completed](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Completed 'TinyLife.Actions.Action.CompletionType.Completed') if the given [time](Action#TinyLife_Actions_Action_CompleteInTime(System_TimeSpan_bool_TinyLife_Skills_SkillType_float_bool)_time 'TinyLife.Actions.Action.CompleteInTime(System.TimeSpan, bool, TinyLife.Skills.SkillType, float, bool).time') has passed.  
This method makes use of [GetEfficiencyModifier(SkillType, float)](Person#TinyLife_Objects_Person_GetEfficiencyModifier(TinyLife_Skills_SkillType_float) 'TinyLife.Objects.Person.GetEfficiencyModifier(TinyLife.Skills.SkillType, float)') to return true faster or slower based on the person's current mood and skill levels.  
```csharp
protected TinyLife.Actions.Action.CompletionType CompleteInTime(System.TimeSpan time, bool efficiencyMatters=false, TinyLife.Skills.SkillType skill=null, float levelModifier=0.1f, bool autoOnly=false);
```
#### Parameters
<a name='TinyLife_Actions_Action_CompleteInTime(System_TimeSpan_bool_TinyLife_Skills_SkillType_float_bool)_time'></a>
`time` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The (total!) amount of time after which this action should be completed
  
<a name='TinyLife_Actions_Action_CompleteInTime(System_TimeSpan_bool_TinyLife_Skills_SkillType_float_bool)_efficiencyMatters'></a>
`efficiencyMatters` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the person's efficiency modifier ([GetEfficiencyModifier(SkillType, float)](Person#TinyLife_Objects_Person_GetEfficiencyModifier(TinyLife_Skills_SkillType_float) 'TinyLife.Objects.Person.GetEfficiencyModifier(TinyLife.Skills.SkillType, float)')) should be taken into account for the total time required
  
<a name='TinyLife_Actions_Action_CompleteInTime(System_TimeSpan_bool_TinyLife_Skills_SkillType_float_bool)_skill'></a>
`skill` [SkillType](SkillType 'TinyLife.Skills.SkillType')  
A skill that optionally influences the completion time
  
<a name='TinyLife_Actions_Action_CompleteInTime(System_TimeSpan_bool_TinyLife_Skills_SkillType_float_bool)_levelModifier'></a>
`levelModifier` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount that each [skill](Action#TinyLife_Actions_Action_CompleteInTime(System_TimeSpan_bool_TinyLife_Skills_SkillType_float_bool)_skill 'TinyLife.Actions.Action.CompleteInTime(System.TimeSpan, bool, TinyLife.Skills.SkillType, float, bool).skill') level should influence the returned time by. Defaults to 0.1.
  
<a name='TinyLife_Actions_Action_CompleteInTime(System_TimeSpan_bool_TinyLife_Skills_SkillType_float_bool)_autoOnly'></a>
`autoOnly` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the action should only be completed in the given amount of time if it has been [StartedAutomatically](Action#TinyLife_Actions_Action_StartedAutomatically 'TinyLife.Actions.Action.StartedAutomatically'). If both this value and [StartedAutomatically](Action#TinyLife_Actions_Action_StartedAutomatically 'TinyLife.Actions.Action.StartedAutomatically') are true, this method always returns [Active](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Active 'TinyLife.Actions.Action.CompletionType.Active').
  
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
[Completed](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Completed 'TinyLife.Actions.Action.CompletionType.Completed') if the time has passed, [Active](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Active 'TinyLife.Actions.Action.CompletionType.Active') otherwise
  
<a name='TinyLife_Actions_Action_FindAllFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_bool_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool_bool)'></a>
## Action.FindAllFreeFurniture(Person, ObjectCategory, FurnitureType, bool, Nullable&lt;Vector2&gt;, Nullable&lt;float&gt;, bool, bool) Method
A helper method to find a set of all [Furniture](Furniture 'TinyLife.Objects.Furniture') instances that are currently valid for interaction with the passed [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person')
```csharp
public static System.Collections.Generic.IEnumerable<TinyLife.Objects.Furniture> FindAllFreeFurniture(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory categories, TinyLife.Objects.FurnitureType objectSpotType=null, bool needsFreeActionSpot=true, System.Nullable<Microsoft.Xna.Framework.Vector2> position=null, System.Nullable<float> radius=null, bool allowBroken=false, bool ignoreVisibility=false);
```
#### Parameters
<a name='TinyLife_Actions_Action_FindAllFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_bool_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool_bool)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that wants to start the aciton
  
<a name='TinyLife_Actions_Action_FindAllFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_bool_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool_bool)_categories'></a>
`categories` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The categories that the furniture should have
  
<a name='TinyLife_Actions_Action_FindAllFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_bool_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool_bool)_objectSpotType'></a>
`objectSpotType` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The type of item that an object spot should be available for, or null if this is not required
  
<a name='TinyLife_Actions_Action_FindAllFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_bool_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool_bool)_needsFreeActionSpot'></a>
`needsFreeActionSpot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the furniture returned needs a non-occupied [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')
  
<a name='TinyLife_Actions_Action_FindAllFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_bool_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool_bool)_position'></a>
`position` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The position that we should find people around, or null to use the passed person's position
  
<a name='TinyLife_Actions_Action_FindAllFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_bool_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool_bool)_radius'></a>
`radius` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The radius that should be searched for people in, or 32 by default
  
<a name='TinyLife_Actions_Action_FindAllFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_bool_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool_bool)_allowBroken'></a>
`allowBroken` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether furniture that is [Broken](BreakableFurniture#TinyLife_Objects_BreakableFurniture_Broken 'TinyLife.Objects.BreakableFurniture.Broken') can be returned
  
<a name='TinyLife_Actions_Action_FindAllFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_bool_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool_bool)_ignoreVisibility'></a>
`ignoreVisibility` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the visibility ([IsLotVisible(Lot)](Household#TinyLife_World_Household_IsLotVisible(TinyLife_World_Lot) 'TinyLife.World.Household.IsLotVisible(TinyLife.World.Lot)')) of the object's lot should be ignored, or false by default
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Furniture](Furniture 'TinyLife.Objects.Furniture')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of valid furniture
  
<a name='TinyLife_Actions_Action_FindAllFreeGround(TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)'></a>
## Action.FindAllFreeGround(Person, Nullable&lt;Vector2&gt;, Nullable&lt;float&gt;, bool) Method
A helper method to find a set of all positions on the ground that are currently valid for interaction  
```csharp
public static System.Collections.Generic.IEnumerable<Microsoft.Xna.Framework.Point> FindAllFreeGround(TinyLife.Objects.Person person, System.Nullable<Microsoft.Xna.Framework.Vector2> position=null, System.Nullable<float> radius=null, bool ignoreVisibility=false);
```
#### Parameters
<a name='TinyLife_Actions_Action_FindAllFreeGround(TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that wants to start the aciton
  
<a name='TinyLife_Actions_Action_FindAllFreeGround(TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)_position'></a>
`position` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The position that the ground should be around, or null to use the [person](Action#TinyLife_Actions_Action_FindAllFreeGround(TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)_person 'TinyLife.Actions.Action.FindAllFreeGround(TinyLife.Objects.Person, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, System.Nullable&lt;float&gt;, bool).person')'s position
  
<a name='TinyLife_Actions_Action_FindAllFreeGround(TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)_radius'></a>
`radius` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The radius that should be searched for ground positions in, or 32 by default
  
<a name='TinyLife_Actions_Action_FindAllFreeGround(TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)_ignoreVisibility'></a>
`ignoreVisibility` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the visibility ([IsLotVisible(Lot)](Household#TinyLife_World_Household_IsLotVisible(TinyLife_World_Lot) 'TinyLife.World.Household.IsLotVisible(TinyLife.World.Lot)')) of the object's lot should be ignored, or false by default
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of valid locations
  
<a name='TinyLife_Actions_Action_FindAllFreePeople(TinyLife_Actions_ActionType_TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)'></a>
## Action.FindAllFreePeople(ActionType, Person, Nullable&lt;Vector2&gt;, Nullable&lt;float&gt;, bool) Method
A helper method to find a set of all [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person') instances that are currently valid for interaction with the passed [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person')
```csharp
public static System.Collections.Generic.IEnumerable<TinyLife.Objects.Person> FindAllFreePeople(TinyLife.Actions.ActionType type, TinyLife.Objects.Person person, System.Nullable<Microsoft.Xna.Framework.Vector2> position=null, System.Nullable<float> radius=null, bool ignoreVisibility=false);
```
#### Parameters
<a name='TinyLife_Actions_Action_FindAllFreePeople(TinyLife_Actions_ActionType_TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type of action we want to start
  
<a name='TinyLife_Actions_Action_FindAllFreePeople(TinyLife_Actions_ActionType_TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that wants to start the aciton
  
<a name='TinyLife_Actions_Action_FindAllFreePeople(TinyLife_Actions_ActionType_TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)_position'></a>
`position` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The position that we should find people around, or null to use the passed person's position
  
<a name='TinyLife_Actions_Action_FindAllFreePeople(TinyLife_Actions_ActionType_TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)_radius'></a>
`radius` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The radius that should be searched for people in, or 32 by default
  
<a name='TinyLife_Actions_Action_FindAllFreePeople(TinyLife_Actions_ActionType_TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)_ignoreVisibility'></a>
`ignoreVisibility` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the visibility ([IsLotVisible(Lot)](Household#TinyLife_World_Household_IsLotVisible(TinyLife_World_Lot) 'TinyLife.World.Household.IsLotVisible(TinyLife.World.Lot)')) of the object's lot should be ignored, or false by default
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Person](Person 'TinyLife.Objects.Person')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of valid interaction partners
  
<a name='TinyLife_Actions_Action_FindAllFreeWalls(TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)'></a>
## Action.FindAllFreeWalls(Person, Nullable&lt;Vector2&gt;, Nullable&lt;float&gt;, bool) Method
A helper method to find a set of all [Wall](Wall 'TinyLife.World.Wall') instances that are currently valid for interaction with the passed [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person')
```csharp
public static System.Collections.Generic.IEnumerable<TinyLife.World.Wall> FindAllFreeWalls(TinyLife.Objects.Person person, System.Nullable<Microsoft.Xna.Framework.Vector2> position=null, System.Nullable<float> radius=null, bool ignoreVisibility=false);
```
#### Parameters
<a name='TinyLife_Actions_Action_FindAllFreeWalls(TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that wants to start the aciton
  
<a name='TinyLife_Actions_Action_FindAllFreeWalls(TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)_position'></a>
`position` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The position that the walls should be around, or null to use the [person](Action#TinyLife_Actions_Action_FindAllFreeWalls(TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)_person 'TinyLife.Actions.Action.FindAllFreeWalls(TinyLife.Objects.Person, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, System.Nullable&lt;float&gt;, bool).person')'s position
  
<a name='TinyLife_Actions_Action_FindAllFreeWalls(TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)_radius'></a>
`radius` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The radius that should be searched for walls in, or 32 by default
  
<a name='TinyLife_Actions_Action_FindAllFreeWalls(TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool)_ignoreVisibility'></a>
`ignoreVisibility` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the visibility ([IsLotVisible(Lot)](Household#TinyLife_World_Household_IsLotVisible(TinyLife_World_Lot) 'TinyLife.World.Household.IsLotVisible(TinyLife.World.Lot)')) of the object's lot should be ignored, or false by default
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Wall](Wall 'TinyLife.World.Wall')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of valid walls
  
<a name='TinyLife_Actions_Action_FindFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_System_Nullable_Microsoft_Xna_Framework_Vector2__bool)'></a>
## Action.FindFreeFurniture(Person, ObjectCategory, FurnitureType, Nullable&lt;Vector2&gt;, bool) Method
A helper method to find the best [Furniture](Furniture 'TinyLife.Objects.Furniture') instance to interact with based on the given data.  
Note that this method always returns a [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo') related to the first result from [FindAllFreeFurniture(Person, ObjectCategory, FurnitureType, bool, Nullable&lt;Vector2&gt;, Nullable&lt;float&gt;, bool, bool)](Action#TinyLife_Actions_Action_FindAllFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_bool_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool_bool) 'TinyLife.Actions.Action.FindAllFreeFurniture(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType, bool, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, System.Nullable&lt;float&gt;, bool, bool)').  
```csharp
public static TinyLife.Actions.ActionInfo FindFreeFurniture(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory categories, TinyLife.Objects.FurnitureType objectSpotType=null, System.Nullable<Microsoft.Xna.Framework.Vector2> position=null, bool allowBroken=false);
```
#### Parameters
<a name='TinyLife_Actions_Action_FindFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_System_Nullable_Microsoft_Xna_Framework_Vector2__bool)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that wants to start the aciton
  
<a name='TinyLife_Actions_Action_FindFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_System_Nullable_Microsoft_Xna_Framework_Vector2__bool)_categories'></a>
`categories` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The categories that the furniture should have
  
<a name='TinyLife_Actions_Action_FindFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_System_Nullable_Microsoft_Xna_Framework_Vector2__bool)_objectSpotType'></a>
`objectSpotType` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The type of item that an object spot should be available for, or null if this is not required
  
<a name='TinyLife_Actions_Action_FindFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_System_Nullable_Microsoft_Xna_Framework_Vector2__bool)_position'></a>
`position` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The position that we should find people around, or null to use the passed person's position
  
<a name='TinyLife_Actions_Action_FindFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_System_Nullable_Microsoft_Xna_Framework_Vector2__bool)_allowBroken'></a>
`allowBroken` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether furniture that is [Broken](BreakableFurniture#TinyLife_Objects_BreakableFurniture_Broken 'TinyLife.Objects.BreakableFurniture.Broken') can be returned
  
#### Returns
[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
An action info for the best furniture, or null if there is none
  
<a name='TinyLife_Actions_Action_GetDisplayName()'></a>
## Action.GetDisplayName() Method
Returns a localized string that explains this action in short.  
By default, this method returns [GetDisplayName(ActionInfo, bool)](ActionType#TinyLife_Actions_ActionType_GetDisplayName(TinyLife_Actions_ActionInfo_bool) 'TinyLife.Actions.ActionType.GetDisplayName(TinyLife.Actions.ActionInfo, bool)').  
```csharp
public virtual string GetDisplayName();
```
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
This action's display name
  
<a name='TinyLife_Actions_Action_GetFreeChair(TinyLife_Objects_Person_TinyLife_Objects_Furniture)'></a>
## Action.GetFreeChair(Person, Furniture) Method
A helper method that returns an [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo') for a [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot') on a [Furniture](Furniture 'TinyLife.Objects.Furniture') with the [Chair](ObjectCategory#TinyLife_Objects_ObjectCategory_Chair 'TinyLife.Objects.ObjectCategory.Chair') category that is closest to the given object which is on a desk or table.  
The furniture returned is the one that the person should [Sit(Furniture, GameSpeed, ActionSpot)](Action#TinyLife_Actions_Action_Sit(TinyLife_Objects_Furniture_TinyLife_GameSpeed_TinyLife_Objects_ActionSpot) 'TinyLife.Actions.Action.Sit(TinyLife.Objects.Furniture, TinyLife.GameSpeed, TinyLife.Objects.ActionSpot)') on when interacting with the passed [deskObject](Action#TinyLife_Actions_Action_GetFreeChair(TinyLife_Objects_Person_TinyLife_Objects_Furniture)_deskObject 'TinyLife.Actions.Action.GetFreeChair(TinyLife.Objects.Person, TinyLife.Objects.Furniture).deskObject').  
This method will return the [deskObject](Action#TinyLife_Actions_Action_GetFreeChair(TinyLife_Objects_Person_TinyLife_Objects_Furniture)_deskObject 'TinyLife.Actions.Action.GetFreeChair(TinyLife.Objects.Person, TinyLife.Objects.Furniture).deskObject')'s parent itself if it is a picnic-style table that has benches directly attached to it.  
```csharp
public static (TinyLife.Objects.Furniture Chair,TinyLife.Objects.ActionSpot Spot,MLEM.Misc.Direction2 Direction) GetFreeChair(TinyLife.Objects.Person person, TinyLife.Objects.Furniture deskObject);
```
#### Parameters
<a name='TinyLife_Actions_Action_GetFreeChair(TinyLife_Objects_Person_TinyLife_Objects_Furniture)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to get the free chair for
  
<a name='TinyLife_Actions_Action_GetFreeChair(TinyLife_Objects_Person_TinyLife_Objects_Furniture)_deskObject'></a>
`deskObject` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The object that is sat on a desk
  
#### Returns
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[Furniture](Furniture 'TinyLife.Objects.Furniture')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
The corresponding chair, [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot') and the action spot's rotation, or default if there is none
  
<a name='TinyLife_Actions_Action_GetIconObject()'></a>
## Action.GetIconObject() Method
Returns the map object that is displayed in the action queue in the top left of the screen.  
Note that this value is ignored if this action's type has a [Texture](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_Texture 'TinyLife.Actions.ActionType.TypeSettings.Texture').  
By default, the [GetActionObject&lt;T&gt;()](ActionInfo#TinyLife_Actions_ActionInfo_GetActionObject_T_() 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()') is returned.  
```csharp
public virtual TinyLife.Objects.MapObject GetIconObject();
```
#### Returns
[MapObject](MapObject 'TinyLife.Objects.MapObject')  
The icon object
  
<a name='TinyLife_Actions_Action_GetInProgressTime()'></a>
## Action.GetInProgressTime() Method
Returns the amount of time that this action has "properly" been in progress for.  
This is used by [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') and [SocialAction](SocialAction 'TinyLife.Actions.SocialAction') and returns true only once the first actions are completed or the conversation has started, respectively.  
By default, [ElapsedTime](Action#TinyLife_Actions_Action_ElapsedTime 'TinyLife.Actions.Action.ElapsedTime') is returned.  
```csharp
public virtual System.TimeSpan GetInProgressTime();
```
#### Returns
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that this action has properly been in progress for
  
<a name='TinyLife_Actions_Action_GetNextAction(TinyLife_Actions_Action_CompletionType)'></a>
## Action.GetNextAction(CompletionType) Method
Returns an action that should be queued up immediately after this action completes.  
The queued up action is immediately started in the slot that this action occupied.  
Can be null, and is null by default.  
```csharp
public virtual TinyLife.Actions.Action GetNextAction(TinyLife.Actions.Action.CompletionType completion);
```
#### Parameters
<a name='TinyLife_Actions_Action_GetNextAction(TinyLife_Actions_Action_CompletionType)_completion'></a>
`completion` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type that this action completed with
  
#### Returns
[Action](Action 'TinyLife.Actions.Action')  
The follow-up action
  
<a name='TinyLife_Actions_Action_GetPlaceDirection(TinyLife_Objects_FurnitureType)'></a>
## Action.GetPlaceDirection(FurnitureType) Method
Returns a [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') that represents the facing that the given [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') should be placed with.  
The direction is determined by the [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person')'s current rotation.  
```csharp
protected MLEM.Misc.Direction2 GetPlaceDirection(TinyLife.Objects.FurnitureType item=null);
```
#### Parameters
<a name='TinyLife_Actions_Action_GetPlaceDirection(TinyLife_Objects_FurnitureType)_item'></a>
`item` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The item to place
  
#### Returns
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The facing the item should be placed with
  
<a name='TinyLife_Actions_Action_GetTableSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ActionSpot)'></a>
## Action.GetTableSpot(Furniture, ActionSpot) Method
A helper method that returns the [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot') on the table or desk that the given chair is connected to.  
This is the object spot that should be used for interaction if a person sits on the given chair.  
```csharp
public static (TinyLife.Objects.Furniture Table,TinyLife.Objects.ObjectSpot Spot) GetTableSpot(TinyLife.Objects.Furniture chair, TinyLife.Objects.ActionSpot actionSpot=null);
```
#### Parameters
<a name='TinyLife_Actions_Action_GetTableSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ActionSpot)_chair'></a>
`chair` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The chair to get the table spot for
  
<a name='TinyLife_Actions_Action_GetTableSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ActionSpot)_actionSpot'></a>
`actionSpot` [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')  
The action spot on the [chair](Action#TinyLife_Actions_Action_GetTableSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ActionSpot)_chair 'TinyLife.Actions.Action.GetTableSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot).chair') to get the table spot for
  
#### Returns
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[Furniture](Furniture 'TinyLife.Objects.Furniture')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
The table spot, or null if there is none
  
<a name='TinyLife_Actions_Action_Initialize()'></a>
## Action.Initialize() Method
This method is called when the action is first started by a [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person').  
Note that it is not called when the action gets added to the [ActionQueue](Person#TinyLife_Objects_Person_ActionQueue 'TinyLife.Objects.Person.ActionQueue'), but when it is moved to [CurrentActions](Person#TinyLife_Objects_Person_CurrentActions 'TinyLife.Objects.Person.CurrentActions').  
```csharp
public abstract void Initialize();
```
  
<a name='TinyLife_Actions_Action_IsCompleted()'></a>
## Action.IsCompleted() Method
This method is called every update frame by a [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person') if this action is currently active to check if it should be stopped.  
If this returns a result other than [Completed](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Completed 'TinyLife.Actions.Action.CompletionType.Completed'), [OnCompleted(CompletionType)](Action#TinyLife_Actions_Action_OnCompleted(TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.Action.OnCompleted(TinyLife.Actions.Action.CompletionType)') will be called and the action is stopped.  
By default, only [ForceFail](Action#TinyLife_Actions_Action_ForceFail 'TinyLife.Actions.Action.ForceFail') modifies the completion type, otherwise [Active](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Active 'TinyLife.Actions.Action.CompletionType.Active') is returned.  
```csharp
public virtual TinyLife.Actions.Action.CompletionType IsCompleted();
```
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The current completion type of this action
  
<a name='TinyLife_Actions_Action_IsFullyInProgress()'></a>
## Action.IsFullyInProgress() Method
Returns whether this action is currently "properly" in progress.  
This is used by [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') and [SocialAction](SocialAction 'TinyLife.Actions.SocialAction') and returns true only once the first actions are completed or the conversation has started, respectively.  
By default, this method returns true if [GetInProgressTime()](Action#TinyLife_Actions_Action_GetInProgressTime() 'TinyLife.Actions.Action.GetInProgressTime()') is greater than [System.TimeSpan.Zero](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan.Zero 'System.TimeSpan.Zero').  
```csharp
public virtual bool IsFullyInProgress();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is fully in progress
  
<a name='TinyLife_Actions_Action_OnCompleted(TinyLife_Actions_Action_CompletionType)'></a>
## Action.OnCompleted(CompletionType) Method
This method is called when this action [IsCompleted()](Action#TinyLife_Actions_Action_IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), or if it is canceled from an outside source.  
Note that, if this method is called as a result of [IsCompleted()](Action#TinyLife_Actions_Action_IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), the [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType') passed will be the same.  
```csharp
public virtual void OnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife_Actions_Action_OnCompleted(TinyLife_Actions_Action_CompletionType)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type that this action completed with
  
  
<a name='TinyLife_Actions_Action_OpenPlayerPrompt(string_System_Predicate_MLEM_Ui_Elements_Panel__System_Action_MLEM_Ui_Elements_Panel__bool_MLEM_Ui_Elements_Element__)'></a>
## Action.OpenPlayerPrompt(string, Predicate&lt;Panel&gt;, Action&lt;Panel&gt;, bool, Element[]) Method
Opens a prompt for the player with the given elements, also pausing the game.  
This behavior is used for things like the [TinyLife.Actions.ActionType.QuitJob](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.QuitJob 'TinyLife.Actions.ActionType.QuitJob') action, where a confirmation panel pops up.  
```csharp
protected MLEM.Ui.Elements.Group OpenPlayerPrompt(string title, System.Predicate<MLEM.Ui.Elements.Panel> canFinish, System.Action<MLEM.Ui.Elements.Panel> onFinished, bool canExit, params MLEM.Ui.Elements.Element[] children);
```
#### Parameters
<a name='TinyLife_Actions_Action_OpenPlayerPrompt(string_System_Predicate_MLEM_Ui_Elements_Panel__System_Action_MLEM_Ui_Elements_Panel__bool_MLEM_Ui_Elements_Element__)_title'></a>
`title` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The title that should be displayed in the box, has to be localized if required
  
<a name='TinyLife_Actions_Action_OpenPlayerPrompt(string_System_Predicate_MLEM_Ui_Elements_Panel__System_Action_MLEM_Ui_Elements_Panel__bool_MLEM_Ui_Elements_Element__)_canFinish'></a>
`canFinish` [System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[MLEM.Ui.Elements.Panel](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Panel 'MLEM.Ui.Elements.Panel')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')  
A function that determines whether the Okay button can be pressed. If the function is null, no button is displayed.
  
<a name='TinyLife_Actions_Action_OpenPlayerPrompt(string_System_Predicate_MLEM_Ui_Elements_Panel__System_Action_MLEM_Ui_Elements_Panel__bool_MLEM_Ui_Elements_Element__)_onFinished'></a>
`onFinished` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[MLEM.Ui.Elements.Panel](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Panel 'MLEM.Ui.Elements.Panel')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
A function that is called once the Okay button is pressed. Can be null.
  
<a name='TinyLife_Actions_Action_OpenPlayerPrompt(string_System_Predicate_MLEM_Ui_Elements_Panel__System_Action_MLEM_Ui_Elements_Panel__bool_MLEM_Ui_Elements_Element__)_canExit'></a>
`canExit` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the user can exit the window without making a decision by clicking the background
  
<a name='TinyLife_Actions_Action_OpenPlayerPrompt(string_System_Predicate_MLEM_Ui_Elements_Panel__System_Action_MLEM_Ui_Elements_Panel__bool_MLEM_Ui_Elements_Element__)_children'></a>
`children` [MLEM.Ui.Elements.Element](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Element 'MLEM.Ui.Elements.Element')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The elements that should be displayed in this prompt, along with the title and possibly the Okay button if [canFinish](Action#TinyLife_Actions_Action_OpenPlayerPrompt(string_System_Predicate_MLEM_Ui_Elements_Panel__System_Action_MLEM_Ui_Elements_Panel__bool_MLEM_Ui_Elements_Element__)_canFinish 'TinyLife.Actions.Action.OpenPlayerPrompt(string, System.Predicate&lt;MLEM.Ui.Elements.Panel&gt;, System.Action&lt;MLEM.Ui.Elements.Panel&gt;, bool, MLEM.Ui.Elements.Element[]).canFinish') is used
  
#### Returns
[MLEM.Ui.Elements.Group](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Group 'MLEM.Ui.Elements.Group')  
#### Exceptions
[System.InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/System.InvalidOperationException 'System.InvalidOperationException')  
Thrown if this action was [StartedAutomatically](Action#TinyLife_Actions_Action_StartedAutomatically 'TinyLife.Actions.Action.StartedAutomatically')
  
<a name='TinyLife_Actions_Action_OpenTextPrompt(string_System_Action_string__System_Predicate_string__MLEM_Ui_Elements_TextField_Rule)'></a>
## Action.OpenTextPrompt(string, Action&lt;string&gt;, Predicate&lt;string&gt;, Rule) Method
Opens a prompt with a text box that allows the player to input a string.  
While the prompt is open, the game will be paused.  
```csharp
protected void OpenTextPrompt(string title, System.Action<string> onFinished, System.Predicate<string> isNameValid=null, MLEM.Ui.Elements.TextField.Rule rule=null);
```
#### Parameters
<a name='TinyLife_Actions_Action_OpenTextPrompt(string_System_Action_string__System_Predicate_string__MLEM_Ui_Elements_TextField_Rule)_title'></a>
`title` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The text to display in the prompt
  
<a name='TinyLife_Actions_Action_OpenTextPrompt(string_System_Action_string__System_Predicate_string__MLEM_Ui_Elements_TextField_Rule)_onFinished'></a>
`onFinished` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
An action that is executed when the okay button is pressed, which contains the string that was input into the text box
  
<a name='TinyLife_Actions_Action_OpenTextPrompt(string_System_Action_string__System_Predicate_string__MLEM_Ui_Elements_TextField_Rule)_isNameValid'></a>
`isNameValid` [System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')  
A function that determines whether the name is valid. If this is null, all text inputs (except an empty string) will be valid.
  
<a name='TinyLife_Actions_Action_OpenTextPrompt(string_System_Action_string__System_Predicate_string__MLEM_Ui_Elements_TextField_Rule)_rule'></a>
`rule` [MLEM.Ui.Elements.TextField.Rule](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.TextField.Rule 'MLEM.Ui.Elements.TextField.Rule')  
A rule to use for the [MLEM.Ui.Elements.TextField](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.TextField 'MLEM.Ui.Elements.TextField')
  
  
<a name='TinyLife_Actions_Action_OpenYesNoPrompt(string_System_Action_System_Action)'></a>
## Action.OpenYesNoPrompt(string, Action, Action) Method
Opens a prompt for the player that contains a yes and a no button along with some text.  
This prompt can be used to ensure that a player selected the right option in an important decision.  
While the prompt is open, the game will be paused.  
```csharp
protected void OpenYesNoPrompt(string title, System.Action onYes, System.Action onNo=null);
```
#### Parameters
<a name='TinyLife_Actions_Action_OpenYesNoPrompt(string_System_Action_System_Action)_title'></a>
`title` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The text to display in the prompt
  
<a name='TinyLife_Actions_Action_OpenYesNoPrompt(string_System_Action_System_Action)_onYes'></a>
`onYes` [System.Action](https://docs.microsoft.com/en-us/dotnet/api/System.Action 'System.Action')  
The action that should be executed when the yes button is pressed
  
<a name='TinyLife_Actions_Action_OpenYesNoPrompt(string_System_Action_System_Action)_onNo'></a>
`onNo` [System.Action](https://docs.microsoft.com/en-us/dotnet/api/System.Action 'System.Action')  
The action that should be executed when the no button is pressed
  
  
<a name='TinyLife_Actions_Action_PutDownOrGoTo(TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType__)'></a>
## Action.PutDownOrGoTo(ObjectCategory, FurnitureType[]) Method
A helper method used by [TinyLife.Actions.PrepareFoodAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.PrepareFoodAction 'TinyLife.Actions.PrepareFoodAction') and [TinyLife.Actions.CookFoodAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.CookFoodAction 'TinyLife.Actions.CookFoodAction') that causes the [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person') to walk to a valid surface with the action item on it, plcae the action item down on a valid surface or move the action object from its current location to a valid surface.  
The validity of the surface is determined by [parentToPutOn](Action#TinyLife_Actions_Action_PutDownOrGoTo(TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType__)_parentToPutOn 'TinyLife.Actions.Action.PutDownOrGoTo(TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType[]).parentToPutOn'), and the item to find is any of [items](Action#TinyLife_Actions_Action_PutDownOrGoTo(TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType__)_items 'TinyLife.Actions.Action.PutDownOrGoTo(TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType[]).items').  
```csharp
protected System.Collections.Generic.IEnumerable<TinyLife.Actions.Action> PutDownOrGoTo(TinyLife.Objects.ObjectCategory parentToPutOn, params TinyLife.Objects.FurnitureType[] items);
```
#### Parameters
<a name='TinyLife_Actions_Action_PutDownOrGoTo(TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType__)_parentToPutOn'></a>
`parentToPutOn` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
An object category that the object's surface should have
  
<a name='TinyLife_Actions_Action_PutDownOrGoTo(TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType__)_items'></a>
`items` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The items that should be found on the surface
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Action](Action 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of actions that cause the person to set the action object up correctly
  
<a name='TinyLife_Actions_Action_Sit(TinyLife_Objects_Furniture_TinyLife_GameSpeed_TinyLife_Objects_ActionSpot)'></a>
## Action.Sit(Furniture, GameSpeed, ActionSpot) Method
A helper method that causes the [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person') to sit on the given object.  
This method causes the action spot to be occupied and the person's [CurrentPose](Person#TinyLife_Objects_Person_CurrentPose 'TinyLife.Objects.Person.CurrentPose') to be changed to [Sitting](Person_Pose#TinyLife_Objects_Person_Pose_Sitting 'TinyLife.Objects.Person.Pose.Sitting').  
Additionally, the [TinyLife.NeedType.Energy](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.NeedType.Energy 'TinyLife.NeedType.Energy') need is restored a little bit.  
Note that this method has to be called every [Update(GameTime, TimeSpan, GameSpeed)](Action#TinyLife_Actions_Action_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.Action.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') frame for the person to stay sat down.  
```csharp
protected bool Sit(TinyLife.Objects.Furniture chair, TinyLife.GameSpeed speed, TinyLife.Objects.ActionSpot spot=null);
```
#### Parameters
<a name='TinyLife_Actions_Action_Sit(TinyLife_Objects_Furniture_TinyLife_GameSpeed_TinyLife_Objects_ActionSpot)_chair'></a>
`chair` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The chair to sit on
  
<a name='TinyLife_Actions_Action_Sit(TinyLife_Objects_Furniture_TinyLife_GameSpeed_TinyLife_Objects_ActionSpot)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The current game speed
  
<a name='TinyLife_Actions_Action_Sit(TinyLife_Objects_Furniture_TinyLife_GameSpeed_TinyLife_Objects_ActionSpot)_spot'></a>
`spot` [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')  
The action spot to sit on, or null to select one automatically
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the chair can be sat on
  
<a name='TinyLife_Actions_Action_SpeakAlone(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_int)'></a>
## Action.SpeakAlone(GameTime, GameSpeed, EmoteCategory, SpeakStyle, int) Method
Displays emotes for this action's [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person') with the given settings as if they were talking to themselves out loud.  
This is used by actions like [TinyLife.Actions.ActionType.PracticeJokes](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.PracticeJokes 'TinyLife.Actions.ActionType.PracticeJokes') and [TinyLife.Actions.ActionType.PracticeSpeech](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.PracticeSpeech 'TinyLife.Actions.ActionType.PracticeSpeech').  
```csharp
protected bool SpeakAlone(Microsoft.Xna.Framework.GameTime time, TinyLife.GameSpeed speed, TinyLife.Actions.EmoteCategory emoteCategories, TinyLife.Objects.SpeakStyle speakStyles, int totalAmount=int.MaxValue);
```
#### Parameters
<a name='TinyLife_Actions_Action_SpeakAlone(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_int)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's current time
  
<a name='TinyLife_Actions_Action_SpeakAlone(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_int)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed
  
<a name='TinyLife_Actions_Action_SpeakAlone(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_int)_emoteCategories'></a>
`emoteCategories` [EmoteCategory](EmoteCategory 'TinyLife.Actions.EmoteCategory')  
The categories to pick emotes from, can be a combined flag
  
<a name='TinyLife_Actions_Action_SpeakAlone(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_int)_speakStyles'></a>
`speakStyles` [SpeakStyle](SpeakStyle 'TinyLife.Objects.SpeakStyle')  
The speak styles to use for speech sounds, can be a combined flag
  
<a name='TinyLife_Actions_Action_SpeakAlone(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_int)_totalAmount'></a>
`totalAmount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The total amount of emotes to display, defaults to an infinite amount ([System.Int32.MaxValue](https://docs.microsoft.com/en-us/dotnet/api/System.Int32.MaxValue 'System.Int32.MaxValue'))
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether all emotes were succesfully displayed. This method only returns true if [totalAmount](Action#TinyLife_Actions_Action_SpeakAlone(Microsoft_Xna_Framework_GameTime_TinyLife_GameSpeed_TinyLife_Actions_EmoteCategory_TinyLife_Objects_SpeakStyle_int)_totalAmount 'TinyLife.Actions.Action.SpeakAlone(Microsoft.Xna.Framework.GameTime, TinyLife.GameSpeed, TinyLife.Actions.EmoteCategory, TinyLife.Objects.SpeakStyle, int).totalAmount') is less than the default value
  
<a name='TinyLife_Actions_Action_TryForceFail(TinyLife_Actions_ActionType_CanExecuteResult)'></a>
## Action.TryForceFail(CanExecuteResult) Method
This is an external version of [ForceFail](Action#TinyLife_Actions_Action_ForceFail 'TinyLife.Actions.Action.ForceFail') which can be called from outside sources, like a [BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture') object.  
A reason is provided that can be used to decide whether the external object can cause this action to fail.  
By default, this action sets [ForceFail](Action#TinyLife_Actions_Action_ForceFail 'TinyLife.Actions.Action.ForceFail') to true and returns true always.  
```csharp
public virtual bool TryForceFail(TinyLife.Actions.ActionType.CanExecuteResult reason);
```
#### Parameters
<a name='TinyLife_Actions_Action_TryForceFail(TinyLife_Actions_ActionType_CanExecuteResult)_reason'></a>
`reason` [CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
The reason for this action to fail
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action was successfully forced to fail (if returning true, [ForceFail](Action#TinyLife_Actions_Action_ForceFail 'TinyLife.Actions.Action.ForceFail') should also be set to true)
  
<a name='TinyLife_Actions_Action_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## Action.Update(GameTime, TimeSpan, GameSpeed) Method
This method is called every update frame if this action is currently active.  
By default, only the [ElapsedTime](Action#TinyLife_Actions_Action_ElapsedTime 'TinyLife.Actions.Action.ElapsedTime') is modified in this method and [ActionUpdate(Action, GameTime, TimeSpan, GameSpeed, bool)](MapObject#TinyLife_Objects_MapObject_ActionUpdate(TinyLife_Actions_Action_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_bool) 'TinyLife.Objects.MapObject.ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)') is called.  
```csharp
public virtual void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_Action_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_Action_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Actions_Action_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed setting
  
  
<a name='TinyLife_Actions_Action_Validate(TinyLife_Objects_Person)'></a>
## Action.Validate(Person) Method
Validates this action's data.  
This is called when a map is loaded from disk.  
When returning false on this method, the action is removed from the [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person').  
```csharp
public virtual bool Validate(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Actions_Action_Validate(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that this action belongs to
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the action is still valid (or if it has invalid data)
  
