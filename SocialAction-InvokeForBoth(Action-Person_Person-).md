#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[SocialAction](./SocialAction.md 'TinyLife.Actions.SocialAction')
## SocialAction.InvokeForBoth(System.Action&lt;TinyLife.Objects.Person,TinyLife.Objects.Person&gt;) Method
Invokes the given action for both the [Person](./Person.md 'TinyLife.Objects.Person') and the [Partner](./SocialAction-Partner.md 'TinyLife.Actions.SocialAction.Partner'), passing both of them in the following way:  
```csharp

action(Person, Partner);
action(Partner, Person);

```  
```csharp
public void InvokeForBoth(System.Action<TinyLife.Objects.Person,TinyLife.Objects.Person> action);
```
#### Parameters
<a name='TinyLife-Actions-SocialAction-InvokeForBoth(System-Action-TinyLife-Objects-Person_TinyLife-Objects-Person-)-action'></a>
`action` [System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[Person](./Person.md 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[Person](./Person.md 'TinyLife.Objects.Person')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')  
The action to invoke for both people of this conversation  
  
