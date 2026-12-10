## Power Apps for Developer
https://powerapps.microsoft.com/

## Creating an Environment
It is a good idea to have both a developer environment and a production environment.

Access the Power Platform admin centre (https://admin.powerplatform.microsoft.com) and sign in. Select '*Get Started*', if a Welcome to the Power Platform modal is displayed.

Select '*Manage*' -> '*Environments*', in the left-hand menu. There might be a default environment listed, and any others that were created previously for the organisation.
In this menu, we also have the option of creating a new environment. The Type option for this can be 'Developer' or 'Production.

On the '*Add Dataverse*' tab, select '*Save*'.

A solution within an environment should contain:
- Microsoft Dataverse data model
- Power Apps Model-driven app
- Power Apps Canvas app

----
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
## Power Apps Component Framework (PCF)
Custom Power App components can be developed using the Power Apps Component Framework (PCF). These can be developed using ready-made libraries, such as React and Vue.

The rough process for PCF development is:
- Use the Power Apps command line utility to initialise a new component.
- Develop the component's logic using TypeScript.
- Publish the component.
- Configure a form to use the component.

### Initialising a PCF Project
Install Node.js, ideally the LTS version.
Start the developer command line, and create the PCF component project directory.

```powershell
cd C:\LabFiles\L07
mkdir pcfTimelineControl
cd pcfTimelineControl
mkdir src
cd src
```

Initialise the component in the command line:

```powershell
pac pcf init --name [component name] --namespace [namespace] --template [template name]
npm install  
```

After building and testing the code locally, using 'npm build' and 'npm start', we want to build the project as a PCF solution, using pac.

```powershell
pac solution init --publisher-name [your name] --publisher-prefix [your name]
pac solution add-reference --path ..\src
msbuild /t:build /restore
```

### Publish to Microsoft Dataverse

Exercise 2: Publish to Microsoft Dataverse
Objective: In this exercise, you will publish the timeline control to your Microsoft Dataverse and add it to the Permit main form.

- Get the environment URL from https://admin.powerplatform.microsoft.com.

- In the project's source directory, in Visual Studio Code, run the following command:
```pac auth create --environment <Environment URL>```

- After authenticating with the Power Apps platform, run the following command to build the project:
```msbuild /t:build /restore```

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
>- OnStart()
>- OnVisible()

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
## Power Automate
See the [Power Automate] page.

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

----
## Dataverse
We can use REST or the Dataverse SDKs.

There is an entire architecture for Dataverse.
- Persistent Dataverse
- Rules and Logic
- Security
- Schema
- APIs

A Plug-in is a managed class that is registered and run when an event occurs. It will use the Dataverse SDK and/or Web API. It can run in synchronous or asynchronous mode.

### Event Pipeline
- Pre-validation
- Pre-operation
- Main operation
- Post-operation

Development should only be started when there are no native features to provide the same thing in Power Automate or a Power App.

- A plug-in will perform better.
- A well-developed plug-in would always be the most efficient way to apply business logic.
- A plug-in can be more versatile than native features.
- A plug-in could perform more data operations than a client script.

Not sure if the IPlugin interface has been moved into .NET Core yet.

Tracing service for logging messages coming back from the Dataverse.

Cancel on pre-validation state instead of pre-operation state.

Input parameters are typically entity collections.
Output parameters are tables.

### Troubleshooting
- ITracing service
- Plug-in trace logs

- Filter columns to trigger a plug-in on, so it runs only when required.
- Don't register a plug-in on any table.
- Minimise operations as 2 minute limit.
- Check the depth of a transaction.
- Handle all errors.
- Use pre and post image to remove the need to retrieve data as a first step.
- Configure a Custom API message.

When deploying, we'll use pac tool prt. This enables us to register an endpoint or Custom API. Create a connection. Register an assembly.



