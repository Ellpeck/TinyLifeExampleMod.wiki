#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')
## ActionInfo.OccupyFreeActionSpot(TinyLife.Objects.ObjectCategory, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;) Method
This is a shorthand method for [GetFreeActionSpot(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)](./Furniture-GetFreeActionSpot(Person_ObjectCategory).md 'TinyLife.Objects.Furniture.GetFreeActionSpot(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)') and [OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)](./Person-OccupyActionSpot(Furniture_ActionSpot_bool_Nullable-Direction2-).md 'TinyLife.Objects.Person.OccupyActionSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ActionSpot, bool, System.Nullable&lt;MLEM.Misc.Direction2&gt;)').  
Note that this method needs to be called every update frame for the person to keep occupying the action spot.  
```csharp
public bool OccupyFreeActionSpot(TinyLife.Objects.ObjectCategory context=TinyLife.Objects.ObjectCategory.Nothing, bool enter=false, System.Nullable<MLEM.Misc.Direction2> rotation=null);
```
#### Parameters
<a name='TinyLife-Actions-ActionInfo-OccupyFreeActionSpot(TinyLife-Objects-ObjectCategory_bool_System-Nullable-MLEM-Misc-Direction2-)-context'></a>
`context` [ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory')  
The category that the action spot should have  
  
<a name='TinyLife-Actions-ActionInfo-OccupyFreeActionSpot(TinyLife-Objects-ObjectCategory_bool_System-Nullable-MLEM-Misc-Direction2-)-enter'></a>
`enter` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the action spot should be entered  
  
<a name='TinyLife-Actions-ActionInfo-OccupyFreeActionSpot(TinyLife-Objects-ObjectCategory_bool_System-Nullable-MLEM-Misc-Direction2-)-rotation'></a>
`rotation` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The rotation that the person should have, or the action spot's rotation by default  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not we were able to occupy a free action spot  
