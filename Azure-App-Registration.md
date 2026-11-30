App Registration / API Setup

## Azure Active Directory and Microsoft Graph Configuration
Access the Microsoft Azure Portal at https://portal.azure.com/, and select 'App Registrations' from the main service menu.

Create a new App Registration, and give it an appropriate name that identifies it as being for the client application. Click the Register button, when you're happy with the name.

Record the Application ID and the Directory ID. These values might be referred to as the 'Client ID' and 'Tenant ID' in the client application's configuration.

The next step involves setting up a client secret or certificate. Click the 'Add a certificate or secret' option, and 'New client secret'. At that point, we can add a description and set a validity period for the secret. It's important to record the client secret when it's generated, adding it to a Key Vault or password manager.

## App Registration Permissions
The next step is to add permissions to the App Registration, which will grant the client application the ability to perform specific actions via Azure Active Directory. This configuration can be found in the 'API permissions' view.
Typically we want to create Application Permissions that use Microsoft Graph.

This might require granting admin consent for the organisation.

## Microsoft Service Configuration
This step would need to be performed by a Microsoft 365 or Teams administrator for the organisation. The administrator would need to add an application access policy to associate the Application ID with the Microsoft 365 or Teams users. This enables the application to act of behalf of the users in performing whichever actions the integration is being used for.

This action can only be performed after the Enterprise Application and/or App Registration has been configured.

## Configure Client Application
The following should be added to the client application's configuration:
- Tenant ID
- Client ID
- Client Secret

User accounts in the client application might also need to be mapped to the Azure Active Directory accounts. These will typically be matched by email address or User Principal Name.
