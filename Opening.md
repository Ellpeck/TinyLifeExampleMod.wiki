#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World')
## Opening Class
An opening is some sort of extrusion in a [Wall](Wall 'TinyLife.World.Wall'), like a window or a door.  
Openings are created from their underlying [OpeningType](OpeningType 'TinyLife.World.OpeningType').  
```csharp
public class Opening :
TinyLife.World.IPricedObject
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Opening  

Derived  
&#8627; [Door](Door 'TinyLife.World.Door')  

Implements [IPricedObject](IPricedObject 'TinyLife.World.IPricedObject')  
### Constructors
- [Opening(TinyLife.World.OpeningType, int)](Opening-Opening(OpeningType_int) 'TinyLife.World.Opening.Opening(TinyLife.World.OpeningType, int)')
### Fields
- [Color](Opening-Color 'TinyLife.World.Opening.Color')
- [Type](Opening-Type 'TinyLife.World.Opening.Type')
### Methods
- [CanWalkThrough()](Opening-CanWalkThrough() 'TinyLife.World.Opening.CanWalkThrough()')
- [GetPrice()](Opening-GetPrice() 'TinyLife.World.Opening.GetPrice()')
