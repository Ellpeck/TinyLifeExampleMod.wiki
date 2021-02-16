# [ExportedLot](./ExportedLot.md)

Namespace: [TinyLife]() > [World]()

Assembly: Tiny Life.dll

Implements [IPricedObject](./IPricedObject.md)

## Summary
An exported lot is all of the relevant data of a [Lot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md) that should be exported to a file when clicking the "Export" button in the build menu.  To create an exported lot from a lot, use [Export](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot/Export.md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ExportedLot (  ) |  | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Area | The area that this lot covers in the world | 
| Furniture | The [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/ExportedLot.md) that is present on this lot | 
| Roofs | The roofs that are present on this lot | 
| Tiles | The ground tiles of this lot | 
| Type | This lot's [LotType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/LotType.md) | 
| Walls | The walls that are present on this lot | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| GetCoveredArea (  ) | Returns a [RectangleF](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Misc/RectangleF.md) that represents the area that this lot actually covers.  The area covered by this lot is always bounded by its [Area](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/ExportedLot.md), but will be smaller if there are fewer objects on the lot. | 
| GetPrice (  ) |  | 


