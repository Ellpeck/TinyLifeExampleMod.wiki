#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World').[Household](Household 'TinyLife.World.Household')
## Household.AreUtilitiesDisabled(System.Nullable&lt;System.TimeSpan&gt;) Method
Returns whether power and water should currently be considered disabled for the [Lot](Household-Lot 'TinyLife.World.Household.Lot') that this household is on.  
This method returns true when [UnopenedMail](Household-UnopenedMail 'TinyLife.World.Household.UnopenedMail') has contained a [BillsMail](BillsMail 'TinyLife.World.BillsMail') for three or more in-game days.  
```csharp
public bool AreUtilitiesDisabled(System.Nullable<System.TimeSpan> time=null);
```
#### Parameters
<a name='TinyLife-World-Household-AreUtilitiesDisabled(System-Nullable-System-TimeSpan-)-time'></a>
`time` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The current time, or null to default to [CurrentTime](GameImpl-CurrentTime 'TinyLife.GameImpl.CurrentTime')  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether utilites are disabled  
