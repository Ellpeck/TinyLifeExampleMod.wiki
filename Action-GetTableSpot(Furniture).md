#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[Action](Action 'TinyLife.Actions.Action')
## Action.GetTableSpot(TinyLife.Objects.Furniture) Method
A helper method that returns the [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot') on the table or desk that the given chair is connected to.  
This is the object spot that should be used for interaction if a person sits on the given chair.  
```csharp
protected static TinyLife.Objects.ObjectSpot GetTableSpot(TinyLife.Objects.Furniture chair);
```
#### Parameters
<a name='TinyLife-Actions-Action-GetTableSpot(TinyLife-Objects-Furniture)-chair'></a>
`chair` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The chair to get the table spot for  
  
#### Returns
[ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')  
The table spot, or null if there is none  
