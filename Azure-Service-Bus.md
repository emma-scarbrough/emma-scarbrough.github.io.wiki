Applications, such as Logic Apps and Function Apps, can only process a limited number of requests concurrently, so requests for a scalable service must be queued in a Service Bus.

In SQL Server, a Service Bus is essentially a database partition, with a special type of table that stores messages. When a message is read by any client, it is removed from that table. I'm assuming the same is true for an Azure Service Bus.

A setup can include the following:
- Service Bus with at least one queue
- A 'publisher' Logic App, which pushes messages onto the Service Bus Queue
- A 'consumer' Logic App, which reads and processes a message from the Service Bus queue

## Service Bus
The queues for the Service Bus can be viewed under the '*Entities*' section in the left-hand window of the Azure Portal view for the Service Bus.
For my setup, I just gave the queue the name '*request-queue*'.

Also, we'll need the connection string for that Service Bus, not the connection string for the specific queue.

## Publisher Logic App
This receives an HTTP request trigger from an external application, does something with the JSON payload and pushes that data onto the Service Bus queue.

Add a step to the Logic App for sending the message onto the Service Bus queue. The first thing that's needed for this step is to add a connection, which will be set up when the connection string for the Service Bus is added.

I call this Logic App the 'publisher'.

It has three steps:
- HTTP trigger
- Deserialise HTTP request
- Send message to the Service Bus queue

The entire deserialised request body goes into the Service Bus as the message content. 

## Consumer Logic App
This is another Logic App that checks the Service Bus queue regularly for new messages. The first steps for this are:
- When a message is received in a queue (auto-complete) - I set this to run every 5 minutes.
- Initialise variable - Set the Service Bus queue message as a string variable.

## Testing
Assuming no authentication is required.

Will first need the Workflow URL for the publishing/listening Logic App. In Postman I created the API call with the POST method, and the message queue fields in JSON format as the API call's body.
e.g.
```json
{
    ProductId: "PROD002",
    ProductVersion: "2.3.1",
    UserEmail: "emma@mynetwork.net"
}
```