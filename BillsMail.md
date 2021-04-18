#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## BillsMail Class
A [Mail](Mail 'TinyLife.World.Mail') type that represents bills for a [Household](Household 'TinyLife.World.Household') to pay  
```csharp
public class BillsMail : TinyLife.World.Mail
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Mail](Mail 'TinyLife.World.Mail') &#129106; BillsMail  
### Constructors
<a name='TinyLife_World_BillsMail_BillsMail(System_Guid_float)'></a>
## BillsMail.BillsMail(Guid, float) Constructor
Creates a new bills mail with the given settings  
```csharp
public BillsMail(System.Guid receivingLot, float amount);
```
#### Parameters
<a name='TinyLife_World_BillsMail_BillsMail(System_Guid_float)_receivingLot'></a>
`receivingLot` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The [Id](Lot#TinyLife_World_Lot_Id 'TinyLife.World.Lot.Id') of the lot that should receive this mail
  
<a name='TinyLife_World_BillsMail_BillsMail(System_Guid_float)_amount'></a>
`amount` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount of tiny bucks that needs to be paid by the receiving household
  
  
### Fields
<a name='TinyLife_World_BillsMail_Amount'></a>
## BillsMail.Amount Field
The amount of tiny bucks that needs to be paid by the receiving household  
```csharp
public readonly float Amount;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
### Methods
<a name='TinyLife_World_BillsMail_OnReceived(TinyLife_World_Map)'></a>
## BillsMail.OnReceived(Map) Method
This method is called automatically when this mail item is received by the receiving lot.  
A custom mail instance can execute its custom action in this method.  
```csharp
public override void OnReceived(TinyLife.World.Map map);
```
#### Parameters
<a name='TinyLife_World_BillsMail_OnReceived(TinyLife_World_Map)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map
  
  
