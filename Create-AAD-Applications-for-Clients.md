We will create three client applications (there are different identities in AAD).  We will assign each client application a different role to use when accessing the Api.  

Note the ClientConsoleApplication stores the identity for each of the client applications and accesses the Api with each identity in turn, and outputs the results.

## Create APIPermissionDemoClient1

Logon to the Azure portal.  Select the Azure AD where you want to register your applications, and click **New application registration** at the top of the screen.

![Create client applicaiton1](https://xekinadev.blob.core.windows.net/blogimages/ApiPermissionDemoClient1-Create.jpg)