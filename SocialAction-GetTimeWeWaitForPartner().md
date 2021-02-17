#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[SocialAction](./SocialAction.md 'TinyLife.Actions.SocialAction')
## SocialAction.GetTimeWeWaitForPartner() Method
Returns the amount of time that the [Person](./Person.md 'TinyLife.Objects.Person') should wait for their [Partner](./SocialAction-Partner.md 'TinyLife.Actions.SocialAction.Partner') for before the interaction is canceled.  
By default, this method returns 30 minutes if the [Partner](./SocialAction-Partner.md 'TinyLife.Actions.SocialAction.Partner')[IsCloseForTalking(Microsoft.Xna.Framework.Vector2)](./Person-IsCloseForTalking(Vector2).md 'TinyLife.Objects.Person.IsCloseForTalking(Microsoft.Xna.Framework.Vector2)'), and 15 minutes otherwise.  
```csharp
protected virtual System.TimeSpan GetTimeWeWaitForPartner();
```
#### Returns
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of in-game time that this person should wait for their partner  
