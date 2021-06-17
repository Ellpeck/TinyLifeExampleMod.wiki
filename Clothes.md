#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## Clothes Class
A set of information and a registry for clothing items (and hair) that a [Person](Person 'TinyLife.Objects.Person') can wear.  
Custom clothes can be registered using [Register(Clothes)](Clothes#TinyLife_Objects_Clothes_Register(TinyLife_Objects_Clothes) 'TinyLife.Objects.Clothes.Register(TinyLife.Objects.Clothes)').  
```csharp
public class Clothes :
TinyLife.World.IPricedObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Clothes  

Implements [IPricedObject](IPricedObject 'TinyLife.World.IPricedObject')  
### Constructors
<a name='TinyLife_Objects_Clothes_Clothes(string_TinyLife_Objects_ClothesLayer_MLEM_Textures_TextureRegion_float_TinyLife_Objects_ClothesIntention_MLEM_Textures_TextureRegion_bool_TinyLife_Utilities_ColorScheme__)'></a>
## Clothes.Clothes(string, ClothesLayer, TextureRegion, float, ClothesIntention, TextureRegion, bool, ColorScheme[]) Constructor
Creates a new clothes item with the given data  
```csharp
public Clothes(string name, TinyLife.Objects.ClothesLayer layer, MLEM.Textures.TextureRegion region, float price, TinyLife.Objects.ClothesIntention intentions, MLEM.Textures.TextureRegion icon=null, bool nonBuyable=false, params TinyLife.Utilities.ColorScheme[] colors);
```
#### Parameters
<a name='TinyLife_Objects_Clothes_Clothes(string_TinyLife_Objects_ClothesLayer_MLEM_Textures_TextureRegion_float_TinyLife_Objects_ClothesIntention_MLEM_Textures_TextureRegion_bool_TinyLife_Utilities_ColorScheme__)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of this clothes item
  
<a name='TinyLife_Objects_Clothes_Clothes(string_TinyLife_Objects_ClothesLayer_MLEM_Textures_TextureRegion_float_TinyLife_Objects_ClothesIntention_MLEM_Textures_TextureRegion_bool_TinyLife_Utilities_ColorScheme__)_layer'></a>
`layer` [ClothesLayer](ClothesLayer 'TinyLife.Objects.ClothesLayer')  
The [ClothesLayer](ClothesLayer 'TinyLife.Objects.ClothesLayer') that this clothes item should render on
  
<a name='TinyLife_Objects_Clothes_Clothes(string_TinyLife_Objects_ClothesLayer_MLEM_Textures_TextureRegion_float_TinyLife_Objects_ClothesIntention_MLEM_Textures_TextureRegion_bool_TinyLife_Utilities_ColorScheme__)_region'></a>
`region` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The top left (standing frame 1) [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion') that this clothes item uses in the world
  
<a name='TinyLife_Objects_Clothes_Clothes(string_TinyLife_Objects_ClothesLayer_MLEM_Textures_TextureRegion_float_TinyLife_Objects_ClothesIntention_MLEM_Textures_TextureRegion_bool_TinyLife_Utilities_ColorScheme__)_price'></a>
`price` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The price of this piece of clothing
  
<a name='TinyLife_Objects_Clothes_Clothes(string_TinyLife_Objects_ClothesLayer_MLEM_Textures_TextureRegion_float_TinyLife_Objects_ClothesIntention_MLEM_Textures_TextureRegion_bool_TinyLife_Utilities_ColorScheme__)_intentions'></a>
`intentions` [ClothesIntention](ClothesIntention 'TinyLife.Objects.ClothesIntention')  
A set of [ClothesIntention](ClothesIntention 'TinyLife.Objects.ClothesIntention') flags that determine what this clothes item can be used for
  
<a name='TinyLife_Objects_Clothes_Clothes(string_TinyLife_Objects_ClothesLayer_MLEM_Textures_TextureRegion_float_TinyLife_Objects_ClothesIntention_MLEM_Textures_TextureRegion_bool_TinyLife_Utilities_ColorScheme__)_icon'></a>
`icon` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The character creator icon for this object, which represents the category / theme / mod that it comes from
  
<a name='TinyLife_Objects_Clothes_Clothes(string_TinyLife_Objects_ClothesLayer_MLEM_Textures_TextureRegion_float_TinyLife_Objects_ClothesIntention_MLEM_Textures_TextureRegion_bool_TinyLife_Utilities_ColorScheme__)_nonBuyable'></a>
`nonBuyable` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this item should be unable to be bought in the character creator
  
<a name='TinyLife_Objects_Clothes_Clothes(string_TinyLife_Objects_ClothesLayer_MLEM_Textures_TextureRegion_float_TinyLife_Objects_ClothesIntention_MLEM_Textures_TextureRegion_bool_TinyLife_Utilities_ColorScheme__)_colors'></a>
`colors` [ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The [ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme') that this clothes item can have its colors selected from
  
  
### Fields
<a name='TinyLife_Objects_Clothes_Colors'></a>
## Clothes.Colors Field
The set of [ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')s that this clothes item can have its colors selected from.  
The color scheme at index i will be mapped to the [TextureRegions](Clothes#TinyLife_Objects_Clothes_TextureRegions 'TinyLife.Objects.Clothes.TextureRegions') entry at index i.  
```csharp
public readonly ColorScheme[] Colors;
```
#### Field Value
[ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Objects_Clothes_Icon'></a>
## Clothes.Icon Field
The character creator icon for this object, which represents the category / theme / mod that it comes from.  
If this value is nonnull, the icon will be displayed in the corner of the character creator button for this object.  
```csharp
public readonly TextureRegion Icon;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_Objects_Clothes_Intentions'></a>
## Clothes.Intentions Field
A set of [ClothesIntention](ClothesIntention 'TinyLife.Objects.ClothesIntention') flags that determine what this clothes item can be used for.  
This value is used by [GetMatchingOutfit(ClothesIntention, float)](Person#TinyLife_Objects_Person_GetMatchingOutfit(TinyLife_Objects_ClothesIntention_float) 'TinyLife.Objects.Person.GetMatchingOutfit(TinyLife.Objects.ClothesIntention, float)').  
```csharp
public readonly ClothesIntention Intentions;
```
#### Field Value
[ClothesIntention](ClothesIntention 'TinyLife.Objects.ClothesIntention')
  
<a name='TinyLife_Objects_Clothes_Layer'></a>
## Clothes.Layer Field
The [ClothesLayer](ClothesLayer 'TinyLife.Objects.ClothesLayer') that this clothes item should render on  
```csharp
public readonly ClothesLayer Layer;
```
#### Field Value
[ClothesLayer](ClothesLayer 'TinyLife.Objects.ClothesLayer')
  
<a name='TinyLife_Objects_Clothes_Layers'></a>
## Clothes.Layers Field
A set of all valid [ClothesLayer](ClothesLayer 'TinyLife.Objects.ClothesLayer') values  
```csharp
public static readonly ClothesLayer[] Layers;
```
#### Field Value
[ClothesLayer](ClothesLayer 'TinyLife.Objects.ClothesLayer')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Objects_Clothes_Name'></a>
## Clothes.Name Field
The name of this clothes item.  
Since this is used for the [Types](Clothes#TinyLife_Objects_Clothes_Types 'TinyLife.Objects.Clothes.Types') registry, the name must be unique across mods.  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Objects_Clothes_NonBuyable'></a>
## Clothes.NonBuyable Field
This value determines whether this clothes item can be bought in the character creator.  
If this value is false, the only way for this clothes item to be visible in the character creator is by adding it to the [ClothesStorage](Household#TinyLife_World_Household_ClothesStorage 'TinyLife.World.Household.ClothesStorage').  
```csharp
public readonly bool NonBuyable;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_Clothes_Price'></a>
## Clothes.Price Field
The price of this piece of clothing.  
Use [GetPrice()](Clothes#TinyLife_Objects_Clothes_GetPrice() 'TinyLife.Objects.Clothes.GetPrice()') to retrieve this value for consistency.  
```csharp
public readonly float Price;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Objects_Clothes_ReferencePrice'></a>
## Clothes.ReferencePrice Field
The reference price for a piece of clothing.  
When clothes items are randomly chosen for a new [Person](Person 'TinyLife.Objects.Person'), the items chosen will be guaranteed to have a price equal to or below this value.  
```csharp
public const int ReferencePrice = 50;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Objects_Clothes_TextureRegions'></a>
## Clothes.TextureRegions Field
The [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion') that this clothes item uses in the world.  
The texture region specified in the constructor only needs to cover the top left animation frame of the [Person](Person 'TinyLife.Objects.Person'), any remaining frames will automatically be gathered.  
Multiple layers will be gathered if [Colors](Clothes#TinyLife_Objects_Clothes_Colors 'TinyLife.Objects.Clothes.Colors') has multiple entries. Each new layer will be gathered to the right of the passed region's area.   
```csharp
public readonly TextureRegion[] TextureRegions;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Objects_Clothes_Types'></a>
## Clothes.Types Field
A registry that contains all [Clothes](Clothes 'TinyLife.Objects.Clothes') in the game and all mods  
```csharp
public static readonly IDictionary<string,Clothes> Types;
```
#### Field Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[Clothes](Clothes 'TinyLife.Objects.Clothes')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
  
### Methods
<a name='TinyLife_Objects_Clothes_GetIntentionDescription()'></a>
## Clothes.GetIntentionDescription() Method
Returns a set of strings (split into multiple lines) that describes this clothes item's [Intentions](Clothes#TinyLife_Objects_Clothes_Intentions 'TinyLife.Objects.Clothes.Intentions') in a localized fashion  
```csharp
public System.Collections.Generic.IEnumerable<string> GetIntentionDescription();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
This clothes item's intention description
  
<a name='TinyLife_Objects_Clothes_GetIntentionMatchingOutfit(System_Collections_Generic_IEnumerable_System_Collections_Generic_IEnumerable_TinyLife_Objects_Clothes___TinyLife_Objects_ClothesIntention_float)'></a>
## Clothes.GetIntentionMatchingOutfit(IEnumerable&lt;IEnumerable&lt;Clothes&gt;&gt;, ClothesIntention, float) Method
Returns the index for an outfit that best matches the given [ClothesIntention](ClothesIntention 'TinyLife.Objects.ClothesIntention') out of all of the passed outfits.  
This method is used by [GetMatchingOutfit(ClothesIntention, float)](Person#TinyLife_Objects_Person_GetMatchingOutfit(TinyLife_Objects_ClothesIntention_float) 'TinyLife.Objects.Person.GetMatchingOutfit(TinyLife.Objects.ClothesIntention, float)') and evaluates the best match by using [GetIntentionPercentage(IEnumerable&lt;Clothes&gt;, ClothesIntention)](Clothes#TinyLife_Objects_Clothes_GetIntentionPercentage(System_Collections_Generic_IEnumerable_TinyLife_Objects_Clothes__TinyLife_Objects_ClothesIntention) 'TinyLife.Objects.Clothes.GetIntentionPercentage(System.Collections.Generic.IEnumerable&lt;TinyLife.Objects.Clothes&gt;, TinyLife.Objects.ClothesIntention)').  
```csharp
public static int GetIntentionMatchingOutfit(System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<TinyLife.Objects.Clothes>> outfits, TinyLife.Objects.ClothesIntention intention, float requiredMatchPercentage=0f);
```
#### Parameters
<a name='TinyLife_Objects_Clothes_GetIntentionMatchingOutfit(System_Collections_Generic_IEnumerable_System_Collections_Generic_IEnumerable_TinyLife_Objects_Clothes___TinyLife_Objects_ClothesIntention_float)_outfits'></a>
`outfits` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Clothes](Clothes 'TinyLife.Objects.Clothes')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of outfits, each of which is a set of clothing items
  
<a name='TinyLife_Objects_Clothes_GetIntentionMatchingOutfit(System_Collections_Generic_IEnumerable_System_Collections_Generic_IEnumerable_TinyLife_Objects_Clothes___TinyLife_Objects_ClothesIntention_float)_intention'></a>
`intention` [ClothesIntention](ClothesIntention 'TinyLife.Objects.ClothesIntention')  
The intention to match the best outfit to
  
<a name='TinyLife_Objects_Clothes_GetIntentionMatchingOutfit(System_Collections_Generic_IEnumerable_System_Collections_Generic_IEnumerable_TinyLife_Objects_Clothes___TinyLife_Objects_ClothesIntention_float)_requiredMatchPercentage'></a>
`requiredMatchPercentage` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
An optional minimum percentage that the returned outfit needs to have. If this is greater than 0, this method can return -1, meaning no outfit is sufficiently matching.
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The index in the [outfits](Clothes#TinyLife_Objects_Clothes_GetIntentionMatchingOutfit(System_Collections_Generic_IEnumerable_System_Collections_Generic_IEnumerable_TinyLife_Objects_Clothes___TinyLife_Objects_ClothesIntention_float)_outfits 'TinyLife.Objects.Clothes.GetIntentionMatchingOutfit(System.Collections.Generic.IEnumerable&lt;System.Collections.Generic.IEnumerable&lt;TinyLife.Objects.Clothes&gt;&gt;, TinyLife.Objects.ClothesIntention, float).outfits') collection that best matches the intention, or -1 if [requiredMatchPercentage](Clothes#TinyLife_Objects_Clothes_GetIntentionMatchingOutfit(System_Collections_Generic_IEnumerable_System_Collections_Generic_IEnumerable_TinyLife_Objects_Clothes___TinyLife_Objects_ClothesIntention_float)_requiredMatchPercentage 'TinyLife.Objects.Clothes.GetIntentionMatchingOutfit(System.Collections.Generic.IEnumerable&lt;System.Collections.Generic.IEnumerable&lt;TinyLife.Objects.Clothes&gt;&gt;, TinyLife.Objects.ClothesIntention, float).requiredMatchPercentage') is set and there is no sufficient match
  
<a name='TinyLife_Objects_Clothes_GetIntentionPercentage(System_Collections_Generic_IEnumerable_TinyLife_Objects_Clothes__TinyLife_Objects_ClothesIntention)'></a>
## Clothes.GetIntentionPercentage(IEnumerable&lt;Clothes&gt;, ClothesIntention) Method
Returns a value between 0 and 1 that represents how well the given set of clothes ([outfit](Clothes#TinyLife_Objects_Clothes_GetIntentionPercentage(System_Collections_Generic_IEnumerable_TinyLife_Objects_Clothes__TinyLife_Objects_ClothesIntention)_outfit 'TinyLife.Objects.Clothes.GetIntentionPercentage(System.Collections.Generic.IEnumerable&lt;TinyLife.Objects.Clothes&gt;, TinyLife.Objects.ClothesIntention).outfit')) matches the given [ClothesIntention](ClothesIntention 'TinyLife.Objects.ClothesIntention').  
For a person, this method is used by [GetMatchingOutfit(ClothesIntention, float)](Person#TinyLife_Objects_Person_GetMatchingOutfit(TinyLife_Objects_ClothesIntention_float) 'TinyLife.Objects.Person.GetMatchingOutfit(TinyLife.Objects.ClothesIntention, float)').  
```csharp
public static float GetIntentionPercentage(System.Collections.Generic.IEnumerable<TinyLife.Objects.Clothes> outfit, TinyLife.Objects.ClothesIntention intention);
```
#### Parameters
<a name='TinyLife_Objects_Clothes_GetIntentionPercentage(System_Collections_Generic_IEnumerable_TinyLife_Objects_Clothes__TinyLife_Objects_ClothesIntention)_outfit'></a>
`outfit` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Clothes](Clothes 'TinyLife.Objects.Clothes')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The outfit whose intention percentage to query
  
<a name='TinyLife_Objects_Clothes_GetIntentionPercentage(System_Collections_Generic_IEnumerable_TinyLife_Objects_Clothes__TinyLife_Objects_ClothesIntention)_intention'></a>
`intention` [ClothesIntention](ClothesIntention 'TinyLife.Objects.ClothesIntention')  
The intention to match the outfit to
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The intention match percentage, between 0 and 1
  
<a name='TinyLife_Objects_Clothes_GetPrice()'></a>
## Clothes.GetPrice() Method
Returns the price that this object can be bought or sold for.  
Note that, like in the case of the [Painting](Painting 'TinyLife.Objects.Painting'), the returned price isn't necessarily the full price that the object can be sold for. Instead, the price returned here should be the price that this object has when bought or sold from the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') or similar.  
```csharp
public float GetPrice();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The object's price

Implements [GetPrice()](IPricedObject#TinyLife_World_IPricedObject_GetPrice() 'TinyLife.World.IPricedObject.GetPrice()')  
  
<a name='TinyLife_Objects_Clothes_Register(TinyLife_Objects_Clothes)'></a>
## Clothes.Register(Clothes) Method
Register the given clothes instance to the [Types](Clothes#TinyLife_Objects_Clothes_Types 'TinyLife.Objects.Clothes.Types') registry  
```csharp
public static void Register(TinyLife.Objects.Clothes clothes);
```
#### Parameters
<a name='TinyLife_Objects_Clothes_Register(TinyLife_Objects_Clothes)_clothes'></a>
`clothes` [Clothes](Clothes 'TinyLife.Objects.Clothes')  
The clothes to register
  
  
