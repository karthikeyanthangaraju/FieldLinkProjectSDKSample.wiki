## TFLX Job 

* FieldLink - TFLX job will be created and modified using the Trimble.FieldLink.Job library. 
* JobService is the class used to open an existing job OR create a new project. The below code will describe TFLX job open and creation. OpenJob method will return the IJob interface object 
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-4db0bb63-7fff-b37f-378e-969dca4607a2"><div dir="ltr" style="margin-left:42.75pt;" align="left">

Job - Openvar jobPath = @“C:\Projects\Sample1-Open.Tflx”var jobservice = new JobService(); return jobservice.OpenJob(jobPath);
--


</div></b><!--EndFragment-->
</body>
</html>

Same OpenJob method of the JobServices will be used to create a project. JobService class will 
create the TFLX job in the path specified as the parameter in OpenJob method 

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-cc7e717f-7fff-f1db-4350-3f2e7d6c2d6a"><div dir="ltr" style="margin-left:42.75pt;" align="left">

Job - Createvar jobPath = @“C:\Projects\Sample-2-Create.Tflx”var jobservice = new JobService(); return jobservice.OpenJob(jobPath);
--


</div><br /></b><!--EndFragment-->
</body>
</html>

* DesignPoint, Arc, Line, etc. will be added to a TLFX job file using the Add method of the IJob interface. Below sample code below describes the same 
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-297efb14-7fff-8421-10b1-10c0f4a6f447"><div dir="ltr" style="margin-left:54pt;" align="left">

IJob - Add Methods | Sample Code
-- | --
Add(DesignPoint point) | var jobPath = @“C:\Projects\Sample1-Open.Tflx”var jobservice = new JobService();using var job =  jobservice.OpenJob(jobPath);\var designPoint = DesignPoint.Create("100", 0, 0, 0, job.DefaultLayer); job.Add(designPoint);job.Save();
Add(Line line) | var jobPath = @“C:\Projects\Sample1-Open.Tflx”var jobservice = new JobService();using var job =  jobservice.OpenJob(jobPath);var startPoint = DesignPoint.Create("100", 0, 0, 0, job.DefaultLayer); var endPoint = DesignPoint.Create("101", 0, 0, 0, job.DefaultLayer); var line = Line.Create(startPoint, endPoint); job.Add(startPoint); job.Add(endPoint); job.Add(line); job.Save();
Add(Arc arc) | var jobPath = @“C:\Projects\Sample1-Open.Tflx”var jobservice = new JobService();using var job =  jobservice.OpenJob(jobPath);var startPoint = DesignPoint.Create("100", 0, 0, 0, job.DefaultLayer); var endPoint = DesignPoint.Create("101", 0, 0, 0, job.DefaultLayer); var arcPoint = DesignPoint.Create("102", 0, 0, 0, job.DefaultLayer);var arc = Arc.Create(startPoint, endPoint, arcPoint);  job.Add(startPoint); job.Add(endPoint); job.Add(arcPoint); job.Add(arc); job.Save();
Add(Layer layer) | var jobPath = @“C:\Projects\Sample1-Open.Tflx”var jobservice = new JobService();using var job =  jobservice.OpenJob(jobPath);  var layer = Layer.Create("test");  job.Add(layer); job.Save();

</div></b><!--EndFragment-->
</body>
</html>
