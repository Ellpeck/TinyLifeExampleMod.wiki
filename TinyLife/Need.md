# [Need](./Need.md)

Namespace: [TinyLife]()

Assembly: Tiny Life.dll

## Summary
A need is a desire that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can have to a given extent, defined by [Value](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Need.md).  Each need is instantiated through its associated [NeedType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/NeedType.md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Need ( [`NeedType`](./NeedType.md) ) | Instantiate a new need from the given [NeedType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/NeedType.md) | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Type | The [NeedType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/NeedType.md) that this need instance originates from | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Percentage | The [Value](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Need.md) divided by [Max](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Need.md), yielding a floating point number between 0 and 1, representing the percentage fullness of this need | 
| Value | The current value of this need.  Automatically gets clamped to a number between 0 and [Max](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Need.md). | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Max | The maximum value that the [Value](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Need.md) can have | 


