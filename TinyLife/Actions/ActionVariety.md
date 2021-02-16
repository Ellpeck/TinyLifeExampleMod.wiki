# [ActionVariety](./ActionVariety.md)

Namespace: [TinyLife]() > [Actions]()

Assembly: Tiny Life.dll

## Summary
An action variety is a modification to a [ActionType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType.md) that represents a slightly changed version of the generic action type.  Action varieties are used, for example, by [PrepareFood](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType.md) to determine the kind of food that should be prepared.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ActionVariety ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String) ) | Creates a new action variety with the given name | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CanExecute | A function that returns whether or not this action variety can currently be chosen.  This is an extension of [CanExecute](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/TypeSettings.md) | 
| Description | A function that is called to describe this action variety in more detail.  This is used in the menu that pops up when the underlying [ActionType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType.md) is picked. | 
| DisplayName | A function that is called to describe this action variety.  This is used in the menu that pops up when the underlying [ActionType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType.md) is picked. | 
| Name | The name of this action variety | 
| PassivePriority | A function that returns the passive priority of this action variety.  This is an extension of [PassivePriority](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType/AiSettings.md) | 


