# Microsoft Entra ID Group and User Administration

## Objective
Practise identity administration by creating a Microsoft Entra ID group, managing membership, creating a user, and assigning group ownership.

## Environment / Resources
- Temporary Pluralsight Microsoft Azure sandbox
- Azure Portal
- Microsoft Entra ID
- Lab-provided and newly created identities

## Architecture
The lab used a group-based identity model: users become members of a group, while ownership is a separate management relationship.

## Configuration
- Created an Entra ID group
- Added an existing user as a member
- Created a new Entra ID user
- Assigned a user as group owner

## What I Did
I created a group representing an internship population and used membership to demonstrate scalable identity administration rather than managing every user independently.

## Verification / Evidence
Membership and ownership were confirmed in Microsoft Entra ID. No screenshots were retained because this lab preceded the structured evidence-capture process.

## What I Learned
A member belongs to the group. An owner manages the group. Ownership does not automatically make the owner a member or grant access that is assigned through group membership. A user can be both where appropriate.

## Security / Operational Considerations
Group ownership should follow least privilege. Group membership alone does not grant Azure resource permissions; Azure RBAC or another entitlement still needs to be assigned at an appropriate scope.

## Cleanup
Identities and the group existed only within the temporary Pluralsight sandbox.
