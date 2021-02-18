#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[Furniture](Furniture 'TinyLife.Objects.Furniture')
## Furniture.GetFreeActionSpotInfo(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory) Method
Returns the first free action spot from [GetFreeActionSpot(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)](Furniture-GetFreeActionSpot(Person_ObjectCategory) 'TinyLife.Objects.Furniture.GetFreeActionSpot(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)'), but packed into an [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo').  
```csharp
public TinyLife.Actions.ActionInfo GetFreeActionSpotInfo(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory context=TinyLife.Objects.ObjectCategory.Nothing);
```
#### Parameters
<a name='TinyLife-Objects-Furniture-GetFreeActionSpotInfo(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory)-person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to query free action spots for  
  
<a name='TinyLife-Objects-Furniture-GetFreeActionSpotInfo(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory)-context'></a>
`context` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The object category that this action spot needs to have  
  
#### Returns
[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The first free action spot as an [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
