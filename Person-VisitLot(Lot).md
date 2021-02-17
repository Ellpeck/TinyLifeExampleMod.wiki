#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.VisitLot(TinyLife.World.Lot) Method
Marks the given lot as visited, setting [LotVisitCooldown](./Person-LotVisitCooldown.md 'TinyLife.Objects.Person.LotVisitCooldown') to 4 hours if the lot is the person's home lot, and 2 otherwise  
The passed lot is additionally marked as visible using [MarkLotVisible(TinyLife.World.Lot)](./Household-MarkLotVisible(Lot).md 'TinyLife.World.Household.MarkLotVisible(TinyLife.World.Lot)'),  
```csharp
public void VisitLot(TinyLife.World.Lot lot);
```
#### Parameters
<a name='TinyLife-Objects-Person-VisitLot(TinyLife-World-Lot)-lot'></a>
`lot` [Lot](./Lot.md 'TinyLife.World.Lot')  
The lot to mark as visited  
  
