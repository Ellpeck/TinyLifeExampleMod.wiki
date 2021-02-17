#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.IsCloseForTalking(Microsoft.Xna.Framework.Vector2) Method
Returns true if [pos](#TinyLife-Objects-Person-IsCloseForTalking(Microsoft-Xna-Framework-Vector2)-pos 'TinyLife.Objects.Person.IsCloseForTalking(Microsoft.Xna.Framework.Vector2).pos') is considered close enough for talking.  
For a person to be close enough for talking, they have to be at least 0.25 and at most 2.5 tiles away.  
```csharp
public bool IsCloseForTalking(Microsoft.Xna.Framework.Vector2 pos);
```
#### Parameters
<a name='TinyLife-Objects-Person-IsCloseForTalking(Microsoft-Xna-Framework-Vector2)-pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position of the person to query closeness for  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the person is close enough to talk to  
