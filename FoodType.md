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
<a name='TinyLife_Skills_FoodType_FoodType(string_int_int_int_bool)'></a>
## FoodType.FoodType(string, int, int, int, bool) Constructor
Creates a new food type with the given settings  
```csharp
public FoodType(string name, int requiredCookingLevel, int price, int foodAmount, bool needsCooking=true);
```
#### Parameters
<a name='TinyLife_Skills_FoodType_FoodType(string_int_int_int_bool)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The food type's name
  
<a name='TinyLife_Skills_FoodType_FoodType(string_int_int_int_bool)_requiredCookingLevel'></a>
`requiredCookingLevel` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The required cooking skill level
  
<a name='TinyLife_Skills_FoodType_FoodType(string_int_int_int_bool)_price'></a>
`price` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The price to prepare this food type
  
<a name='TinyLife_Skills_FoodType_FoodType(string_int_int_int_bool)_foodAmount'></a>
`foodAmount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The amount of food points that this food gives
  
<a name='TinyLife_Skills_FoodType_FoodType(string_int_int_int_bool)_needsCooking'></a>
`needsCooking` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this food item needs to be cooked on a stove
  
  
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
  
<a name='TinyLife_Skills_FoodType_NeedsCooking'></a>
## FoodType.NeedsCooking Field
Whether or not this food item needs to be cooked on a stove to be created.  
If this value is false, the food will instantly go from being on a cutting board to being finished.  
```csharp
public readonly bool NeedsCooking;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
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
<a name='TinyLife_Skills_FoodType_DisplayName'></a>
## FoodType.DisplayName Property
This food type's [Name](FoodType#TinyLife_Skills_FoodType_Name 'TinyLife.Skills.FoodType.Name'), but localized using [Food](LnCategory#TinyLife_LnCategory_Food 'TinyLife.LnCategory.Food')
```csharp
public string DisplayName { get; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
### Methods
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
  
  
