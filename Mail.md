#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World')
## Mail Class
A class used for sending and receiving mail.  
To add new mail to be sent to a [Household](Household 'TinyLife.World.Household'), add it to [MailToSend](Map-MailToSend 'TinyLife.World.Map.MailToSend').  
```csharp
public abstract class Mail : MLEM.Misc.GenericDataHolder
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Mail  

Derived  
&#8627; [BillsMail](BillsMail 'TinyLife.World.BillsMail')  
### Constructors
- [Mail(System.Guid)](Mail-Mail(Guid) 'TinyLife.World.Mail.Mail(System.Guid)')
### Fields
- [Id](Mail-Id 'TinyLife.World.Mail.Id')
- [SentTime](Mail-SentTime 'TinyLife.World.Mail.SentTime')
### Methods
- [GetReceivingLot(TinyLife.World.Map)](Mail-GetReceivingLot(Map) 'TinyLife.World.Mail.GetReceivingLot(TinyLife.World.Map)')
- [GetReceivingMailbox(TinyLife.World.Map)](Mail-GetReceivingMailbox(Map) 'TinyLife.World.Mail.GetReceivingMailbox(TinyLife.World.Map)')
- [OnReceived(TinyLife.World.Map)](Mail-OnReceived(Map) 'TinyLife.World.Mail.OnReceived(TinyLife.World.Map)')
