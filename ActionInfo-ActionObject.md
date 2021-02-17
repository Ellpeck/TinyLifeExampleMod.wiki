#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')
## ActionInfo.ActionObject Field
The [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid') of the object that this action is related to. Can be [System.Guid.Empty](https://docs.microsoft.com/en-us/dotnet/api/System.Guid.Empty 'System.Guid.Empty'), which indicates that there is no action object.  
To retrieve the actual object, use [GetActionObject&lt;T&gt;()](./ActionInfo-GetActionObject-T-().md 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()').  
```csharp
public readonly Guid ActionObject;
```
#### Field Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
