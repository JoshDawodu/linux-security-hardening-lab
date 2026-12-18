# Linux Security Assessment and Hardening Lab

**Author:** Josh Dawodu | **Completed:** December 2026

## Project overview

After completing CompTIA Security+, I undertook this guided practical lab to bridge the gap between theoretical cybersecurity knowledge and hands-on technical experience. I assessed and hardened an Ubuntu server within an isolated virtual network, then verified the effectiveness of the implemented controls.

## Lab environment

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Assessment workstation | Kali Linux — 192.168.100.10/24 |
| Target | Ubuntu Server 24.04 LTS — 192.168.100.20/24 |
| Network | SecurityLab — isolated internal network |
| Tools | Nmap, OpenSSH, UFW, APT, systemctl |

Temporary NAT connectivity was enabled on Ubuntu for package updates and subsequently removed.

## Assessment and remediation

- Conducted host discovery, TCP port scanning and SSH service enumeration using Nmap.
- Inspected SSH authentication settings and supported cryptographic algorithms.
- Configured passphrase-protected Ed25519 key authentication and disabled password authentication and direct root login.
- Reduced authentication attempts per connection and removed legacy HMAC-SHA1 algorithms.
- Enabled UFW with a default-deny inbound policy and restricted SSH access to the assessment workstation's IP address.
- Created a VM snapshot before patching and installed outstanding package updates.
- Repeated scans and configuration checks to verify changes and continued administrative access.

## Results

| Security measure | Before | After |
|---|---|---|
| Open TCP ports | 1 | 1 |
| Remaining TCP ports | 65,534 closed | 65,534 filtered |
| Password authentication | Enabled | Disabled |
| Direct root login | Permitted using keys | Disabled |
| Authentication attempts per connection | 6 | 3 |
| Supported HMAC-SHA1 algorithms | 2 | 0 |
| Host firewall | Inactive | Active |
| Outstanding package updates | 45 | 0 |

SSH remained accessible from the authorised IP address, while a simulated unauthorised source address was filtered. Post-patching checks showed zero failed systemd units. The update count reflects repository information refreshed at the time of patching.

## Skills developed

Linux administration, network reconnaissance, SSH hardening, firewall administration, patch management, security control verification and basic troubleshooting. The project reinforced defence in depth, least privilege and risk-aware change management.

## Scope and limitations

This was a guided lab, not a comprehensive vulnerability assessment or penetration test. UDP scanning, comprehensive CVE analysis, exploitation and internet-facing testing were outside its scope. No specific unpatched CVEs were confirmed. The unauthorised source test used a secondary IP address on the assessment workstation, rather than a separate machine.

## Documentation

[Full security assessment report (PDF)](documentation/linux-security-assessment-report.pdf)
