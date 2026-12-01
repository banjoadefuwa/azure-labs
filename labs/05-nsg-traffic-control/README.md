# Configure Basic Traffic Control with Azure Network Security Groups

## Objective
Configure HTTP and HTTPS NSG rules and troubleshoot a priority conflict affecting web traffic.

## Environment / Resources
- Temporary Pluralsight Microsoft Azure sandbox
- Azure Portal
- Azure VM and Network Security Group
- Lab-hosted status application

## Architecture
Incoming web traffic followed: **client -> public endpoint -> NSG -> VM -> status application**.

## Configuration
Final significant rules included:
- `AllowWebTraffic`: priority 110, TCP/80, Allow
- `AllowHTTPSTraffic`: priority 120, TCP/443, Allow
- `SecurityBaseline`: priority 300, broader Deny rule

## What I Did
I added the minimum required web-access rules. I then resolved a deliberate HTTPS rule conflict by ensuring the specific Allow rule was evaluated before the broader baseline Deny rule.

## Verification / Evidence
The retained evidence shows the final rule ordering:

![NSG rule priority remediation](images/nsg-rule-priorities.png)

The managed endpoint used for the lab restricted direct browser validation of the temporary public IP. Therefore, this portfolio does not claim independent browser rendering where it was not observed.

## What I Learned
The existence of an Allow rule does not guarantee traffic will be allowed. Azure evaluates matching NSG rules by priority, with lower numerical values evaluated first.

## Security / Operational Considerations
Avoid broad Allow rules as a troubleshooting shortcut. Evaluate source, destination, protocol, port, priority and action. Endpoint security controls can also affect client-side testing and must be distinguished from Azure-side failures.

## Cleanup
Resources were temporary Pluralsight sandbox resources.
