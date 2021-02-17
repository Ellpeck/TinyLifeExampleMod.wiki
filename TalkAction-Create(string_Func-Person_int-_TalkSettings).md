#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[TalkAction](./TalkAction.md 'TinyLife.Actions.TalkAction')
## TalkAction.Create(string, System.Func&lt;TinyLife.Objects.Person,int&gt;, TinyLife.Actions.TalkAction.TalkSettings) Method
A helper method to create a [TalkAction](./TalkAction.md 'TinyLife.Actions.TalkAction'), which is a very simple implementation of a [SocialAction](./SocialAction.md 'TinyLife.Actions.SocialAction')  
```csharp
public static TinyLife.Actions.ActionType.TypeSettings Create(string name, System.Func<TinyLife.Objects.Person,int> priority, TinyLife.Actions.TalkAction.TalkSettings settings);
```
#### Parameters
<a name='TinyLife-Actions-TalkAction-Create(string_System-Func-TinyLife-Objects-Person_int-_TinyLife-Actions-TalkAction-TalkSettings)-name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the action  
  
<a name='TinyLife-Actions-TalkAction-Create(string_System-Func-TinyLife-Objects-Person_int-_TinyLife-Actions-TalkAction-TalkSettings)-priority'></a>
`priority` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](./Person.md 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
The passive priority of this action  
  
<a name='TinyLife-Actions-TalkAction-Create(string_System-Func-TinyLife-Objects-Person_int-_TinyLife-Actions-TalkAction-TalkSettings)-settings'></a>
`settings` [TalkAction.TalkSettings](./TalkAction-TalkSettings.md 'TinyLife.Actions.TalkAction.TalkSettings')  
The additional settings for this action  
  
#### Returns
[ActionType.TypeSettings](./ActionType-TypeSettings.md 'TinyLife.Actions.ActionType.TypeSettings')  
A new TypeSettings instance with the given settings, which initializes a [TalkAction](./TalkAction.md 'TinyLife.Actions.TalkAction') when constructed  
