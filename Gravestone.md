#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## Gravestone Class
A furniture is an instance of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') which is placed in the world, or in a [Person](Person 'TinyLife.Objects.Person')'s hand.  
To register a custom furniture, use [Register(TypeSettings)](FurnitureType#TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  
```csharp
public class Gravestone : TinyLife.Objects.Furniture
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; [Furniture](Furniture 'TinyLife.Objects.Furniture') &#129106; Gravestone  
### Constructors
<a name='TinyLife_Objects_Gravestone_Gravestone(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)'></a>
## Gravestone.Gravestone(Guid, FurnitureType, int[], Map, Vector2) Constructor
Creates a new furniture instance.  
By default, this is done using [Construct(int[], Map, Vector2, Nullable&lt;Guid&gt;)](FurnitureType#TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_) 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)').  
```csharp
public Gravestone(System.Guid id, TinyLife.Objects.FurnitureType type, int[] colors, TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 pos);
```
#### Parameters
<a name='TinyLife_Objects_Gravestone_Gravestone(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The id to apply to the created furniture instance
  
<a name='TinyLife_Objects_Gravestone_Gravestone(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_type'></a>
`type` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The type to create an instance of
  
<a name='TinyLife_Objects_Gravestone_Gravestone(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to apply to the furniture
  
<a name='TinyLife_Objects_Gravestone_Gravestone(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to create the furniture on
  
<a name='TinyLife_Objects_Gravestone_Gravestone(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the furniture should have
  
  
### Fields
<a name='TinyLife_Objects_Gravestone_Reason'></a>
## Gravestone.Reason Field
The [DeathReason](Person_DeathReason 'TinyLife.Objects.Person.DeathReason') for this gravestone's [DeadPerson](Gravestone#TinyLife_Objects_Gravestone_DeadPerson 'TinyLife.Objects.Gravestone.DeadPerson')'s death  
```csharp
public DeathReason Reason;
```
#### Field Value
[DeathReason](Person_DeathReason 'TinyLife.Objects.Person.DeathReason')
  
### Properties
<a name='TinyLife_Objects_Gravestone_DeadPerson'></a>
## Gravestone.DeadPerson Property
The [Person](Person 'TinyLife.Objects.Person') that is "stored" in this gravestone.  
Note that the actual dead person is stored in [GetDeadPerson(Guid)](Map#TinyLife_World_Map_GetDeadPerson(System_Guid) 'TinyLife.World.Map.GetDeadPerson(System.Guid)').  
```csharp
public TinyLife.Objects.Person DeadPerson { get; set; }
```
#### Property Value
[Person](Person 'TinyLife.Objects.Person')
  
### Methods
<a name='TinyLife_Objects_Gravestone_GetHoverInfo()'></a>
## Gravestone.GetHoverInfo() Method
Returns a [MLEM.Ui.Elements.Tooltip](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Tooltip 'MLEM.Ui.Elements.Tooltip') object that is displayed whenever the mouse is hovered over this object in the world.  
By default, this method returns null, which will cause no tooltip to be displayed.  
```csharp
public override MLEM.Ui.Elements.Tooltip GetHoverInfo();
```
#### Returns
[MLEM.Ui.Elements.Tooltip](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Tooltip 'MLEM.Ui.Elements.Tooltip')  
The tooltip to display
  
