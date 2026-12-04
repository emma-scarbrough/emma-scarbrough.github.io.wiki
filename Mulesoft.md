There can be three layers of Mulesoft APIs, to make a collection of them more manageable:
- **Experience Layer:**
- **Process Layer:** The applications in this layer should handle most the data transformation and processing. Essentially this layer is where the business logic should exist.
- **System Layer:** The applications at this layer communicate directly with the data source. There should be one application for each data source, ideally.

----

## Mulesoft API Lifecycle
1. Design with RAML 
2. Test the API without writing the code (API Console) 
3. Publish the API to exchange: 
4. Automatically an API portal will be generated 
5. Share the API to our internal as well as external developers. 

----
## API Implementation(Building the API) 
1. Build the API using Anypoint Studio 
2. Test the API using ARC/Postman 

----
## API Deployment and Management Phase: 
1. Deploy the project using runtime manager 
2. Create the proxy using API manager 
3. Enforce policies 
4. Add SLA tiers 
5. Add Contracts 
6. Request access as an external developer where we can see client id and client secret in the exchange 
7. Analyze the API  
8. Monitor the API 

----
## Secure Configuration Properties

This is a short guide to storing a secret value in the Secure Configuration file and reading it from within the Mulesoft application flow.

The secret value must be encrypted before it's added to the Secure Configuration, using the same key that '*mule.key*' is referencing. We can use the online [Secure Properties Generator](https://secure-properties-api.us-e1.cloudhub.io/) to perform the encryption.

In this example, the secret value is named '*cfValue*'.

The Secure Configuration files are typically found in the *config.secure* path of the Mulesoft project, in Anypoint Studio. It should look something like this, when *cfValue* is added:

```
https:
	tls:
		keyPassword: "![encrypted value]"
		password: "![encrypted value]"  

external-api:
	clientId: "![encrypted client ID]"
	clientSecret: "![encrypted client secret]"  

additional-secret-value:  
	cfValue: "![encrypted cfValue]"  
```

The property will also need to be referenced in mule-artifact.json:
  
```JSON
{
	"minMuleVersion": "4.6.9",
	"javaSpecificationVersions": ["17"],
	"secureProperties": [
		"anypoint.platform.client_secret",
		"mule.key",
		"additional-secret-value"
		]
}
```


To read the value in the Mulesoft application flow, an expression like the following can be used:
```p('secure::additional-secret-value.cfValue')```

Or it could be passed directly to a header field of an HTTP Request component:  

```DataWeave
output application/java
---
{
	"Authorization" : "Bearer " ++ (vars.oauthToken.access_token as String),
	"Content-Type" : "application/json",
	"User-Agent" : "Mulesoft Application",
	"advice-zone-cf-auth" : p('secure::additional-secret-value.cfValue')
}
```

----
## Mulesoft Unit Testing

I think the more steps we can break the flow down into, the easier the application would be to debug. For example, I probably should have separated the OAuth token request and the main HTTP request into separate steps, and that would have made it easier to determine which part needed fixing.

There should be an *src/test/munit* path in the project.

Right-click on the main flow, and select '*MUnit*' -> '*Create blank test for this flow*'. A new test flow diagram will be generated in *src/test/munit*. In this diagram there should be a flow reference to the main part of the application, and a section in which we can add validation steps. Alternatively, right-click *src/test/munit*, and add a new MUnit test (probably need to select '*New*' -> '*Other...*'). In the MUnit test suite window, we can select the available flows to test.

The following locations are important:
- **src/test/resources:** This is where the mock data files are typically placed.
- **src/test/munit:** Contains the .xml files for the unit tests themselves.

Initially, we're shown a new flow, with three sections: A section to add 'mocks and spies', an Execution section containing a flow reference, and a Validation section.

To the first section, the '*MUnit Tools - Mock when*' step should be added from the Mule Palette. In the configuration for that, a processor needs to be selected. Clicking the '*Pick processor*' button, the target processor can be selected.

I selected the first step in the main flow (an HTTP request). For this, I selected the following:
- method
- config-ref
- path

To find validation steps to add to the test, I entered 'assert' in the Mule Pallette search, and found the following:
- Assert equals
- Assert expression
- Assert that

If the application is consuming JSON data from a source, we can provide test data by adding a Set Payload step to the test flow.

In src/test/resources, I added a JSON file containing test values, with the same format as the JSON the application itself will be consuming.

In the Value field, I added:
```dataweave
#[dw::core::File::readUrl('classpath://quercus-sys-response.json')]
```

And set the MIME type to 'application'/json'.

Assert expression examples:
```payload containsKey 'email'```

----

