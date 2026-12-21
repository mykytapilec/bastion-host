# Bastion Host

A local bastion host lab demonstrating secure SSH access to private infrastructure.

## Project Overview

This project implements a bastion host architecture using two Ubuntu Server virtual machines running locally in UTM.

The bastion host acts as a controlled entry point to a private server. Direct SSH access to the private server from the host machine is not part of the intended architecture.

## Architecture

The lab consists of two virtual machines:

- **Bastion Host** — the SSH gateway with access to the host network and the private network.
- **Private Server** — an internal server accessible through the bastion host.

### Network Topology

```text
                    macOS Host
                        |
                        |
                 UTM Shared Network
                        |
                        |
                 +--------------+
                 | Bastion Host |
                 +--------------+
                        |
                        |
                 UTM Host-Only Network
                        |
                        |
                +---------------+
                | Private Server|
                +---------------+
```

## Technology Stack

- UTM
- Ubuntu Server 24.04 LTS (ARM64)
- OpenSSH
- UFW
- Linux networking
- SSH ProxyJump

## Project Goals

- Set up two isolated Linux virtual machines.
- Configure SSH access on both servers.
- Configure the bastion host as the gateway to the private network.
- Restrict direct access to the private server.
- Configure SSH ProxyJump for secure access through the bastion host.
- Apply basic firewall rules.
- Document the configuration and verification procedures.

## Implementation Status

- [x] Create the Bastion Host virtual machine.
- [x] Install Ubuntu Server on the Bastion Host.
- [x] Install and enable OpenSSH on the Bastion Host.
- [x] Configure the Bastion Host network interfaces.
- [x] Enable UFW with default incoming traffic restrictions.
- [x] Create the Private Server virtual machine.
- [x] Install Ubuntu Server on the Private Server.
- [ ] Configure and verify SSH access to the Private Server.
- [ ] Restrict Private Server SSH access to the Bastion Host.
- [ ] Configure SSH ProxyJump.
- [ ] Verify end-to-end connectivity.
- [ ] Document final security configuration.

## Security Considerations

- Private SSH keys must never be committed to this repository.
- The Private Server must not be directly exposed to external networks.
- SSH access must be restricted according to the lab network architecture.
- Firewall rules must follow the principle of least privilege.
- No production credentials or sensitive infrastructure details should be stored in this repository.

## Environment

This project uses a local virtualized environment and does not require a paid cloud provider.

All infrastructure is intended for educational and testing purposes.
