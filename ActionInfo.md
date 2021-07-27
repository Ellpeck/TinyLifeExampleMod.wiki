#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## ActionInfo Class
An action info is a set of information that is required to execute an action  
```csharp
public class ActionInfo : MLEM.Misc.GenericDataHolder
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; ActionInfo  
### Fields
<a name='TinyLife_Actions_ActionInfo_ActionLocation'></a>
## ActionInfo.ActionLocation Field
The location that this action should be executed in.  
Note that, for manually executed actions, this is always the world position that the mouse was in.  
For automatically executed actions, this is often the [GetActionObject&lt;T&gt;()](ActionInfo#TinyLife_Actions_ActionInfo_GetActionObject_T_() 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()')'s location or an offset based on the [ActionSpot](ActionInfo#TinyLife_Actions_ActionInfo_ActionSpot 'TinyLife.Actions.ActionInfo.ActionSpot').  
```csharp
public readonly Vector2 ActionLocation;
```
#### Field Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
### Properties
<a name='TinyLife_Actions_ActionInfo_ActionSpot'></a>
## ActionInfo.ActionSpot Property
c  
            The [ActionSpot](ActionInfo#TinyLife_Actions_ActionInfo_ActionSpot 'TinyLife.Actions.ActionInfo.ActionSpot') that this action is related to. Can be null, even if the [TinyLife.Actions.ActionInfo.actionObject](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionInfo.actionObject 'TinyLife.Actions.ActionInfo.actionObject') exists.  
            
```csharp
public TinyLife.Objects.ActionSpot ActionSpot { get; set; }
```
#### Property Value
[ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')
  
<a name='TinyLife_Actions_ActionInfo_Map'></a>
## ActionInfo.Map Property
The [Map](ActionInfo#TinyLife_Actions_ActionInfo_Map 'TinyLife.Actions.ActionInfo.Map') that the action is executed on  
```csharp
public TinyLife.World.Map Map { get; }
```
#### Property Value
[Map](Map 'TinyLife.World.Map')
  
<a name='TinyLife_Actions_ActionInfo_Person'></a>
## ActionInfo.Person Property
The [Person](ActionInfo#TinyLife_Actions_ActionInfo_Person 'TinyLife.Actions.ActionInfo.Person') that is currently executing the action  
```csharp
public TinyLife.Objects.Person Person { get; set; }
```
#### Property Value
[Person](Person 'TinyLife.Objects.Person')
  
### Methods
<a name='TinyLife_Actions_ActionInfo_AddAuxiliaryObject(TinyLife_Objects_MapObject_TinyLife_Objects_ActionSpot)'></a>
## ActionInfo.AddAuxiliaryObject(MapObject, ActionSpot) Method
Adds an additional object that, along with the [TinyLife.Actions.ActionInfo.actionObject](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionInfo.actionObject 'TinyLife.Actions.ActionInfo.actionObject'), is involved in this action.  
Adding an auxiliary object causes [GetInvolvedObjects&lt;T&gt;(ObjectCategory, bool)](ActionInfo#TinyLife_Actions_ActionInfo_GetInvolvedObjects_T_(TinyLife_Objects_ObjectCategory_bool) 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory, bool)') to consider it, as well as [ActionUpdate(Action, GameTime, TimeSpan, GameSpeed, bool)](MapObject#TinyLife_Objects_MapObject_ActionUpdate(TinyLife_Actions_Action_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_bool) 'TinyLife.Objects.MapObject.ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)') to be called for it.  
```csharp
public void AddAuxiliaryObject(TinyLife.Objects.MapObject o, TinyLife.Objects.ActionSpot spot=null);
```
#### Parameters
<a name='TinyLife_Actions_ActionInfo_AddAuxiliaryObject(TinyLife_Objects_MapObject_TinyLife_Objects_ActionSpot)_o'></a>
`o` [MapObject](MapObject 'TinyLife.Objects.MapObject')  
The object to add
  
<a name='TinyLife_Actions_ActionInfo_AddAuxiliaryObject(TinyLife_Objects_MapObject_TinyLife_Objects_ActionSpot)_spot'></a>
`spot` [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')  
An optional action spot to store with the object which can be retrieved later using [GetInvolvedActionSpot(Furniture)](ActionInfo#TinyLife_Actions_ActionInfo_GetInvolvedActionSpot(TinyLife_Objects_Furniture) 'TinyLife.Actions.ActionInfo.GetInvolvedActionSpot(TinyLife.Objects.Furniture)')
  
  
<a name='TinyLife_Actions_ActionInfo_FromLocation(TinyLife_Objects_Person_Microsoft_Xna_Framework_Vector2)'></a>
## ActionInfo.FromLocation(Person, Vector2) Method
Returns a new [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo') based on the given location (and no objects)  
```csharp
public static TinyLife.Actions.ActionInfo FromLocation(TinyLife.Objects.Person person, Microsoft.Xna.Framework.Vector2 location);
```
#### Parameters
<a name='TinyLife_Actions_ActionInfo_FromLocation(TinyLife_Objects_Person_Microsoft_Xna_Framework_Vector2)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that this action info should be related to
  
<a name='TinyLife_Actions_ActionInfo_FromLocation(TinyLife_Objects_Person_Microsoft_Xna_Framework_Vector2)_location'></a>
`location` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The location that this action info should have
  
#### Returns
[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
A new action info with the given data
  
<a name='TinyLife_Actions_ActionInfo_FromObjectGeneric(TinyLife_Objects_Person_TinyLife_Objects_MapObject)'></a>
## ActionInfo.FromObjectGeneric(Person, MapObject) Method
Returns a new [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo') basd on the given object, but no object spot  
```csharp
public static TinyLife.Actions.ActionInfo FromObjectGeneric(TinyLife.Objects.Person person, TinyLife.Objects.MapObject obj);
```
#### Parameters
<a name='TinyLife_Actions_ActionInfo_FromObjectGeneric(TinyLife_Objects_Person_TinyLife_Objects_MapObject)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that this action info should be related to
  
<a name='TinyLife_Actions_ActionInfo_FromObjectGeneric(TinyLife_Objects_Person_TinyLife_Objects_MapObject)_obj'></a>
`obj` [MapObject](MapObject 'TinyLife.Objects.MapObject')  
The object that this action info should have
  
#### Returns
[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
A new action info with the given data
  
<a name='TinyLife_Actions_ActionInfo_GetActionObject_T_()'></a>
## ActionInfo.GetActionObject&lt;T&gt;() Method
Returns the object that this action is related to, or null if there is none or the object isn't of the given type.  
If this action is related to a [Wall](Wall 'TinyLife.World.Wall') and [T](ActionInfo#TinyLife_Actions_ActionInfo_GetActionObject_T_()_T 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;().T') is [Wall](Wall 'TinyLife.World.Wall'), the wall is returned. Otherwise, the involved [MapObject](MapObject 'TinyLife.Objects.MapObject') is returned, if it matches [T](ActionInfo#TinyLife_Actions_ActionInfo_GetActionObject_T_()_T 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;().T').  
```csharp
public T GetActionObject<T>();
```
#### Type parameters
<a name='TinyLife_Actions_ActionInfo_GetActionObject_T_()_T'></a>
`T`  
The type that the action object is expected to be of
  
#### Returns
[T](ActionInfo#TinyLife_Actions_ActionInfo_GetActionObject_T_()_T 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;().T')  
The action object, or null if there is none or the type does not match
  
<a name='TinyLife_Actions_ActionInfo_GetInvolvedActionSpot(TinyLife_Objects_Furniture)'></a>
## ActionInfo.GetInvolvedActionSpot(Furniture) Method
Returns the involved action spot for the given involved [Furniture](Furniture 'TinyLife.Objects.Furniture').  
If the furniture passed is the [GetActionObject&lt;T&gt;()](ActionInfo#TinyLife_Actions_ActionInfo_GetActionObject_T_() 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()'), the [ActionSpot](ActionInfo#TinyLife_Actions_ActionInfo_ActionSpot 'TinyLife.Actions.ActionInfo.ActionSpot') will be returned.  
Otherwise, the action spot of the involved furniture stored using [AddAuxiliaryObject(MapObject, ActionSpot)](ActionInfo#TinyLife_Actions_ActionInfo_AddAuxiliaryObject(TinyLife_Objects_MapObject_TinyLife_Objects_ActionSpot) 'TinyLife.Actions.ActionInfo.AddAuxiliaryObject(TinyLife.Objects.MapObject, TinyLife.Objects.ActionSpot)') is returned.  
```csharp
public TinyLife.Objects.ActionSpot GetInvolvedActionSpot(TinyLife.Objects.Furniture involved);
```
#### Parameters
<a name='TinyLife_Actions_ActionInfo_GetInvolvedActionSpot(TinyLife_Objects_Furniture)_involved'></a>
`involved` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The involved object whose action spot to return
  
#### Returns
[ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')  
The involved action spot, or null if there is none
  
<a name='TinyLife_Actions_ActionInfo_GetInvolvedObject_T_(TinyLife_Objects_ObjectCategory_bool)'></a>
## ActionInfo.GetInvolvedObject&lt;T&gt;(ObjectCategory, bool) Method
A helper method that returns the first available entry from [GetInvolvedObjects&lt;T&gt;(ObjectCategory, bool)](ActionInfo#TinyLife_Actions_ActionInfo_GetInvolvedObjects_T_(TinyLife_Objects_ObjectCategory_bool) 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory, bool)') or null if there is none  
```csharp
public T GetInvolvedObject<T>(TinyLife.Objects.ObjectCategory category=null, bool includeIndirectly=true)
    where T : TinyLife.Objects.MapObject;
