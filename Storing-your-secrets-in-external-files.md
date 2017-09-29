To avoid publishing any of my secrets or other sensitive information about which AAD I used, I externalised these settings. You could use [key vault](https://azure.microsoft.com/en-us/services/key-vault/).

### AppSettings for WebApiService
The AppSettings are stored in web.config.  The secret information is referenced as a file in the AppSettings element, and will be merged with those in web.config at runtime:

`<appSettings file="C:\Users\nhill\Dropbox\Settings Files\WebApiService.Settings.config">`

The settings you will need are:

  ` <add key="ida:ClientID" value="ClientId for ApiPermissionDemoService" />`

  ` <add key="ida:Password" value="ClientSecret for ApiPermissionDemoService" />`

  ` <add key="ida:Tenant" value="<your-tenant>.onmicrosoft.com" />`

  ` <add key="ida:Audience" value="https://="<your-tenant>.onmicrosoft.com/ApiPermissionDemoService" />`

### AppSettings for WebApiClientConsoleApp
The AppSettings are stored in app.config. The secret information is referenced as a file in the AppSettings element, and will be merged with those in app.config at runtime:

`<appSettings file="C:\Users\nhill\Dropbox\Settings Files\WebApiClientConsoleApp.Settings.config">`

The settings you will need are:

`<add key="client1" value="<ClientId for ApiPermissionDemoApp1>,<ClientSecret for ApiPermissionDemoApp1>"/>`

`<add key="client2" value="<ClientId for ApiPermissionDemoApp2>,<ClientSecret for ApiPermissionDemoApp2>"/>`

`<add key="client3" value="<ClientId for ApiPermissionDemoApp3>,<ClientSecret for ApiPermissionDemoApp3>"/>`

`<add key="ida:Authority" value="https://login.microsoftonline.com/="<your-tenant>.onmicrosoft.com" />`

`<add key="api:AppIdUri" value="https://="<your-tenant>.onmicrosoft.com/ApiPermissionDemoService"/`

You can either just put the settings back in the web.config and app.config if you don't intend to publish or share your code, or just update the paths to wherever you choose to put your settings.

