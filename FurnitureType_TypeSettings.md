#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects').[FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')
## FurnitureType.TypeSettings Struct
A set of settings that define the properties of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')
```csharp
public struct FurnitureType.TypeSettings :
MLEM.Misc.IGenericDataHolder
```

Implements [MLEM.Misc.IGenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.IGenericDataHolder 'MLEM.Misc.IGenericDataHolder')  
### Constructors
<a name='TinyLife_Objects_FurnitureType_TypeSettings_TypeSettings(string_Microsoft_Xna_Framework_Point_TinyLife_Objects_ObjectCategory_float_TinyLife_Utilities_ColorScheme__)'></a>
## FurnitureType.TypeSettings.TypeSettings(string, Point, ObjectCategory, float, ColorScheme[]) Constructor
Initializes a new [TypeSettings](FurnitureType_TypeSettings 'TinyLife.Objects.FurnitureType.TypeSettings') instance with the given data  
```csharp
public TypeSettings(string name, Microsoft.Xna.Framework.Point size, TinyLife.Objects.ObjectCategory categories, float price, params TinyLife.Utilities.ColorScheme[] colorSchemes);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_TypeSettings_TypeSettings(string_Microsoft_Xna_Framework_Point_TinyLife_Objects_ObjectCategory_float_TinyLife_Utilities_ColorScheme__)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name that this furniture type should have
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_TypeSettings(string_Microsoft_Xna_Framework_Point_TinyLife_Objects_ObjectCategory_float_TinyLife_Utilities_ColorScheme__)_size'></a>
`size` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The size that this furniture type should have
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_TypeSettings(string_Microsoft_Xna_Framework_Point_TinyLife_Objects_ObjectCategory_float_TinyLife_Utilities_ColorScheme__)_categories'></a>
`categories` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The categories that this furniture type should have
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_TypeSettings(string_Microsoft_Xna_Framework_Point_TinyLife_Objects_ObjectCategory_float_TinyLife_Utilities_ColorScheme__)_price'></a>
`price` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The price of this furniture type
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_TypeSettings(string_Microsoft_Xna_Framework_Point_TinyLife_Objects_ObjectCategory_float_TinyLife_Utilities_ColorScheme__)_colorSchemes'></a>
`colorSchemes` [ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The color schemes that this furniture type should have. Cannot be empty.
  
  
### Fields
<a name='TinyLife_Objects_FurnitureType_TypeSettings_ActionSpots'></a>
## FurnitureType.TypeSettings.ActionSpots Field
An array of [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot') instances that this furniture type should have.  
By default, every tile that this furniture covers has an action spot reachable from all sides.  
```csharp
public ActionSpot[] ActionSpots;
```
#### Field Value
[ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_BrokenBehavior'></a>
## FurnitureType.TypeSettings.BrokenBehavior Field
A set of [BrokenBehavior](BreakableFurniture_BrokenBehavior 'TinyLife.Objects.BreakableFurniture.BrokenBehavior') that this object should have if it is broken.  
This is only relevant if [Reliability](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_Reliability 'TinyLife.Objects.FurnitureType.TypeSettings.Reliability') is non-null.  
```csharp
public BrokenBehavior BrokenBehavior;
```
#### Field Value
[BrokenBehavior](BreakableFurniture_BrokenBehavior 'TinyLife.Objects.BreakableFurniture.BrokenBehavior')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_BuyableVariations'></a>
## FurnitureType.TypeSettings.BuyableVariations Field
An array of actions that can modify the passed [Furniture](Furniture 'TinyLife.Objects.Furniture') instance.  
If this is set, additional variations of this furniture type will show up in the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool'), and buying them will invoke this action that can then modify the furniture type.  
This is used, for example, for [TinyLife.Objects.FurnitureType.FoodPlate](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.FoodPlate 'TinyLife.Objects.FurnitureType.FoodPlate') and [TinyLife.Objects.FurnitureType.CustomPainting](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Objects.FurnitureType.CustomPainting 'TinyLife.Objects.FurnitureType.CustomPainting').  
```csharp
public Action<Furniture>[] BuyableVariations;
```
#### Field Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[Furniture](Furniture 'TinyLife.Objects.Furniture')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_Categories'></a>
## FurnitureType.TypeSettings.Categories Field
A set of [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory') flags that this furniture should have  
```csharp
public ObjectCategory Categories;
```
#### Field Value
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_ColorMap'></a>
## FurnitureType.TypeSettings.ColorMap Field
An array of indices that determines which layers should use which color schemes.  
A furniture will always have the same amount of layers as there are color map entries.  
```csharp
public int[] ColorMap;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_ColorSchemes'></a>
## FurnitureType.TypeSettings.ColorSchemes Field
An array of color schemes that this furniture type should have.  
If [ColorMap](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_ColorMap 'TinyLife.Objects.FurnitureType.TypeSettings.ColorMap') is not set, its value is determined automatically by the amount of color schemes supplied.  
```csharp
public ColorScheme[] ColorSchemes;
```
#### Field Value
[ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_ConstructedType'></a>
## FurnitureType.TypeSettings.ConstructedType Field
A delegate to a [System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type') that is constructed when this furniture type is instantiated using [Construct(int[], Map, Vector2, Nullable&lt;Guid&gt;)](FurnitureType#TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_) 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)').  
The type needs to have a constructor with the same signature as [Furniture(Guid, FurnitureType, int[], Map, Vector2)](Furniture#TinyLife_Objects_Furniture_Furniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2) 'TinyLife.Objects.Furniture.Furniture(System.Guid, TinyLife.Objects.FurnitureType, int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2)').  
If this value is null, a [Furniture](Furniture 'TinyLife.Objects.Furniture') instance will be constructed from this type if its [Reliability](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_Reliability 'TinyLife.Objects.FurnitureType.TypeSettings.Reliability') is null, or a [BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture') instance if it is non-null.  
```csharp
public Type ConstructedType;
```
#### Field Value
[System.Type](https://docs.microsoft.com/en-us/dotnet/api/System.Type 'System.Type')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_CreateLights'></a>
## FurnitureType.TypeSettings.CreateLights Field
The lights that should be created for an instance of this furniture type.  
Note that, if this value is set, [Construct(int[], Map, Vector2, Nullable&lt;Guid&gt;)](FurnitureType#TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_) 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)') will automatically construct an instance of [LightFurniture](LightFurniture 'TinyLife.Objects.LightFurniture'), and any custom [ConstructedType](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_ConstructedType 'TinyLife.Objects.FurnitureType.TypeSettings.ConstructedType') should extend [LightFurniture](LightFurniture 'TinyLife.Objects.LightFurniture') as well.  
```csharp
public Func<LightFurniture,Light[]> CreateLights;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[LightFurniture](LightFurniture 'TinyLife.Objects.LightFurniture')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Light](Light 'TinyLife.Objects.Light')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_DecorativeRating'></a>
## FurnitureType.TypeSettings.DecorativeRating Field
A function that returns an integer for a given [Furniture](Furniture 'TinyLife.Objects.Furniture') instance of this type.  
The integer represents the decoration (or prettiness) rating of the object. The rating determines some [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier') values.  
A negative return value makes the object be perceived as ugly, whereas a positive rating makes the object be perceived as pretty.  
By default, this function returns 0.  
```csharp
public Func<Furniture,int> DecorativeRating;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Furniture](Furniture 'TinyLife.Objects.Furniture')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_DefaultColors'></a>
## FurnitureType.TypeSettings.DefaultColors Field
The default color selection for this furniture type.  
If not specified, this defaults to the first entries in each of the [ColorSchemes](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_ColorSchemes 'TinyLife.Objects.FurnitureType.TypeSettings.ColorSchemes').  
```csharp
public int[] DefaultColors;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_DefaultRotation'></a>
## FurnitureType.TypeSettings.DefaultRotation Field
The rotation that this furniture type should have when picked from the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool'). [MLEM.Misc.Direction2.Up](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2.Up 'MLEM.Misc.Direction2.Up') by default.  
```csharp
public Direction2 DefaultRotation;
```
#### Field Value
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_ElectricityRating'></a>
## FurnitureType.TypeSettings.ElectricityRating Field
This object's electricity rating. A higher electricity rating means the bills for the lot this object is on will be higher.  
The electricity rating is also displayed in the furniture tool menu.  
```csharp
public float ElectricityRating;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_HeldPivot'></a>
## FurnitureType.TypeSettings.HeldPivot Field
Whether, when this object is held by a [Person](Person 'TinyLife.Objects.Person'), its textures should maintain their defined pivot points.  
If this value is false, the item is centered, meaning that its center is in the person's hand.  
```csharp
public bool HeldPivot;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_HeldScale'></a>
## FurnitureType.TypeSettings.HeldScale Field
The scale that this furniture should be drawn with when held by a [Person](Person 'TinyLife.Objects.Person')
```csharp
public float HeldScale;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_Icon'></a>
## FurnitureType.TypeSettings.Icon Field
The build mode icon for this object, which represents the category / theme / mod that it comes from.  
If this value is nonnull, the icon will be displayed in the corner of the build mode button for this object.  
```csharp
public TextureRegion Icon;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_Name'></a>
## FurnitureType.TypeSettings.Name Field
The name of the furniture type. Should be unique across all game content, including all mods.  
```csharp
public string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_ObjectSpots'></a>
## FurnitureType.TypeSettings.ObjectSpots Field
An array of [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot') instances that this furniture type should have.  
By default, there are no object spots.  
```csharp
public ObjectSpot[] ObjectSpots;
```
#### Field Value
[ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_Price'></a>
## FurnitureType.TypeSettings.Price Field
The price that this furniture should have  
```csharp
public float Price;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_Reliability'></a>
## FurnitureType.TypeSettings.Reliability Field
The reliability of this furniture item, which should be a value between 1 and 10.  
This value defaults to null, menaing this object is non-breakable.  
Note that, if this value is non-null, [Construct(int[], Map, Vector2, Nullable&lt;Guid&gt;)](FurnitureType#TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_) 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)') will construct a [BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture') by default.  
```csharp
public Nullable<int> Reliability;
```
#### Field Value
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_Size'></a>
## FurnitureType.TypeSettings.Size Field
The size, in full tiles, that this furniture should take up  
```csharp
public Point Size;
```
#### Field Value
[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_Tab'></a>
## FurnitureType.TypeSettings.Tab Field
The [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') tab that this object should display in.  
This value defaults to the tab returned by [GetDefaultTab(ObjectCategory)](Extensions#TinyLife_Utilities_Extensions_GetDefaultTab(TinyLife_Objects_ObjectCategory) 'TinyLife.Utilities.Extensions.GetDefaultTab(TinyLife.Objects.ObjectCategory)').  
```csharp
public Tab Tab;
```
#### Field Value
[Tab](FurnitureTool_Tab 'TinyLife.Tools.FurnitureTool.Tab')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_TextureName'></a>
## FurnitureType.TypeSettings.TextureName Field
The name of the base texture that this furniture type should use.  
If this is not explicitly set, it defaults to this furniture type's [Name](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_Name 'TinyLife.Objects.FurnitureType.TypeSettings.Name').  
```csharp
public string TextureName;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_Visibility'></a>
## FurnitureType.TypeSettings.Visibility Field
The visibility settings for this furniture type.  
The visibility determines whether this object gets culled if the camera is far away, etc.  
This value defaults to [WhenVisible](Visibility#TinyLife_Objects_Visibility_WhenVisible 'TinyLife.Objects.Visibility.WhenVisible').  
```csharp
public Visibility Visibility;
```
#### Field Value
[Visibility](Visibility 'TinyLife.Objects.Visibility')
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_WaterRating'></a>
## FurnitureType.TypeSettings.WaterRating Field
This object's water consumption rating. A higher water consumption rating means the bills for the lot this object is on will be higher.  
The water consumption rating is also displayed in the furniture tool menu.  
```csharp
public float WaterRating;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
### Methods
<a name='TinyLife_Objects_FurnitureType_TypeSettings_GetData_T_(string)'></a>
## FurnitureType.TypeSettings.GetData&lt;T&gt;(string) Method
Returns a piece of generic data of the given type on this object.  
```csharp
public T GetData<T>(string key);
```
#### Type parameters
<a name='TinyLife_Objects_FurnitureType_TypeSettings_GetData_T_(string)_T'></a>
`T`  
The type of the data stored
  
#### Parameters
<a name='TinyLife_Objects_FurnitureType_TypeSettings_GetData_T_(string)_key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The key that the data is stored by
  
#### Returns
[T](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_GetData_T_(string)_T 'TinyLife.Objects.FurnitureType.TypeSettings.GetData&lt;T&gt;(string).T')  
The data, or default if it doesn't exist

Implements [GetData<T>(string)](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.IGenericDataHolder.GetData--1#MLEM_Misc_IGenericDataHolder_GetData__1_System_String_ 'MLEM.Misc.IGenericDataHolder.GetData``1(System.String)')  
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_GetDataKeys()'></a>
## FurnitureType.TypeSettings.GetDataKeys() Method
Returns all of the generic data that this object stores.  
```csharp
public System.Collections.Generic.IReadOnlyCollection<string> GetDataKeys();
```
#### Returns
[System.Collections.Generic.IReadOnlyCollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection-1 'System.Collections.Generic.IReadOnlyCollection`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection-1 'System.Collections.Generic.IReadOnlyCollection`1')  
The generic data on this object

Implements [GetDataKeys()](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.IGenericDataHolder.GetDataKeys 'MLEM.Misc.IGenericDataHolder.GetDataKeys')  
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_SetData(string_object)'></a>
## FurnitureType.TypeSettings.SetData(string, object) Method
Store a piece of generic data on this object.  
```csharp
public void SetData(string key, object data);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_TypeSettings_SetData(string_object)_key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The key to store the data by
  
<a name='TinyLife_Objects_FurnitureType_TypeSettings_SetData(string_object)_data'></a>
`data` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')  
The data to store in the object
  

Implements [SetData(string, object)](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.IGenericDataHolder.SetData#MLEM_Misc_IGenericDataHolder_SetData_System_String,System_Object_ 'MLEM.Misc.IGenericDataHolder.SetData(System.String,System.Object)')  
  
