#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[Person](Person 'TinyLife.Objects.Person')
## Person.FocusCameraOnEvent() Method
A helper method that causes the game camera to focus on this person if it is relevant.  
This person is considered relevant if its [Household](Person-Household 'TinyLife.Objects.Person.Household') is current or if the [CurrentLot](MapObject-CurrentLot 'TinyLife.Objects.MapObject.CurrentLot') is visible to the [CurrentHousehold](GameImpl-CurrentHousehold 'TinyLife.GameImpl.CurrentHousehold').  
```csharp
public void FocusCameraOnEvent();
```
