#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.GetPlaceDirection(TinyLife.Objects.FurnitureType) Method
Returns a [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') that represents the facing that the given [FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType') should be placed with.  
The direction is determined by the [Person](./Action-Person.md 'TinyLife.Actions.Action.Person')'s current rotation.  
```csharp
protected MLEM.Misc.Direction2 GetPlaceDirection(TinyLife.Objects.FurnitureType item=null);
```
#### Parameters
<a name='TinyLife-Actions-Action-GetPlaceDirection(TinyLife-Objects-FurnitureType)-item'></a>
`item` [FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')  
The item to place  
  
#### Returns
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The facing the item should be placed with  
