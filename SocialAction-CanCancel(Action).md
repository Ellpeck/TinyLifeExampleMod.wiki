#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[SocialAction](SocialAction 'TinyLife.Actions.SocialAction')
## SocialAction.CanCancel(TinyLife.Actions.Action) Method
Returns whether or not this action can be canceled by the given outside source.  
Note that the outside source can be null, and if it is, it means that the player canceled the action manually.  
By default, actions can only be canceled if the [cancelSource](#TinyLife-Actions-SocialAction-CanCancel(TinyLife-Actions-Action)-cancelSource 'TinyLife.Actions.SocialAction.CanCancel(TinyLife.Actions.Action).cancelSource') is null.  
```csharp
public override bool CanCancel(TinyLife.Actions.Action cancelSource);
```
#### Parameters
<a name='TinyLife-Actions-SocialAction-CanCancel(TinyLife-Actions-Action)-cancelSource'></a>
`cancelSource` [Action](Action 'TinyLife.Actions.Action')  
The source of the cancelation, or null if the player canceled it  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the action can be canceled  
