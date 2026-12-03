# Lab 01 – Linux Hardening & Access Control

**Enterprise Security Baseline Implementation | Ubuntu Server 24.04 LTS**

![Ubuntu](https://img.shields.io/badge/OS-Ubuntu%20Server%2024.04-E95420?logo=ubuntu&logoColor=white)
![Security](https://img.shields.io/badge/Focus-Infrastructure%20Security-blue)
![SSH](https://img.shields.io/badge/SSH-Key%20Authentication-success)
![Firewall](https://img.shields.io/badge/Firewall-UFW-orange)
![Audit](https://img.shields.io/badge/Auditing-Auditd-purple)

---

## 1. Project Overview

This project implements an enterprise security baseline on **Ubuntu Server 24.04 LTS**.

The lab simulates a corporate multi-user environment where distinct departments share a centralized Linux infrastructure while enforcing strict security boundaries.

The primary objective is to secure the server through multiple layers of protection, including:

- SSH authentication hardening.
- Network perimeter protection.
- Automated brute-force attack prevention.
- Centralized user and group management.
- Granular filesystem permissions and POSIX ACLs.
- Restricted administrative privileges.
- Security event monitoring and auditing.
- Automated security updates.

This project follows a defense-in-depth approach, combining authentication controls, network security, access management and security monitoring.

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
| Remote Administration | OpenSSH |
| Firewall | UFW |
| Intrusion Prevention | Fail2ban |
| Access Management | Linux Users, Groups & ACLs |
| Security Auditing | Auditd |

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
| Authentication | OpenSSH / Ed25519 | Key-based authentication |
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
| SSH Integrity | Remote root login attempt | Explicitly Denied |
| Credential Lock | Password-based SSH authentication | Explicitly Denied |
| Identity Proof | Authorized private key authentication | Successful Handshake |
| Network Border | Firewall status verification | Active / Enforcing |
| Dynamic Block | Repeated SSH authentication failures | Automated IP Drop |
| IAM Isolation | Cross-department directory access | Permission Denied |
| Sudo Restriction | Unauthorized privilege escalation | Operational Refusal |
| Security Telemetry | Audit rule verification (`auditctl -l`) | Audit Rules Loaded |

## 4. Implementation & Technical Configuration

### 4.1 Initial Infrastructure Setup

**Objective:** Deploy and prepare the Ubuntu Server environment.

Implementation:

- Install Ubuntu Server 24.04 LTS.
- Configure the server hostname.
- Create a dedicated administrative account.
- Install and enable OpenSSH Server.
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

### 4.2 SSH Hardening & Authentication Security

**Objective:** Enforce secure remote administration and eliminate password-based SSH authentication.

Security controls:

- Disable direct root login.
- Disable password authentication.
- Enable public key authentication.
- Use Ed25519 SSH keys.
- Restrict SSH access to authorized users.

Configuration file:

`/etc/ssh/sshd_config.d/99-hardening.conf`

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AuthenticationMethods publickey
AllowUsers pauladmin
```

Validation:

```bash
sudo sshd -t

sudo sshd -T | grep -E \
'permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication|authenticationmethods|allowusers'

sudo systemctl reload ssh
```

Expected results:

- Root remote login disabled.
- Password authentication disabled.
- Authorized SSH key authentication successful.

**Screenshot – SSH Hardening Verification**

![SSH Hardened Configuration](./screenshots/02_ssh_hardened_config.png)

---

### 4.3 Network Perimeter Protection – UFW

**Objective:** Reduce the attack surface by controlling incoming network traffic.

Firewall policy:

- Default incoming policy: DENY.
- Default outgoing policy: ALLOW.
- SSH access explicitly permitted.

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

![UFW Firewall Status](./screenshots/03_ufw_status_verbose.png)

---

### 4.4 Intrusion Prevention – Fail2ban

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

![Fail2ban Jail Status](./screenshots/04_fail2ban_jail_status.png)

---

### 4.5 Automated Security Updates

**Objective:** Maintain system security through automated package updates.

Implementation:

```bash
sudo apt install unattended-upgrades apt-listchanges -y

sudo dpkg-reconfigure -plow unattended-upgrades
```

Configuration verification:

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Expected configuration:

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Log verification:

```bash
sudo tail -n 50 \
/var/log/unattended-upgrades/unattended-upgrades.log
```

Test execution:

```bash
sudo unattended-upgrade --dry-run --debug
```

Expected results:

- Automatic package list updates enabled.
- Automatic unattended upgrades enabled.
- Security update activity available for inspection.

**Screenshot – Unattended Upgrades Logs**

![Unattended Upgrades](./screenshots/05_unattended_upgrades_log.png)

---

### 4.6 Corporate Identity – Users & Groups

**Objective:** Implement a departmental identity structure using Linux local accounts and groups.

Create departmental groups:

```bash
sudo groupadd it
sudo groupadd hr
sudo groupadd finance
sudo groupadd operations
```

Create corporate users:

```bash
sudo useradd -m -s /bin/bash alice
sudo useradd -m -s /bin/bash bob
sudo useradd -m -s /bin/bash charlie
sudo useradd -m -s /bin/bash david
```

Assign users to their respective departments:

```bash
sudo usermod -aG it alice
sudo usermod -aG hr bob
sudo usermod -aG finance charlie
sudo usermod -aG operations david
```

Set user passwords:

```bash
sudo passwd alice
sudo passwd bob
sudo passwd charlie
sudo passwd david
```

Identity verification:

```bash
id alice
id bob
id charlie
id david
```

Expected results:

Each user belongs to their corresponding departmental group.

**Screenshot – Corporate User & Group Matrix**

![User Group ID Matrix](./screenshots/06_user_group_id_matrix.png)

---

### 4.7 Filesystem Segregation – POSIX Permissions & ACLs

**Objective:** Enforce departmental filesystem isolation and prevent unauthorized cross-department access.

Create the corporate directory structure:

```bash
sudo mkdir -p /srv/company/{it,hr,finance,operations}
```

Assign departmental ownership:

```bash
sudo chown root:it /srv/company/it
sudo chown root:hr /srv/company/hr
sudo chown root:finance /srv/company/finance
sudo chown root:operations /srv/company/operations
```

Apply restrictive permissions:

```bash
sudo chmod 2770 /srv/company/it
sudo chmod 2770 /srv/company/hr
sudo chmod 2770 /srv/company/finance
sudo chmod 2770 /srv/company/operations
```

Configure default ACLs:

```bash
sudo setfacl -d -m g::rwx /srv/company/it
sudo setfacl -d -m g::rwx /srv/company/hr
sudo setfacl -d -m g::rwx /srv/company/finance
sudo setfacl -d -m g::rwx /srv/company/operations
```

ACL verification:

```bash
getfacl /srv/company/it
getfacl /srv/company/hr
getfacl /srv/company/finance
getfacl /srv/company/operations
```

Access control testing:

Authorized access:

```bash
sudo -u alice touch /srv/company/it/alice-test.txt
```

Unauthorized access:

```bash
sudo -u alice touch /srv/company/finance/alice-test.txt
```

Expected results:

- Department members can access their authorized directories.
- Cross-department access is denied.
- New files inherit the directory group through the setgid mechanism.

**Screenshot – POSIX Advanced Permissions**

![GETFACL Directory Output](./screenshots/07_getfacl_directory_output.png)

---

### 4.8 Privilege Management – Sudoers

**Objective:** Prevent unauthorized privilege escalation by standard departmental users.

Verify administrative privileges:

```bash
sudo -l
```

Check departmental user permissions:

```bash
sudo -l -U alice
sudo -l -U bob
sudo -l -U charlie
sudo -l -U david
```

Test unauthorized privilege escalation:

```bash
sudo -u alice sudo whoami
```

Expected result:

```text
alice is not in the sudoers file.
```

Validate sudoers syntax:

```bash
sudo visudo -c
```

Expected result:

```text
/etc/sudoers: parsed OK
```

Security outcome:

- Administrative privileges restricted to authorized accounts.
- Standard departmental users cannot execute privileged commands.
- Sudoers configuration syntax verified.

**Screenshot – Sudo Privilege Enforcement**

![Sudo Privilege Test](./screenshots/08_sudo_privilege_test.png)

---

### 4.9 Security Auditing & Telemetry – Auditd

**Objective:** Monitor critical system configuration files and generate security audit events.

Install audit tools:

```bash
sudo apt install auditd audispd-plugins -y

sudo systemctl enable --now auditd
```

Create the audit rules file:

`/etc/audit/rules.d/50-linux-hardening.rules`

```text
-w /etc/ssh/sshd_config -p wa -k ssh_config
-w /etc/ssh/sshd_config.d/ -p wa -k ssh_config
-w /etc/sudoers -p wa -k sudo_config
-w /etc/sudoers.d/ -p wa -k sudo_config
-w /etc/passwd -p wa -k identity
-w /etc/group -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/gshadow -p wa -k identity
```

Load audit rules:

```bash
sudo augenrules --load
```

Verify active rules:

```bash
sudo auditctl -l
```

Generate and inspect audit events:

```bash
sudo touch /etc/ssh/sshd_config.d/99-audit-test.conf

sudo ausearch -k ssh_config
```

Remove the test file:

```bash
sudo rm /etc/ssh/sshd_config.d/99-audit-test.conf
```

Inspect audit logs:

```bash
sudo tail -n 50 /var/log/audit/audit.log
```

Expected results:

- Auditd service active.
- Security monitoring rules loaded.
- Configuration file activity recorded.
- Events searchable through audit keys.

**Screenshot – Auditd Security Telemetry**

![Auditd Log Generation](./screenshots/09_auditd_log_generation.png)

---

## 5. Security Validation Matrix

The following matrix summarizes the expected outcomes of the security tests.

| Security Control | Validation Method | Expected Outcome |
|---|---|---|
| SSH Root Login | Remote root login test | DENIED |
| SSH Password Authentication | Password-only SSH attempt | DENIED |
| SSH Public Key | Authorized key connection | SUCCESS |
| UFW | `ufw status verbose` | ACTIVE |
| Fail2ban | `fail2ban-client status sshd` | ACTIVE |
| Automated Updates | Configuration and log inspection | ENABLED |
| User Management | `id username` | VERIFIED |
| Department Isolation | Cross-department access test | DENIED |
| Sudo Restrictions | Unauthorized sudo test | DENIED |
| Auditd | `auditctl -l` | RULES LOADED |

*Note: These are expected outcomes. Actual test results and screenshots should be added after successful validation.*

## 6. Repository Structure

```text
IT-labs/
│
├── README.md
│
├── 01-linux-hardening-and-ac/
│   │
│   ├── README.md
│   │
│   ├── screenshots/
│   │   ├── 01_base_ubuntu_install.png
│   │   ├── 02_ssh_hardened_config.png
│   │   ├── 03_ufw_status_verbose.png
│   │   ├── 04_fail2ban_jail_status.png
│   │   ├── 05_unattended_upgrades_log.png
│   │   ├── 06_user_group_id_matrix.png
│   │   ├── 07_getfacl_directory_output.png
│   │   ├── 08_sudo_privilege_test.png
│   │   └── 09_auditd_log_generation.png
│   │
│   └── scripts/
│
└── _templates/
```

## 7. Key Skills Demonstrated

This project demonstrates practical knowledge in:

**Linux System Administration**
- Ubuntu Server installation and configuration.
- Linux service management with systemd.
- Package management and security updates.
- User and group administration.

**Infrastructure Security**
- SSH hardening and key-based authentication.
- Firewall configuration and network access control.
- Brute-force attack prevention.
- Security baseline implementation.

**Identity & Access Management**
- Departmental identity structures.
- Role-based filesystem access.
- POSIX permissions and ACL management.
- Least privilege and sudo restrictions.

**Security Monitoring**
- Auditd configuration.
- Security event collection.
- Log analysis and verification.
- Security control validation.

## 8. Lessons Learned

This lab provided hands-on experience in implementing a layered Linux security baseline within a simulated corporate environment.

Key takeaways:

- Understanding the importance of securing remote administrative access.
- Applying defense-in-depth principles to Linux infrastructure.
- Implementing granular access control through users, groups and ACLs.
- Enforcing least-privilege principles.
- Automating intrusion prevention and security updates.
- Monitoring critical configuration changes through system auditing.
- Validating security controls through practical testing.

The project also highlights the importance of documenting configurations and maintaining verifiable evidence of security enforcement.

## 9. Project Status & Future Improvements

**Current project scope:** Linux Hardening & Access Control.

Future improvements may include:

- Centralized authentication with LDAP or Active Directory.
- Centralized log collection and SIEM integration.
- Advanced audit rules and monitoring.
- Automated security configuration using Ansible.
- Automated compliance checks.
- Infrastructure configuration backup and recovery.

---

**Author:** Paul-LORENZO-IT  
**Platform:** Ubuntu Server 24.04 LTS  
**Project:** Systems, Networks & IAM Learning Path  
**Focus:** Linux Administration | Infrastructure Security | Identity & Access Management

[← Back to IT-labs Portfolio](../README.md)
