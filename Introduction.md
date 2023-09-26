## TFLX Job
* FieldLink - TFLX job will be created and modified using the Trimble.FieldLink.Job library. 
* JobService is the class used to open an existing job OR create a new project. The below code will describe TFLX job open and creation. OpenJob method will return the IJob interface object 

`var jobPath = @“C:\Projects\Sample1-Open.Tflx”`

`var jobservice = new JobService();`

 `return jobservice.OpenJob(jobPath);`


***

