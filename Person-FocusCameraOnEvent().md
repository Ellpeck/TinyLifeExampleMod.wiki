#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.FocusCameraOnEvent() Method
A helper method that causes the game camera to focus on this person if it is relevant.  
This person is considered relevant if its [Household](./Person-Household.md 'TinyLife.Objects.Person.Household') is current or if the [CurrentLot](./MapObject-CurrentLot.md 'TinyLife.Objects.MapObject.CurrentLot') is visible to the [CurrentHousehold](./GameImpl-CurrentHousehold.md 'TinyLife.GameImpl.CurrentHousehold').  
```csharp
public void FocusCameraOnEvent();
```
