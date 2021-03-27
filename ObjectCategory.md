#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects')
## ObjectCategory Enum
An object category is a way to tell the [Action](Action 'TinyLife.Actions.Action') and [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot') system what type an object is.  
An object can have any number of categories attached to it, since this is a [System.FlagsAttribute](https://docs.microsoft.com/en-us/dotnet/api/System.FlagsAttribute 'System.FlagsAttribute') enumeration.  
Custom modded categories can be added and retrieved using [GetModCategory(string)](MapObject-GetModCategory(string) 'TinyLife.Objects.MapObject.GetModCategory(string)').  
```csharp
public enum ObjectCategory : System.Int64
```
### Fields
<a name='ObjectCategory-Nothing'></a>
`Nothing` 0  
An object category that reprsents an object without any properties  
  
<a name='ObjectCategory-Ground'></a>
`Ground` 1  
An object category that represents the ground  
  
<a name='ObjectCategory-Chair'></a>
`Chair` 2  
An object category that represents sittable surfaces  
  
<a name='ObjectCategory-Toilet'></a>
`Toilet` 4  
An object category that represents objects where one can use the toilet  
  
<a name='ObjectCategory-Bed'></a>
`Bed` 8  
An object category that represents objects where one can sleep  
  
<a name='ObjectCategory-Fridge'></a>
`Fridge` 16  
An object category that represents objects where one can get food ingredients  
  
<a name='ObjectCategory-Shower'></a>
`Shower` 32  
An object category that represents objects where one can shower  
  
<a name='ObjectCategory-Counter'></a>
`Counter` 64  
An object category that represents objects where one can prepare food and place [CounterObject](#ObjectCategory-CounterObject 'TinyLife.Objects.ObjectCategory.CounterObject') objects  
  
<a name='ObjectCategory-Stove'></a>
`Stove` 128  
An object category that represents objects where one can cook food  
  
<a name='ObjectCategory-SmallObject'></a>
`SmallObject` 256  
An object category that represents objects that can sit on [Counter](#ObjectCategory-Counter 'TinyLife.Objects.ObjectCategory.Counter') and [Table](#ObjectCategory-Table 'TinyLife.Objects.ObjectCategory.Table') objects  
  
<a name='ObjectCategory-NonBuyable'></a>
`NonBuyable` 512  
An object category that represents objects that cannot be bought in the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool')  
  
<a name='ObjectCategory-Table'></a>
`Table` 1024  
An object category that represents objects where one can place [SmallObject](#ObjectCategory-SmallObject 'TinyLife.Objects.ObjectCategory.SmallObject') objects  
  
<a name='ObjectCategory-Holdable'></a>
`Holdable` 2048  
An object category that represents objects that can be held by a [Person](Person 'TinyLife.Objects.Person')  
  
<a name='ObjectCategory-DeskObject'></a>
`DeskObject` 4096  
An object category that represents objects that can be placed on desk-like tables  
  
<a name='ObjectCategory-DisallowedOnGround'></a>
`DisallowedOnGround` 8192  
An object category that represents objects that cannot be placed on the ground, but only in object spots  
  
<a name='ObjectCategory-Computer'></a>
`Computer` 16384  
An object category that represents computers  
  
<a name='ObjectCategory-Sink'></a>
`Sink` 32768  
An object category that represents objects where one can clean dishes and wash hands  
  
<a name='ObjectCategory-CounterObject'></a>
`CounterObject` 65536  
An object category that represents objects that can be placed on [Counter](#ObjectCategory-Counter 'TinyLife.Objects.ObjectCategory.Counter') objects  
  
<a name='ObjectCategory-Cleanable'></a>
`Cleanable` 131072  
An object category that represents objects that can be cleaned in a [Sink](#ObjectCategory-Sink 'TinyLife.Objects.ObjectCategory.Sink')  
  
<a name='ObjectCategory-People'></a>
`People` 262144  
An object category that all [Person](Person 'TinyLife.Objects.Person') instances hae  
  
<a name='ObjectCategory-Mailbox'></a>
`Mailbox` 524288  
An object category that represents mailboxes  
  
<a name='ObjectCategory-Wardrobe'></a>
`Wardrobe` 1048576  
An object category that represents objects where a [Person](Person 'TinyLife.Objects.Person') can change  
  
<a name='ObjectCategory-NaturalGroundRequired'></a>
`NaturalGroundRequired` 2097152  
An object category that represents objects that can only be placed on natural ground, namely grass tiles  
  
<a name='ObjectCategory-Self'></a>
`Self` 4194304  
An object category that represents the object that contains it  
  
<a name='ObjectCategory-WallHanging'></a>
`WallHanging` 8388608  
An object category that represents objects which need to be hung on [Wall](Wall 'TinyLife.World.Wall') objects  
  
<a name='ObjectCategory-ForceGridPlacement'></a>
`ForceGridPlacement` 16777216  
An object category that represents objects which cannot be placed off the grid using the ALT key in the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool')  
  
<a name='ObjectCategory-Easel'></a>
`Easel` 33554432  
An object category that represents places where one can paint paintings  
  
<a name='ObjectCategory-Mirror'></a>
`Mirror` 67108864  
An object category that represents mirrors  
  
<a name='ObjectCategory-Bookshelf'></a>
`Bookshelf` 134217728  
An object category that represents things that books are stored in  
  
<a name='ObjectCategory-NonColliding'></a>
`NonColliding` 268435456  
An object category that represents things that a [Person](Person 'TinyLife.Objects.Person') does not collide with  
  
<a name='ObjectCategory-Gravestone'></a>
`Gravestone` 536870912  
An object category that represents gravestones  
  
<a name='ObjectCategory-NonSellable'></a>
`NonSellable` 1073741824  
An object category that represents things that cannot be solved or removed using [RemoveTool](RemoveTool 'TinyLife.Tools.RemoveTool')  
  
<a name='ObjectCategory-NonMovable'></a>
`NonMovable` 2147483648  
An object category that represents things that cannot be moved using [MoveTool](MoveTool 'TinyLife.Tools.MoveTool')  
  
<a name='ObjectCategory-Tree'></a>
`Tree` 4294967296  
An object category that represents trees  
  
<a name='ObjectCategory-GentleCulling'></a>
`GentleCulling` 8589934592  
An object category that represents objects that should be culled more gently (in a bigger radius). This property should be assigned to objects that are fairly large in display size.  
  
<a name='ObjectCategory-Television'></a>
`Television` 17179869184  
An object category that represents televisions  
  
<a name='ObjectCategory-BartendingObject'></a>
`BartendingObject` 34359738368  
An object category that represents objects a bartender can use  
  
