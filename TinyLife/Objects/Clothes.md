# [Clothes](./Clothes.md)

Namespace: [TinyLife]() > [Objects]()

Assembly: Tiny Life.dll

Implements [IPricedObject](./../World/IPricedObject.md)

## Summary
A set of information and a registry for clothing items (and hair) that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can wear.  Custom clothes can be registered using [Clothes)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes/Register(TinyLife/Objects/Clothes).md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Clothes ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`ClothesLayer`](./ClothesLayer.md), [`TextureRegion`](./Clothes.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`TextureRegion`](./Clothes.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`ColorScheme`](./Clothes.md)[] ) |  | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Colors | The set of [ColorScheme](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Utilities/ColorScheme.md)s that this clothes item can have its colors selected from.  The color scheme at index i will be mapped to the [TextureRegions](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes.md) entry at index i. | 
| Icon | The character creator icon for this object, which represents the category / theme / mod that it comes from.  If this value is nonnull, the icon will be displayed in the corner of the character creator button for this object. | 
| Layer | The [ClothesLayer](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ClothesLayer.md) that this clothes item should render on | 
| Name | The name of this clothes item.  Since this is used for the [Types](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes.md) registry, the name must be unique across mods. | 
| NonBuyable | This value determines whether this clothes item can be bought in the character creator.  If this value is false, the only way for this clothes item to be visible in the character creator is by adding it to the [ClothesStorage](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Household.md). | 
| Price | The price of this piece of clothing.  Use [GetPrice](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes/GetPrice.md) to retrieve this value for consistency. | 
| TextureRegions | The [TextureRegion](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Textures/TextureRegion.md) that this clothes item uses in the world.  The texture region specified in the constructor only needs to cover the top left animation frame of the [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md), any remaining frames will automatically be gathered.  Multiple layers will be gathered if [Colors](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes.md) has multiple entries. Each new layer will be gathered to the right of the passed region's area. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| GetPrice (  ) |  | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Layers | A set of all valid [ClothesLayer](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ClothesLayer.md) values | 
| ReferencePrice | The reference price for a piece of clothing.  When clothes items are randomly chosen for a new [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md), the items chosen will be guaranteed to have a price equal to or below this value. | 
| Types | A registry that contains all [Clothes](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes.md) in the game and all mods | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Register ( [`Clothes`](./Clothes.md) ) | Register the given clothes instance to the [Types](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes.md) registry | 


