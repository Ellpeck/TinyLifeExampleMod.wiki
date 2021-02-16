# [Job](./Job.md)

Namespace: [TinyLife]() > [Goals]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./Job.md)

## Summary
A job is a kind of work that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/Job.md) can have.  The person's current job is accessible using [Job](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md).  A job instance is constructed from its underlying [JobType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/JobType.md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Job ( [`JobType`](./JobType.md), [`Person`](./../Objects/Person.md) ) | Creates a new job from the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Type | The underlying [JobType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/JobType.md) that this job results from | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CurrentHourlyPay | The amount of tiny bucks that this job pays per hour. This is based on [HourlyPay](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/JobType.md) and the current [Level](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/Job.md). | 
| Level | The current level that this job is at.  Note that the default level is 0, and the level goes up to a maximum of 9. | 
| Performance | This job's current performance, ranging from 0 to 1, representing the percentage of work performance.  The default value is 0.5. | 
| Person | The [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/Job.md) that currently has this job | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AddLevel ( [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32) ) | Adds (or removes) the given amount of levels to this job's [Level](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/Job.md).  Note that the level value is automatically clamped between 0 and 9, inclusively. | 
| AddPerformance ( [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) | Adds (or removes) the given amount of performance to this job's [Performance](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/Job.md).  If the total [Performance](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/Job.md) rolls over (below 0 or above 1), [Int32)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/Job/AddLevel(System/Int32).md) is called and the performace is reset accordingly. | 
| Update ( [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan) ) | Updates this job, changing the [Performance](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/Job.md) and [Level](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/Job.md) according to this job's person's current actions.  This is called in [GameSpeed)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person/Update(Microsoft/Xna/Framework/GameTime,System/TimeSpan,TinyLife/GameSpeed).md). | 
| Validate ( [`Person`](./../Objects/Person.md) ) |  | 


