# [WornClothes](./WornClothes.md)

Namespace: [TinyLife]() > [Objects]()

Assembly: Tiny Life.dll

## Summary
WornClothes is a wrapper around [Clothes](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes.md) that additionally stores the colors and whether or not the clothes are from the [ClothesStorage](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Household.md) or not

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| WornClothes ( [`Clothes`](./Clothes.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[] ) | Creates a new worn [Clothes](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes.md) instance with the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Colors | The colors of this [Clothes](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes.md) instance.  Each index references the color of the underlying [Type](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/WornClothes.md)'s [Colors](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes.md).  The actual color can be retrieved easily using [Int32)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/WornClothes/GetColor(System/Int32).md). | 
| FromStorage | This value is true if this clothes item is from the [ClothesStorage](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Household.md) | 
| Type | The [Clothes](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Clothes.md) type that these worn clothes reference | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| GetColor ( [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32) ) | Returns the [Color](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Color.md) of the given layer | 
| Validate (  ) | This method is called when this object is loaded from disk. | 


