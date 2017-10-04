We will create three client applications (there are different identities in AAD).  We will assign each client application a different role to use when accessing the Api.  

Note the ClientConsoleApplication stores the identity for each of the client applications and accesses the Api with each identity in turn, and outputs the results.

## Create APIPermissionDemoClient1

Logon to the Azure portal.  Select the Azure AD where you want to register your applications, and click **New application registration** at the top of the screen.

![Create APIPermissionDemoClient1](https://xekinadev.blob.core.windows.net/blogimages/ApiPermissionDemoClient1-Create.jpg)

### Record Application Id

Select your newly created application and look at the settings.  Make a note of the **Application Id**.  This will be used in your settings for the ClientConsoleApplication.

![View APIPermissionDemoClient1 settings](https://xekinadev.blob.core.windows.net/blogimages/ApiPermissionDemoClient1-Properties2.jpg)

### Generate Key

Next choose the **Keys** option.  Generate a new key.  Record the key for use in your settings for the ClientConsoleApplication.

![Generate key for APIPermissionDemoClient1](https://xekinadev.blob.core.windows.net/blogimages/ApiPermissionDemoClient1-GenerateKey.jpg)

### Manage Required Permissions

This is a key stage of the sample.  You now access the required permissions for your newly created application.  You are presented with a list of existing permissions (which will include permissions to AAD).  

![Generate key for APIPermissionDemoClient1](https://xekinadev.blob.core.windows.net/blogimages/ApiPermissionDemoClient1-RequiredPermissions.jpg)

You can then add permissions to the ApiPermissionDemoService Api. Click add and search for 'Api'.  _Api is not a special word, its just 3 characters from the name of the service._ Select **ApiPermissionDemoService **

![Search for target Api](https://xekinadev.blob.core.windows.net/blogimages/ApiPermissionDemoClient1-RequiredPermissions-Add.jpg)

Next, select the permissions that the Client application should have to the Api we have developed.  You should see that the roles we defined in the application manifest for the service Api are now available to assign to your client application.  For the first client application select **Products**.

![Select permissions for APIPermissionDemoClient1](https://xekinadev.blob.core.windows.net/blogimages/ApiPermissionDemoClient1-RequiredPermissions-EnableAccess.jpg)

## Create APIPermissionDemoClient2

Repeat the process above for **APIPermissionDemoClient2**.  When assigning permissions assign to the role **Customers**

![Select permissions for APIPermissionDemoClient2](https://xekinadev.blob.core.windows.net/blogimages/ApiPermissionDemoClient2-RequiredPermissions-Add.jpg)

## Create APIPermissionDemoClient3

![Select permissions for APIPermissionDemoClient3](https://xekinadev.blob.core.windows.net/blogimages/ApiPermissionDemoClient3-RequiredPermissions-Add.jpg)

Repeat the process above for **APIPermissionDemoClient3**.  When assigning permissions assign to the role **All Services**

## Updating settings for WebApiClientConsoleApp

`<add key="client1" value="<**Client Id for ApiPermissionDemoApp1**>,<ClientSecret for ApiPermissionDemoApp1>"/>`

The above example for the is for the first client application.  You will need to add similar settings for the other client applications. [More details can be found here](Storing-your-secrets-in-external-files).  Note that the pattern of using a List<string> for Client Ids and Secrets is not standard, and is only used because our WebApiClientConsoleApp assumes the identity of 3 client applications in turn.





