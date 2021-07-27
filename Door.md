#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## Door Class
An opening is some sort of extrusion in a [Wall](Wall 'TinyLife.World.Wall'), like a window or a door.  
Openings are created from their underlying [OpeningType](OpeningType 'TinyLife.World.OpeningType').  
```csharp
public class Door : TinyLife.World.Opening
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Opening](Opening 'TinyLife.World.Opening') &#129106; Door  

Derived  
&#8627; [SwingingDoor](SwingingDoor 'TinyLife.World.SwingingDoor')  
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
<a name='TinyLife_World_Door_CanWalkThrough(TinyLife_World_Wall_TinyLife_Objects_Person)'></a>
## Door.CanWalkThrough(Wall, Person) Method
Returns whether a [Person](Person 'TinyLife.Objects.Person') is able to walk through a [Wall](Wall 'TinyLife.World.Wall') that has this opening.  
This returns true for [Door](Door 'TinyLife.World.Door') and [SwingingDoor](SwingingDoor 'TinyLife.World.SwingingDoor') and false for [Opening](Opening 'TinyLife.World.Opening').  
```csharp
public override bool CanWalkThrough(TinyLife.World.Wall wall, TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_World_Door_CanWalkThrough(TinyLife_World_Wall_TinyLife_Objects_Person)_wall'></a>
`wall` [Wall](Wall 'TinyLife.World.Wall')  
  
<a name='TinyLife_World_Door_CanWalkThrough(TinyLife_World_Wall_TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='TinyLife_World_Door_IsWindow()'></a>
## Door.IsWindow() Method
Whether the opening is a window that objects with the [CanCoverWindow](ObjectCategory#TinyLife_Objects_ObjectCategory_CanCoverWindow 'TinyLife.Objects.ObjectCategory.CanCoverWindow') category can be attached to  
```csharp
public override bool IsWindow();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the opening is a window
  
