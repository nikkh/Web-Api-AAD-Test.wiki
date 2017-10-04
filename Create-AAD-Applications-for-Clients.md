We will create three client applications (there are different identities in AAD).  We will assign each client application a different role to use when accessing the Api.  

Note the ClientConsoleApplication stores the identity for each of the client applications and accesses the Api with each identity in turn, and outputs the results.

## Create APIPermissionDemoClient1

Logon to the Azure portal.  Select the Azure AD where you want to register your applications, and click **New application registration** at the top of the screen.

![Create APIPermissionDemoClient1](https://xekinadev.blob.core.windows.net/blogimages/ApiPermissionDemoClient1-Create.jpg)

Select your newly created application and look at the settings.  Make a note of the **Application Id**.  This will be used in your settings for the ClientConsoleApplication.

![Create APIPermissionDemoClient1](https://xekinadev.blob.core.windows.net/blogimages/ApiPermissionDemoClient1-Properties2.jpg)

`<add key="client1" value="<ClientId for ApiPermissionDemoApp1>,<ClientSecret for ApiPermissionDemoApp1>"/>`

[More details can be found here](Storing-your-secrets-in-external-files).



