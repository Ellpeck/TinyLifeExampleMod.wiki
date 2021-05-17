#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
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
<a name='TinyLife_World_Opening_Opening(TinyLife_World_OpeningType_int)'></a>
## Opening.Opening(OpeningType, int) Constructor
Creates a new opening from the given opening type and color  
```csharp
public Opening(TinyLife.World.OpeningType type, int color);
```
#### Parameters
<a name='TinyLife_World_Opening_Opening(TinyLife_World_OpeningType_int)_type'></a>
`type` [OpeningType](OpeningType 'TinyLife.World.OpeningType')  
The opening type
  
<a name='TinyLife_World_Opening_Opening(TinyLife_World_OpeningType_int)_color'></a>
`color` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The index of the color
  
  
### Fields
<a name='TinyLife_World_Opening_Color'></a>
## Opening.Color Field
The index of the [OpeningType](OpeningType 'TinyLife.World.OpeningType')'s [ColorScheme](OpeningType#TinyLife_World_OpeningType_ColorScheme 'TinyLife.World.OpeningType.ColorScheme') that this opening instance has  
```csharp
public readonly int Color;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_World_Opening_Type'></a>
## Opening.Type Field
The [OpeningType](OpeningType 'TinyLife.World.OpeningType') that this opening has  
```csharp
public readonly OpeningType Type;
```
#### Field Value
[OpeningType](OpeningType 'TinyLife.World.OpeningType')
  
### Methods
<a name='TinyLife_World_Opening_CanWalkThrough()'></a>
## Opening.CanWalkThrough() Method
Returns whether a [Person](Person 'TinyLife.Objects.Person') is able to walk through a [Wall](Wall 'TinyLife.World.Wall') that has this opening.  
This returns true for [Door](Door 'TinyLife.World.Door') and false for [Opening](Opening 'TinyLife.World.Opening').  
```csharp
public virtual bool CanWalkThrough();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='TinyLife_World_Opening_GetPrice()'></a>
## Opening.GetPrice() Method
Returns the price that this object can be bought or sold for.  
Note that, like in the case of the [Painting](Painting 'TinyLife.Objects.Painting'), the returned price isn't necessarily the full price that the object can be sold for. Instead, the price returned here should be the price that this object has when bought or sold from the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') or similar.  
```csharp
public float GetPrice();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The object's price

Implements [GetPrice()](IPricedObject#TinyLife_World_IPricedObject_GetPrice() 'TinyLife.World.IPricedObject.GetPrice()')  
  
