#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## ObjectCategory Enum
An object category is a way to tell the [Action](Action 'TinyLife.Actions.Action') and [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') system what type an object is.  
An object can have any number of categories attached to it, since this is a [System.FlagsAttribute](https://docs.microsoft.com/en-us/dotnet/api/System.FlagsAttribute 'System.FlagsAttribute') enumeration.  
Custom modded categories can be added and retrieved using [GetModCategory(string)](MapObject#TinyLife_Objects_MapObject_GetModCategory(string) 'TinyLife.Objects.MapObject.GetModCategory(string)').  
```csharp
public enum ObjectCategory
 : System.Int64
```
#### Fields
<a name='TinyLife_Objects_ObjectCategory_BartendingObject'></a>
`BartendingObject` 17179869184  
An object category that represents objects a bartender can use
  
<a name='TinyLife_Objects_ObjectCategory_Bed'></a>
`Bed` 8  
An object category that represents objects where one can sleep
  
<a name='TinyLife_Objects_ObjectCategory_Bookshelf'></a>
`Bookshelf` 134217728  
An object category that represents things that books are stored in
  
<a name='TinyLife_Objects_ObjectCategory_Chair'></a>
`Chair` 2  
An object category that represents sittable surfaces
  
<a name='TinyLife_Objects_ObjectCategory_Cleanable'></a>
`Cleanable` 131072  
An object category that represents objects that can be cleaned in a [Sink](ObjectCategory#TinyLife_Objects_ObjectCategory_Sink 'TinyLife.Objects.ObjectCategory.Sink')
  
<a name='TinyLife_Objects_ObjectCategory_Computer'></a>
`Computer` 16384  
An object category that represents computers
  
<a name='TinyLife_Objects_ObjectCategory_Counter'></a>
`Counter` 64  
An object category that represents objects where one can prepare food and place [CounterObject](ObjectCategory#TinyLife_Objects_ObjectCategory_CounterObject 'TinyLife.Objects.ObjectCategory.CounterObject') objects
  
<a name='TinyLife_Objects_ObjectCategory_CounterObject'></a>
`CounterObject` 65536  
An object category that represents objects that can be placed on [Counter](ObjectCategory#TinyLife_Objects_ObjectCategory_Counter 'TinyLife.Objects.ObjectCategory.Counter') objects
  
<a name='TinyLife_Objects_ObjectCategory_DeskObject'></a>
`DeskObject` 4096  
An object category that represents objects that can be placed on desk-like tables
  
<a name='TinyLife_Objects_ObjectCategory_DisallowedOnGround'></a>
`DisallowedOnGround` 8192  
An object category that represents objects that cannot be placed on the ground, but only in object spots
  
<a name='TinyLife_Objects_ObjectCategory_Easel'></a>
`Easel` 33554432  
An object category that represents places where one can paint paintings
  
<a name='TinyLife_Objects_ObjectCategory_ForceGridPlacement'></a>
`ForceGridPlacement` 16777216  
An object category that represents objects which cannot be placed off the grid using the ALT key in the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool')
  
<a name='TinyLife_Objects_ObjectCategory_Fridge'></a>
`Fridge` 16  
An object category that represents objects where one can get food ingredients
  
<a name='TinyLife_Objects_ObjectCategory_Gravestone'></a>
`Gravestone` 536870912  
An object category that represents gravestones
  
<a name='TinyLife_Objects_ObjectCategory_Ground'></a>
`Ground` 1  
An object category that represents the ground
  
<a name='TinyLife_Objects_ObjectCategory_Holdable'></a>
`Holdable` 2048  
An object category that represents objects that can be held by a [Person](Person 'TinyLife.Objects.Person')
  
<a name='TinyLife_Objects_ObjectCategory_Mailbox'></a>
`Mailbox` 524288  
An object category that represents mailboxes
  
<a name='TinyLife_Objects_ObjectCategory_Mirror'></a>
`Mirror` 67108864  
An object category that represents mirrors
  
<a name='TinyLife_Objects_ObjectCategory_NaturalGroundRequired'></a>
`NaturalGroundRequired` 2097152  
An object category that represents objects that can only be placed on natural ground, namely grass tiles
  
<a name='TinyLife_Objects_ObjectCategory_NonBuyable'></a>
`NonBuyable` 512  
An object category that represents objects that cannot be bought in the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool')
  
<a name='TinyLife_Objects_ObjectCategory_NonColliding'></a>
`NonColliding` 268435456  
An object category that represents things that a [Person](Person 'TinyLife.Objects.Person') does not collide with
  
<a name='TinyLife_Objects_ObjectCategory_NonMovable'></a>
`NonMovable` 2147483648  
An object category that represents things that cannot be moved using [MoveTool](MoveTool 'TinyLife.Tools.MoveTool')
  
<a name='TinyLife_Objects_ObjectCategory_NonSellable'></a>
`NonSellable` 1073741824  
An object category that represents things that cannot be solved or removed using [RemoveTool](RemoveTool 'TinyLife.Tools.RemoveTool')
  
<a name='TinyLife_Objects_ObjectCategory_Nothing'></a>
`Nothing` 0  
An object category that reprsents an object without any properties
  
<a name='TinyLife_Objects_ObjectCategory_People'></a>
`People` 262144  
An object category that all [Person](Person 'TinyLife.Objects.Person') instances hae
  
<a name='TinyLife_Objects_ObjectCategory_Self'></a>
`Self` 4194304  
An object category that represents the object that contains it
  
<a name='TinyLife_Objects_ObjectCategory_Shower'></a>
`Shower` 32  
An object category that represents objects where one can shower
  
<a name='TinyLife_Objects_ObjectCategory_Sink'></a>
`Sink` 32768  
An object category that represents objects where one can clean dishes and wash hands
  
<a name='TinyLife_Objects_ObjectCategory_SmallObject'></a>
`SmallObject` 256  
An object category that represents objects that can sit on [Counter](ObjectCategory#TinyLife_Objects_ObjectCategory_Counter 'TinyLife.Objects.ObjectCategory.Counter') and [Table](ObjectCategory#TinyLife_Objects_ObjectCategory_Table 'TinyLife.Objects.ObjectCategory.Table') objects
  
<a name='TinyLife_Objects_ObjectCategory_Stove'></a>
`Stove` 128  
An object category that represents objects where one can cook food
  
<a name='TinyLife_Objects_ObjectCategory_Table'></a>
`Table` 1024  
An object category that represents objects where one can place [SmallObject](ObjectCategory#TinyLife_Objects_ObjectCategory_SmallObject 'TinyLife.Objects.ObjectCategory.SmallObject') objects
  
<a name='TinyLife_Objects_ObjectCategory_Television'></a>
`Television` 8589934592  
An object category that represents televisions
  
<a name='TinyLife_Objects_ObjectCategory_Toilet'></a>
`Toilet` 4  
An object category that represents objects where one can use the toilet
  
<a name='TinyLife_Objects_ObjectCategory_Tree'></a>
`Tree` 4294967296  
An object category that represents trees
  
<a name='TinyLife_Objects_ObjectCategory_WallHanging'></a>
`WallHanging` 8388608  
An object category that represents objects which need to be hung on [Wall](Wall 'TinyLife.World.Wall') objects
  
<a name='TinyLife_Objects_ObjectCategory_Walls'></a>
`Walls` 34359738368  
An object category that represents [Wall](Wall 'TinyLife.World.Wall') objects. If this category is used, [FindAllFreeWalls(Person, Nullable&lt;int&gt;)](Action#TinyLife_Actions_Action_FindAllFreeWalls(TinyLife_Objects_Person_System_Nullable_int_) 'TinyLife.Actions.Action.FindAllFreeWalls(TinyLife.Objects.Person, System.Nullable&lt;int&gt;)') is used for AI-based invocation.
  
<a name='TinyLife_Objects_ObjectCategory_Wardrobe'></a>
`Wardrobe` 1048576  
An object category that represents objects where a [Person](Person 'TinyLife.Objects.Person') can change
  
<a name='TinyLife_Objects_ObjectCategory_WorkoutEquipment'></a>
`WorkoutEquipment` 68719476736  
An object category that represents any workout equipment, which is used by the [Set.Workout](https://docs.microsoft.com/en-us/dotnet/api/Set.Workout 'Set.Workout') set
  
