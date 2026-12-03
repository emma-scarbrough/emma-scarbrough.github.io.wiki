[[SQL Reference]]

----

## SQL Server Integration Services (SSIS)
For data integration and data transformation.

See Data Transformation Services (DTS).

----

### Fixing a Deployed SSIS Package
Pretty good if you can't get files onto a server, and the server happens to have Visual Studio installed with Microsoft Data Tools installed.

Since later versions of Visual Studio don't support SSIS packages, you'll need to install the Microsoft Data Tools.

In Visual Studio, select '*Extensions*' -> '*Manage Extensions...*'. Next, search for '*SQL Server Integration Services Projects*. Download and run *Microsoft.DataTools.IntegrationServices.exe*. Will run its own installer, and add to Visual Studio.

With this set up, the package can be imported into Visual Studio as a project/solution.

Project type is '*Business Intelligence*' -> '*Integration Services*'. From the available options, we want '*Integration Services Project Import Wizard*'.

This will set up the package as a Visual Studio project.

Apply the fixes. Usually a connection string or source-destination mappings.

To redeploy the SSIS package, right-click on the solution, or a *.dtsx* file, and select '*Deploy Package*'. Most the steps are pretty self-explanatory, but the 'Connect' button for the server field will need to be used before the package can be deployed.

----

### Sources

https://docs.microsoft.com/en-us/sql/integration-services/sql-server-integration-services
