#### [Tiny Life](Home 'Home')
## TinyLife.Goals Namespace
### Classes

***
[Job](Job 'TinyLife.Goals.Job')

A job is a kind of work that a [Person](Job#TinyLife_Goals_Job_Person 'TinyLife.Goals.Job.Person') can have.  
The person's current job is accessible using [Job](Person#TinyLife_Objects_Person_Job 'TinyLife.Objects.Person.Job').  
A job instance is constructed from its underlying [JobType](JobType 'TinyLife.Goals.JobType').  

***
[JobType](JobType 'TinyLife.Goals.JobType')

A job type is a singleton containing various kinds of data for a [Job](Job 'TinyLife.Goals.Job') instance.  
New jobs can be registered using [Register(JobType)](JobType#TinyLife_Goals_JobType_Register(TinyLife_Goals_JobType) 'TinyLife.Goals.JobType.Register(TinyLife.Goals.JobType)').  

***
[Project](Project 'TinyLife.Goals.Project')

A project is a thing that can be done, saved, completed and monetized by a [Person](Project#TinyLife_Goals_Project_Person 'TinyLife.Goals.Project.Person').  
A project should be used for actions like writing and programming, where there isn't a physical, [MapObject](MapObject 'TinyLife.Objects.MapObject')-based representation of the projecgt in the world (like with paintings).  
### Structs

***
[Project.ActionSettings](Project_ActionSettings 'TinyLife.Goals.Project.ActionSettings')

A struct that represents a set of settings for [CreateActions(ActionSettings)](Project#TinyLife_Goals_Project_CreateActions(TinyLife_Goals_Project_ActionSettings) 'TinyLife.Goals.Project.CreateActions(TinyLife.Goals.Project.ActionSettings)')
