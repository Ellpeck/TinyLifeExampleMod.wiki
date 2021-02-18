#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[Action](Action 'TinyLife.Actions.Action')
## Action.GetChair(TinyLife.Objects.Furniture) Method
A helper method that returns a [Furniture](Furniture 'TinyLife.Objects.Furniture') with the [Chair](ObjectCategory#ObjectCategory-Chair 'TinyLife.Objects.ObjectCategory.Chair') category that is closest to the given object which is on a desk or table.  
The furniture returned is the one that the person should [Sit(TinyLife.Objects.Furniture, TinyLife.GameSpeed)](Action-Sit(Furniture_GameSpeed) 'TinyLife.Actions.Action.Sit(TinyLife.Objects.Furniture, TinyLife.GameSpeed)') on when interacting with the passed [deskObject](#TinyLife-Actions-Action-GetChair(TinyLife-Objects-Furniture)-deskObject 'TinyLife.Actions.Action.GetChair(TinyLife.Objects.Furniture).deskObject').  
```csharp
public static TinyLife.Objects.Furniture GetChair(TinyLife.Objects.Furniture deskObject);
```
#### Parameters
<a name='TinyLife-Actions-Action-GetChair(TinyLife-Objects-Furniture)-deskObject'></a>
`deskObject` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The object that is sat on a desk  
  
#### Returns
[Furniture](Furniture 'TinyLife.Objects.Furniture')  
The corresponding chair, or null if there is none  
