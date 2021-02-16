# [JobType](./JobType.md)

Namespace: [TinyLife]() > [Goals]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./JobType.md)

## Summary
A job type is a singleton containing various kinds of data for a [Job](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/Job.md) instance.  New jobs can be registered using [JobType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/JobType/Register(TinyLife/Goals/JobType).md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| JobType ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Range`](./JobType.md)\<[`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)>, [`DayOfWeek`](https://docs.microsoft.com/en-us/dotnet/api/System.DayOfWeek)[] ) | Creates a new job type with the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| HourlyPay | The amount of dollars that being at the job for an hour pays.  In [WorkAction](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/WorkAction.md), this is automatically added to the household funds. | 
| Name | The name of this job type | 
| OffWorkDays | A set of [DayOfWeek](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/DayOfWeek.md) values which are days off of this job.  On [Weekday](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md)s contained in this list, the [WorkHours](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/JobType.md) don't apply. | 
| WorkHours | A [Range](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/Range.md) of hours that this job requires each day.  Note that the [Min](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MonoGame/Extended/Range-1.md) value is inclusive, but the [Max](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MonoGame/Extended/Range-1.md) value is exclusive. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Construct ( [`Person`](./../Objects/Person.md) ) | Creates a new [Job](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/Job.md) from this type's information | 
| GetDisplayName ( [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)> ) | Returns the display name of this [JobType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/JobType.md), based on the given `level`.  If no level is given, the job's regular name, without the level-based suffix, is returned. | 
| IsTimeToWork ( [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan)> ) | Returns whether the given time (or the game's current time) is in the bounds of [WorkHours](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/JobType.md) and outside of the bounds of [OffWorkDays](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/JobType.md).  If this method returns true, [WorkAction](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/WorkAction.md) can be started. | 
| ToScheduleString (  ) | Returns a string representation of the schedule.  The string includes a line that states the [WorkHours](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/JobType.md) and a line that states the [OffWorkDays](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/JobType.md). | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Types | A registry of all [JobType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/JobType.md) instances in the game and mods.  Register new jobs using [JobType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/JobType/Register(TinyLife/Goals/JobType).md). | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Register ( [`JobType`](./JobType.md) ) | Registers the given job type to the [Types](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Goals/JobType.md) registry | 


