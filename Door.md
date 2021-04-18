#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## Door Class
An opening is some sort of extrusion in a [Wall](Wall 'TinyLife.World.Wall'), like a window or a door.  
Openings are created from their underlying [OpeningType](OpeningType 'TinyLife.World.OpeningType').  
```csharp
public class Door : TinyLife.World.Opening
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Opening](Opening 'TinyLife.World.Opening') &#129106; Door  
### Constructors
<a name='TinyLife_World_Door_Door(TinyLife_World_OpeningType_int)'></a>
## Door.Door(OpeningType, int) Constructor
Creates a new opening from the given opening type and color  
```csharp
public Door(TinyLife.World.OpeningType type, int color);
```
#### Parameters
<a name='TinyLife_World_Door_Door(TinyLife_World_OpeningType_int)_type'></a>
`type` [OpeningType](OpeningType 'TinyLife.World.OpeningType')  
The opening type
  
<a name='TinyLife_World_Door_Door(TinyLife_World_OpeningType_int)_color'></a>
`color` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The index of the color
  
  
### Methods
<a name='TinyLife_World_Door_CanWalkThrough()'></a>
## Door.CanWalkThrough() Method
Returns whether a [Person](Person 'TinyLife.Objects.Person') is able to walk through a [Wall](Wall 'TinyLife.World.Wall') that has this opening.  
This returns true for [Door](Door 'TinyLife.World.Door') and false for [Opening](Opening 'TinyLife.World.Opening').  
```csharp
public override bool CanWalkThrough();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
