* A job for FieldLink's TFLX layout will be created and edited through the Trimble.FieldLink.Job library.
* JobService is the class used to either open an existing job or create a new one. The following code describes how to open or create a TFLX job, and the OpenJob method returns an IJob interface object.

_### Job - Open_

`var jobPath = @“C:\Projects\Sample1-Open.tflx”`

`var jobservice = new JobService();`

`return jobservice.OpenJob(jobPath);`

