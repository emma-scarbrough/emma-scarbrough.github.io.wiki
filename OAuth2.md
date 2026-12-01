From the sysadmin's perspective, the way OAuth works is quite straightforward (though I'm still simplifying things here): We register a client application with a token provider service. The most common token provider I come across is Azure Active Directory, and the 'app registration' is very much like a typical AD user account. The difference here is that an 'app registration' provides three values:
- Client ID: The identifier for the client application
- Client Secret: The 'password' for the clientapplication
- Tenant ID: The identifier for the token provider

Whenever the client application needs to communicate with the restricted service, it doesn't authenticate itself directly with the service will send the Client ID, Client Secret and Tenant ID to the service it's trying to access. The service will check those values with the token provider, and, if they're valid, will relay an OAuth token back to the client application. The client application will include the OAuth token in the header field of all subsequent requests.

OAuth details are sent, and the OAuth tokens received, after an HTTPS session has been established. HTTPS, of course, happens separately, and is the transport layer for this.

The following are the advantages I can see with using OAuth:

User account and app registrations are stored and managed on one server, rather than on every server we need to access. This makes things a lot easier to secure.

The Client ID and Client Secret and Tenant ID are much harder to guess or bruteforce than the details of a username and password combination.

OAuth is based on an 'app registration', which is a little different to a user account. An app registration can be created or revoked for an application, or a component of an application, so the authentoication happens independently of any user account.

Unlike username/password for a user account, which could be compromised and used indefinitely, OAuth tokens typically expire after a relatively short period.

An OAuth token is granted during the authentication stage, and is included in the Authorization header of every subsequent request by the recipient. This makes it harder for a third-party to impersonate the client that initially authenticated with the service.

A Client Secret is a 'set-and-forget' thing. A developer or sysadmin generates a Client Secret value, sets it in the third-party application, and leaves it at that. Most user interfaces will mask the Client Secret value thereafter.

In reality, though, developers and sysadmins will often copy the Client Secret into a key vault or password manager, if they want to re-use the app registration for testing, debugging and troubleshooting.
