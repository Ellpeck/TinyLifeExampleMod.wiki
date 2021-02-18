#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World').[Lot](Lot 'TinyLife.World.Lot')
## Lot.GetFrontDoor() Method
Returns the [Wall](Wall 'TinyLife.World.Wall') that this lot's front door is located in.  
The front door is the door that is closest to this lot's [TinyLife.Objects.FurnitureType.Mailbox](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.Mailbox 'TinyLife.Objects.FurnitureType.Mailbox') that also connects a non-room (the outside) to a room (the inside).  
```csharp
public TinyLife.World.Wall GetFrontDoor();
```
#### Returns
[Wall](Wall 'TinyLife.World.Wall')  
The wall that the front door is contained in, or null if there is none  
