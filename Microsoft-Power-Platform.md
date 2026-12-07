## Power Apps for Developer
https://powerapps.microsoft.com/

To create an environment, we should select 'Default', and select 'Developer' in the Type drop-down. There will be one or more environments for the development of Power Apps.

To this, we might want to add a Dataverse.

A solution within an environment should contain:
- Microsoft Dataverse data model
- Power Apps Model-driven app
- Power Apps Canvas app

### Canvas Apps
Created in Power Apps Maker portal.

Applications can be created in SharePoint Lists. These can be integrated into Power Apps.

SharePoint Lists can be used to design the apps.

SharePoint list can be used as a data source. It is a relational database, and a data model.

A process diagram and a data model can be viewed in the Power Apps designer.

Can also use DataVerse as a data source. DataVerse requires a premium licence.

For an interactive element, such as a button, in the Canvas App, we can use a formula for presenting data. e.g.
```
Patch(Inspections, 'Inspection List'.Selected, {'Status Reason':'Status Reason (Inspections)'.Failed});Back(ScreenTransition.UnCoverRight);
```

----
### Model Apps
Select model-driven option. The data model is displayed first. This is for navigating data and data models.

The better option to use for applications centred around writing and modifying data, whereas Canvas Apps are more about the presentation of data.

----
## Development Hints
There are three types of variables:
- Global - Generally application scope.
- Context - Generally screen or view scope.
- Collections - For storing a table of data. Other data sources can be loaded into it. A collection is not going to include an entire database, and should be updated. Cleared when the application is closed.

>[!NOTE] Functions
>- Patch() : Create a row of data, and specify the columns to populate.
>- Filter()
>- Clear() : Remove all rows in a collection.
>- Collect() : Update all rows in a collection.
>- ClearCollect() : Handle data caching.
>- Concurrent() : Load data from multiple sources.

A variable can store a single row of data.

Consider using 'Batch Patch'.

It's a good idea to minimise the number of controls in an app view.

Try to avoid referencing controls in other screens.

Avoid the N+1 problem.

SharePoint lists are not relational databases.

Try to display data to users progressively.

A filter can be used on a one-to-many relationship.

Delegation limits in Canvas Apps depend on the data size.

Non-delegable functions refer to data sizes that exceed the limit.

----
### Configuration Migration Tool
Used for importing a solution into a Power Apps environment.

In PowerShell, run:
```PowerShell
pac tool cmt
```

If that doesn't work, try the following:
Getting the data imported, as the pac tool cmt doesn't work.

- Get the Nupkg for the [[Microsoft.PowerApps.CLI](https://www.nuget.org/packages/Microsoft.PowerApps.CLI)](https://www.nuget.org/packages/Microsoft.PowerApps.CLI)
- Rename the package file extension to .zip and extract.
- Navigate to the /tools subdirectory.
- Run the DataMigrationUtility.exe program.
- The data import option is the third one in the menu.

----
## Using Power Automate
Looking at 'Cloud Flows', mainly.

Can use this with Logic Apps.

Will be found inside the Azure Portal.

A full workflow system can be created to use this.

Runs under the 'consumption' plan/model.

Triggers and actions used in Power Automate. Primary format is JSON.

Power Automate design view is very similar to the design view for a Logic App.

There are several types of Power Automate flow.

The 'Cloud flow activity' to see the status of the Power Automate platform.

Error handling is important. Can use the Try-Catch pattern for this, in addition to the standard fail conditions.

Anything using the DataVerse will requireme a premium licence.

Business Units are related to security. Found under environment settings. Permissions are inherited from the scope. Can be applied to Power Automate triggers.

Filtering update triggers.

Query types:
- OData
- FetchXML query

Advanced features
- Handle sensitive data. Secure inputs and outputs in the settings for the environment. Gives access to Key Vaults. Security roles can be configured by running the Power Automate under an Azure Active Directory Security Principal.
- Child flows can be triggered by a parent flow. Might be better off creating as a Logic App in that case.
- A Power Automate flow could be called from a Canvas app.

----
## Technical Design for Power Apps
Power Apps don't need tp be complex, and the design can follow a few basic principles.

Things to consider:
- The entry page or entry view
- What the user sees when a view or page is displayed
- Does the Power App need a welcome screen

The Power Platform has a 'Plan' section, which we might want to use during the design stage.

With the basic design decided on, the next step is to determine whether some of the requirements can be met with existing components and services. Are there developers available to maintain the components?

For the automation and data transforms, decide whether Logic Apps or Power Automate would be more appropriate.

Determine when to use serverless computing, plug-ins or Power Automate

Design an authentication and authorisation strategy.

Design Azure integrations

Design accessible code components

If Co-Pilot is being used, look at Co-Pilot Studio.

Evaluate configure vs. code options

Get UI design ideas from Vercel.
