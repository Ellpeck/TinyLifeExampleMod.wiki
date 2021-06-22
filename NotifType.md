#### [Tiny Life](Home 'Home')
### [TinyLife.Uis](TinyLife_Uis 'TinyLife.Uis')
## NotifType Enum
An enumeration that represents a type that a [Notifications](Notifications 'TinyLife.Uis.Notifications') panel can have.  
The notification type mainly changes the color that its panel is displayed with.  
```csharp
public enum NotifType

```
#### Fields
<a name='TinyLife_Uis_NotifType_Hint'></a>
`Hint` 3  
A notification type used by [InGameHint](InGameHint 'TinyLife.Uis.InGameHint'), which displays in green  
  
<a name='TinyLife_Uis_NotifType_Info'></a>
`Info` 0  
The default notification type, which displays with a panel's regular color  
  
<a name='TinyLife_Uis_NotifType_VeryImportant'></a>
`VeryImportant` 2  
A notification type for very important messages, especially debug and error messages.  
This type displays in bright red.  
  
<a name='TinyLife_Uis_NotifType_Warning'></a>
`Warning` 1  
A notification type for warnings, which displays in orange  
  
