- This can be used with Azure Logic Apps.

- Portal: https://make.powerautomate.com/home

- A Power Automate flow would usually run under the 'consumption' plan.

- Power Automate can be started by triggers and actions. The primary data format is JSON.

- Error handling is important. Can use the Try-Catch pattern for this, in addition to the standard fail conditions.

- Anything using the DataVerse will require a premium licence.

- Business Units are related to security. Found under environment settings. Permissions are inherited from the scope. Can be applied to Power Automate triggers.

Query types:
- OData
- FetchXML query

## Advanced features
- Handle sensitive data. Secure inputs and outputs in the settings for the environment. Gives access to Key Vaults. Security roles can be configured by running the Power Automate under an Azure Active Directory Security Principal.
- Child flows can be triggered by a parent flow. Might be better off creating as a Logic App in that case.
- A Power Automate flow could be called from a Canvas app.