#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World')
## Opening Class
An opening is some sort of extrusion in a [Wall](./Wall.md 'TinyLife.World.Wall'), like a window or a door.  
Openings are created from their underlying [OpeningType](./OpeningType.md 'TinyLife.World.OpeningType').  
```csharp
public class Opening :
IPricedObject
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Opening  

Derived  
&#8627; [Door](./Door.md 'TinyLife.World.Door')  

Implements [IPricedObject](./IPricedObject.md 'TinyLife.World.IPricedObject')  
### Constructors
- [Opening(TinyLife.World.OpeningType, int)](./Opening-Opening(OpeningType_int).md 'TinyLife.World.Opening.Opening(TinyLife.World.OpeningType, int)')
### Fields
- [Color](./Opening-Color.md 'TinyLife.World.Opening.Color')
- [Type](./Opening-Type.md 'TinyLife.World.Opening.Type')
### Methods
- [CanWalkThrough()](./Opening-CanWalkThrough().md 'TinyLife.World.Opening.CanWalkThrough()')
- [GetPrice()](./Opening-GetPrice().md 'TinyLife.World.Opening.GetPrice()')
