#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.PutDownOrGoTo(TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType[]) Method
A helper method used by [TinyLife.Actions.PrepareFoodAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.PrepareFoodAction 'TinyLife.Actions.PrepareFoodAction') and [TinyLife.Actions.CookFoodAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.CookFoodAction 'TinyLife.Actions.CookFoodAction') that causes the [Person](./Action-Person.md 'TinyLife.Actions.Action.Person') to walk to a valid surface with the action item on it, plcae the action item down on a valid surface or move the action object from its current location to a valid surface.  
The validity of the surface is determined by [parentToPutOn](#TinyLife-Actions-Action-PutDownOrGoTo(TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType--)-parentToPutOn 'TinyLife.Actions.Action.PutDownOrGoTo(TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType[]).parentToPutOn'), and the item to find is any of [items](#TinyLife-Actions-Action-PutDownOrGoTo(TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType--)-items 'TinyLife.Actions.Action.PutDownOrGoTo(TinyLife.Objects.ObjectCategory, TinyLife.Objects.FurnitureType[]).items').  
```csharp
protected System.Collections.Generic.IEnumerable<TinyLife.Actions.Action> PutDownOrGoTo(TinyLife.Objects.ObjectCategory parentToPutOn, params TinyLife.Objects.FurnitureType[] items);
```
#### Parameters
<a name='TinyLife-Actions-Action-PutDownOrGoTo(TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType--)-parentToPutOn'></a>
`parentToPutOn` [ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory')  
An object category that the object's surface should have  
  
<a name='TinyLife-Actions-Action-PutDownOrGoTo(TinyLife-Objects-ObjectCategory_TinyLife-Objects-FurnitureType--)-items'></a>
`items` [FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The items that should be found on the surface  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Action](./Action.md 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of actions that cause the person to set the action object up correctly  