```
#### Type parameters
<a name='TinyLife_Actions_ActionInfo_GetInvolvedObject_T_(TinyLife_Objects_ObjectCategory_bool)_T'></a>
`T`  
The type that the objects returned should have
  
#### Parameters
<a name='TinyLife_Actions_ActionInfo_GetInvolvedObject_T_(TinyLife_Objects_ObjectCategory_bool)_category'></a>
`category` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The category that the objects should have. Defaults to Nothing, meaning all categories are considered.
  
<a name='TinyLife_Actions_ActionInfo_GetInvolvedObject_T_(TinyLife_Objects_ObjectCategory_bool)_includeIndirectly'></a>
`includeIndirectly` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether indirectly involved objects, like the [ParentFurniture](Furniture#TinyLife_Objects_Furniture_ParentFurniture 'TinyLife.Objects.Furniture.ParentFurniture') and [GetChildren&lt;T&gt;()](Furniture#TinyLife_Objects_Furniture_GetChildren_T_() 'TinyLife.Objects.Furniture.GetChildren&lt;T&gt;()') of furniture should be included
  
#### Returns
[T](ActionInfo#TinyLife_Actions_ActionInfo_GetInvolvedObject_T_(TinyLife_Objects_ObjectCategory_bool)_T 'TinyLife.Actions.ActionInfo.GetInvolvedObject&lt;T&gt;(TinyLife.Objects.ObjectCategory, bool).T')  
The first object that matches the criteria described in [GetInvolvedObjects&lt;T&gt;(ObjectCategory, bool)](ActionInfo#TinyLife_Actions_ActionInfo_GetInvolvedObjects_T_(TinyLife_Objects_ObjectCategory_bool) 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory, bool)')
  
<a name='TinyLife_Actions_ActionInfo_GetInvolvedObjects_T_(TinyLife_Objects_ObjectCategory_bool)'></a>
## ActionInfo.GetInvolvedObjects&lt;T&gt;(ObjectCategory, bool) Method
Returns a set of objects of the given type [T](ActionInfo#TinyLife_Actions_ActionInfo_GetInvolvedObjects_T_(TinyLife_Objects_ObjectCategory_bool)_T 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory, bool).T') that match the given [category](ActionInfo#TinyLife_Actions_ActionInfo_GetInvolvedObjects_T_(TinyLife_Objects_ObjectCategory_bool)_category 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory, bool).category').  
The objects considered are the [TinyLife.Actions.ActionInfo.actionObject](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionInfo.actionObject 'TinyLife.Actions.ActionInfo.actionObject'), its [ParentFurniture](Furniture#TinyLife_Objects_Furniture_ParentFurniture 'TinyLife.Objects.Furniture.ParentFurniture'), its [GetChildren&lt;T&gt;()](Furniture#TinyLife_Objects_Furniture_GetChildren_T_() 'TinyLife.Objects.Furniture.GetChildren&lt;T&gt;()'), the [Person](ActionInfo#TinyLife_Actions_ActionInfo_Person 'TinyLife.Actions.ActionInfo.Person')'s [GetHeldObject&lt;T&gt;()](Person#TinyLife_Objects_Person_GetHeldObject_T_() 'TinyLife.Objects.Person.GetHeldObject&lt;T&gt;()') and the auxiliary objects added using [AddAuxiliaryObject(MapObject, ActionSpot)](ActionInfo#TinyLife_Actions_ActionInfo_AddAuxiliaryObject(TinyLife_Objects_MapObject_TinyLife_Objects_ActionSpot) 'TinyLife.Actions.ActionInfo.AddAuxiliaryObject(TinyLife.Objects.MapObject, TinyLife.Objects.ActionSpot)').  
```csharp
public System.Collections.Generic.IEnumerable<T> GetInvolvedObjects<T>(TinyLife.Objects.ObjectCategory category=null, bool includeIndirectly=true);
```
#### Type parameters
<a name='TinyLife_Actions_ActionInfo_GetInvolvedObjects_T_(TinyLife_Objects_ObjectCategory_bool)_T'></a>
`T`  
The type that the objects returned should have
  
#### Parameters
<a name='TinyLife_Actions_ActionInfo_GetInvolvedObjects_T_(TinyLife_Objects_ObjectCategory_bool)_category'></a>
`category` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The category that the objects should have. Defaults to Nothing, meaning all categories are considered.
  
<a name='TinyLife_Actions_ActionInfo_GetInvolvedObjects_T_(TinyLife_Objects_ObjectCategory_bool)_includeIndirectly'></a>
`includeIndirectly` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether indirectly involved objects, like the [ParentFurniture](Furniture#TinyLife_Objects_Furniture_ParentFurniture 'TinyLife.Objects.Furniture.ParentFurniture') and [GetChildren&lt;T&gt;()](Furniture#TinyLife_Objects_Furniture_GetChildren_T_() 'TinyLife.Objects.Furniture.GetChildren&lt;T&gt;()') of furniture should be included
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](ActionInfo#TinyLife_Actions_ActionInfo_GetInvolvedObjects_T_(TinyLife_Objects_ObjectCategory_bool)_T 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory, bool).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of objects that match the above criteria
  
<a name='TinyLife_Actions_ActionInfo_OccupyFreeActionSpot(TinyLife_Objects_ObjectCategory_bool_System_Nullable_MLEM_Misc_Direction2_)'></a>
## ActionInfo.OccupyFreeActionSpot(ObjectCategory, bool, Nullable&lt;Direction2&gt;) Method
This is a shorthand method for [OccupyFreeActionSpot(Furniture, ObjectCategory, bool, Nullable&lt;Direction2&gt;)](Person#TinyLife_Objects_Person_OccupyFreeActionSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectCategory_bool_System_Nullable_MLEM_Misc_Direction2_) 'TinyLife.Objects.Person.OccupyFreeActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectCategory, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)').  
Note that this method needs to be called every update frame for the person to keep occupying the action spot.  
```csharp
public bool OccupyFreeActionSpot(TinyLife.Objects.ObjectCategory context=null, bool enter=false, System.Nullable<MLEM.Misc.Direction2> rotation=null);
```
#### Parameters
<a name='TinyLife_Actions_ActionInfo_OccupyFreeActionSpot(TinyLife_Objects_ObjectCategory_bool_System_Nullable_MLEM_Misc_Direction2_)_context'></a>
`context` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The category that the action spot should have
  
<a name='TinyLife_Actions_ActionInfo_OccupyFreeActionSpot(TinyLife_Objects_ObjectCategory_bool_System_Nullable_MLEM_Misc_Direction2_)_enter'></a>
`enter` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the action spot should be entered
  
<a name='TinyLife_Actions_ActionInfo_OccupyFreeActionSpot(TinyLife_Objects_ObjectCategory_bool_System_Nullable_MLEM_Misc_Direction2_)_rotation'></a>
`rotation` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The rotation that the person should have, or the action spot's rotation by default
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not we were able to occupy a free action spot
  
<a name='TinyLife_Actions_ActionInfo_ToFreeActionSpot(TinyLife_Objects_ObjectCategory)'></a>
## ActionInfo.ToFreeActionSpot(ObjectCategory) Method
Returns the first free action spot that matches the given [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory') flag for this action's [GetActionObject&lt;T&gt;()](ActionInfo#TinyLife_Actions_ActionInfo_GetActionObject_T_() 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()').  
If this action has no action object and [context](ActionInfo#TinyLife_Actions_ActionInfo_ToFreeActionSpot(TinyLife_Objects_ObjectCategory)_context 'TinyLife.Actions.ActionInfo.ToFreeActionSpot(TinyLife.Objects.ObjectCategory).context') contains [Ground](ObjectCategory#TinyLife_Objects_ObjectCategory_Ground 'TinyLife.Objects.ObjectCategory.Ground'), ```csharp
this```
 is returned.  
```csharp
public TinyLife.Actions.ActionInfo ToFreeActionSpot(TinyLife.Objects.ObjectCategory context=null);
```
#### Parameters
<a name='TinyLife_Actions_ActionInfo_ToFreeActionSpot(TinyLife_Objects_ObjectCategory)_context'></a>
`context` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The category that the action spot should have
  
#### Returns
[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The corresponding action info, or null if there is none
  
<a name='TinyLife_Actions_ActionInfo_Validate(TinyLife_Objects_Person)'></a>
## ActionInfo.Validate(Person) Method
Validates this action info.  
This method should only be called when this action info is read from disk.  
```csharp
public void Validate(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Actions_ActionInfo_Validate(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that this action info belongs to
  
  
