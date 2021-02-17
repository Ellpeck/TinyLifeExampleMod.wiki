#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.FindAllFreePeople(TinyLife.Actions.ActionType, TinyLife.Objects.Person, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, int) Method
A helper method to find a set of all [Person](./Action-Person.md 'TinyLife.Actions.Action.Person') instances that are currently valid for interaction with the passed [Person](./Action-Person.md 'TinyLife.Actions.Action.Person')  
```csharp
public static System.Collections.Generic.IEnumerable<TinyLife.Objects.Person> FindAllFreePeople(TinyLife.Actions.ActionType type, TinyLife.Objects.Person person, System.Nullable<Microsoft.Xna.Framework.Vector2> position=null, int radius=32);
```
#### Parameters
<a name='TinyLife-Actions-Action-FindAllFreePeople(TinyLife-Actions-ActionType_TinyLife-Objects-Person_System-Nullable-Microsoft-Xna-Framework-Vector2-_int)-type'></a>
`type` [ActionType](./ActionType.md 'TinyLife.Actions.ActionType')  
The type of action we want to start  
  
<a name='TinyLife-Actions-Action-FindAllFreePeople(TinyLife-Actions-ActionType_TinyLife-Objects-Person_System-Nullable-Microsoft-Xna-Framework-Vector2-_int)-person'></a>
`person` [Person](./Person.md 'TinyLife.Objects.Person')  
The person that wants to start the aciton  
  
<a name='TinyLife-Actions-Action-FindAllFreePeople(TinyLife-Actions-ActionType_TinyLife-Objects-Person_System-Nullable-Microsoft-Xna-Framework-Vector2-_int)-position'></a>
`position` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The position that we should find people around, or null to use the passed person's position  
  
<a name='TinyLife-Actions-Action-FindAllFreePeople(TinyLife-Actions-ActionType_TinyLife-Objects-Person_System-Nullable-Microsoft-Xna-Framework-Vector2-_int)-radius'></a>
`radius` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The radius that should be searched for people in, or 32 by default  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Person](./Person.md 'TinyLife.Objects.Person')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of valid interaction partners  
