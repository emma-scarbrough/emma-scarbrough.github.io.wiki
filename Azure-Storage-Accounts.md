Azure Blob storage can be used, among other things, to store vast amounts of unstructured data as objects. Possible uses include:
- Hosting images for a Web sire.
- Storage of files for distributed access.
- Video and audio streaming.
- Log file access.
- Storage for archiving and disaster recovery.
- Storage for data analysis.
- Hosting of data to be made available via REST APIs.

The following resources are provided:
- Storage account
- Containers
- Blobs

Clients can also securely connect to Blob Storage by using SSH File Transfer Protocol (SFTP) and mount Blob Storage containers by using the Network File System (NFS) 3.0 protocol.


## Sorage Accounts
A storage account provides a namespace on Azure for a collection of blobs. Every object in Azure Storage has an address that's based on the account name and the Blob Storage endpoint.

## Storage Blob Types
- General Purpose: This is appropriate for storing file shares and database tables.
- Block: Best for streaming data.
- Append: Suitable for appending existing data.
- Page: Used where dynamic read/write operations are required.

## Containers
A storage account can have an unlimited number of containers, and a container can have an unlimited number of blobs. A container is a way of organising collections of data.

Every container must have a DNS name, which forms part of the URI used to access it. Rules for naming a container are:
- A name must be between 3 and 63 characters in length.
- The name must begin with a letter or a number.
- The name can contain only lower-case letters, numbers and a '-' character.

e.g.
```
https://myaccount.blob.core.windows.net/mycontainer
```


When naming a blob, the rules are:
- The name can contain any combination of characters.
- The maximum number of characters for the name is 1,024.
- The names are case-sensitive.
- The path cannot exceed 254 segments.

The URI for a blob will be something like:
```
https://myaccount.blob.core.windows.net/mycontainer/myblob
```
or
```
https://myaccount.blob.core.windows.net/mycontainer/myvirtualdirectory/myblob
```

## Moving Existing Data to Blob Storage
- **AzCopy:** The Azure Command Line utility can be used to copy data to and from Blob Storage, and between Azure containers and accounts.
- **Azure Storage Data Movement Library:** This can be used in a .NET application or service for moving data between Azure Storage services.
- **Azure Data Factory:** 
- **Blobfuse:** A virtual Linux filesystem driver for Azure Storage.
- **Azure Data Box:** This hardware-based solution enables the transfer of large volumes of on-premise data to Blob Storage, when it's not practical to send that data over the Internet.
- **Azure Import/Export service:** This enables the import and export of large volumes of data, using hard drives provided by the customer.

----
## API Calls
```
- List containers: GET https://myaccount.blob.core.windows.net/?comp=list
- List Blobs: GET https://myaccount.blob.core.windows.net/mycontainer?restype=container&comp=list
- List Blobs and metadata: GET https://myaccount.blob.core.windows.net/mycontainer?restype=container&comp=list&include=snapshots&include=metadata
- Delete Blob: DELETE https://myaccount.blob.core.windows.net/mycontainer/myblob
- Delete Blob (by version ID): DELETE https://myaccount.blob.core.windows.net/mycontainer/myblob?versionid=<DateTime>
```

----
## Further Information
[Azure.Storage.Blobs - .NET Library](https://github.com/Azure/azure-sdk-for-net/blob/Azure.Storage.Blobs_12.14.1/sdk/storage/Azure.Storage.Blobs/README.md)

[Microsoft Learn: Azure Blob Storage REST API](https://learn.microsoft.com/en-us/rest/api/storageservices/blob-service-rest-api)

[Microsoft Learn: List Blobs](https://learn.microsoft.com/en-us/rest/api/storageservices/list-blobs?tabs=azure-ad)

[Microsoft Learn: Listing Blob storage resources](https://learn.microsoft.com/en-us/rest/api/storageservices/enumerating-blob-resources#list-blobs-and-snapshots)
