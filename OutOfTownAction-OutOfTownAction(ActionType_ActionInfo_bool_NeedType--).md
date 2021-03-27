#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[OutOfTownAction](OutOfTownAction 'TinyLife.Actions.OutOfTownAction')
## OutOfTownAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo, bool, TinyLife.NeedType[]) Constructor
Creates a new out-of-town action with the given settings.  
Note that, since some data is not saved to disk, all of the information should be provided by a subclass constructor.  
```csharp
public OutOfTownAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info, bool restoreNeedsEqually, params TinyLife.NeedType[] needsToTakeCareOf);
```
#### Parameters
<a name='TinyLife-Actions-OutOfTownAction-OutOfTownAction(TinyLife-Actions-ActionType_TinyLife-Actions-ActionInfo_bool_TinyLife-NeedType--)-type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The action type  
  
<a name='TinyLife-Actions-OutOfTownAction-OutOfTownAction(TinyLife-Actions-ActionType_TinyLife-Actions-ActionInfo_bool_TinyLife-NeedType--)-info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info  
  
<a name='TinyLife-Actions-OutOfTownAction-OutOfTownAction(TinyLife-Actions-ActionType_TinyLife-Actions-ActionInfo_bool_TinyLife-NeedType--)-restoreNeedsEqually'></a>
`restoreNeedsEqually` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether all needs should be restored equally. If this is true, all specified needs will be restored perpetually instead of just low ones.  
  
<a name='TinyLife-Actions-OutOfTownAction-OutOfTownAction(TinyLife-Actions-ActionType_TinyLife-Actions-ActionInfo_bool_TinyLife-NeedType--)-needsToTakeCareOf'></a>
`needsToTakeCareOf` [NeedType](NeedType 'TinyLife.NeedType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The needs that should automatically be taken care of  
  
