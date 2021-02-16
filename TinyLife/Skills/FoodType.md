# [FoodType](./FoodType.md)

Namespace: [TinyLife]() > [Skills]()

Assembly: Tiny Life.dll

## Summary
A food type is a type of dish that can be cooked using [GetIngredients](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType.md).  Food types store information such as their name and texture, but also the cooking level that is required to make them.  Food types are registered using [FoodType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/FoodType/Register(TinyLife/Skills/FoodType).md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| FoodType ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Creates a new food type with the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| FoodAmount | The amount of food points that this food gives.  This is passed to [FoodLeft](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Food.md) when a dish is created.  For reference, the mac and cheese dish has a food amount of 100. | 
| Name | This food type's name | 
| NeedsCooking | Whether or not this food item needs to be cooked on a stove to be created.  If this value is false, the food will instantly go from being on a cutting board to being finished. | 
| Price | The price that creating this food type has | 
| RequiredCookingLevel | The level of the [Cooking](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillType.md) skill that is required to prepare this dish | 
| Texture | This food type's texture region.  The texture is loaded from the [GetCustomFurnitureTextures](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/Mod/GetCustomFurnitureTextures.md) as "Food[Name](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/FoodType.md)"  Since the plate will automatically be rendered below this food type, the texture only needs to contain the dish itself. | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| DisplayName | This food type's [Name](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/FoodType.md), but localized using [Food](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/LnCategory.md) | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Types | All of the [FoodType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/FoodType.md) instances that are registered by the game and mods | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Register ( [`FoodType`](./FoodType.md) ) | Registers a new [FoodType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/FoodType.md) with the given settings | 


