#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[ActionType](ActionType 'TinyLife.Actions.ActionType')
## ActionType.Construct(TinyLife.Actions.ActionInfo, System.Nullable&lt;TinyLife.Actions.ActionVariety&gt;) Method
Creates a new [Action](Action 'TinyLife.Actions.Action') instance of this [ActionType](ActionType 'TinyLife.Actions.ActionType').  
```csharp
public TinyLife.Actions.Action Construct(TinyLife.Actions.ActionInfo info, System.Nullable<TinyLife.Actions.ActionVariety> variety=null);
```
#### Parameters
<a name='TinyLife-Actions-ActionType-Construct(TinyLife-Actions-ActionInfo_System-Nullable-TinyLife-Actions-ActionVariety-)-info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The info that this action should be constructed with  
  
<a name='TinyLife-Actions-ActionType-Construct(TinyLife-Actions-ActionInfo_System-Nullable-TinyLife-Actions-ActionVariety-)-variety'></a>
`variety` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[ActionVariety](ActionVariety 'TinyLife.Actions.ActionVariety')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The variety, or null if this action has no varieties  
  
#### Returns
[Action](Action 'TinyLife.Actions.Action')  
A new action instance with the given information  
