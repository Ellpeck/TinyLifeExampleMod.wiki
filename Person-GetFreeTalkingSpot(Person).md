#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.GetFreeTalkingSpot(TinyLife.Objects.Person) Method
Returns an [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo') for a location that this person can be talked to from.  
This method returns the best possible location from [GetFreeTalkingSpots()](./Person-GetFreeTalkingSpots().md 'TinyLife.Objects.Person.GetFreeTalkingSpots()') as an [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo').  
```csharp
public TinyLife.Actions.ActionInfo GetFreeTalkingSpot(TinyLife.Objects.Person personComingToMe);
```
#### Parameters
<a name='TinyLife-Objects-Person-GetFreeTalkingSpot(TinyLife-Objects-Person)-personComingToMe'></a>
`personComingToMe` [Person](./Person.md 'TinyLife.Objects.Person')  
The person that wants to talk to this person  
  
#### Returns
[ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')  
An action info representing a free talking spot, or null if there is none  
