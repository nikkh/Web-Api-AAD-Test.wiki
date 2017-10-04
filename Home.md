# What does this sample do?

## WebApiService
This is an aspnet WebAPI project that has 5 controllers.  The only method implemented is get.  The 5 controllers don't actually do anything, but just return a string representing which controller it is, and the date and time of invocation.  The WebAPI is linked to an Azure Active Directory (AAD) application.  The different operations in the Api are either publically accessible, protected so that you must any clients must be authenticated with AAD, or protected so that the clients must be both authenticated and a member of a certain role.

## WebApiClientConsoleApp
This is a console application that is a client of the WebApiService.  This application can use up to 3 different AAD Applications, each of which have different permissions to the WebApiService.  The application retrieves the AAD ClientId and ClientSecret for each application in turn, and obtains a bearer token from AAD.  Since the applications have different permissions, this means that different roles are in the token.  When a request reaches the WebApiService then the behaviour is different based on which application the token was issued for.  Consequently the application reports what it is about to do, what the expected results are for the operation and what the actual result was. 

IF you are interested to try it out see [running the application](Running-the-application). I hope this helps with the set-up for application permissions.

