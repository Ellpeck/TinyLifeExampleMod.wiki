#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## WornClothes Class
WornClothes is a wrapper around [Clothes](Clothes 'TinyLife.Objects.Clothes') that additionally stores the colors and whether or not the clothes are from the [ClothesStorage](Household#TinyLife_World_Household_ClothesStorage 'TinyLife.World.Household.ClothesStorage') or not  
```csharp
public class WornClothes
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; WornClothes  
### Constructors
<a name='TinyLife_Objects_WornClothes_WornClothes(TinyLife_Objects_Clothes_int__)'></a>
## WornClothes.WornClothes(Clothes, int[]) Constructor
Creates a new worn [Clothes](Clothes 'TinyLife.Objects.Clothes') instance with the given settings  
```csharp
public WornClothes(TinyLife.Objects.Clothes type, int[] colors);
```
#### Parameters
<a name='TinyLife_Objects_WornClothes_WornClothes(TinyLife_Objects_Clothes_int__)_type'></a>
`type` [Clothes](Clothes 'TinyLife.Objects.Clothes')  
The [Clothes](Clothes 'TinyLife.Objects.Clothes') type
  
<a name='TinyLife_Objects_WornClothes_WornClothes(TinyLife_Objects_Clothes_int__)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The indices of the colors that this instance should have
  
  
### Fields
<a name='TinyLife_Objects_WornClothes_Colors'></a>
## WornClothes.Colors Field
The colors of this [Clothes](Clothes 'TinyLife.Objects.Clothes') instance.  
Each index references the color of the underlying [Type](WornClothes#TinyLife_Objects_WornClothes_Type 'TinyLife.Objects.WornClothes.Type')'s [Colors](Clothes#TinyLife_Objects_Clothes_Colors 'TinyLife.Objects.Clothes.Colors').  
The actual color can be retrieved easily using [GetColor(int)](WornClothes#TinyLife_Objects_WornClothes_GetColor(int) 'TinyLife.Objects.WornClothes.GetColor(int)').  
```csharp
public int[] Colors;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Objects_WornClothes_FromStorage'></a>
## WornClothes.FromStorage Field
This value is true if this clothes item is from the [ClothesStorage](Household#TinyLife_World_Household_ClothesStorage 'TinyLife.World.Household.ClothesStorage')
```csharp
public bool FromStorage;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_WornClothes_Type'></a>
## WornClothes.Type Field
The [Clothes](Clothes 'TinyLife.Objects.Clothes') type that these worn clothes reference  
```csharp
public readonly Clothes Type;
```
#### Field Value
[Clothes](Clothes 'TinyLife.Objects.Clothes')
  
### Methods
<a name='TinyLife_Objects_WornClothes_GetColor(int)'></a>
## WornClothes.GetColor(int) Method
Returns the [Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color') of the given layer  
```csharp
public Microsoft.Xna.Framework.Color GetColor(int layer);
```
#### Parameters
<a name='TinyLife_Objects_WornClothes_GetColor(int)_layer'></a>
`layer` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The layer to query the color for
  
#### Returns
[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')  
The color that the layer has, based on [Colors](WornClothes#TinyLife_Objects_WornClothes_Colors 'TinyLife.Objects.WornClothes.Colors')
  
<a name='TinyLife_Objects_WornClothes_Validate()'></a>
## WornClothes.Validate() Method
This method is called when this object is loaded from disk.  
```csharp
public bool Validate();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
