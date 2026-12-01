# Azure Policy and Resource Locks

## Objective
Explore Azure governance controls and implement a resource lock that protects an Azure resource from accidental deletion.

## Environment / Resources
- Temporary Pluralsight Microsoft Azure sandbox
- Azure Portal
- Azure Policy and custom policy definition interfaces
- Azure Web App
- Azure Resource Manager lock

## Architecture
Azure Policy was reviewed as a compliance/governance mechanism, while a management lock was applied directly to a Web App to restrict deletion.

## Configuration
- Reviewed Azure Policy and custom policy definitions
- Reviewed policy scope concepts
- Applied a Delete (`CanNotDelete`) lock named `Production App` to the lab Web App

## What I Did
After reviewing Azure Policy, I applied a Delete lock to the supplied Web App. I then attempted the operation the lock was designed to prevent rather than assuming the configuration worked.

## Verification / Evidence
The first image shows the configured Delete lock. The second demonstrates Azure blocking an attempted deletion.

![Delete lock configured](images/delete-lock-configured.png)

![Delete protection verified](images/delete-lock-verified.png)

This demonstrates: **configure protection -> attempt protected operation -> deletion blocked**.

## What I Learned
Azure Policy evaluates resource compliance against organisational rules. Resource Locks restrict management operations. A Delete/CanNotDelete lock permits authorised changes while preventing deletion; ReadOnly is more restrictive.

## Security / Operational Considerations
Locks complement rather than replace Azure RBAC. Controls should meet the requirement without unnecessarily preventing legitimate administration.

## Cleanup
Resources were hosted within the temporary Pluralsight sandbox.
