#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## Mail Class
A class used for sending and receiving mail.  
To add new mail to be sent to a [Household](Household 'TinyLife.World.Household'), use [SendMail(Mail)](Map#TinyLife_World_Map_SendMail(TinyLife_World_Mail) 'TinyLife.World.Map.SendMail(TinyLife.World.Mail)').  
```csharp
public abstract class Mail : MLEM.Misc.GenericDataHolder
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Mail  

Derived  
&#8627; [BillsMail](BillsMail 'TinyLife.World.BillsMail')  
### Constructors
<a name='TinyLife_World_Mail_Mail(System_Guid)'></a>
## Mail.Mail(Guid) Constructor
Creates a new mail instance with the given settings  
```csharp
protected Mail(System.Guid receivingLot);
```
#### Parameters
<a name='TinyLife_World_Mail_Mail(System_Guid)_receivingLot'></a>
`receivingLot` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The [Id](Lot#TinyLife_World_Lot_Id 'TinyLife.World.Lot.Id') of the lot that should receive this mail
  
  
### Fields
<a name='TinyLife_World_Mail_Id'></a>
## Mail.Id Field
The global, unique id of this mail item.  
Used for saving and loading from disk.  
```csharp
public readonly Guid Id;
```
#### Field Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')
  
<a name='TinyLife_World_Mail_SentTime'></a>
## Mail.SentTime Field
The in-game time that this mail was sent (created) on  
```csharp
public readonly TimeSpan SentTime;
```
#### Field Value
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')
  
### Methods
<a name='TinyLife_World_Mail_GetReceivingLot(TinyLife_World_Map)'></a>
## Mail.GetReceivingLot(Map) Method
Returns the [Lot](Lot 'TinyLife.World.Lot') that should receive this mail instance  
```csharp
public TinyLife.World.Lot GetReceivingLot(TinyLife.World.Map map);
```
#### Parameters
<a name='TinyLife_World_Mail_GetReceivingLot(TinyLife_World_Map)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map
  
#### Returns
[Lot](Lot 'TinyLife.World.Lot')  
The lot that should receive this mail
  
<a name='TinyLife_World_Mail_GetReceivingMailbox(TinyLife_World_Map)'></a>
## Mail.GetReceivingMailbox(Map) Method
Returns the mailbox [Furniture](Furniture 'TinyLife.Objects.Furniture') that should receive this mail instance.  
If there is no valid mailbox, null is returned.  
```csharp
public TinyLife.Objects.Furniture GetReceivingMailbox(TinyLife.World.Map map);
```
#### Parameters
<a name='TinyLife_World_Mail_GetReceivingMailbox(TinyLife_World_Map)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map
  
#### Returns
[Furniture](Furniture 'TinyLife.Objects.Furniture')  
The mailbox to receive this mail
  
<a name='TinyLife_World_Mail_OnReceived(TinyLife_World_Map)'></a>
## Mail.OnReceived(Map) Method
This method is called automatically when this mail item is received by the receiving lot.  
A custom mail instance can execute its custom action in this method.  
```csharp
public virtual void OnReceived(TinyLife.World.Map map);
```
#### Parameters
<a name='TinyLife_World_Mail_OnReceived(TinyLife_World_Map)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map
  
  
