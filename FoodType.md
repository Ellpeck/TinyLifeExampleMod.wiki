#### [Tiny Life](Home 'Home')
### [TinyLife.Skills](TinyLife_Skills 'TinyLife.Skills')
## FoodType Class
A food type is a type of dish that can be cooked using [TinyLife.Actions.ActionType.GetIngredientsSingle](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.GetIngredientsSingle 'TinyLife.Actions.ActionType.GetIngredientsSingle').  
Food types store information such as their name and texture, but also the cooking level that is required to make them.  
Food types are registered using [Register(FoodType)](FoodType#TinyLife_Skills_FoodType_Register(TinyLife_Skills_FoodType) 'TinyLife.Skills.FoodType.Register(TinyLife.Skills.FoodType)').  
```csharp
public class FoodType
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; FoodType  
### Constructors
<a name='TinyLife_Skills_FoodType_FoodType(string_int_int_int_TinyLife_Skills_FoodType_IngredientSource)'></a>
## FoodType.FoodType(string, int, int, int, IngredientSource) Constructor
Creates a new food type with the given settings  
```csharp
public FoodType(string name, int requiredCookingLevel, int price, int foodAmount, TinyLife.Skills.FoodType.IngredientSource source=TinyLife.Skills.FoodType.IngredientSource.Fridge);
```
#### Parameters
<a name='TinyLife_Skills_FoodType_FoodType(string_int_int_int_TinyLife_Skills_FoodType_IngredientSource)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The food type's name
  
<a name='TinyLife_Skills_FoodType_FoodType(string_int_int_int_TinyLife_Skills_FoodType_IngredientSource)_requiredCookingLevel'></a>
`requiredCookingLevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The required cooking skill level
  
<a name='TinyLife_Skills_FoodType_FoodType(string_int_int_int_TinyLife_Skills_FoodType_IngredientSource)_price'></a>
`price` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The price to prepare this food type
  
<a name='TinyLife_Skills_FoodType_FoodType(string_int_int_int_TinyLife_Skills_FoodType_IngredientSource)_foodAmount'></a>
`foodAmount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The amount of food points that this food gives
  
<a name='TinyLife_Skills_FoodType_FoodType(string_int_int_int_TinyLife_Skills_FoodType_IngredientSource)_source'></a>
`source` [IngredientSource](FoodType_IngredientSource 'TinyLife.Skills.FoodType.IngredientSource')  
The [IngredientSource](FoodType_IngredientSource 'TinyLife.Skills.FoodType.IngredientSource') that this food type can be created in, defaults to [Fridge](FoodType_IngredientSource#TinyLife_Skills_FoodType_IngredientSource_Fridge 'TinyLife.Skills.FoodType.IngredientSource.Fridge')
  
  
### Fields
<a name='TinyLife_Skills_FoodType_FoodAmount'></a>
## FoodType.FoodAmount Field
The amount of food points that this food gives.  
This is passed to [FoodLeft](Food#TinyLife_Objects_Food_FoodLeft 'TinyLife.Objects.Food.FoodLeft') when a dish is created.  
For reference, the mac and cheese dish has a food amount of 100.   
```csharp
public readonly int FoodAmount;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Skills_FoodType_Name'></a>
## FoodType.Name Field
This food type's name  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Skills_FoodType_Price'></a>
## FoodType.Price Field
The price that creating this food type has  
```csharp
public readonly int Price;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Skills_FoodType_RequiredCookingLevel'></a>
## FoodType.RequiredCookingLevel Field
The level of the [TinyLife.Skills.SkillType.Cooking](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Skills.SkillType.Cooking 'TinyLife.Skills.SkillType.Cooking') skill that is required to prepare this dish  
```csharp
public readonly int RequiredCookingLevel;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Skills_FoodType_Source'></a>
## FoodType.Source Field
The [IngredientSource](FoodType_IngredientSource 'TinyLife.Skills.FoodType.IngredientSource') that this food type can be created in  
```csharp
public readonly IngredientSource Source;
```
#### Field Value
[IngredientSource](FoodType_IngredientSource 'TinyLife.Skills.FoodType.IngredientSource')
  
<a name='TinyLife_Skills_FoodType_Texture'></a>
## FoodType.Texture Field
This food type's texture region.  
The texture is loaded from the [GetCustomFurnitureTextures()](Mod#TinyLife_Mods_Mod_GetCustomFurnitureTextures() 'TinyLife.Mods.Mod.GetCustomFurnitureTextures()') as "Food[Name](FoodType#TinyLife_Skills_FoodType_Name 'TinyLife.Skills.FoodType.Name')"  
Since the plate will automatically be rendered below this food type, the texture only needs to contain the dish itself.  
```csharp
public readonly TextureRegion Texture;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_Skills_FoodType_Types'></a>
## FoodType.Types Field
All of the [FoodType](FoodType 'TinyLife.Skills.FoodType') instances that are registered by the game and mods  
```csharp
public static readonly IDictionary<string,FoodType> Types;
```
#### Field Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[FoodType](FoodType 'TinyLife.Skills.FoodType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
  
### Properties
<a name='TinyLife_Skills_FoodType_CanEat'></a>
## FoodType.CanEat Property
An optional [CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines whether this food item can be eaten.  
If this is null, which is also the default value, this food item can always be eaten.  
```csharp
public TinyLife.Actions.ActionType.CanExecuteDelegate CanEat { get; set; }
```
#### Property Value
[CanExecuteDelegate(ActionInfo, bool)](ActionType_CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)')
  
<a name='TinyLife_Skills_FoodType_DisplayName'></a>
## FoodType.DisplayName Property
This food type's [Name](FoodType#TinyLife_Skills_FoodType_Name 'TinyLife.Skills.FoodType.Name'), but localized using [Food](LnCategory#TinyLife_LnCategory_Food 'TinyLife.LnCategory.Food')
```csharp
public string DisplayName { get; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Skills_FoodType_IsInGlass'></a>
## FoodType.IsInGlass Property
A property that stores whether this food type should be served in a glass rather than on a plate  
```csharp
public bool IsInGlass { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Skills_FoodType_NeedsCooking'></a>
## FoodType.NeedsCooking Property
Whether or not this food item needs to be cooked on a stove to be created.  
If this value is false, [GetActions(int, IngredientSource)](FoodType#TinyLife_Skills_FoodType_GetActions(int_TinyLife_Skills_FoodType_IngredientSource) 'TinyLife.Skills.FoodType.GetActions(int, TinyLife.Skills.FoodType.IngredientSource)') will not check if there is a [Stove](ObjectCategory#TinyLife_Objects_ObjectCategory_Stove 'TinyLife.Objects.ObjectCategory.Stove') nearby.  
```csharp
public bool NeedsCooking { get; set; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Skills_FoodType_OnEaten'></a>
## FoodType.OnEaten Property
An optional action that is invoked when this food object has been eaten.  
This method is called if the underlying [Action](Action 'TinyLife.Actions.Action') is completed after a sufficient amount of time, so the food item has not necessarily been fully finished when this action is invoked.  
```csharp
public System.Action<TinyLife.Actions.Action> OnEaten { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')[Action](Action 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1 'System.Action`1')
  
### Methods
<a name='TinyLife_Skills_FoodType_Construct(TinyLife_World_Map_TinyLife_Skills_Quality_System_TimeSpan_int_System_Guid_System_Nullable_System_Guid_)'></a>
## FoodType.Construct(Map, Quality, TimeSpan, int, Guid, Nullable&lt;Guid&gt;) Method
Constructs a new [Food](Food 'TinyLife.Objects.Food') furniture instance based on this food type's [GetContainer(int)](FoodType#TinyLife_Skills_FoodType_GetContainer(int) 'TinyLife.Skills.FoodType.GetContainer(int)')
```csharp
public TinyLife.Objects.Food Construct(TinyLife.World.Map map, TinyLife.Skills.Quality quality, System.TimeSpan expirationTime, int servingSize, System.Guid creator=default(System.Guid), System.Nullable<System.Guid> id=null);
```
#### Parameters
<a name='TinyLife_Skills_FoodType_Construct(TinyLife_World_Map_TinyLife_Skills_Quality_System_TimeSpan_int_System_Guid_System_Nullable_System_Guid_)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map
  
<a name='TinyLife_Skills_FoodType_Construct(TinyLife_World_Map_TinyLife_Skills_Quality_System_TimeSpan_int_System_Guid_System_Nullable_System_Guid_)_quality'></a>
`quality` [Quality](Quality 'TinyLife.Skills.Quality')  
The quality that the food should have, which also affects the [FoodLeft](Food#TinyLife_Objects_Food_FoodLeft 'TinyLife.Objects.Food.FoodLeft')
  
<a name='TinyLife_Skills_FoodType_Construct(TinyLife_World_Map_TinyLife_Skills_Quality_System_TimeSpan_int_System_Guid_System_Nullable_System_Guid_)_expirationTime'></a>
`expirationTime` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The in-game time that the resulting food should expire at. This should be based on [CurrentTime](GameImpl#TinyLife_GameImpl_CurrentTime 'TinyLife.GameImpl.CurrentTime').
  
<a name='TinyLife_Skills_FoodType_Construct(TinyLife_World_Map_TinyLife_Skills_Quality_System_TimeSpan_int_System_Guid_System_Nullable_System_Guid_)_servingSize'></a>
`servingSize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The serving size
  
<a name='TinyLife_Skills_FoodType_Construct(TinyLife_World_Map_TinyLife_Skills_Quality_System_TimeSpan_int_System_Guid_System_Nullable_System_Guid_)_creator'></a>
`creator` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
An optional id of a [Person](Person 'TinyLife.Objects.Person') that created this food item
  
<a name='TinyLife_Skills_FoodType_Construct(TinyLife_World_Map_TinyLife_Skills_Quality_System_TimeSpan_int_System_Guid_System_Nullable_System_Guid_)_id'></a>
`id` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
An optional id to give to the [Food](Food 'TinyLife.Objects.Food') instance returned
  
#### Returns
[Food](Food 'TinyLife.Objects.Food')  
A new food instance with the given settings
  
<a name='TinyLife_Skills_FoodType_ConstructUnfinished(TinyLife_Objects_FurnitureType_TinyLife_World_Map_System_TimeSpan_int_System_Guid_System_Nullable_System_Guid_)'></a>
## FoodType.ConstructUnfinished(FurnitureType, Map, TimeSpan, int, Guid, Nullable&lt;Guid&gt;) Method
Constructs a new [FoodTypedItem](FoodTypedItem 'TinyLife.Objects.FoodTypedItem') furniture instance based on the passed [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')
```csharp
public TinyLife.Objects.FoodTypedItem ConstructUnfinished(TinyLife.Objects.FurnitureType container, TinyLife.World.Map map, System.TimeSpan expirationTime, int servingSize, System.Guid creator=default(System.Guid), System.Nullable<System.Guid> id=null);
```
#### Parameters
<a name='TinyLife_Skills_FoodType_ConstructUnfinished(TinyLife_Objects_FurnitureType_TinyLife_World_Map_System_TimeSpan_int_System_Guid_System_Nullable_System_Guid_)_container'></a>
`container` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') that an instance of should be returned, has to construct a [FoodTypedItem](FoodTypedItem 'TinyLife.Objects.FoodTypedItem')
  
<a name='TinyLife_Skills_FoodType_ConstructUnfinished(TinyLife_Objects_FurnitureType_TinyLife_World_Map_System_TimeSpan_int_System_Guid_System_Nullable_System_Guid_)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map
  
<a name='TinyLife_Skills_FoodType_ConstructUnfinished(TinyLife_Objects_FurnitureType_TinyLife_World_Map_System_TimeSpan_int_System_Guid_System_Nullable_System_Guid_)_expirationTime'></a>
`expirationTime` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The in-game time that the resulting food should expire at. This should be based on [CurrentTime](GameImpl#TinyLife_GameImpl_CurrentTime 'TinyLife.GameImpl.CurrentTime').
  
<a name='TinyLife_Skills_FoodType_ConstructUnfinished(TinyLife_Objects_FurnitureType_TinyLife_World_Map_System_TimeSpan_int_System_Guid_System_Nullable_System_Guid_)_servingSize'></a>
`servingSize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The serving size
  
<a name='TinyLife_Skills_FoodType_ConstructUnfinished(TinyLife_Objects_FurnitureType_TinyLife_World_Map_System_TimeSpan_int_System_Guid_System_Nullable_System_Guid_)_creator'></a>
`creator` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
An optional id of a [Person](Person 'TinyLife.Objects.Person') that created this food item
  
<a name='TinyLife_Skills_FoodType_ConstructUnfinished(TinyLife_Objects_FurnitureType_TinyLife_World_Map_System_TimeSpan_int_System_Guid_System_Nullable_System_Guid_)_id'></a>
`id` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
An optional id to give to the [Food](Food 'TinyLife.Objects.Food') instance returned
  
#### Returns
[FoodTypedItem](FoodTypedItem 'TinyLife.Objects.FoodTypedItem')  
  
<a name='TinyLife_Skills_FoodType_GetActions(int_TinyLife_Skills_FoodType_IngredientSource)'></a>
## FoodType.GetActions(int, IngredientSource) Method
Returns a set of action varieties for all [FoodType](FoodType 'TinyLife.Skills.FoodType') objects that match the given predicate  
```csharp
public static System.Collections.Generic.IEnumerable<TinyLife.Actions.ActionVariety> GetActions(int servingSize, TinyLife.Skills.FoodType.IngredientSource source);
```
#### Parameters
<a name='TinyLife_Skills_FoodType_GetActions(int_TinyLife_Skills_FoodType_IngredientSource)_servingSize'></a>
`servingSize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The serving size that should be served when using the variety
  
<a name='TinyLife_Skills_FoodType_GetActions(int_TinyLife_Skills_FoodType_IngredientSource)_source'></a>
`source` [IngredientSource](FoodType_IngredientSource 'TinyLife.Skills.FoodType.IngredientSource')  
The ingredient source to return actions for
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[ActionVariety](ActionVariety 'TinyLife.Actions.ActionVariety')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of action varieties representing food types
  
<a name='TinyLife_Skills_FoodType_GetAllContainers(int)'></a>
## FoodType.GetAllContainers(int) Method
Returns all of the [GetContainer(int)](FoodType#TinyLife_Skills_FoodType_GetContainer(int) 'TinyLife.Skills.FoodType.GetContainer(int)') furniture types that any registered food types will be stored in, based on the serving size.  
This method returns a distinct array of [GetContainer(int)](FoodType#TinyLife_Skills_FoodType_GetContainer(int) 'TinyLife.Skills.FoodType.GetContainer(int)') instances of all [Types](FoodType#TinyLife_Skills_FoodType_Types 'TinyLife.Skills.FoodType.Types').  
```csharp
public static TinyLife.Objects.FurnitureType[] GetAllContainers(int servingSize);
```
#### Parameters
<a name='TinyLife_Skills_FoodType_GetAllContainers(int)_servingSize'></a>
`servingSize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The serving size
  
#### Returns
[FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
All food containers for the given serving size
  
<a name='TinyLife_Skills_FoodType_GetContainer(int)'></a>
## FoodType.GetContainer(int) Method
Returns the container that this food type should be stored in based on the serving size.  
For custom food types, this method can be overrided to use custom containers with it.  
It is expected that the constructed type of the returned [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') is or extends [Food](Food 'TinyLife.Objects.Food').  
```csharp
public virtual TinyLife.Objects.FurnitureType GetContainer(int servingSize);
```
#### Parameters
<a name='TinyLife_Skills_FoodType_GetContainer(int)_servingSize'></a>
`servingSize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The serving size
  
#### Returns
[FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The furniture type that this food type should be stored in
#### Exceptions
[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Thrown by default if this food type [IsInGlass](FoodType#TinyLife_Skills_FoodType_IsInGlass 'TinyLife.Skills.FoodType.IsInGlass') and the serving size is greater than 1
  
<a name='TinyLife_Skills_FoodType_GetEmptyContainer()'></a>
## FoodType.GetEmptyContainer() Method
Returns the container that should be spawned if the [GetContainer(int)](FoodType#TinyLife_Skills_FoodType_GetContainer(int) 'TinyLife.Skills.FoodType.GetContainer(int)') of this food type becomes empty.  
For custom food types, this method can be overrided to use custom containers with it.  
```csharp
public virtual TinyLife.Objects.FurnitureType GetEmptyContainer();
```
#### Returns
[FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The empty container for this food type
  
<a name='TinyLife_Skills_FoodType_GetPrice(int)'></a>
## FoodType.GetPrice(int) Method
Returns the price of this food type, based on the amount of servings provided  
```csharp
public float GetPrice(int servingSize);
```
#### Parameters
<a name='TinyLife_Skills_FoodType_GetPrice(int)_servingSize'></a>
`servingSize` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The amount of servings to get the price for
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The price for this food type
  
<a name='TinyLife_Skills_FoodType_Register(TinyLife_Skills_FoodType)'></a>
## FoodType.Register(FoodType) Method
Registers a new [FoodType](FoodType 'TinyLife.Skills.FoodType') with the given settings  
```csharp
public static void Register(TinyLife.Skills.FoodType type);
```
#### Parameters
<a name='TinyLife_Skills_FoodType_Register(TinyLife_Skills_FoodType)_type'></a>
`type` [FoodType](FoodType 'TinyLife.Skills.FoodType')  
The food type to register
  
  
