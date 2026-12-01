
## Recovering Files from a Legacy SQL Database
It turned out that recovering files stored as IMAGE data in a legacy MS SQL database wasn't straitforward. I'd had a request to recover data from that.


### Problem 1 - Converting hex string to bytes
Each file is stored as a hex string in a database table. The hex string must be converted to bytes, and those bytes need to be written to a new file.

Put together a basic .NET Windows Form application for this. Now, this is all I want the Windows Forms application to do, which is why I didn't bother setting up SQL Reader and whatever was needed to handle MFA authentication the database connection would need in this case.

I couldn't find a standard .NET library to convert entire hex strings to bytes, so a custom method was needed. The HexStringToBytes() method first uses string manipulation to remove the '0x' prefix and any whitespace from the input string. It then uses a bit of arithmetic to pad the string, if it has an odd number of characters. I find that appending '0' works:

```cs
if (hex.Length % 2 != 0)
{
	hex += "0";
}
```

Since every two characters in the hex string represents a byte, the byte array will be half the length of the input string. We then need to iterate over each set of two characters and convert that to a byte.

```cs
int length = hex.Length;
byte[] result = new byte[length / 2];

for (int i = 0; i < length; i += 2)
{
	result[i / 2] = Convert.ToByte(hex.Substring(i, 2), 16);
}
```

When the method exits, the result byte array will be written directly to a file, using the WriteAllBytes() method. If the complete hex string was copied out of the database table for a file, the application will generate a valid file.


### SQL Server result string lengths
At first, I though the files were corrupted. I knew the application was converting the hex strings and writing the bytes correctly. Why was the file apparently corrupted, when I could see the PDF data structures in the PDF?

It turned out the hex string was being truncated, primary in the SQL Server results.

First thing to try is casting as a VARBINARY(MAX):
```sql
SELECT CAST([FAT_CONT] AS VARBINARY(MAX)) 
FROM [dbo].[FAT]
WHERE [FAT_CODE] = '000000000002'
```

We might need to change the max value for SQL Server Management Studio itself, in
'Tools' -> 'Options...' -> 'Query Results' -> 'Results to Text'. I set it to '2097152', if I remember.

This isn't going to work with larger files. For that, the data needs reading out in chunks.
Modify the script, according to the byte length.

```sql
DECLARE @ptrval VARBINARY(MAX);
DECLARE @size BIGINT;

SELECT @ptrval = [FAT_CONT]
FROM [dbo].[FAT]
WHERE [FAT_CODE] = '000000000002';

SELECT @size = DATALENGTH(@ptrval)

-- Return the first 8000 bytes as hex
SELECT SUBSTRING(@ptrval, 1, 5000) AS Chunk1;
SELECT SUBSTRING(@ptrval, 5001, 5000) AS Chunk2;
SELECT SUBSTRING(@ptrval, 10001, 5000) AS Chunk3;
SELECT SUBSTRING(@ptrval, 15001, 5000) AS Chunk4;
SELECT SUBSTRING(@ptrval, 20001, 5000) AS Chunk5;
SELECT SUBSTRING(@ptrval, 25001, 5000) AS Chunk6;
SELECT SUBSTRING(@ptrval, 30001, 5000) AS Chunk7;
-- and so on...

SELECT SUBSTRING(@ptrval, ((@size - 1) / 5000) * 5000 + 1, 5000) AS LastChunk
```

Each chunk can be pasted into the .NET application's text box, and the application will process them as a single long hex string, after removing all the whitespace and '0x' characters.

### Problem 2 - TextBox max character limit
The Windows Forms text box also has a default character limit, but that can be changed in Form.Designer.cs with the following line:
```cs
this.txtHexCode.MaxLength = 0;
```

Using '0' for the length makes it virtually unlimited.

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

[#SQL](https://github.com/emma-scarbrough/emma-scarbrough.github.io/wiki/SQL-and-Databases/_edit#SQL) [#MS-SQL](https://github.com/emma-scarbrough/emma-scarbrough.github.io/wiki/SQL-and-Databases/_edit#MS-SQL) [#Database](https://github.com/emma-scarbrough/emma-scarbrough.github.io/wiki/SQL-and-Databases/_edit#Database) [#bbjobs](https://github.com/emma-scarbrough/emma-scarbrough.github.io/wiki/SQL-and-Databases/_edit#bbjobs) [#SSIS](https://github.com/emma-scarbrough/emma-scarbrough.github.io/wiki/SQL-and-Databases/_edit#SSIS) [#SSMS](https://github.com/emma-scarbrough/emma-scarbrough.github.io/wiki/SQL-and-Databases/_edit#SSMS)