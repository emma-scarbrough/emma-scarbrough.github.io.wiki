## Power Apps for Developer
https://powerapps.microsoft.com/

To create an environment, we should select 'Default', and select 'Developer' in the Type drop-down. There will be one or more environments for the development of Power Apps.

To this, we might want to add a Dataverse.

A solution within an environment should contain:
- Microsoft Dataverse data model
- Power Apps Model-driven app
- Power Apps Canvas app

### Canvas Apps
Created in Power Apps.

Applications can be created in SharePoint Lists. These can be integrated into Power Apps.

SharePoint Lists can be used to design the apps.

SharePoint list can be used as a data source. It is a relational database, and a data model.

A process diagram and a data model can be viewed in the Power Apps designer.

Can also use DataVerse as a data source. DataVerse requires a premium licence.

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