# Lab 01 – Linux Hardening & Access Control

**Enterprise Security Baseline Implementation | Ubuntu Server 24.04 LTS**

![Ubuntu](https://img.shields.io/badge/OS-Ubuntu%20Server%2024.04-E95420?logo=ubuntu&logoColor=white)
![Security](https://img.shields.io/badge/Focus-Infrastructure%20Security-blue)
![Firewall](https://img.shields.io/badge/Firewall-UFW-orange)
![Intrusion Prevention](https://img.shields.io/badge/Protection-Fail2ban-success)
![Auditing](https://img.shields.io/badge/Auditing-Auditd-purple)

---

## 1. Project Overview

This project implements an enterprise security baseline on **Ubuntu Server 24.04 LTS**.

The lab simulates a corporate multi-user environment where distinct departments share a centralized Linux infrastructure while enforcing strict security boundaries.

The primary objective is to secure the server through multiple layers of protection, including:

- Network perimeter protection.
- Automated brute-force attack prevention.
- Centralized user and group management.
- Granular filesystem permissions and POSIX ACLs.
- Restricted administrative privileges.
- Security event monitoring and auditing.
- Automated security updates.

This project follows a defense-in-depth approach, combining network security, identity management, access control and security monitoring.

## 2. Lab Environment & Architecture

### Infrastructure Specifications

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server 24.04 LTS |
| Hostname | srv-linux-01 |
| CPU | 2 vCPU |
| RAM | 4 GB |
| Storage | 25–40 GB |
| Network | Virtual Machine Network |
| Firewall | UFW |
| Intrusion Prevention | Fail2ban |
| Access Management | Linux Users, Groups & ACLs |
| Security Auditing | Auditd |
| Patch Management | Unattended Upgrades |

### Corporate User Structure

The environment simulates four corporate departments:

| Department | User | Group |
|---|---|---|
| IT | alice | it |
| Human Resources | bob | hr |
| Finance | charlie | finance |
| Operations | david | operations |

Each department has a dedicated filesystem directory with restricted access.

### Security Components

| Security Layer | Technology | Purpose |
|---|---|---|
| Network Security | UFW | Incoming traffic restriction |
| Intrusion Prevention | Fail2ban | Automated IP banning |
| Patch Management | Unattended Upgrades | Automated security updates |
| Identity Management | Linux Users & Groups | Departmental identities |
| Access Control | POSIX Permissions / ACL | Filesystem segregation |
| Privilege Management | Sudoers | Administrative restrictions |
| Security Monitoring | Auditd | Security event logging |

## 3. Security Objectives & Expected Results

The following table defines the security validation scenarios for this project.

| Target Mechanism | Operational Test | Expected Result |
|---|---|---|
| Network Border | Firewall status verification | Active / Enforcing |
| Dynamic Block | Repeated SSH authentication failures | Automated IP Drop |
| IAM Isolation | Cross-department directory access | Permission Denied |
| Sudo Restriction | Unauthorized privilege escalation | Operational Refusal |
| Automated Updates | Security update configuration check | Enabled |
| Identity Management | User and group verification | Correct Assignment |
| Security Telemetry | Audit rule verification (`auditctl -l`) | Audit Rules Loaded |

## 4. Implementation & Technical Configuration

### 4.1 Initial Infrastructure Setup

**Objective:** Deploy and prepare the Ubuntu Server environment.

Implementation:

- Install Ubuntu Server 24.04 LTS.
- Configure the server hostname.
- Create a dedicated administrative account.
- Install essential system utilities.
- Update the operating system.

Commands:

```bash
hostnamectl
cat /etc/os-release
ip -br a

sudo apt update
sudo apt full-upgrade -y
```

**Screenshot – Initial Infrastructure**

![Initial Ubuntu Server Installation](./screenshots/01_base_ubuntu_install.png)

---

### 4.2 Network Perimeter Protection – UFW

**Objective:** Reduce the attack surface by controlling incoming network traffic.

Firewall policy:

- Default incoming policy: DENY.
- Default outgoing policy: ALLOW.
- SSH access explicitly permitted for remote administration.

Implementation:

```bash
sudo apt install ufw -y

sudo ufw default deny incoming
sudo ufw default allow outgoing

sudo ufw allow OpenSSH

sudo ufw enable
```

Validation:

```bash
sudo ufw status verbose
```

Expected results:

- UFW active.
- Incoming connections denied by default.
- SSH permitted for remote administration.

**Screenshot – Firewall Rules Status**

![UFW Firewall Status](./screenshots/02_ufw_status_verbose.png)

---

### 4.3 Intrusion Prevention – Fail2ban

**Objective:** Automatically detect and block repeated SSH authentication failures.

Fail2ban configuration:

File: `/etc/fail2ban/jail.local`

```ini
[DEFAULT]
bantime = 10m
findtime = 10m
maxretry = 5
backend = systemd

[sshd]
enabled = true
port = ssh
```

Configuration parameters:

| Parameter | Value | Description |
|---|---|---|
| bantime | 10m | IP ban duration |
| findtime | 10m | Failure detection window |
| maxretry | 5 | Maximum failed attempts |
| backend | systemd | Authentication log source |

Enable the service:

```bash
sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban
```

Validation:

```bash
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

Expected results:

- SSH jail enabled.
- Authentication failures monitored.
- Repeated failures trigger an IP ban.

**Screenshot – Fail2ban SSH Jail Status**

![Fail2ban Jail Status](./screenshots/03_fail2ban_jail_status.png)

---

### 4.4 Automated Security Updates

**Objective:** Maintain system security through automated package updates.

Implementation:

```bash
sudo apt install unattended-upgrades
