#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')
## ActionInfo.ToFreeActionSpot(TinyLife.Objects.ObjectCategory) Method
This is a shorthand method for [GetFreeActionSpotInfo(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)](Furniture-GetFreeActionSpotInfo(Person_ObjectCategory) 'TinyLife.Objects.Furniture.GetFreeActionSpotInfo(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)') that is applied to our action object ([GetActionObject&lt;T&gt;()](ActionInfo-GetActionObject-T-() 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()')).  
```csharp
public TinyLife.Actions.ActionInfo ToFreeActionSpot(TinyLife.Objects.ObjectCategory context=TinyLife.Objects.ObjectCategory.Nothing);
```
#### Parameters
<a name='TinyLife-Actions-ActionInfo-ToFreeActionSpot(TinyLife-Objects-ObjectCategory)-context'></a>
`context` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The category that the action spot should have  
  
#### Returns
[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The corresponding action info, or null if there is none  
