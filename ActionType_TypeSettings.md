#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions').[ActionType](ActionType 'TinyLife.Actions.ActionType')
## ActionType.TypeSettings Struct
A struct that contains information about an [ActionType](ActionType 'TinyLife.Actions.ActionType')
```csharp
public struct ActionType.TypeSettings :
MLEM.Misc.IGenericDataHolder
```

Implements [MLEM.Misc.IGenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.IGenericDataHolder 'MLEM.Misc.IGenericDataHolder')  
### Constructors
<a name='TinyLife_Actions_ActionType_TypeSettings_TypeSettings(string_TinyLife_Objects_ObjectCategory_System_Type)'></a>
## ActionType.TypeSettings.TypeSettings(string, ObjectCategory, Type) Constructor
Creates a new type settings instance with the given values  
```csharp
public TypeSettings(string name, TinyLife.Objects.ObjectCategory context, System.Type constructedType);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_TypeSettings_TypeSettings(string_TinyLife_Objects_ObjectCategory_System_Type)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of this action type
  
<a name='TinyLife_Actions_ActionType_TypeSettings_TypeSettings(string_TinyLife_Objects_ObjectCategory_System_Type)_context'></a>
`context` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
A combined [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory') flag that represents all of the objects that this action can be executed on. Setting the context to [Nothing](ObjectCategory#TinyLife_Objects_ObjectCategory_Nothing 'TinyLife.Objects.ObjectCategory.Nothing') and giving the action [AiSettings](ActionType_AiSettings 'TinyLife.Actions.ActionType.AiSettings') causes it to be invoked from the AI as if it had the [Self](ObjectCategory#TinyLife_Objects_ObjectCategory_Self 'TinyLife.Objects.ObjectCategory.Self') category instead.
  
<a name='TinyLife_Actions_ActionType_TypeSettings_TypeSettings(string_TinyLife_Objects_ObjectCategory_System_Type)_constructedType'></a>
`constructedType` [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')  
The type that is constructed in [Construct(ActionInfo, Nullable&lt;ActionVariety&gt;)](ActionType#TinyLife_Actions_ActionType_Construct(TinyLife_Actions_ActionInfo_System_Nullable_TinyLife_Actions_ActionVariety_) 'TinyLife.Actions.ActionType.Construct(TinyLife.Actions.ActionInfo, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;)') to create a new action instance. If additional arguments are required, use [ConstructorArguments](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_ConstructorArguments 'TinyLife.Actions.ActionType.TypeSettings.ConstructorArguments')
  
  
### Fields
<a name='TinyLife_Actions_ActionType_TypeSettings_Ai'></a>
## ActionType.TypeSettings.Ai Field
A set of settings for [PersonAi](PersonAi 'TinyLife.Objects.PersonAi') invocation of this action.  
This value defaults to default.  
```csharp
public AiSettings Ai;
```
#### Field Value
[AiSettings](ActionType_AiSettings 'TinyLife.Actions.ActionType.AiSettings')
  
<a name='TinyLife_Actions_ActionType_TypeSettings_CanExecute'></a>
## ActionType.TypeSettings.CanExecute Field
A delegate that returns a [CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult') based on whether the given situation allows this action to be executed.  
This value is initialized always return [Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid').  
To query this delegate effectively, use [CanExecute(ActionInfo, bool)](ActionType#TinyLife_Actions_ActionType_CanExecute(TinyLife_Actions_ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecute(TinyLife.Actions.ActionInfo, bool)'), which also validates the [RequiredSkill](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_RequiredSkill 'TinyLife.Actions.ActionType.TypeSettings.RequiredSkill'), the [RequiredPersonality](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_RequiredPersonality 'TinyLife.Actions.ActionType.TypeSettings.RequiredPersonality') and the [RequiredEmotion](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_RequiredEmotion 'TinyLife.Actions.ActionType.TypeSettings.RequiredEmotion').  
```csharp
public CanExecuteDelegate CanExecute;
```
#### Field Value
[CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)')
  
<a name='TinyLife_Actions_ActionType_TypeSettings_ConstructedType'></a>
## ActionType.TypeSettings.ConstructedType Field
The type that is constructed in [Construct(ActionInfo, Nullable&lt;ActionVariety&gt;)](ActionType#TinyLife_Actions_ActionType_Construct(TinyLife_Actions_ActionInfo_System_Nullable_TinyLife_Actions_ActionVariety_) 'TinyLife.Actions.ActionType.Construct(TinyLife.Actions.ActionInfo, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;)') to create a new action instance.  
If additional arguments are required, use [ConstructorArguments](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_ConstructorArguments 'TinyLife.Actions.ActionType.TypeSettings.ConstructorArguments').  
```csharp
public Type ConstructedType;
```
#### Field Value
[System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')
  
<a name='TinyLife_Actions_ActionType_TypeSettings_ConstructorArguments'></a>
## ActionType.TypeSettings.ConstructorArguments Field
A function that can, optionally, return a set of [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') instances that should be passed to this action type's [ConstructedType](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_ConstructedType 'TinyLife.Actions.ActionType.TypeSettings.ConstructedType')'s constructor.  
If this function is null, which is its default value, the two arguments it receives (the [ActionType](ActionType 'TinyLife.Actions.ActionType') and an [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')) are passed directly to the constructor.  
```csharp
public Func<ActionType,ActionInfo,IEnumerable<object>> ConstructorArguments;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[ActionType](ActionType 'TinyLife.Actions.ActionType')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')
  
