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
