# Bastion Host

A local infrastructure security project demonstrating how to securely access a private Linux server through a Bastion Host using SSH ProxyJump.

## Project Overview

The goal of this project is to build a secure network architecture in which a private server cannot be accessed directly from the local machine. All SSH connections to the private server must pass through a Bastion Host.

The project is implemented locally using virtual machines. No cloud services or paid infrastructure are required.

## Architecture

The environment consists of two Ubuntu Server virtual machines:

- **Bastion Host** — the entry point to the private network.
- **Private Server** — an internal server accessible only through the Bastion Host.

### Network Design

- The Bastion Host has two network interfaces:
  - Shared Network interface for access from the host machine.
  - Host-only interface for communication with the Private Server.
- The Private Server has only a Host-only network interface.
- The Private Server does not have direct access from the host machine.
- SSH access to the Private Server is restricted to the Bastion Host.

### Connection Flow

```text
Local Machine
     |
     | SSH
     v
Bastion Host
     |
     | SSH
     v
Private Server
```

The local machine uses SSH ProxyJump to connect to the Private Server through the Bastion Host.

## Technology Stack

- Ubuntu Server 24.04 LTS (ARM64)
- UTM
- OpenSSH
- SSH ProxyJump
- SSH key-based authentication
- UFW firewall
- Netplan
- Git and GitHub

## Implementation Progress

### 1. Project Initialization

- [x] Create the Git repository.
- [x] Configure the `main` and `dev` branches.
- [x] Initialize the project documentation.
- [x] Add `.gitignore`.

### 2. Virtual Machine Setup

- [x] Create the Bastion Host virtual machine.
- [x] Install Ubuntu Server on the Bastion Host.
- [x] Create the Private Server virtual machine.
- [x] Install Ubuntu Server on the Private Server.
- [x] Configure the virtual network interfaces.
- [x] Verify network connectivity between the servers.

### 3. Bastion Host Configuration

- [x] Install and enable OpenSSH Server.
- [x] Configure UFW firewall.
- [x] Allow SSH access to the Bastion Host.
- [x] Verify SSH connectivity from the local machine.
- [x] Configure SSH key-based authentication.
- [x] Disable password-based SSH authentication.
- [x] Verify passwordless SSH access.

### 4. Private Server Configuration

- [x] Install and enable OpenSSH Server.
- [x] Configure UFW firewall.
- [x] Restrict SSH access to the Bastion Host.
- [x] Verify SSH connectivity from the Bastion Host.
- [x] Configure SSH key-based authentication.
- [x] Disable password-based SSH authentication.
- [x] Verify passwordless SSH access.

### 5. SSH ProxyJump Configuration

- [x] Configure SSH client aliases on the local machine.
- [x] Configure ProxyJump for the Private Server.
- [x] Configure SSH key-based authentication for the Private Server.
- [x] Verify passwordless SSH access through the Bastion Host.
- [x] Disable password-based SSH authentication on both servers.
- [x] Verify passwordless SSH access to both servers after disabling password authentication.
- [x] Verify that direct SSH access to the Private Server is unavailable.
- [x] Verify that SSH access to the Private Server is allowed only from the Bastion Host.

### 6. Documentation and Security Review

- [ ] Document the final network configuration.
- [ ] Review SSH server security settings.
- [ ] Review firewall rules.
- [ ] Document connection and verification procedures.

## Security Requirements

- The Private Server must not be directly accessible from the local machine.
- SSH access to the Private Server must be allowed only from the Bastion Host.
- SSH connections must use key-based authentication.
- Password-based SSH authentication must be disabled on both servers.
- Incoming traffic must be denied by default.
- Only explicitly required network traffic should be allowed.

## Local Environment

The project runs entirely on a local machine using UTM virtual machines.

No cloud infrastructure, paid services, or publicly exposed servers are required.

## Repository Workflow

The project follows a feature-branch Git workflow:

- `main` — stable project version.
- `dev` — development branch.
- `feature/*` — individual implementation tasks.

Feature branches are created from `dev` and merged back into `dev` through Pull Requests.
