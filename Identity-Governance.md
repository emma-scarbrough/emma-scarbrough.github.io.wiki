Identity Governance and Administration (IGA) can be considered an area of expertise in itself. Essentially it's about solving one specific problem: How would an organisation manage user accounts across all those applications, applying policies consistently?

The answer should be simple. An organisation could maintain a single authoritive database containing all employee records, with a Web application to apply changes made to the records consistently across multiple other services.

An IGA portal could be a Web application that updates Active Directory identities whenever changes are made to employee records in the authoritive database, and it could create, remove, enable and disable accounts across multiple other services. Such an application can be developed using common technologies - SQL, .NET, REST APIs, etc.

More often, IGA is outsourced to vendors that specialise in providing it as an SaaS product.

----
## Technical Challenges of using third-party IGA SaaS


### Data volume and processing loads
It's still going to be a batch processing system, involving large amounts of data, depending on the number of people who need accounts on the managed system.
The main issue I can see is the aggregators are fetching something like ~20,000 records from multiple systems, and they're running hourly. Apparently they need to be scheduled that way to keep everything in sync. That's a very resource-intensive thing, given the amount of JSON that's being communicated in the background.
The volume of data being aggregated for each application might be a challenge. We need to think about rate limiting, timeouts and how much XML or JSON is being sent for each user account.
Before developing a connector for an application, the API must be thoroughly researched.
Each application the IGA system needs to interact with will have its own API, and its own user account schema. Therefore, the IGA system will need connectors and transforms to get data from one schema to another.

### Resource Linitations
There are arbitrary resource limitations apply, even if the customer is paying a considerable amount to use the application. That's something I've found with all third-party SaaS platforms - they are more limited in terms of memory and processing speed than low-spec physical server.

The vendors are also doing things on the cheap.

### Shortage of Documentation
Also, the documentation for some services is hard to find or non-existent. One product has almost no documentation, and the 'official' documentation amounts to customers answering each others' questions, while the vendor charges for support.

The level of customer support might not be so great. One of your customers or clients might report an issue, which then sometimes needs to be passed onto the SaaS provider's support team.

### Vendor Dependency
The concept of a third-party IGA system goes against the current trend of 'cloud repatriation'. We have all the problems with dependency on any third-party service.

You're likely going to be dependent on the vendor for technical support, as the SaaS will typically be deployed as a finished product on another hosting provider such as Azure or AWS.

We need to factor in the costs of technical support from the vendor, who likely would be the only ones with access to the back-end things.

What happens in the third-party dramatically increases the costs, or goes out of business? How long would it take to migrate to another system, and how much effort would be involved in provisioning the accounts manually?

Not sure whether it's a good idea to become that dependent on a vendor-specific solution few have heard of. We can say the same thing for most services, really. My main worry is what happens if the vendor goes out of business and the platform is no longer supported.
This dependency extends to technical support as well. Of course, another issue is that customers might become even more frustrated, as requests now need to go through two layers of support, whereas I could have understood and fixed issues pretty quickly with the old system.

### Configuring an IGA SaaS Still Requires Work
The first problem is that outsourcing to vendors rarely reduces the workload or the costs, and they won't necessarily be able to do a better job than in-house engineers. All the groundwork still needs doing. Requirements gathering, design, documentation, technical support to the vendor, testing, etc. Actually there's even more overhead. Realistically, one is only outsourcing 30% of the work, because 30% of a project's workload is coding.

We needed to create connectors - basically REST requests - for each of those services. That, in turn, means that we needed to add transforms for the different account schemas. And that meant a lot of thorough integration testing was needed.

With IGA, we're not dealing with accounts, but instead service-agnostic identities. Accounts are associated with identities.
The thing is this should be really simple, but it's actually over-complicated, when we talk about identities, accounts, identity lifecycles, roles, entitlements, etc. 

The single disadvantage of using a third-party IGA service, aside from it being expensive, is it takes a surprising amount of time and effort to configure everything.

On top of that, there's a ton of documentation for anyone working with a complicated vendor-specific way of doing things.

Initially there were perhaps two or three of us managing the old system. With the new IGA system, it's taken a dozen of us 18 months of configuration and development. We keep finding edge cases that need more development work.

### Visibility
The vendor-specific things are often too opaque
We don't see what's going on in the background, when it comes to third-party services, and that could be a problem. IGA involves a lot of integrations between applications and the identity providers. There is nothing worse, for a software engineer, than completely shooting in the dark when there's a problem.
Things might be harder to adapt. Previously, with our in-house system, we were able to investigate and sort out data issues, with a bit of SQL, and we could usually modify the application to make sysadmins' lives easier.
As with most vendor-specific products, the IGA system we're using now is pretty opaque.
Another development I've seen in the industry is that everything's becoming more abstracted and disconnected from the underlying systems. For example, we no longer develop much in C#, where we get to see all the low-level stuff. These days we're trying to build things in 'low-code' editors that run on a vendor-specific platform. Similar situation with network security, where we're supposed to trust that a vendor's product would reflect the true state of our networks and apply configurations to the infrastructure.
There is a 'low-code' designer thing under the Workflows tab. This is used for automating Sailpoint tasks. The Workflow Builder looks very much like the UI for the Azure Logic App designer. You can't do much in the way of low-level programming here, and there aren't any data transform options I could see.
And too much abstraction can be a very bad thing.


### Security concerns
This is a big one for me. It can enhance security, in another perspective, because it enables a person's account to be disabled or removed across all corporate services. And it minimises the possibility of dormant accounts across all the organisation's services.
Using third-party product for IGA carries its own risks. It is a single point of failure, and a single point of compromise. Impact of exploited vulnerabilities. Might have been coded using some LLM, which could mean sub-standard code.
Wouldn't SailPoint be a single point of failure, or a single point of compromise for a number of other services? If we could break into that, we could create accounts on a range of other systems, and even modify Active Directory permissions. We basically granted a third-party application the permissions to modify Active Directory accounts.
The IGA system can be a single point of failure or compromise. It's important to choose the product or service carefully. For example, how do we know the IGA product wasn't 'vibe coded' and full of security vulnerabilities? The IGA product would itself be storing the secret valuesand authentication tokens and passwords for accounts with admin permissions for most an organisation's services. This is the biggest worry. The risk probably scales up when the product is an instance of the software on the third-party's server.
Security of the platfom itself is a major issue. It needs admin permissions for all applications it's managing accounts on. That means it would be storing client secrets and passwords. Who has admin permissions for the platform? Is the platform being patched? How was it developed - 'vibe coding' or actual software engineering? It's proprietary software, so how is it being audited?


### Transferrable skills and expertise
Every engineer involved in supporting SaaS is probably thinking about this, wondering whether it's going to progress their careers and whether the skills are transferrable.
I think it's much better to maintain our in-house skills in developing our own solutions based on core technologies. For example, wouldn't it be preferable to develop a more lightweight Java API or integration instead of a huge Mulesoft application? Wouldn't it be preferable to develop a lightweight alternative to Sailpoint as a .NET MVC application, or manage accounts directly in Azure AD? One of the concerns is around losing core skills.
Of course, IT professionals would be asking themselves whether the knowledge in the vendor-specific platforms is transferrable. How does it further one's career to become an expert in the vendor-specific platforms? Is expertise in Sailpoint or Mulesoft in demand?in