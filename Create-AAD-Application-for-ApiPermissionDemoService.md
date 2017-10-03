Logon to the [Azure portal](https://portal.azure.com)

## Create a new Azure AD Application

Select the Azure AD where you want to register your applications, and click **New application registration** at the top of the screen. 

![New Azure Active Directory Application](https://xekinadev.blob.core.windows.net/blogimages/New-AzureAD-Application.jpg)

Enter _ApiPermissionDemoService_ as the Name, leave the Application type as _Web App / Api_ and set the Sign-on URL to _https://ApiPermissionDemoService_.  (The Sign-on URL will not be used since this is an Api).

![Create the Azure Active Directory Application](https://xekinadev.blob.core.windows.net/blogimages/Create-AAD-ApiPermissionDemoService.jpg)

## Note the Application Id

Click on the newly created application - you should see a summary page of its properties and settings.  Note down the **Application Id** for the application.  This will be used as the **ClientId** in the web.config for the Api Service.

![Note the application id](https://xekinadev.blob.core.windows.net/blogimages/ApiPermissionDemoService-noteAppId.jpg)

## Generate a key for this application

To the right of the screen click **Keys**.  Give the new key a name, specify a duration for it to be valid and press **Save**.  This will generate a new key.  Copy and save this key (you will never get the chance again).  This key will be used as the **ClientSecret** in your configuration files.

![Generate key for application](https://xekinadev.blob.core.windows.net/blogimages/ApiPermissionDemoService-generateKey2.jpg)

## Note the App Id Uri

The AppId Uri is effectively a unique identifier for this application.  It will be used by client applications to specify the identity of the service (Api) that they want to use.  A unique value is generated when you create the application, but you can override it to something more meaningful.

![Note the App Id Uril](https://xekinadev.blob.core.windows.net/blogimages/ApiPermissionDemoService-properties.jpg)

Make a note of the App Id Uri for use in you configuration files.

## Add your custom roles to the application manifest

We have now defined an AAD application.  This application will act as an identity for API.  Later we will also define applications that will serve as identities for each of our clients.  We now need to define roles in our application which we can later authorise client applications to use.  This is done by editing the application manifest associated with the application:

![Editing the application manifest](https://xekinadev.blob.core.windows.net/blogimages/ApiPermissionDemoService-editmanifest.jpg)

In the above example we define 3 roles in the application:

* All Services
* Customers
* Products

[move on to defining the client applications](Create-AAD-Applications-for-Clients)