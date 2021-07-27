#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## ObjectCategory Class
An object category is a way to tell the [Action](Action 'TinyLife.Actions.Action') and [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') system what type an object is.  
An object can have any number of categories attached to it, since [MLEM.Data.DynamicEnum](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.DynamicEnum 'MLEM.Data.DynamicEnum') provides [System.FlagsAttribute](https://docs.microsoft.com/en-us/dotnet/api/System.FlagsAttribute 'System.FlagsAttribute')-like behavior.  
Custom modded categories can be added and retrieved using [GetModCategory(string)](MapObject#TinyLife_Objects_MapObject_GetModCategory(string) 'TinyLife.Objects.MapObject.GetModCategory(string)').  
```csharp
public class ObjectCategory : MLEM.Data.DynamicEnum
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Data.DynamicEnum](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.DynamicEnum 'MLEM.Data.DynamicEnum') &#129106; ObjectCategory  
### Constructors
<a name='TinyLife_Objects_ObjectCategory_ObjectCategory(string_System_Numerics_BigInteger)'></a>
## ObjectCategory.ObjectCategory(string, BigInteger) Constructor
Creates a new dynamic enum instance.  
This constructor is protected as it is only invoked via reflection.  
```csharp
protected ObjectCategory(string name, System.Numerics.BigInteger value);
```
#### Parameters
<a name='TinyLife_Objects_ObjectCategory_ObjectCategory(string_System_Numerics_BigInteger)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the enum value
  
<a name='TinyLife_Objects_ObjectCategory_ObjectCategory(string_System_Numerics_BigInteger)_value'></a>
`value` [System.Numerics.BigInteger](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.BigInteger 'System.Numerics.BigInteger')  
The value
  
  
### Fields
<a name='TinyLife_Objects_ObjectCategory_Barbecue'></a>
## ObjectCategory.Barbecue Field
An object category for outdoor cooking spots
```csharp
public static readonly ObjectCategory Barbecue;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_BartendingObject'></a>
## ObjectCategory.BartendingObject Field
An object category that represents objects a bartender can use
```csharp
public static readonly ObjectCategory BartendingObject;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Bed'></a>
## ObjectCategory.Bed Field
An object category that represents objects where one can sleep
```csharp
public static readonly ObjectCategory Bed;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Bookshelf'></a>
## ObjectCategory.Bookshelf Field
An object category that represents things that books are stored in
```csharp
public static readonly ObjectCategory Bookshelf;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_CanBeThrownAway'></a>
## ObjectCategory.CanBeThrownAway Field
An object category for items that can be thrown away in a [TrashCan](ObjectCategory#TinyLife_Objects_ObjectCategory_TrashCan 'TinyLife.Objects.ObjectCategory.TrashCan'), if they also have the [Holdable](ObjectCategory#TinyLife_Objects_ObjectCategory_Holdable 'TinyLife.Objects.ObjectCategory.Holdable') category
```csharp
public static readonly ObjectCategory CanBeThrownAway;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_CanCoverWindow'></a>
## ObjectCategory.CanCoverWindow Field
An object category for things that can be attached to windows. If an object doesn't also have the [WallHanging](ObjectCategory#TinyLife_Objects_ObjectCategory_WallHanging 'TinyLife.Objects.ObjectCategory.WallHanging') category, this category has no effect.
```csharp
public static readonly ObjectCategory CanCoverWindow;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_CeilingHanging'></a>
## ObjectCategory.CeilingHanging Field
An object category for things that are hanging on the ceiling. For most objects in this category, [NonColliding](ObjectCategory#TinyLife_Objects_ObjectCategory_NonColliding 'TinyLife.Objects.ObjectCategory.NonColliding') should also be used.
```csharp
public static readonly ObjectCategory CeilingHanging;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Chair'></a>
## ObjectCategory.Chair Field
An object category that represents sittable surfaces
```csharp
public static readonly ObjectCategory Chair;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Cleanable'></a>
## ObjectCategory.Cleanable Field
An object category that represents objects that can be cleaned in a [Sink](ObjectCategory#TinyLife_Objects_ObjectCategory_Sink 'TinyLife.Objects.ObjectCategory.Sink')
```csharp
public static readonly ObjectCategory Cleanable;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Computer'></a>
## ObjectCategory.Computer Field
An object category that represents computers
```csharp
public static readonly ObjectCategory Computer;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Counter'></a>
## ObjectCategory.Counter Field
An object category that represents objects where one can prepare food and place [CounterObject](ObjectCategory#TinyLife_Objects_ObjectCategory_CounterObject 'TinyLife.Objects.ObjectCategory.CounterObject') objects
```csharp
public static readonly ObjectCategory Counter;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_CounterObject'></a>
## ObjectCategory.CounterObject Field
An object category that represents objects that can be placed on [Counter](ObjectCategory#TinyLife_Objects_ObjectCategory_Counter 'TinyLife.Objects.ObjectCategory.Counter') objects
```csharp
public static readonly ObjectCategory CounterObject;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_DeskObject'></a>
## ObjectCategory.DeskObject Field
An object category that represents objects that can be placed on desks and standing desks
```csharp
public static readonly ObjectCategory DeskObject;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_DisallowedOnGround'></a>
## ObjectCategory.DisallowedOnGround Field
An object category that represents objects that cannot be placed on the ground, but only in object spots
```csharp
public static readonly ObjectCategory DisallowedOnGround;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Easel'></a>
## ObjectCategory.Easel Field
An object category that represents places where one can paint paintings
```csharp
public static readonly ObjectCategory Easel;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_ForceGridPlacement'></a>
## ObjectCategory.ForceGridPlacement Field
An object category that represents objects which cannot be placed off the grid using the ALT key in the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool')
```csharp
public static readonly ObjectCategory ForceGridPlacement;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Fridge'></a>
## ObjectCategory.Fridge Field
An object category that represents objects where one can get food ingredients
```csharp
public static readonly ObjectCategory Fridge;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Gravestone'></a>
## ObjectCategory.Gravestone Field
An object category that represents gravestones
```csharp
public static readonly ObjectCategory Gravestone;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Ground'></a>
## ObjectCategory.Ground Field
An object category that represents the ground
```csharp
public static readonly ObjectCategory Ground;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Holdable'></a>
## ObjectCategory.Holdable Field
An object category that represents objects that can be held by a [Person](Person 'TinyLife.Objects.Person')
```csharp
public static readonly ObjectCategory Holdable;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Lamp'></a>
## ObjectCategory.Lamp Field
An object category for lamps that can be turned on and off. Objects that have this category are expected to extend [LightFurniture](LightFurniture 'TinyLife.Objects.LightFurniture').
```csharp
public static readonly ObjectCategory Lamp;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_LargeSurfaceObject'></a>
## ObjectCategory.LargeSurfaceObject Field
An object category that represents an object which is large and can sit on a surface. This is a non-small version of [SmallObject](ObjectCategory#TinyLife_Objects_ObjectCategory_SmallObject 'TinyLife.Objects.ObjectCategory.SmallObject').
```csharp
public static readonly ObjectCategory LargeSurfaceObject;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Mailbox'></a>
## ObjectCategory.Mailbox Field
An object category that represents mailboxes
```csharp
public static readonly ObjectCategory Mailbox;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Mirror'></a>
## ObjectCategory.Mirror Field
An object category that represents mirrors
```csharp
public static readonly ObjectCategory Mirror;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_NaturalGroundRequired'></a>
## ObjectCategory.NaturalGroundRequired Field
An object category that represents objects that can only be placed on natural ground, namely grass tiles
```csharp
public static readonly ObjectCategory NaturalGroundRequired;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_NonBuyable'></a>
## ObjectCategory.NonBuyable Field
An object category that represents objects that cannot be bought in the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool')
```csharp
public static readonly ObjectCategory NonBuyable;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_NonColliding'></a>
## ObjectCategory.NonColliding Field
An object category that represents things that a [Person](Person 'TinyLife.Objects.Person') does not collide with
```csharp
public static readonly ObjectCategory NonColliding;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_NonMovable'></a>
## ObjectCategory.NonMovable Field
An object category that represents things that cannot be moved using [MoveTool](MoveTool 'TinyLife.Tools.MoveTool')
```csharp
public static readonly ObjectCategory NonMovable;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_NonSellable'></a>
## ObjectCategory.NonSellable Field
An object category that represents things that cannot be solved or removed using [RemoveTool](RemoveTool 'TinyLife.Tools.RemoveTool')
```csharp
public static readonly ObjectCategory NonSellable;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Nothing'></a>
## ObjectCategory.Nothing Field
An object category that reprsents an object without any properties
```csharp
public static readonly ObjectCategory Nothing;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_People'></a>
## ObjectCategory.People Field
An object category that all [Person](Person 'TinyLife.Objects.Person') instances hae
```csharp
public static readonly ObjectCategory People;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Self'></a>
## ObjectCategory.Self Field
An object category that represents the object that contains it
```csharp
public static readonly ObjectCategory Self;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Shower'></a>
## ObjectCategory.Shower Field
An object category that represents objects where one can shower
```csharp
public static readonly ObjectCategory Shower;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Sink'></a>
## ObjectCategory.Sink Field
An object category that represents objects where one can clean dishes and wash hands
```csharp
public static readonly ObjectCategory Sink;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_SmallObject'></a>
## ObjectCategory.SmallObject Field
An object category that represents objects that can sit on [Counter](ObjectCategory#TinyLife_Objects_ObjectCategory_Counter 'TinyLife.Objects.ObjectCategory.Counter') and [Table](ObjectCategory#TinyLife_Objects_ObjectCategory_Table 'TinyLife.Objects.ObjectCategory.Table') objects. For objects that sit on these surfaces, but are not small, [LargeSurfaceObject](ObjectCategory#TinyLife_Objects_ObjectCategory_LargeSurfaceObject 'TinyLife.Objects.ObjectCategory.LargeSurfaceObject') should be used.
```csharp
public static readonly ObjectCategory SmallObject;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_StandingDesk'></a>
## ObjectCategory.StandingDesk Field
An object category that represents desks that a person stands at, rather than sitting. Usually, objects with this category should also have the [Table](ObjectCategory#TinyLife_Objects_ObjectCategory_Table 'TinyLife.Objects.ObjectCategory.Table') category.
```csharp
public static readonly ObjectCategory StandingDesk;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Stove'></a>
## ObjectCategory.Stove Field
An object category that represents objects where one can cook food
```csharp
public static readonly ObjectCategory Stove;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Table'></a>
## ObjectCategory.Table Field
An object category that represents objects where one can place [SmallObject](ObjectCategory#TinyLife_Objects_ObjectCategory_SmallObject 'TinyLife.Objects.ObjectCategory.SmallObject') objects
```csharp
public static readonly ObjectCategory Table;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Television'></a>
## ObjectCategory.Television Field
An object category that represents televisions
```csharp
public static readonly ObjectCategory Television;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Toilet'></a>
## ObjectCategory.Toilet Field
An object category that represents objects where one can use the toilet
```csharp
public static readonly ObjectCategory Toilet;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_TrashCan'></a>
## ObjectCategory.TrashCan Field
An object category for places where items with the [CanBeThrownAway](ObjectCategory#TinyLife_Objects_ObjectCategory_CanBeThrownAway 'TinyLife.Objects.ObjectCategory.CanBeThrownAway') category can be thrown away
```csharp
public static readonly ObjectCategory TrashCan;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Tree'></a>
## ObjectCategory.Tree Field
An object category that represents trees
```csharp
public static readonly ObjectCategory Tree;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_WallHanging'></a>
## ObjectCategory.WallHanging Field
An object category that represents objects which need to be hung on [Wall](Wall 'TinyLife.World.Wall') objects. If an object should be able to hang on a window, it should additionally have the [CanCoverWindow](ObjectCategory#TinyLife_Objects_ObjectCategory_CanCoverWindow 'TinyLife.Objects.ObjectCategory.CanCoverWindow') category.
```csharp
public static readonly ObjectCategory WallHanging;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Walls'></a>
## ObjectCategory.Walls Field
An object category that represents [Wall](Wall 'TinyLife.World.Wall') objects. If this category is used, [FindAllFreeWalls(Person, Nullable&lt;Vector2&gt;, Nullable&lt;float&gt;, bool)](Action#TinyLife_Actions_Action_FindAllFreeWalls(TinyLife_Objects_Person_System_Nullable_Microsoft_Xna_Framework_Vector2__System_Nullable_float__bool) 'TinyLife.Actions.Action.FindAllFreeWalls(TinyLife.Objects.Person, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;, System.Nullable&lt;float&gt;, bool)') is used for AI-based invocation.
```csharp
public static readonly ObjectCategory Walls;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_Wardrobe'></a>
## ObjectCategory.Wardrobe Field
An object category that represents objects where a [Person](Person 'TinyLife.Objects.Person') can change
```csharp
public static readonly ObjectCategory Wardrobe;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_ObjectCategory_WorkoutEquipment'></a>
## ObjectCategory.WorkoutEquipment Field
An object category that represents any workout equipment, which is used by the [Workout](Set#TinyLife_Set_Workout 'TinyLife.Set.Workout') set
```csharp
public static readonly ObjectCategory WorkoutEquipment;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
