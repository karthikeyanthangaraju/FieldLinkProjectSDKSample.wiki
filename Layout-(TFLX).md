
* A job for FieldLink's TFLX layout will be created and edited through the Trimble.FieldLink.Job library.
* JobService is the class used to either open an existing job or create a new one. The following code describes how to open or create a TFLX job, and the OpenJob method returns an IJob interface object.

**_Job - Open_**

If you want to access a project that already exists, you can utilize the JobService class "OpenJob" method.

`var jobPath = @“C:\Projects\Sample1-Open.tflx”`

`var jobservice = new JobService();`

`return jobservice.OpenJob(jobPath);`

**_Job - Create_**

The JobService class will utilize the OpenJob method to create a project, specifying the project path as a parameter.

`var jobPath = @“C:\Projects\Sample-2-Create.tflx”`

`var jobservice = new JobService();`

`return jobservice.OpenJob(jobPath);`