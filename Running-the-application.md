Firstly, clone or download this repository, load the project in Visual Studio and ensure the project builds.  

Then you will need to create your AAD Applications.  You can create an AAD [here](https://account.windowsazure.com/organization). If you have an AAD and you have permissions to register applications then great, otherwise you [you can learn everything you need to know](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-create-service-principal-portal).

You will need to create 4 applications:

1. ApiPermissionDemoService (which will represent the api) [detailed instructions](Create-AAD-Application-for-ApiPermissionDemoService)
1. ApiPermissionDemoClient1
1. ApiPermissionDemoClient2
1. ApiPermissionDemoClient3

The last three applications represent the 3 different client applications which all have different permissions to use the API [detailed instructions](Create-AAD-Applications-for-Clients).

Once you are done, for each application you should have noted:

* ClientId
* ClientSecret
* AppiIDUrl

and for the clients you have assigned the correct permissions and 'granted' them.  Next you should [store your secrets in external files](Storing-your-secrets-in-external-files).

That's it.  You can now run the sample and you should see the output with the expected results and actual results:

![Sample Results](https://xekinadev.blob.core.windows.net/blogimages/Web-Api-AAD-Test-Results2.jpg)



 




 