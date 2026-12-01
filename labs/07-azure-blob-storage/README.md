# Configure, Secure, and Optimize Azure Blob Storage

## Objective
Create secure Azure Blob Storage, configure resilience and data protection, and apply lifecycle management for storage-tier optimisation.

## Environment / Resources
- Temporary Pluralsight Microsoft Azure sandbox
- Azure Storage account
- Blob container and Block Blob
- Azure Blob lifecycle management

## Architecture
**Storage Account -> Container -> Block Blob**, with lifecycle movement through Hot, Cool/Cold and Archive tiers.

## Configuration
The storage account included:
- Primary region: East US
- Geo-replicated secondary region: West US
- Blob soft delete: 7 days
- Container soft delete: 7 days
- Versioning enabled
- Change feed enabled
- Secure transfer enabled
- Minimum TLS 1.2
- Anonymous Blob access disabled

Lifecycle policy conditions included movement toward Cool after 30 days, Cold after 90 days, and Archive according to the configured 180-day/tier-change criteria.

## What I Did
I configured storage resilience/security, uploaded a Block Blob in the Hot tier, and created lifecycle-management rules to automate movement toward lower-cost tiers as data ages.

## Verification / Evidence
Blob upload:

![Blob uploaded](images/blob-upload.png)

Lifecycle-management policy:

![Lifecycle policy](images/lifecycle-policy.png)

The evidence demonstrates both successful object storage and the actual automated tiering policy logic.

## What I Learned
Storage tier selection balances storage cost against access frequency and retrieval behaviour. Archive is appropriate for long-term rarely accessed data but requires rehydration before normal access. Lifecycle automation is more consistent than relying on administrators to perform manual tier changes.

## Security / Operational Considerations
Redundancy is not the same as backup. Soft delete and versioning provide additional data-protection mechanisms. Keys, SAS tokens, connection strings and secrets must never be committed to a public repository.

## Cleanup
Storage resources expired with the temporary sandbox.
