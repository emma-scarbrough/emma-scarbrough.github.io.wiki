## Authentication - Custom and Third-Party
[[SAML Authentication]]

## Authorization (custom code and MS Graph)
This deals with authorization - ensuring a given user has permissions to perform whichever actions through the application. This can be applied with Role-Based Access Control (RBAC) at the controller method level.
[See page on adding RBAC to .NET APIs...](https://github.com/emma-scarbrough/emma-scarbrough.github.io/wiki/RBAC)

## Vulnerability scanning
Though there are a number of tools available for scanning applications, vulnerability scanning is more commonly performed against dependencies.
[[Software Vulnerability Scanning]]

## Security testing
- Test for input validation
- Protections against SQLi
- Ensure controller methods function the way they should. This could be done with unit testing.
- Penetration testing

## OAuth
See [[OAuth2]]

## Secure configurations and secrets
Several years ago, we started storing sensitive environment variables in configuration files, which should be inaccessible through the application itself. There is a danger the configuration files, containing secrets, would be inadvertently uploaded to a public repository, and that is one of the common ways security breaches occur.
These days it's best practice to store sensitive variables in a Key Vault, or suchlike secrets storage, and reference them in the configuration files.

## Web Application Firewall
See:
- [[Cloudflare]]
- [[Azure Front Door]]