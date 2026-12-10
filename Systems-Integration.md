REST APIs normally use HTTP and JSON.

There are several REST methods:
- GET
- POST
- PUT
- DELETE

Additionally, there are two methods that aren't used so frequently:
- PATCH
- QUERY

----

## Authentication Methods
- [[OAuth2]]
- Basic
- App Registration
----

## Types of Systems Integration
### .NET APIs
Basically a .NET API can be considered an MVC Web application without the view layer. It will listen for HTTP requests, route the requests to whichever controller method and return the response over HTTP. Instead of returning the HTML for a Web page, a .NET API will typically return data as a JSON payload.

A .NET API canm be deployed as a stand-alone application or as an Azure Function App.

### Azure Integration Services
See the [[Azure Integration Services]] page.

### Mulesoft
While Mulesoft applications are cumbersome and inefficient, this method is worth considering for organisations wanting to move a large number of integrations to a centralised platform.

See the [[Mulesoft]] page.

### SQL Server Integration Services
This could require SQL Server administration expertise. The official Microsoft SSIS package editor has been deprecated.

Typically these are automated SQL Server jobs that can read data from a source and sent the transformed output to a destination. Typically used as a systems integration between separate databases with different schema, where one database is being updated with records from another database.

----
## Testing APIs
The best tools I've come across for this are:
- Bruno
- cURL

### Why I'd Avoid Using Postman
I'd been using Postman since the start of my career, when it was a handy, lightweight tool that did one thing really well: Sending REST requests and capturing API responses. Eventually, it became another victim of the Silicon Valley Lifecycle ('enshittification' is such an over-used term. One particular change created a huge problem for engineers using Postman on corporate networks.

Almost all API secrets I come across have admin-like permissions attached to them, meaning anyone with access to a secret could read, write, modify and delete whatever data they wanted on whichever system. It shouldn't be that way, but anything using an API would typically need that level of access. The risk of a hacker actually exploiting that is very low, assuming the system is well-engineered, and assuming the API secrets are stored securely enough.

Protecting API secrets from disclosure is extremely important. Organisations should have a clearly defined policy about where and how they're stored, and that should be in the most secure method of storage possible. One definitely wouldn't go uploading API secrets as a plaintext file to DropBox.

Postman can't be used as an offline application, and all the users' API endpoint addresses and their secrets are uploaded to Postman's servers by default. In most cases (and I suspect by design), that happens long before a developer notices there's a very small icon for a local storage method.

As far as I can tell, Postman doesn't use end-to-end encryption for this, and the level of security Postman claims to offer is only provided with the most expensive subscription. Honestly, the 'encryption at rest' and TLS thing means sod all, as does the endorsement of big-name corporations, since it's a demonstrable fact that big-name corporations are practically unaccountable when data breaches do happen. The point is that our API secrets _should not be on Postman's servers in the first place_.

On a corporate development team, there will always be people registering Postman accounts with personal email address that aren't protected by MFA. Secrets for maybe half a dozen APIs are going to be uploaded to at least one of those accounts. Multiply that by the number of corporate development teams out there, and it becomes apparent Postman's servers are a prized target with a large attack surface. I see that as a potentially catastrophic data breach waiting to happen.

So, we needed to go looking for alternatives. There's always cURL, maybe with a personal repo of scripts that pipe the output to a _.json_ file. That's what I'd go with. I'm also working on a .NET application that does what the early versions of Postman did.

Most my colleagues are using Bruno as the main replacement, which may or may not go the way Postman did anytime soon. One thing I really like about Bruno is it can generate an implementation of the HTTP request in any of the mainstream programming and scripting languages. Just select '_Generate Code_' from the menu, on any HTTP request within a collection, and we get code that's known to work with an API.


