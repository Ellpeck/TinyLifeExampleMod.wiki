#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## ActionVariety Struct
An action variety is a modification to a [ActionType](ActionType 'TinyLife.Actions.ActionType') that represents a slightly changed version of the generic action type.  
Action varieties are used, for example, by [TinyLife.Actions.ActionType.PrepareFood](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.PrepareFood 'TinyLife.Actions.ActionType.PrepareFood') to determine the kind of food that should be prepared.  
```csharp
public struct ActionVariety :
MLEM.Misc.IGenericDataHolder
```

Implements [MLEM.Misc.IGenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.IGenericDataHolder 'MLEM.Misc.IGenericDataHolder')  
### Constructors
<a name='TinyLife_Actions_ActionVariety_ActionVariety(string)'></a>
## ActionVariety.ActionVariety(string) Constructor
Creates a new action variety with the given name  
```csharp
public ActionVariety(string name);
```
#### Parameters
<a name='TinyLife_Actions_ActionVariety_ActionVariety(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of this action variety
  
  
### Fields
<a name='TinyLife_Actions_ActionVariety_CanExecute'></a>
## ActionVariety.CanExecute Field
A function that returns whether or not this action variety can currently be chosen.  
This is an extension of [CanExecute](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_CanExecute 'TinyLife.Actions.ActionType.TypeSettings.CanExecute').  
To query this delegate effectively, use [CanBeExecuted(ActionInfo, bool)](ActionVariety#TinyLife_Actions_ActionVariety_CanBeExecuted(TinyLife_Actions_ActionInfo_bool) 'TinyLife.Actions.ActionVariety.CanBeExecuted(TinyLife.Actions.ActionInfo, bool)').  
```csharp
public CanExecuteDelegate CanExecute;
```
#### Field Value
[CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)')
  
<a name='TinyLife_Actions_ActionVariety_CustomLayout'></a>
## ActionVariety.CustomLayout Field
An action that is invoked when this action variety is added to a play mode ui.  
If this action is set, the [MLEM.Ui.Elements.Button](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Button 'MLEM.Ui.Elements.Button') that is passed can be modified to look different based on this variety.  
Predefined custom layouts such as [ImageLayout(float, DrawCallback, Padding)](ActionVariety#TinyLife_Actions_ActionVariety_ImageLayout(float_MLEM_Ui_Elements_Element_DrawCallback_MLEM_Misc_Padding) 'TinyLife.Actions.ActionVariety.ImageLayout(float, MLEM.Ui.Elements.Element.DrawCallback, MLEM.Misc.Padding)') can be found statically in this class.  
```csharp
public Action<Button> CustomLayout;
```
#### Field Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[MLEM.Ui.Elements.Button](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Button 'MLEM.Ui.Elements.Button')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
<a name='TinyLife_Actions_ActionVariety_Description'></a>
## ActionVariety.Description Field
A function that is called to describe this action variety in more detail.  
This is used in the menu that pops up when the underlying [ActionType](ActionType 'TinyLife.Actions.ActionType') is picked.  
```csharp
public Func<string> Description;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')
  
<a name='TinyLife_Actions_ActionVariety_DisplayName'></a>
## ActionVariety.DisplayName Field
A function that is called to describe this action variety.  
This is used in the menu that pops up when the underlying [ActionType](ActionType 'TinyLife.Actions.ActionType') is picked.  
```csharp
public Func<string> DisplayName;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')
  
<a name='TinyLife_Actions_ActionVariety_Name'></a>
## ActionVariety.Name Field
The name of this action variety  
```csharp
public string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Actions_ActionVariety_PassivePriority'></a>
## ActionVariety.PassivePriority Field
A function that returns the passive priority of this action variety.  
This is an extension of [PassivePriority](ActionType_AiSettings#TinyLife_Actions_ActionType_AiSettings_PassivePriority 'TinyLife.Actions.ActionType.AiSettings.PassivePriority')
```csharp
public Func<Person,int> PassivePriority;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
### Methods
<a name='TinyLife_Actions_ActionVariety_CanBeExecuted(TinyLife_Actions_ActionInfo_bool)'></a>
## ActionVariety.CanBeExecuted(ActionInfo, bool) Method
Returns whether this action variety can be executed using the provided [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo').  
This returns the result of [CanExecute](ActionVariety#TinyLife_Actions_ActionVariety_CanExecute 'TinyLife.Actions.ActionVariety.CanExecute'), or [Valid](ActionType_CanExecuteResult#TinyLife_Actions_ActionType_CanExecuteResult_Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if it is null.  
```csharp
public TinyLife.Actions.ActionType.CanExecuteResult CanBeExecuted(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionVariety_CanBeExecuted(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionVariety_CanBeExecuted(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the action is automatic
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
Whether this variety can currently be executed
  
<a name='TinyLife_Actions_ActionVariety_GetData_T_(string)'></a>
## ActionVariety.GetData&lt;T&gt;(string) Method
Returns a piece of generic data of the given type on this object.  
```csharp
public T GetData<T>(string key);
```
#### Type parameters
<a name='TinyLife_Actions_ActionVariety_GetData_T_(string)_T'></a>
`T`  
The type of the data stored
  
#### Parameters
<a name='TinyLife_Actions_ActionVariety_GetData_T_(string)_key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The key that the data is stored by
  
#### Returns
[T](ActionVariety#TinyLife_Actions_ActionVariety_GetData_T_(string)_T 'TinyLife.Actions.ActionVariety.GetData&lt;T&gt;(string).T')  
The data, or default if it doesn't exist

Implements [GetData<T>(string)](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.IGenericDataHolder.GetData--1#MLEM_Misc_IGenericDataHolder_GetData__1_System_String_ 'MLEM.Misc.IGenericDataHolder.GetData``1(System.String)')  
  
<a name='TinyLife_Actions_ActionVariety_GetDataKeys()'></a>
## ActionVariety.GetDataKeys() Method
Returns all of the generic data that this object stores.  
```csharp
public System.Collections.Generic.IReadOnlyCollection<string> GetDataKeys();
```
#### Returns
[System.Collections.Generic.IReadOnlyCollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection-1 'System.Collections.Generic.IReadOnlyCollection`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection-1 'System.Collections.Generic.IReadOnlyCollection`1')  
The generic data on this object

Implements [GetDataKeys()](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.IGenericDataHolder.GetDataKeys 'MLEM.Misc.IGenericDataHolder.GetDataKeys')  
  
<a name='TinyLife_Actions_ActionVariety_GetDisplayName()'></a>
## ActionVariety.GetDisplayName() Method
Returns the display name of this action varietiy, which is either the value returned by [DisplayName](ActionVariety#TinyLife_Actions_ActionVariety_DisplayName 'TinyLife.Actions.ActionVariety.DisplayName') or a default localized display name  
```csharp
public string GetDisplayName();
```
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
This action variety's display name
  
<a name='TinyLife_Actions_ActionVariety_GetPassivePriority(TinyLife_Objects_Person)'></a>
## ActionVariety.GetPassivePriority(Person) Method
Returns the passive priority of this action variety, which is based on [PassivePriority](ActionVariety#TinyLife_Actions_ActionVariety_PassivePriority 'TinyLife.Actions.ActionVariety.PassivePriority')
```csharp
public int GetPassivePriority(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Actions_ActionVariety_GetPassivePriority(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person for whom to return the passive priority
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The passive priority of this action variety
  
<a name='TinyLife_Actions_ActionVariety_ImageLayout(float_MLEM_Ui_Elements_Element_DrawCallback_MLEM_Misc_Padding)'></a>
## ActionVariety.ImageLayout(float, DrawCallback, Padding) Method
A helper method intended to be used with [CustomLayout](ActionVariety#TinyLife_Actions_ActionVariety_CustomLayout 'TinyLife.Actions.ActionVariety.CustomLayout') that creates a layout with large, rectangular variety buttons that can draw something on themselves.  
This layout is used by actions like [TinyLife.Actions.ActionType.GetIngredientsSingle](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.GetIngredientsSingle 'TinyLife.Actions.ActionType.GetIngredientsSingle') and [TinyLife.Actions.ActionType.ChangeOutfit](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.ChangeOutfit 'TinyLife.Actions.ActionType.ChangeOutfit').  
```csharp
public static System.Action<MLEM.Ui.Elements.Button> ImageLayout(float height, MLEM.Ui.Elements.Element.DrawCallback draw, MLEM.Misc.Padding padding=default(MLEM.Misc.Padding));
```
#### Parameters
<a name='TinyLife_Actions_ActionVariety_ImageLayout(float_MLEM_Ui_Elements_Element_DrawCallback_MLEM_Misc_Padding)_height'></a>
`height` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The height that each button should have
  
<a name='TinyLife_Actions_ActionVariety_ImageLayout(float_MLEM_Ui_Elements_Element_DrawCallback_MLEM_Misc_Padding)_draw'></a>
`draw` [MLEM.Ui.Elements.Element.DrawCallback](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Element.DrawCallback 'MLEM.Ui.Elements.Element.DrawCallback')  
A [MLEM.Ui.Elements.Element.DrawCallback](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Element.DrawCallback 'MLEM.Ui.Elements.Element.DrawCallback') that can be used to draw onto the button
  
<a name='TinyLife_Actions_ActionVariety_ImageLayout(float_MLEM_Ui_Elements_Element_DrawCallback_MLEM_Misc_Padding)_padding'></a>
`padding` [MLEM.Misc.Padding](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Padding 'MLEM.Misc.Padding')  
The padding that the group that the image is displayed on should have, defaults to no padding
  
#### Returns
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[MLEM.Ui.Elements.Button](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Button 'MLEM.Ui.Elements.Button')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')  
An action that can be fed into [CustomLayout](ActionVariety#TinyLife_Actions_ActionVariety_CustomLayout 'TinyLife.Actions.ActionVariety.CustomLayout')
  
<a name='TinyLife_Actions_ActionVariety_SetData(string_object)'></a>
## ActionVariety.SetData(string, object) Method
Store a piece of generic data on this object.  
```csharp
public void SetData(string key, object data);
```
#### Parameters
<a name='TinyLife_Actions_ActionVariety_SetData(string_object)_key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The key to store the data by
  
<a name='TinyLife_Actions_ActionVariety_SetData(string_object)_data'></a>
`data` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
The data to store in the object
  

Implements [SetData(string, object)](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.IGenericDataHolder.SetData#MLEM_Misc_IGenericDataHolder_SetData_System_String,System_Object_ 'MLEM.Misc.IGenericDataHolder.SetData(System.String,System.Object)')  
  
