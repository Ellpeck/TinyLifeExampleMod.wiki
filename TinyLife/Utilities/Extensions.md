# [Extensions](./Extensions.md)

Namespace: [TinyLife]() > [Utilities]()

Assembly: Tiny Life.dll

## Summary
A set of extensions for dealing with various things required by Tiny Life.

## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AddHoverAnimation ( [`Button`](./Extensions.md) ) | Adds a hover animation to the given [Button](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Ui/Elements/Button.md).  The hover animation will automatically start playing when the mouse enters the button. | 
| BothCompleted ( [`CompletionType`](./Extensions.md), [`Func`](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1)\<[`CompletionType`](./Extensions.md)> ) |  | 
| BothValid ( [`CanExecuteResult`](./Extensions.md), [`Func`](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1)\<[`CanExecuteResult`](./Extensions.md)> ) |  | 
| GetDecorativeRating ( [`Quality`](./../Skills/Quality.md) ) | Returns the decorative rating of an object with the given [Quality](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Quality.md).  The returned values are as follows:  [Terrible](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Quality.md): -2,  [Good](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Quality.md): 1,  [Great](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Quality.md): 1,  [Perfect](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Quality.md): 2,  [Masterpiece](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Quality.md): 3,  Else: 0. | 
| GetOpposite ( [`GenealogyType`](./../GenealogyType.md) ) | Returns the opposite of the given [GenealogyType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GenealogyType.md).  The "opposite" is the relationship that the other partner of this [GenealogyType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GenealogyType.md) will have.  For example, the opposite of [Parent](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GenealogyType.md) is [Child](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GenealogyType.md) and vice versa. | 
| GetPriceModifier ( [`Quality`](./../Skills/Quality.md) ) | Returns a multiplier that an object's price should be multiplied with based on the given [Quality](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Quality.md). | 
| IsVertical ( [`Direction2`](./Extensions.md) ) | Returns whether the passed direction is considered vertical.  A vertical direction is [Up](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Misc/Direction2.md) and [Down](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Misc/Direction2.md). All other directions return false. | 
| JsonCopy ( [`T`](./Extensions.md) ) | Copies the given object using the [Serializer](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/SaveHandler.md). | 
| OneCompleted ( [`CompletionType`](./Extensions.md), [`Func`](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1)\<[`CompletionType`](./Extensions.md)> ) |  | 
| RotateBy ( [`Direction2`](./Extensions.md), [`Direction2`](./Extensions.md), [`Direction2`](./Extensions.md) ) | Rotates the given direction by a given reference direction. | 
| ToLocalizedString ( [`Quality`](./../Skills/Quality.md) ) | Returns a localized string for the given [Quality](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Quality.md). | 
| ToScreenPos ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Converts the given world-space position into a draw-space position | 
| ToSellingPriceString ( [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) | Returns a string of the structure "$0.##" that displays the given value as a price in dollars. | 
| ToWallSide ( [`Direction2`](./Extensions.md) ) | Returns an integer that represents the given [Direction2](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Misc/Direction2.md) as a side of a [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md).  Specifically, [Up](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Misc/Direction2.md) and [Left](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Misc/Direction2.md) return 0, any other directions return 1. | 
| ToWorking ( [`Pose`](./Extensions.md) ) |  | 
| ToWorldPos ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2) ) | Converts the given draw-space position into a world-space position | 


