# [WallDisplay](./WallDisplay.md)
Namespace: [TinyLife]()

Assembly: Tiny Life.dll


The possible modes that a [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) and [Roof](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Roof.md) can display in.  The ordering of this enumeration is based on how much of the walls (and roofs) can be seen.

##	Enum

| Value<div><a href="#"><img width=225></a></div> | Name<div><a href="#"><img width=525></a></div> | Summary<div><a href="#"><img width=225></a></div> | 
| --- | --- | --- | 
| 0 | Roofs | A wall display that represents full walls and the roofs of buildings being displayed | 
| 1 | Up | A wall display that represents full walls, but no roofs, being displayed | 
| 2 | Auto | A wall display that represents the back walls of buildings being [Up](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/WallDisplay.md), but the front wals being [Down](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/WallDisplay.md) | 
| 3 | Down | A wall display that represents only the lowest few pixels of each wall being displayed | 


