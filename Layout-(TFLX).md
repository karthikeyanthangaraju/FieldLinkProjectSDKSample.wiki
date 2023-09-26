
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

The TLFX job file can have DesignPoint, Arc, and Line added using the Add method of the IJob interface. See the sample code below.

<html>
<body>
<!--StartFragment-->

IJob - Add Methods | Sample Code
-- | --
Add(DesignPoint point) | var jobPath = @“C:\Projects\Sample1-Open.tflx”var jobservice = new JobService();using var job = jobservice.OpenJob(jobPath);var designPoint = DesignPoint.Create("100", 0, 0, 0, job.DefaultLayer);job.Add(designPoint);job.Save();
Add(Line line) | var jobPath = @“C:\Projects\Sample1-Open.tflx”var jobservice = new JobService();using var job = jobservice.OpenJob(jobPath);var startPoint = DesignPoint.Create("100", 0, 0, 0, job.DefaultLayer);var endPoint = DesignPoint.Create("101", 0, 0, 0, job.DefaultLayer);var line = Line.Create(startPoint, endPoint);job.Add(startPoint);job.Add(endPoint);job.Add(line);job.Save();
Add(Arc arc) | var jobPath = @“C:\Projects\Sample1-Open.tflx”var jobservice = new JobService();using var job = jobservice.OpenJob(jobPath);var startPoint = DesignPoint.Create("100", 0, 0, 0, job.DefaultLayer);var endPoint = DesignPoint.Create("101", 0, 0, 0, job.DefaultLayer);var arcPoint = DesignPoint.Create("102", 0, 0, 0, job.DefaultLayer);var arc = Arc.Create(startPoint, endPoint, arcPoint);job.Add(startPoint);job.Add(endPoint);job.Add(arcPoint);
Add(Layer layer) | var jobPath = @“C:\Projects\Sample1-Open.tflx”var jobservice = new JobService();using var job = jobservice.OpenJob(jobPath);var layer = Layer.Create("test");job.Add(layer);job.Save();

<!--EndFragment-->
</body>
</html>