<a name='TinyLife_Actions_ActionType_TypeSettings_Context'></a>
## ActionType.TypeSettings.Context Field
A combined [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory') flag that represents all of the objects that this action can be executed on.  
Setting the context to [Nothing](ObjectCategory#TinyLife_Objects_ObjectCategory_Nothing 'TinyLife.Objects.ObjectCategory.Nothing') and giving the action [AiSettings](ActionType_AiSettings 'TinyLife.Actions.ActionType.AiSettings') causes it to be invoked from the AI as if it had the [Self](ObjectCategory#TinyLife_Objects_ObjectCategory_Self 'TinyLife.Objects.ObjectCategory.Self') category instead.  
```csharp
public ObjectCategory Context;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Actions_ActionType_TypeSettings_GetDisplayName'></a>
## ActionType.TypeSettings.GetDisplayName Field
A function that determines this action's actual display name.  
The function is given the default display name ([GetDisplayName(ActionInfo, bool)](ActionType#TinyLife_Actions_ActionType_GetDisplayName(TinyLife_Actions_ActionInfo_bool) 'TinyLife.Actions.ActionType.GetDisplayName(TinyLife.Actions.ActionInfo, bool)')) and an [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo') for the current situation.  
If this value is null (which it is by default), the default display name will be displayed.  
```csharp
public Func<string,ActionInfo,string> GetDisplayName;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')
  
<a name='TinyLife_Actions_ActionType_TypeSettings_IconName'></a>
## ActionType.TypeSettings.IconName Field
The name of the icon that this action type should display in front of its name.  
To make the icon work, its name needs to be added to the [MLEM.Ui.UiSystem](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.UiSystem 'MLEM.Ui.UiSystem')'s [MLEM.Formatting.TextFormatter](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Formatting.TextFormatter 'MLEM.Formatting.TextFormatter') using [MLEM.Formatting.Codes.ImageCodeExtensions.AddImage(MLEM.Formatting.TextFormatter,System.String,MLEM.Textures.TextureRegion,System.Boolean)](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Formatting.Codes.ImageCodeExtensions.AddImage#MLEM_Formatting_Codes_ImageCodeExtensions_AddImage_MLEM_Formatting_TextFormatter,System_String,MLEM_Textures_TextureRegion,System_Boolean_ 'MLEM.Formatting.Codes.ImageCodeExtensions.AddImage(MLEM.Formatting.TextFormatter,System.String,MLEM.Textures.TextureRegion,System.Boolean)').  
To access an action's icon name, including automatically set icon names, use [GetIconName()](ActionType#TinyLife_Actions_ActionType_GetIconName() 'TinyLife.Actions.ActionType.GetIconName()') instead.  
```csharp
public string IconName;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Actions_ActionType_TypeSettings_IsInappropriateElsewhere'></a>
## ActionType.TypeSettings.IsInappropriateElsewhere Field
If this value is true, this action will not automatically be invoked by [PersonAi](PersonAi 'TinyLife.Objects.PersonAi') on lots that the person does not own.  
Additionally, when the player invokes an action with this value set to true, the lot's owner will come up to them and tell them to stop.  
```csharp
public bool IsInappropriateElsewhere;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Actions_ActionType_TypeSettings_Name'></a>
## ActionType.TypeSettings.Name Field
The name of this action type  
```csharp
public string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Actions_ActionType_TypeSettings_RequiredEmotion'></a>
## ActionType.TypeSettings.RequiredEmotion Field
The [EmotionType](EmotionType 'TinyLife.Emotions.EmotionType') that is required for this action to be available.  
If the [IconName](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_IconName 'TinyLife.Actions.ActionType.TypeSettings.IconName') is not set, the requird emotion's icon will automatically be used.  
```csharp
public EmotionType RequiredEmotion;
```
#### Field Value
[EmotionType](EmotionType 'TinyLife.Emotions.EmotionType')
  
<a name='TinyLife_Actions_ActionType_TypeSettings_RequiredPersonality'></a>
## ActionType.TypeSettings.RequiredPersonality Field
The [PersonalityType](PersonalityType 'TinyLife.PersonalityType') that is required for this action to be available.  
If the [IconName](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_IconName 'TinyLife.Actions.ActionType.TypeSettings.IconName') is not set, the required personality type's icon will automatically be used.  
```csharp
public PersonalityType RequiredPersonality;
```
#### Field Value
[PersonalityType](PersonalityType 'TinyLife.PersonalityType')
  
<a name='TinyLife_Actions_ActionType_TypeSettings_RequiredSkill'></a>
## ActionType.TypeSettings.RequiredSkill Field
The [SkillType](SkillType 'TinyLife.Skills.SkillType') and level of the skill that is required for this action to become available, where otherwise it will be [Hidden](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Hidden 'TinyLife.Actions.ActionType.CanExecuteResult.Hidden').  
When the required skill is leveled up, this action will also be displayed in the list of now-available actions.  
If the [IconName](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_IconName 'TinyLife.Actions.ActionType.TypeSettings.IconName') is not set, the required skill's icon will automatically be used.  
```csharp
public (SkillType Type,int Level) RequiredSkill;
```
#### Field Value
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[SkillType](SkillType 'TinyLife.Skills.SkillType')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')
  
<a name='TinyLife_Actions_ActionType_TypeSettings_Texture'></a>
## ActionType.TypeSettings.Texture Field
The texture region used in the top left action queue display in-game.  
If this value is null, [GetIconObject()](Action#TinyLife_Actions_Action_GetIconObject() 'TinyLife.Actions.Action.GetIconObject()') is used for the icon instead.  
```csharp
public TextureRegion Texture;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_Actions_ActionType_TypeSettings_Varieties'></a>
## ActionType.TypeSettings.Varieties Field
A set of [ActionVariety](ActionVariety 'TinyLife.Actions.ActionVariety') instances that represent different versions of this action.  
If this is set, and a non-null collection is returned, a menu pops up (like when cooking food) that displays all of the varieties as options to the user. If the returned collection is empty, the action is treated the same as if its [CanExecute](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_CanExecute 'TinyLife.Actions.ActionType.TypeSettings.CanExecute') function returned [Hidden](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Hidden 'TinyLife.Actions.ActionType.CanExecuteResult.Hidden').  
When the [PersonAi](PersonAi 'TinyLife.Objects.PersonAi') invokes an action with a variety, it chooses a variety randomly based on its [PassivePriority](ActionVariety#TinyLife_Actions_ActionVariety_PassivePriority 'TinyLife.Actions.ActionVariety.PassivePriority')
```csharp
public Func<ActionInfo,IEnumerable<ActionVariety>> Varieties;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[ActionVariety](ActionVariety 'TinyLife.Actions.ActionVariety')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
### Properties
<a name='TinyLife_Actions_ActionType_TypeSettings_Categories'></a>
## ActionType.TypeSettings.Categories Property
The categories of this action type. The categories are strings at the start of this action type's [Name](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_Name 'TinyLife.Actions.ActionType.TypeSettings.Name') delimited with a slash (/) character.  
This property automatically returns a substring of [Name](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_Name 'TinyLife.Actions.ActionType.TypeSettings.Name'), converted to an array.  
```csharp
public string[] Categories { get; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Actions_ActionType_TypeSettings_NameWithoutCategory'></a>
## ActionType.TypeSettings.NameWithoutCategory Property
The [Name](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_Name 'TinyLife.Actions.ActionType.TypeSettings.Name') of this action type, but without a possible category prefix.  
This property automatically returns a substring of [Name](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_Name 'TinyLife.Actions.ActionType.TypeSettings.Name').  
```csharp
public string NameWithoutCategory { get; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
### Methods
<a name='TinyLife_Actions_ActionType_TypeSettings_GetData_T_(string)'></a>
## ActionType.TypeSettings.GetData&lt;T&gt;(string) Method
Returns a piece of generic data of the given type on this object.  
```csharp
public T GetData<T>(string key);
```
#### Type parameters
<a name='TinyLife_Actions_ActionType_TypeSettings_GetData_T_(string)_T'></a>
`T`  
The type of the data stored
  
#### Parameters
<a name='TinyLife_Actions_ActionType_TypeSettings_GetData_T_(string)_key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The key that the data is stored by
  
#### Returns
[T](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_GetData_T_(string)_T 'TinyLife.Actions.ActionType.TypeSettings.GetData&lt;T&gt;(string).T')  
The data, or default if it doesn't exist

Implements [GetData<T>(string)](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.IGenericDataHolder.GetData--1#MLEM_Misc_IGenericDataHolder_GetData__1_System_String_ 'MLEM.Misc.IGenericDataHolder.GetData``1(System.String)')  
  
<a name='TinyLife_Actions_ActionType_TypeSettings_GetDataKeys()'></a>
## ActionType.TypeSettings.GetDataKeys() Method
Returns all of the generic data that this object stores.  
```csharp
public System.Collections.Generic.IReadOnlyCollection<string> GetDataKeys();
```
#### Returns
[System.Collections.Generic.IReadOnlyCollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection-1 'System.Collections.Generic.IReadOnlyCollection`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection-1 'System.Collections.Generic.IReadOnlyCollection`1')  
The generic data on this object

Implements [GetDataKeys()](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.IGenericDataHolder.GetDataKeys 'MLEM.Misc.IGenericDataHolder.GetDataKeys')  
  
<a name='TinyLife_Actions_ActionType_TypeSettings_SetData(string_object)'></a>
## ActionType.TypeSettings.SetData(string, object) Method
Store a piece of generic data on this object.  
```csharp
public void SetData(string key, object data);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_TypeSettings_SetData(string_object)_key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The key to store the data by
  
<a name='TinyLife_Actions_ActionType_TypeSettings_SetData(string_object)_data'></a>
`data` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
The data to store in the object
  

Implements [SetData(string, object)](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.IGenericDataHolder.SetData#MLEM_Misc_IGenericDataHolder_SetData_System_String,System_Object_ 'MLEM.Misc.IGenericDataHolder.SetData(System.String,System.Object)')  
  
