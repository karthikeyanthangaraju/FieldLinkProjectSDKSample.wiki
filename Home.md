# TFLX Job 

FieldLink - TFLX job will be created and modified using the Trimble.FieldLink.Job library. 
JobService is the class used to open an existing job OR create a new project. The below code will describe TFLX job open and creation. OpenJob method will return the IJob interface object 
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-7dc97b36-7fff-4481-aa44-b809a7c03d76"><div dir="ltr" style="margin-left:42.75pt;" align="left">

Job - Openvar jobPath = @“C:\Projects\Sample1-Open.Tflx”var jobservice = new JobService(); return jobservice.OpenJob(jobPath);
--


</div><br /></b><!--EndFragment-->
</body>
</html>

