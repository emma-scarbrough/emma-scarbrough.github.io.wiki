Used for looking up objects in Azure Active Directory.

[Microsoft Graph Explorer](https://developer.microsoft.com/en-us/graph/graph-explorer)
[Use Microsoft Graph](https://learn.microsoft.com/en-us/graph/use-the-api)

----
## Implementing Microsoft Graph in a .NET API
The task was to configure the API for role-based security according to the Active Directory group the requestor belongs to. Easy, I thought. There's a well-documented way of adding various authentication methods to .NET and using the Authorize annotations to control access.

The problem we had is the system was configured to use JWT for authentication, and the token didn't include the requestor's Azure AD group ID. This meant we needed to extract the username from the token, then somehow use Microsoft Graph API to get the group ID from its Azure Active Directory profile.

Easy,  initially thought. It should just be a matter of adding the usual Authorize annotations to a few base controller methods.

I probably spoke too soon. My idea of authentication and authorisation works with ASP.NET MVC applications that users interact with directly. The situation is different for a .NET API that's used by a Node.js application. In this case, users don't authenticate themselves directly with the API, but instead with the application that's using it. The latter has an App Registration in Azure Active Directory, and uses that to fetch a JSON Web Token, which it passes to the API. Also, the users' Active Directory groups weren't included in the JWT, so they can't merely be extracted from that.

I need to use something called 'Microsoft Graph', which should enable our API to send REST requests to Azure Active Directory for whatever data, using an identifier that can be extracted from the JWT.


## Get the user name from the token
Set this up in Start.cs:

```
services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddMicrosoftIdentityWebApi(Configuration);
```

In the base controller, use the following to get the user name from the token:
```
string prefUser = User.Claims.FirstOrDefault(c => c.Type == "preferred_username")?.Value;
```

## Set up the requestor groups
Hard-coding the user groups isn't a good idea, so I added them in a dedicated section to my appsettings:

```JSON
"ApplicationGroups": { 
    "READ_ONLY_USERS_GROUP_ID": "924fca66-379c-4717-a558-af2e7ebc03fd",
    "COURSE_AND_MODULE_ADMIN_GROUP_ID": "ff3c1afe-ec52-4937-8908-52286b91c9b9",
    "STATIC_DATA_ADMIN_GROUP_ID": "c038b691-c965-46ac-a6bb-00937de091d0",
    "SUPER_ADMIN_GROUP_ID": "854c0e07-c4a3-4193-aafa-58a434833bb3"
}
```

We need a handler class with a method of reading the application groups from the appsettings:

```CS
public static List<ApplicationGroups> GetApplicationGroups() 
{
    List<ApplicationGroups> groupsList = new List<ApplicationGroups>();

    var thisConfig = Utils.GetConfig().AsEnumerable();
    var applicationGroups = thisConfig.Where(o =>o.Key.Contains("ApplicationGroups") && o.Value != null).ToList();
    ...
    Create list of discovered IDs
    ...
    return groupsList;
}
```

## The Graph API Handler/Client
This method (GetRequestorGroup()) creates an instance of GraphServiceClient() and gets the user groups for the Active Directory identifier (requestorName that was extracted from the JWT:

```CS
public static async Task<string> GetRequestorGroup(string requestorName) 
{
    ...
}
```

In order to initialise GraphServiceClient(), we need to give it the credentials and the scope to perform the lookup:

```CS
string resourceURI = "https://graph.microsoft.com/";
var scopes = new[] { resourceURI + "Users.Read.All" + "/.default" };

var tenantId = thisConfig.Where(o => o.Key == "AzureAd:TenantId").FirstOrDefault().Value.ToString();
var clientId = thisConfig.Where(o => o.Key == "AzureAd:ClientId").FirstOrDefault().Value.ToString();
var clientSecret = thisConfig.Where(o => o.Key == "AzureAd:ClientSecret").FirstOrDefault().Value.ToString();

var options = new TokenCredentialOptions
{
      AuthorityHost = AzureAuthorityHosts.AzurePublicCloud
};
```

Initialise the above as a ClientSecretCredential object:

```
ClientSecretCredential clientSecretCredential = new ClientSecretCredential(tenantId, clientId, clientSecret, options);
```

And initialise the GraphServiceClient itself:

```
GraphServiceClient graphClient = new GraphServiceClient(clientSecretCredential, scopes);
```

Using the GraphServiceClient to make a request:

```CS
var user = graphClient.Users[requestorName];
var adGroups = graphClient.Groups.GetAsync().Result;
var result = adGroups;
```

If the GraphServiceClient is unable to perform the request, it's pretty good at returning exception messages that indicate where the problem is, even if one of the credential values is incorrect. The problem I ran into appears to have something to do with the API being unauthorised to get the data it needs from Active Directory.


### API Permissions and App Registration Problem
The App Registration for the requesting API requires the following permissions:
- Directory.Read.All
- User.Read.All
- User.ReadBasic.All
- User.ReadWrite.All
