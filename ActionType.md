#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## ActionType Class
Action types are blueprints for [Action](Action 'TinyLife.Actions.Action') instances which can be registered using [Register(TypeSettings)](ActionType#TinyLife_Actions_ActionType_Register(TinyLife_Actions_ActionType_TypeSettings) 'TinyLife.Actions.ActionType.Register(TinyLife.Actions.ActionType.TypeSettings)').  
An action type contains information about its action and can create an instance using [ConstructedType](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_ConstructedType 'TinyLife.Actions.ActionType.TypeSettings.ConstructedType').  
```csharp
public class ActionType
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ActionType  
### Fields
<a name='TinyLife_Actions_ActionType_Types'></a>
## ActionType.Types Field
A list of all available action types.  
To register your own action types, use the [Register(TypeSettings)](ActionType#TinyLife_Actions_ActionType_Register(TinyLife_Actions_ActionType_TypeSettings) 'TinyLife.Actions.ActionType.Register(TinyLife.Actions.ActionType.TypeSettings)') method.  
```csharp
public static readonly IDictionary<string,ActionType> Types;
```
#### Field Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[ActionType](ActionType 'TinyLife.Actions.ActionType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
  
### Properties
<a name='TinyLife_Actions_ActionType_Settings'></a>
## ActionType.Settings Property
The [TypeSettings](ActionType_TypeSettings 'TinyLife.Actions.ActionType.TypeSettings') for this action type, which actually contain this type's properties.  
```csharp
public TinyLife.Actions.ActionType.TypeSettings Settings { get; }
```
#### Property Value
[TypeSettings](ActionType_TypeSettings 'TinyLife.Actions.ActionType.TypeSettings')
  
### Methods
<a name='TinyLife_Actions_ActionType_AreDating(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.AreDating(ActionInfo, bool) Method
A helper method intended to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines whether the person and the interaction partner are currently dating  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult AreDating(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_AreDating(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_AreDating(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the action is automatic (unused)
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if they are dating, [Hidden](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Hidden 'TinyLife.Actions.ActionType.CanExecuteResult.Hidden') otherwise
  
<a name='TinyLife_Actions_ActionType_CanBeSexual(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.CanBeSexual(ActionInfo, bool) Method
A helper method intended to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines whether a person can invoke a sexual activity.  
A [Person](Person 'TinyLife.Objects.Person') can invoke such an activity iff [automatic](ActionType#TinyLife_Actions_ActionType_CanBeSexual(TinyLife_Actions_ActionInfo_bool)_automatic 'TinyLife.Actions.ActionType.CanBeSexual(TinyLife.Actions.ActionInfo, bool).automatic') is false, or the person is not asexual ([IsAsexual](Person#TinyLife_Objects_Person_IsAsexual 'TinyLife.Objects.Person.IsAsexual')).  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult CanBeSexual(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_CanBeSexual(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_CanBeSexual(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Hidden](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Hidden 'TinyLife.Actions.ActionType.CanExecuteResult.Hidden') if the person cannot be sexual, [Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') otherwise
  
<a name='TinyLife_Actions_ActionType_CanDoImportantAction(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.CanDoImportantAction(ActionInfo, bool) Method
A helper method intended to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines whether an important action can be executed.  
An important action can be executed if it is manual, not in the current household, or the per-save option [AiImportantActions](PerSaveOptions#TinyLife_PerSaveOptions_AiImportantActions 'TinyLife.PerSaveOptions.AiImportantActions') is true.  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult CanDoImportantAction(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_CanDoImportantAction(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_CanDoImportantAction(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the action is automatic
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if an important action can be executed, [Hidden](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Hidden 'TinyLife.Actions.ActionType.CanExecuteResult.Hidden') otherwise
  
<a name='TinyLife_Actions_ActionType_CanExecute(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.CanExecute(ActionInfo, bool) Method
Returns this action's [CanExecute](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_CanExecute 'TinyLife.Actions.ActionType.TypeSettings.CanExecute') delegate's result.  
This method additionally catches and handles any exceptions by printing them out as a [Notifications](Notifications 'TinyLife.Uis.Notifications') notification to the player.  
```csharp
public TinyLife.Actions.ActionType.CanExecuteResult CanExecute(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_CanExecute(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_CanExecute(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the action is automatically executed
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
A [CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult') that represents whether the action can be executed right now
  
<a name='TinyLife_Actions_ActionType_CanExecuteAll(TinyLife_Actions_ActionInfo_bool_TinyLife_Actions_ActionType_CanExecuteDelegate__)'></a>
## ActionType.CanExecuteAll(ActionInfo, bool, CanExecuteDelegate[]) Method
A helper method intended to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if all of the passed [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') checks pass.  
If one of the passed checks does not pass, its result is returned. If all of them pass, [Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') is returned.  
This method is designed to be used with the other helper methods in this class, for example:  
```csharp
  
CanExecuteAll(info, automatic, HasChair, IsFunctional, IsEmptyHanded)  
```
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult CanExecuteAll(TinyLife.Actions.ActionInfo info, bool automatic, params TinyLife.Actions.ActionType.CanExecuteDelegate[] conditions);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_CanExecuteAll(TinyLife_Actions_ActionInfo_bool_TinyLife_Actions_ActionType_CanExecuteDelegate__)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_CanExecuteAll(TinyLife_Actions_ActionInfo_bool_TinyLife_Actions_ActionType_CanExecuteDelegate__)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic
  
<a name='TinyLife_Actions_ActionType_CanExecuteAll(TinyLife_Actions_ActionInfo_bool_TinyLife_Actions_ActionType_CanExecuteDelegate__)_conditions'></a>
`conditions` [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The conditions that should be checked
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if all of the conditions are valid, else the first invalid result
  
<a name='TinyLife_Actions_ActionType_CanPlaceHeldItem(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.CanPlaceHeldItem(ActionInfo, bool) Method
A helper method intended to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines whether or not the item that is currently held by the given person can be placed in an object spot on the given object.  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult CanPlaceHeldItem(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_CanPlaceHeldItem(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_CanPlaceHeldItem(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this action is started automatically. This property is unused, but present for ease of use with [CanExecute](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_CanExecute 'TinyLife.Actions.ActionType.TypeSettings.CanExecute')
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if the object has a free object spot, otherwise [Hidden](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Hidden 'TinyLife.Actions.ActionType.CanExecuteResult.Hidden')
  
<a name='TinyLife_Actions_ActionType_CanWorkAtDeskObject(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.CanWorkAtDeskObject(ActionInfo, bool) Method
A helper method intended to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if the action object (which is expected to be a desk object like a computer) meets all of the criteria for working at it  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult CanWorkAtDeskObject(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_CanWorkAtDeskObject(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_CanWorkAtDeskObject(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic (unused)
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if the desk object can be worked at, several possible results like [NoChair](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_NoChair 'TinyLife.Actions.ActionType.CanExecuteResult.NoChair') and [HoldingItem](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_HoldingItem 'TinyLife.Actions.ActionType.CanExecuteResult.HoldingItem') otherwise
  
<a name='TinyLife_Actions_ActionType_Construct(TinyLife_Actions_ActionInfo_System_Nullable_TinyLife_Actions_ActionVariety_)'></a>
## ActionType.Construct(ActionInfo, Nullable&lt;ActionVariety&gt;) Method
Creates a new [Action](Action 'TinyLife.Actions.Action') instance of this [ActionType](ActionType 'TinyLife.Actions.ActionType').  
```csharp
public TinyLife.Actions.Action Construct(TinyLife.Actions.ActionInfo info, System.Nullable<TinyLife.Actions.ActionVariety> variety=null);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_Construct(TinyLife_Actions_ActionInfo_System_Nullable_TinyLife_Actions_ActionVariety_)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The info that this action should be constructed with
  
<a name='TinyLife_Actions_ActionType_Construct(TinyLife_Actions_ActionInfo_System_Nullable_TinyLife_Actions_ActionVariety_)_variety'></a>
`variety` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[ActionVariety](ActionVariety 'TinyLife.Actions.ActionVariety')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The variety, or null if this action has no varieties
  
#### Returns
[Action](Action 'TinyLife.Actions.Action')  
A new action instance with the given information
  
<a name='TinyLife_Actions_ActionType_GetDisplayName(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.GetDisplayName(ActionInfo, bool) Method
Returns a localized string that explains this action type in short.  
Note that, for instantiated actions, [GetDisplayName()](Action#TinyLife_Actions_Action_GetDisplayName() 'TinyLife.Actions.Action.GetDisplayName()') should be used.  
```csharp
public string GetDisplayName(TinyLife.Actions.ActionInfo info, bool includeIcon=true);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_GetDisplayName(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info, can be null if no action info is present
  
<a name='TinyLife_Actions_ActionType_GetDisplayName(TinyLife_Actions_ActionInfo_bool)_includeIcon'></a>
`includeIcon` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the [GetIconName()](ActionType#TinyLife_Actions_ActionType_GetIconName() 'TinyLife.Actions.ActionType.GetIconName()') texture should be included at the start of the name
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
This action type's display name
  
<a name='TinyLife_Actions_ActionType_GetIconName()'></a>
## ActionType.GetIconName() Method
Returns the name of this action type's icon, which is either the manually assigned icon ([IconName](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_IconName 'TinyLife.Actions.ActionType.TypeSettings.IconName')), or an automatically assigned icon based on this action type's requirements, including [RequiredSkill](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_RequiredSkill 'TinyLife.Actions.ActionType.TypeSettings.RequiredSkill'), [RequiredEmotion](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_RequiredEmotion 'TinyLife.Actions.ActionType.TypeSettings.RequiredEmotion') and [RequiredPersonality](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_RequiredPersonality 'TinyLife.Actions.ActionType.TypeSettings.RequiredPersonality').  
The icon name can be used in a [MLEM.Ui.Elements.Paragraph](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Paragraph 'MLEM.Ui.Elements.Paragraph') as a [MLEM.Formatting.Codes.ImageCode](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Formatting.Codes.ImageCode 'MLEM.Formatting.Codes.ImageCode') as follows: `<c IconName>`
```csharp
public string GetIconName();
```
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of this action type's icon
  
<a name='TinyLife_Actions_ActionType_GetSkillPriorityMod(TinyLife_Objects_Person_TinyLife_Skills_SkillType)'></a>
## ActionType.GetSkillPriorityMod(Person, SkillType) Method
Returns a modifier that can be used for [PassivePriority](ActionType_AiSettings#TinyLife_Actions_ActionType_AiSettings_PassivePriority 'TinyLife.Actions.ActionType.AiSettings.PassivePriority') if an action involves a skill building activity.  
Actions like [TinyLife.Actions.ActionType.PracticeWriting](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.PracticeWriting 'TinyLife.Actions.ActionType.PracticeWriting') and [TinyLife.Actions.ActionType.PracticeProgramming](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.PracticeProgramming 'TinyLife.Actions.ActionType.PracticeProgramming') use this to make sure that they are only executed if [AiSkillBuilding](PerSaveOptions#TinyLife_PerSaveOptions_AiSkillBuilding 'TinyLife.PerSaveOptions.AiSkillBuilding') is enabled.  
The modifier returned can be multiplied with a constant, default passive priority.  
```csharp
public static float GetSkillPriorityMod(TinyLife.Objects.Person person, TinyLife.Skills.SkillType skill);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_GetSkillPriorityMod(TinyLife_Objects_Person_TinyLife_Skills_SkillType)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to execute an action
  
<a name='TinyLife_Actions_ActionType_GetSkillPriorityMod(TinyLife_Objects_Person_TinyLife_Skills_SkillType)_skill'></a>
`skill` [SkillType](SkillType 'TinyLife.Skills.SkillType')  
The skill whose building is involved in the action
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
A modifier that is between 0 and 1, based on whether the person's personality or existing skills boost the passed skill
  
<a name='TinyLife_Actions_ActionType_HasChairOrIsStandingDesk(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.HasChairOrIsStandingDesk(ActionInfo, bool) Method
A helper method intended to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if the given object is sat on a table or desk that has a chair or sat on a standing desk that doesn't need a chair  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult HasChairOrIsStandingDesk(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_HasChairOrIsStandingDesk(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_HasChairOrIsStandingDesk(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this action is started automatically. This property is unused, but present for ease of use with [CanExecute](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_CanExecute 'TinyLife.Actions.ActionType.TypeSettings.CanExecute')
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if there is a chair, [NoChair](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_NoChair 'TinyLife.Actions.ActionType.CanExecuteResult.NoChair') if there is no valid chair
  
<a name='TinyLife_Actions_ActionType_IsActionType(System_Type)'></a>
## ActionType.IsActionType(Type) Method
Returns whether this action type's [ConstructedType](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_ConstructedType 'TinyLife.Actions.ActionType.TypeSettings.ConstructedType') is or extends the passed type [t](ActionType#TinyLife_Actions_ActionType_IsActionType(System_Type)_t 'TinyLife.Actions.ActionType.IsActionType(System.Type).t').  
This method is equivalent to `Settings.ConstructedType.IsAssignableTo(t)`.  
```csharp
public bool IsActionType(System.Type t);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_IsActionType(System_Type)_t'></a>
`t` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')  
The type to compare this action's constructed type to
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the passed type is a supertype of, or the same type as, this action's constructed type
  
<a name='TinyLife_Actions_ActionType_IsComfortable(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.IsComfortable(ActionInfo, bool) Method
A helper method intended to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if the person is comfortable enough to execute an action.  
A comfortable person is one that doesn't have the [TinyLife.Emotions.EmotionType.Uncomfortable](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Uncomfortable 'TinyLife.Emotions.EmotionType.Uncomfortable') or [TinyLife.Emotions.EmotionType.Sad](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Sad 'TinyLife.Emotions.EmotionType.Sad') emotions.  
To check only for the [TinyLife.Emotions.EmotionType.Uncomfortable](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Uncomfortable 'TinyLife.Emotions.EmotionType.Uncomfortable') emotion, use [IsNotUncomfortable(ActionInfo, bool)](ActionType#TinyLife_Actions_ActionType_IsNotUncomfortable(TinyLife_Actions_ActionInfo_bool) 'TinyLife.Actions.ActionType.IsNotUncomfortable(TinyLife.Actions.ActionInfo, bool)').  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult IsComfortable(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_IsComfortable(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_IsComfortable(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic (unused)
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if the person is comfortable, [TooUncomfortable](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_TooUncomfortable 'TinyLife.Actions.ActionType.CanExecuteResult.TooUncomfortable') otherwise
  
<a name='TinyLife_Actions_ActionType_IsDislikedOrMean(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.IsDislikedOrMean(ActionInfo, bool) Method
A helper method intended to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if the action is executed manually, the given [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')'s person has the [TinyLife.PersonalityType.Mean](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.PersonalityType.Mean 'TinyLife.PersonalityType.Mean') personality type, or if the interaction partner has the [Disliked](RelationshipType#TinyLife_RelationshipType_Disliked 'TinyLife.RelationshipType.Disliked') relationship type (or lower).  
If the person's current [Emotion](Person#TinyLife_Objects_Person_Emotion 'TinyLife.Objects.Person.Emotion') is [TinyLife.Emotions.EmotionType.Angry](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Angry 'TinyLife.Emotions.EmotionType.Angry'), this method also returns [Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid').  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult IsDislikedOrMean(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_IsDislikedOrMean(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_IsDislikedOrMean(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if any of the conditions are met, otherwise [Hidden](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Hidden 'TinyLife.Actions.ActionType.CanExecuteResult.Hidden')
  
<a name='TinyLife_Actions_ActionType_IsEmptyHanded(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.IsEmptyHanded(ActionInfo, bool) Method
A helper method intended to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if the person is not holding an item.  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult IsEmptyHanded(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_IsEmptyHanded(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_IsEmptyHanded(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic (unused)
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if the person's hands are empty, [HoldingItem](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_HoldingItem 'TinyLife.Actions.ActionType.CanExecuteResult.HoldingItem') otherwise
  
<a name='TinyLife_Actions_ActionType_IsFunctional(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.IsFunctional(ActionInfo, bool) Method
A helper method inteded to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if the action object is broken or if utilities are disabled ([AreUtilitiesDisabled(Nullable&lt;TimeSpan&gt;)](Household#TinyLife_World_Household_AreUtilitiesDisabled(System_Nullable_System_TimeSpan_) 'TinyLife.World.Household.AreUtilitiesDisabled(System.Nullable&lt;System.TimeSpan&gt;)')) for the lot that the object is on  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult IsFunctional(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_IsFunctional(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_IsFunctional(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic (unused)
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[ObjectBroken](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_ObjectBroken 'TinyLife.Actions.ActionType.CanExecuteResult.ObjectBroken') if the object is broken, [UtilitiesDisabled](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_UtilitiesDisabled 'TinyLife.Actions.ActionType.CanExecuteResult.UtilitiesDisabled') if utilities are disabled, or otherwise [Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid')
  
<a name='TinyLife_Actions_ActionType_IsHoldingOrValidParent(TinyLife_Actions_ActionInfo_TinyLife_Objects_ObjectCategory_System_Predicate_TinyLife_Objects_Furniture__bool)'></a>
## ActionType.IsHoldingOrValidParent(ActionInfo, ObjectCategory, Predicate&lt;Furniture&gt;, bool) Method
A helper method intended to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that returns [Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') in the following cases:  
<list type="bullet">
  <item>The held object <paramref name="isAllowed" /> and the action object matches the <paramref name="goalParent" /> category</item>
  <item>The held object is null and the action objectt <paramref name="isAllowed" /></item>
</list>  
This helper method is useful in cases like [TinyLife.Actions.ActionType.Eat](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.Eat 'TinyLife.Actions.ActionType.Eat'), where the action should be allowed if the person is holding a food plate and clicking a chair, or if a person is clicking the food plate itself.  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult IsHoldingOrValidParent(TinyLife.Actions.ActionInfo info, TinyLife.Objects.ObjectCategory goalParent, System.Predicate<TinyLife.Objects.Furniture> isAllowed, bool parentHasToExist=false);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_IsHoldingOrValidParent(TinyLife_Actions_ActionInfo_TinyLife_Objects_ObjectCategory_System_Predicate_TinyLife_Objects_Furniture__bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_IsHoldingOrValidParent(TinyLife_Actions_ActionInfo_TinyLife_Objects_ObjectCategory_System_Predicate_TinyLife_Objects_Furniture__bool)_goalParent'></a>
`goalParent` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The object that the required item should be a child of
  
<a name='TinyLife_Actions_ActionType_IsHoldingOrValidParent(TinyLife_Actions_ActionInfo_TinyLife_Objects_ObjectCategory_System_Predicate_TinyLife_Objects_Furniture__bool)_isAllowed'></a>
`isAllowed` [System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[Furniture](Furniture 'TinyLife.Objects.Furniture')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')  
A predicate that checks if the given item is the one searched for
  
<a name='TinyLife_Actions_ActionType_IsHoldingOrValidParent(TinyLife_Actions_ActionInfo_TinyLife_Objects_ObjectCategory_System_Predicate_TinyLife_Objects_Furniture__bool)_parentHasToExist'></a>
`parentHasToExist` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the parent furniture has to be visible somewhere, even if the action object is being held. This is checked using [FindFreeFurniture(Person, ObjectCategory, FurnitureType, Nullable&lt;Vector2&gt;, bool)](Action#TinyLife_Actions_Action_FindFreeFurniture(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory_TinyLife_Objects_FurnitureType_System_Nullable_Microsoft_Xna_Framework_Vector2__bool) 'TinyLife.Actions.Action.FindFreeFurniture(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, bool)').
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
A result that represents the validity of the action
  
<a name='TinyLife_Actions_ActionType_IsNotEmbarrassed(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.IsNotEmbarrassed(ActionInfo, bool) Method
A helper method intended to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if the person is [TinyLife.Emotions.EmotionType.Embarrassed](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Embarrassed 'TinyLife.Emotions.EmotionType.Embarrassed') or not  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult IsNotEmbarrassed(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_IsNotEmbarrassed(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_IsNotEmbarrassed(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic (unused)
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if the person is not embarrassed, [TooEmbarrassed](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_TooEmbarrassed 'TinyLife.Actions.ActionType.CanExecuteResult.TooEmbarrassed') otherwise
  
<a name='TinyLife_Actions_ActionType_IsNotExpired(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.IsNotExpired(ActionInfo, bool) Method
A helper method intended to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines whether the action object is expired, and returns [Expired](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Expired 'TinyLife.Actions.ActionType.CanExecuteResult.Expired') if it is  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult IsNotExpired(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_IsNotExpired(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_IsNotExpired(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the action is automatic (unused)
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if the action object is not expired, [Expired](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Expired 'TinyLife.Actions.ActionType.CanExecuteResult.Expired') otherwise
  
<a name='TinyLife_Actions_ActionType_IsNotUncomfortable(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.IsNotUncomfortable(ActionInfo, bool) Method
A helper method intended to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines whether a person is uncomfortable.  
This method differs from [IsComfortable(ActionInfo, bool)](ActionType#TinyLife_Actions_ActionType_IsComfortable(TinyLife_Actions_ActionInfo_bool) 'TinyLife.Actions.ActionType.IsComfortable(TinyLife.Actions.ActionInfo, bool)') in that only the [TinyLife.Emotions.EmotionType.Uncomfortable](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Uncomfortable 'TinyLife.Emotions.EmotionType.Uncomfortable') emotion is queried.  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult IsNotUncomfortable(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_IsNotUncomfortable(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_IsNotUncomfortable(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic (unused)
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if the person is not uncomfortable, else [TooUncomfortable](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_TooUncomfortable 'TinyLife.Actions.ActionType.CanExecuteResult.TooUncomfortable')
  
<a name='TinyLife_Actions_ActionType_IsReadyForRomance(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionType.IsReadyForRomance(ActionInfo, bool) Method
A helper method intended to be used with [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if the [Person](ActionInfo#TinyLife_Actions_ActionInfo_Person 'TinyLife.Actions.ActionInfo.Person') and their interaction partner are [Unrelated](GenealogyType#TinyLife_GenealogyType_Unrelated 'TinyLife.GenealogyType.Unrelated') and whether the action is executed manually or their [RomanceLevel](Relationship#TinyLife_Relationship_RomanceLevel 'TinyLife.Relationship.RomanceLevel') is higher than 0.  
This method will also return [TooSad](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_TooSad 'TinyLife.Actions.ActionType.CanExecuteResult.TooSad') if the person is currently feeling [TinyLife.Emotions.EmotionType.Sad](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Sad 'TinyLife.Emotions.EmotionType.Sad').  
This method should be used for [SocialAction](SocialAction 'TinyLife.Actions.SocialAction') actions that are romantic in nature.  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult IsReadyForRomance(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_IsReadyForRomance(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_IsReadyForRomance(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if any of the conditions are met, otherwise [Hidden](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Hidden 'TinyLife.Actions.ActionType.CanExecuteResult.Hidden')
  
<a name='TinyLife_Actions_ActionType_Register(TinyLife_Actions_ActionType_TypeSettings)'></a>
## ActionType.Register(TypeSettings) Method
Registers a new action type with the given [TypeSettings](ActionType_TypeSettings 'TinyLife.Actions.ActionType.TypeSettings')
```csharp
public static TinyLife.Actions.ActionType Register(TinyLife.Actions.ActionType.TypeSettings settings);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_Register(TinyLife_Actions_ActionType_TypeSettings)_settings'></a>
`settings` [TypeSettings](ActionType_TypeSettings 'TinyLife.Actions.ActionType.TypeSettings')  
The settings that the action type should have
  
#### Returns
[ActionType](ActionType 'TinyLife.Actions.ActionType')  
The resulting action type instance
  
<a name='TinyLife_Actions_ActionType_RegisterAll(System_Collections_Generic_IEnumerable_TinyLife_Actions_ActionType_TypeSettings_)'></a>
## ActionType.RegisterAll(IEnumerable&lt;TypeSettings&gt;) Method
A helper method that is a mass registering version of [Register(TypeSettings)](ActionType#TinyLife_Actions_ActionType_Register(TinyLife_Actions_ActionType_TypeSettings) 'TinyLife.Actions.ActionType.Register(TinyLife.Actions.ActionType.TypeSettings)')
```csharp
public static TinyLife.Actions.ActionType[] RegisterAll(System.Collections.Generic.IEnumerable<TinyLife.Actions.ActionType.TypeSettings> settings);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_RegisterAll(System_Collections_Generic_IEnumerable_TinyLife_Actions_ActionType_TypeSettings_)_settings'></a>
`settings` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[TypeSettings](ActionType_TypeSettings 'TinyLife.Actions.ActionType.TypeSettings')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The settings that the action types should have
  
#### Returns
[ActionType](ActionType 'TinyLife.Actions.ActionType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The registered action type instances
  
