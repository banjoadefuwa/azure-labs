# Build and Secure an Azure Virtual Network

## Objective
Deploy a virtual network containing separate web and application subnets, provision virtual machines, apply network security controls, and verify private workload connectivity.

## Environment / Resources
- Temporary Pluralsight Microsoft Azure sandbox
- Azure Portal and Azure Cloud Shell
- Azure Virtual Network and two subnets
- Linux virtual machines and NICs
- Network Security Groups

## Architecture
- VNet: `10.0.0.0/16`
- `webSubnet`: `10.0.1.0/24`
- `appSubnet`: `10.0.2.0/24`
- `web-vm`: `10.0.1.4`
- `app-vm`: `10.0.2.4`

```text
lab-vnet 10.0.0.0/16
├── webSubnet 10.0.1.0/24
│   └── web-vm 10.0.1.4
└── appSubnet 10.0.2.0/24
    └── app-vm 10.0.2.4
```

## Configuration
- Created VNet and subnet layout
- Provisioned Linux VMs in separate subnets
- Worked with NIC-level and subnet-level NSGs
- Configured SSH over TCP/22 and HTTP over TCP/80
- Tested SSH and private cross-subnet connectivity

## What I Did
I built the network and deployed the VMs using the lab-provided script. During NSG association, the target VNet was unexpectedly absent from the Portal dropdown.

I verified the VNet with:

```bash
az network vnet list -o table
```

I then checked NSGs using:

```bash
az network nsg list -o table
```

This showed that `web-subnet-sg` had accidentally been created in South Central US while `lab-vnet` was in East US. I removed only the incorrect NSG and recreated it in East US.

## Verification / Evidence
Network configuration:

![VNet validation](images/vnet-configuration.png)

NSG configuration:

![NSG rules](images/nsg-rules.png)

Successful private-IP connectivity from the web VM to `10.0.2.4`:

![Private connectivity](images/private-connectivity.png)

The ping returned 4/4 packets with 0% packet loss, confirming private communication across the VNet.

## What I Learned
I strengthened my understanding of VNets, CIDR ranges, subnets, NICs, VMs, NSGs, and private addressing. I also learned to verify Portal behaviour using Azure CLI and fix only the broken component rather than rebuilding working infrastructure.

## Security / Operational Considerations
Expose only required protocols and ports. Prefer private addressing for workload-to-workload communication that does not require public exposure. Regional placement must be correct for resource associations.

## Cleanup
The sandbox environment expired after the lab.