First thing that's needed is a file containing a test payload. The data type, object names and format should match that of the expected payload. This should be stored in src/test/resources.

The MUnit test flow will need a 'Mock when' step from the Mule Palette.

In the '*The return*' -> '*Payload*' field for this step, add the following reference to the test payload file:
```dataweave
MunitTools::getResourceAsString('quercus-sys-response.json')
```
The Media Type field should be set to 'application/json'.


As a final step, after the main referenced flow had been executed, there should be a step for Assert. In one test, I have used the 'Assert that' component. As a very basic test:
```dataweave
Expression: payload != null
Is: MunitTools::notNullValue()
```

----

Sometimes it's easier to add the mock data in the Payload section for this step's config. It will be the sort of data we'd expect to be in the payload of the response to the request.

If there are errors in the application itself, MUnit will fail to run.

Right-click on a step in the 'low-code' designer, and select '*Add breakpoint*'.

Right-click the .xml file for the unit test, and select '*Debug As*' -> '*MUnit*'.

The step through buttons are at the top-right of the Mule Debugger window.

----
### Assert Processors and Expressions
These are defined as DataWeave expressions. The most basic would check the return data is not null:

```
Expression: payload != null
Is: MunitTools::notNullValue()
```

----

## Common Mulesoft Problems

### Failed to Build Global Error Handler - NullPointerException
- Ensure there is only one Global Error Handler in the project.
- Ensure there is a reference to the specific Global Error Handler in the run configuration.
- The Global Error Handler should be referenced by the '*Error handling*' sections in the flow designer.

----
### Incorrect or Missing .jks File
This refers to the Key Store. Typically the application can use the native Java Key Store.

In *global.xml*, find the '*HTTP Request configuration*'. In the Global Element Properties, there will be TLS configuration fields. The TLS Configuration should be '*Global reference*', and the Global reference should be set to '*TLS_Context*'.

----
### Path must include project and resource name: [...]
Got the following error message when trying to run an MUnit test against a Mulesoft application:
```
'A problem ocurred while trying to run MUnit:Path must include project and resource name: [...]'
```

The message appears to indicate the application and unit tests are being built to different directories, or MUnit can't find the project root. In this case, the project wasn't imported correctly, even though the structure appeared just as it should.

1. Remove the project from the workspace and remove all the project files from the filesystem (assuming the project was cloned from a repo).

2. Clone the project again, ensuring the *.project* file is in the directory.

3. Import the project into the workspace, by selecting '*File*' -> '*Import*', and selecting '*Anypoint Studio project from File System*'. Select the directory containing the project files.

4. In the following window, ensure the option to clone the files into the workspace is not enabled.

5. Next, set the values in the *Environment* tab in the Debug Configurations. They should be something like:
```
"mule.env"="dev"
"mule.key"="[Encryption Key]"
```

----
### Problem authenticating Anypoint Studio with Anypoint Platform
Ensure the region is set to '*US*'.

----
### Missing OJDBC Driver
Error message in the console:
```
The mule application does not contain the following shared libraries: [ojdbc10:com.oracle.ojdbc] -> [Help 1]
```

The driver actually does exist in C:\Users\user\.m2\repository\com\oracle\ojdbc\ojdbc10\19.3.0.0.

There are two possible fixes. The first is to add there reference to it in the build path. Right-click the project, and select '*Build Path*' -> '*Configure Build Path...*'. Under the *Libraries* tab, click '*Add External JARs...*' The file to add is the *.jar* file in the *.m2* directory.

The other way to do it is in *src/main/mule/global.xml*. In the *Global Elements* view, there should be an entry for a database connection, perhaps called 'Database Config'.

In the *Database Config* window, there will be a section for Required Libraries. Clicking '*Modify...*' -> '*Modify Maven dependency...*' will bring up a window that enables us to search for an add dependencies. We can search for and add a OJDBC module.

----
### MUnit error when attempting to deploy to CloudHub
The following error message in the Anypoint Studio console:

```powershell
[ERROR] An error occurred: java.lang.IllegalStateException: Cannot create embedded container at org.mule.runtime.embedded.api...
[...]
[ERROR] Failed to execute goal com.mulesoft.munit.tools:munit-maven-plugin:3.2.0:test (test) on project usw-quercus-sys-api: Build Failed: There was an error running MUnit tests -> [Help 1]
```

Check the pom.xml file, and remove the following elements, if they exist:
```xml
<executions>
    <execution>
        <id>test</id>
        <phase>test</phase>
        <goals>
            <goal>test</goal>
        </goals>
    </execution>
</executions>
```

----
#Mulesoft #Anypoint