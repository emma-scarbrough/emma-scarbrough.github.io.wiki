Government-backed, industry-supported scheme to help organisations protect themselves against common online security threats. Validates the implementation of a set of basic technical controls to mitigate common online security threats. The details of the Cyber Security Essentials certification are vague, but currently the department is being certified by sending a self-assessment form, without external auditing.

There are five areas in which the organisation is assessed:
- Firewalls and Internet Gateways
- Secure Devices and Software Configuration
- Access Control
- Malware Protection
- Software and Operating System Patching

## Policies
- IT Security
- Access Control
- Anti-Malware
- Logging and Monitoring
- Mobile Devices
- Network Security
- Software
- Working Flexibly
- Vulnerability Management
- Web Filtering

----
## Development Team Standards
- Dependabot: Alerts, access across all repostories.
- MEND (Formerly Whitesource Software): This is a method of auditing projects for components that aren't being maintained and/or contain known security vulnerabilities.
- Branch protection
- Cyber Essentials requirements in relation to development and practices
- Splunk: Used for monitoring service and application logs, after deployment.

See [[Application Security]] page.

### Sensitive Configuration Data
- API keys
- SSH Keys
- Configuration files, such as appsettings.json and Web.config
- Dependabot can be used to scan a repository for sensitive keys.

### User Accounts and Groups
- Baseline for minimum user account permissions.

### Private and Public Repositories
All code and scripts should be stored in GitHub. This not only reduces the risks of inadvertent exposure of sensitive data and intellectual property, but also ensures there is a single reference repository for each project.

## Software Used by Developers
- How should the software be used?
- Supported configurations and extensions.
- Is the software maintained?
- Does it present security vulnerabilities?
