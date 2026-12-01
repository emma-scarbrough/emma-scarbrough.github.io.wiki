# SAML Authentication

## SAML and Azure Active Directory

Microsoft has been encouraging the use of Azure-based Active Directory services in place of on-premise servers for ASP.NET MVC applications.

Portals can be configured with identity providers that conform to the Security Assertion Markup Language (SAML) 2.0 standard. In this article, you'll learn about using Azure AD as an example of identity providers that use SAML 2.0. Changes to the authentication settings might take a few minutes to be reflected on the portal. Restart the portal by using portal actions if you want the changes to be reflected immediately.

1. Select Add provider for your portal.

2. For Login provider, select Other. For Protocol, select SAML 2.0.

3. Enter a provider name.

4. Add SAML 2.0 provider.

**Note:** The Reply URL is used by the app to redirect users to the portal after the authentication succeeds. If your portal uses a custom domain name, you might have a different URL than the one provided here.

5. Sign in to the Azure portal.

6. Search for and select Azure Active Directory.

7. Under Manage, select App registrations.

8. Select New registration, and New app registration.

9. Under Redirect URI, select Web (if it isn't already selected).

10. Enter the Reply URL for your portal in the Redirect URI text box. Example: https://contoso-portal.powerappsportals.com/signin-saml_1

**Note:** If you're using the default portal URL, copy and paste the Reply URL as shown in the Create and configure SAML 2.0 provider settings section on the Configure identity provider screen (step 6 above). If you're using a custom domain name for the portal, enter the custom URL. Be sure to use this value when you configure the Assertion consumer service URL in your portal settings while configuring the SAML 2.0 provider. For example, if you enter the Redirect URI in Azure portal as https://contoso-portal.powerappsportals.com/signin-saml_1, you must use it as-is for the SAML 2.0 configuration in portals.

11. Register application.

12. Select Expose an API.

13. For Application ID URI, select Set. Enter the portal URL as the App ID URI. The portal URL might be different if you're using a custom domain name.

14. Keep the Azure portal open, and switch to the SAML 2.0 configuration for Power Apps portals for the next steps. If you closed the browser window after configuring the app registration in the earlier step, sign in to the Azure portal again and go to the app that you registered.

15. Metadata address: To configure the metadata address, do the following: Select Overview in the Azure portal, and select Endpoints.

16. Copy the URL for Federation metadata document.Paste the copied document URL as the Metadata address for portals.

17. Authentication type: To configure the authentication type, do the following:

Copy and paste the Metadata address configured earlier in a new browser window.

Copy the value of the entityID tag from the URL document.

Federation metadata entityID.

Paste the copied value of entityID as the Authentication type.
Example: https://sts.windows.net/7e6ea6c7-a751-4b0d-bbb0-8cf17fe85dbb/

Service provider realm: Enter the portal URL as the service provider realm.
Example: https://contoso-portal.powerappsportals.com

 Note

The portal URL might be different if you're using a custom domain name.

Assertion consumer service URL: Enter the Reply URL for your portal in the Assertion consumer service URL text box.
Example: https://contoso-portal.powerappsportals.com/signin-saml_1

Assertion consumer service URL.

**Note:** If you're using the default portal URL, you can copy and paste the Reply URL as shown in the Create and configure SAML 2.0 provider settings step. If you're using a custom domain name, enter the URL manually. Be sure that the value you enter here is exactly the same as the value you entered as the Redirect URI in the Azure portal earlier.

Confirm configuration.

## Sources

Single Sign-On SAML protocol
https://docs.microsoft.com/en-us/azure/active-directory/develop/single-sign-on-saml-protocol

Configure a SAML 2.0 provider for portals with Azure AD
https://docs.microsoft.com/en-us/powerapps/maker/portals/configure/configure-saml2-settings-azure-ad
