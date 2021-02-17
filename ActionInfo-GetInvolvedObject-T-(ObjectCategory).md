#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')
## ActionInfo.GetInvolvedObject&lt;T&gt;(TinyLife.Objects.ObjectCategory) Method
A helper method that returns the first available entry from [GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory)](./ActionInfo-GetInvolvedObjects-T-(ObjectCategory).md 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory)') or null if there is none  
```csharp
public T GetInvolvedObject<T>(TinyLife.Objects.ObjectCategory category=TinyLife.Objects.ObjectCategory.Nothing);
```
#### Type parameters
<a name='TinyLife-Actions-ActionInfo-GetInvolvedObject-T-(TinyLife-Objects-ObjectCategory)-T'></a>
`T`  
The type that the objects returned should have  
  
#### Parameters
<a name='TinyLife-Actions-ActionInfo-GetInvolvedObject-T-(TinyLife-Objects-ObjectCategory)-category'></a>
`category` [ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory')  
The category that the objects should have. Defaults to Nothing, meaning all categories are considered.  
  
#### Returns
[T](#TinyLife-Actions-ActionInfo-GetInvolvedObject-T-(TinyLife-Objects-ObjectCategory)-T 'TinyLife.Actions.ActionInfo.GetInvolvedObject&lt;T&gt;(TinyLife.Objects.ObjectCategory).T')  
The first object that matches the criteria described in [GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory)](./ActionInfo-GetInvolvedObjects-T-(ObjectCategory).md 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory)')  
