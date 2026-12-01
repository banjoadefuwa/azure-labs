# Deploy a Linux VM and Serve a Web Page

## Objective
Provision an Ubuntu VM, administer it over SSH, install NGINX, configure HTTP access, and verify the web service.

## Environment / Resources
- Temporary Pluralsight Microsoft Azure sandbox
- Azure Portal and Cloud Shell
- Ubuntu Linux VM
- VNet, subnet, NIC, managed disk, public IP and NSG
- NGINX

## Architecture
**Cloud Shell/client -> Azure networking/NSG -> Ubuntu VM -> NGINX -> HTTP service**.

## Configuration
- Provisioned Ubuntu VM
- Connected over SSH
- Installed and started NGINX
- Verified the service locally
- Configured HTTP access through the NSG

## What I Did
I established an SSH session and administered the Linux guest. I verified NGINX with:

```bash
sudo systemctl status nginx --no-pager
```

The service reported `active (running)`.

I then ran:

```bash
curl http://localhost
```

NGINX returned the default `Welcome to nginx!` HTML.

## Verification / Evidence
The strongest evidence demonstrates service health and an actual local HTTP response:

![NGINX running and responding locally](images/nginx-local-verification.png)

This separates application health from external network-path testing. Direct external browser validation from the managed endpoint was constrained by endpoint web-access controls.

## What I Learned
If NGINX is running and localhost returns the page, the application is functioning. An external failure should then shift investigation toward the NSG, guest firewall, public-IP/network path, or client-side controls.

## Security / Operational Considerations
Restrict SSH to trusted sources where possible. Expose HTTP only where required and use HTTPS for production workloads. Never publish passwords, SSH keys or temporary public addresses unnecessarily.

## Cleanup
The VM and supporting resources were ephemeral.
