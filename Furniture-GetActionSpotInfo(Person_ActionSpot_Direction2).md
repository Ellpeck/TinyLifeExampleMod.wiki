#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Furniture](./Furniture.md 'TinyLife.Objects.Furniture')
## Furniture.GetActionSpotInfo(TinyLife.Objects.Person, TinyLife.Objects.ActionSpot, MLEM.Misc.Direction2) Method
Returns a [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo') that corresponds to the given [ActionSpot](./ActionSpot.md 'TinyLife.Objects.ActionSpot') and rotation  
```csharp
public TinyLife.Actions.ActionInfo GetActionSpotInfo(TinyLife.Objects.Person person, TinyLife.Objects.ActionSpot spot, MLEM.Misc.Direction2 direction);
```
#### Parameters
<a name='TinyLife-Objects-Furniture-GetActionSpotInfo(TinyLife-Objects-Person_TinyLife-Objects-ActionSpot_MLEM-Misc-Direction2)-person'></a>
`person` [Person](./Person.md 'TinyLife.Objects.Person')  
The person to query free action spots for  
  
<a name='TinyLife-Objects-Furniture-GetActionSpotInfo(TinyLife-Objects-Person_TinyLife-Objects-ActionSpot_MLEM-Misc-Direction2)-spot'></a>
`spot` [ActionSpot](./ActionSpot.md 'TinyLife.Objects.ActionSpot')  
The action spot to return an info for  
  
<a name='TinyLife-Objects-Furniture-GetActionSpotInfo(TinyLife-Objects-Person_TinyLife-Objects-ActionSpot_MLEM-Misc-Direction2)-direction'></a>
`direction` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The direction to return an info for  
  
#### Returns
[ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')  
A new action info with the given settings  
