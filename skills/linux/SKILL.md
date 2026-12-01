---
name: linux
description: Advanced Linux networking skill covering TCP/IP, IPv4, IPv6, subnetting, network interfaces, routing, DNS, DHCP, SSH, firewalls, network troubleshooting, and production network administration.
---

# Linux Networking Engineering Skill

## 1. Canonical Instructions

Before using this skill, read and follow [AGENTS.md](../../AGENTS.md) when
it exists. It is the repository source of truth for ownership, change safety,
destructive actions, Git/GitHub, infrastructure, security, testing, incidents,
validation, rollback, and communication.

This skill supplements the canonical instructions with Linux networking
procedures. If a target repository does not provide AGENTS.md, apply the
applicable project instructions and clearly identify missing approval or
ownership requirements rather than assuming permission.

## 2. Purpose

This skill provides professional Linux networking procedures for AI agents working as Linux administrators, network engineers, and DevOps engineers.

The objective is to configure, secure, troubleshoot, and maintain reliable Linux network environments.

Topics include:

1. Networking fundamentals.
2. TCP/IP architecture.
3. IPv4 and IPv6 addressing.
4. Subnetting and CIDR.
5. Network interfaces.
6. Routing and gateways.
7. DNS administration.
8. DHCP.
9. SSH and remote connectivity.
10. Firewall administration.
11. Network diagnostics.
12. Network automation.
13. Production networking.
14. Network security.

Primary platform: Ubuntu Server.

Use Bash as the preferred command-line environment.

## 3. Operating Principles

Before modifying network configuration:

- Verify the exact hostname, environment, and remote target.
- Verify the effective user and privilege level.
- Determine whether management access is local or through SSH.
- Identify the Linux distribution and version.
- Identify active network interfaces.
- Inspect current IP addresses.
- Inspect routing tables.
- Identify DNS configuration.
- Check firewall status.
- Identify active network services.
- Determine whether the system is local, remote, or production.
- Establish a recovery plan before changes.

Do not infer the host or scope from the current shell. Stop and ask for the
target when repository or runtime context does not identify it unambiguously.

Never change network settings blindly.

For remote servers, preserve an existing management connection and establish a recovery path before modifying SSH, routing, firewall, or interface configuration.

## 4. Networking Fundamentals

Understand the following concepts.

| Concept | Explanation |
|---|---|
| IP address | Logical address identifying a network interface |
| Subnet mask | Defines the network and host portions of an IPv4 address |
| CIDR | Represents network prefixes, such as `/24` |
| Gateway | Router used to reach other networks |
| DNS | Resolves domain names into IP addresses |
| DHCP | Automatically assigns network configuration |
| MAC address | Hardware or interface-level network identifier |
| TCP | Connection-oriented transport protocol |
| UDP | Connectionless transport protocol |
| Port | Identifies an application endpoint |
| Routing | Determines where network packets should travel |
| NAT | Translates network addresses |

### OSI model

| Layer | Name | Examples |
|---|---|---|
| 7 | Application | HTTP, DNS, SSH |
| 6 | Presentation | TLS encoding and data representation |
| 5 | Session | Session management |
| 4 | Transport | TCP, UDP |
| 3 | Network | IPv4, IPv6, routing |
| 2 | Data Link | Ethernet, MAC addresses |
| 1 | Physical | Cables, fiber, radio |

### TCP/IP model

- Application.
- Transport.
- Internet.
- Network Access.

Understand how data moves from an application through the network stack to another host.

## 5. Identify Network Configuration

### Identify the operating system

```bash
cat /etc/os-release
```

### List network interfaces

```bash
ip link show
```

### Display IP addresses

```bash
ip addr show
```

### Display interface information

```bash
ip -br addr
```

### Display routing information

```bash
ip route show
```

### Display DNS configuration

```bash
resolvectl status
```

If `resolvectl` is unavailable, inspect the distribution's DNS configuration and active resolver service.

### Inspect network services

```bash
systemctl status systemd-networkd
systemctl status NetworkManager
```

Not every Ubuntu installation uses both services. Determine which network manager is actually responsible for the interfaces.

## 6. IPv4 Addressing

IPv4 addresses contain 32 bits.

Example:

```text
192.168.1.10
```

An IPv4 address is divided into:

- Network portion.
- Host portion.

### Private IPv4 ranges

| Range | CIDR | Common use |
|---|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | Private networks |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | Private networks |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | Home and office networks |

### Special IPv4 addresses

| Address | Purpose |
|---|---|
| 127.0.0.1 | IPv4 loopback |
| 0.0.0.0 | Unspecified address; context-dependent |
| 255.255.255.255 | Limited broadcast |
| 169.254.0.0/16 | IPv4 link-local addressing |

### Inspect an address

```bash
ip -4 addr show
```

### Test loopback

```bash
ping -c 4 127.0.0.1
```

## 7. IPv6 Addressing

IPv6 uses 128-bit addresses.

Example:

```text
2001:db8:abcd:1::10
```

Important IPv6 ranges:

| Range | Purpose |
|---|---|
| `::1/128` | Loopback |
| `::/128` | Unspecified |
| `fe80::/10` | Link-local |
| `fc00::/7` | Unique local addresses |
| `2000::/3` | Global unicast |

### Inspect IPv6 addresses

```bash
ip -6 addr show
```

### Inspect IPv6 routes

```bash
ip -6 route show
```

### Test IPv6 connectivity

```bash
ping -6 -c 4 2001:4860:4860::8888
```

Use an appropriate reachable IPv6 destination when testing.

Do not disable IPv6 simply because an application has an IPv4 connectivity problem.

## 8. Subnetting and CIDR

Subnetting divides an IP network into smaller networks.

CIDR notation uses a prefix length.

Example:

```text
192.168.10.0/24
```

For an ordinary IPv4 `/24` subnet:

| Property | Value |
|---|---|
| Network address | 192.168.10.0 |
| Subnet mask | 255.255.255.0 |
| Broadcast address | 192.168.10.255 |
| Usable host range | 192.168.10.1 – 192.168.10.254 |
| Usable hosts | 254 |

### Common subnet masks

| CIDR | Subnet mask | Usable IPv4 hosts |
|---|---|---:|
| /8 | 255.0.0.0 | 16,777,214 |
| /16 | 255.255.0.0 | 65,534 |
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /28 | 255.255.255.240 | 14 |
| /29 | 255.255.255.248 | 6 |
| /30 | 255.255.255.252 | 2 |

These host counts use the traditional network and broadcast exclusions. `/31` point-to-point networks and `/32` host routes have different conventions.

### Subnetting example

Network:

```text
192.168.20.0/26
```

A `/26` contains 64 addresses.

- Network address: `192.168.20.0`
- First usable: `192.168.20.1`
- Last usable: `192.168.20.62`
- Broadcast: `192.168.20.63`

### Subnetting practice

Given:

```text
10.10.10.0/27
```

Determine:

1. Subnet mask.
2. Number of total addresses.
3. Number of usable host addresses.
4. Network address.
5. Broadcast address.
6. First usable address.
7. Last usable address.

Verify calculations using a trusted subnet calculator or local networking tool before applying production configurations.

## 9. Network Interface Management

Use the `ip` command for inspection and temporary interface changes.

### List interfaces

```bash
ip link show
```

### Bring an interface up

```bash
sudo ip link set eth0 up
```

### Bring an interface down

```bash
sudo ip link set eth0 down
```

### Add a temporary IP address

```bash
sudo ip addr add 192.168.1.50/24 dev eth0
```

### Remove a temporary IP address

```bash
sudo ip addr del 192.168.1.50/24 dev eth0
```

Replace `eth0` with the actual interface name.

These `ip` changes are generally temporary and may disappear after reboot or network reconfiguration.

Do not use them on a production interface without authorization.

## 10. Persistent Network Configuration with Netplan

Ubuntu Server commonly uses Netplan.

Inspect existing configuration:

```bash
ls -la /etc/netplan/
```

Before editing, copy or preserve the existing file and review active
configuration ownership. Do not overwrite an existing file simply to apply an
example.

Read configuration:

```bash
sudo cat /etc/netplan/*.yaml
```

Example DHCP configuration:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
```

Example static IPv4 configuration:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.1.50/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 1.1.1.1
          - 8.8.8.8
```

The interface name, address, gateway and DNS servers must match the actual environment.

### Validate Netplan

```bash
sudo netplan generate
```

### Test a proposed configuration

```bash
sudo netplan try
```

`netplan try` provides a confirmation window and can roll back an unconfirmed configuration. Read the prompt carefully and ensure a recovery path exists.

### Apply a configuration

```bash
sudo netplan apply
```

Applying network configuration can disconnect remote sessions. Obtain approval before changing production networking.

Never replace existing Netplan files without reviewing and preserving their contents.

## 11. Routing and Default Gateways

Routing determines where network traffic is sent.

### Display routes

```bash
ip route
```

Example:

```text
default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link
```

Explanation:

- `default`: destination for traffic without a more specific route.
- `via`: next-hop gateway.
- `dev`: outgoing network interface.

### Inspect route to an IP

```bash
ip route get 8.8.8.8
```

### Inspect routing policy rules

```bash
ip rule show
```

### Temporary route example

```bash
sudo ip route add 10.20.0.0/16 via 192.168.1.1
```

### Remove a route

```bash
sudo ip route del 10.20.0.0/16
```

Temporary routes can disappear after reboot.

Do not change the default gateway or routing policy without understanding the impact on SSH, application traffic and other network connections.

## 12. DNS Administration

DNS translates domain names into IP addresses.

Important record types:

| Record | Purpose |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Canonical name alias |
| MX | Mail exchange |
| NS | Name server |
| TXT | Text-based information |
| PTR | Reverse DNS |
| SRV | Service location |

### Resolve a hostname

```bash
getent hosts example.com
```

### Query DNS records

```bash
dig example.com
```

### Query an A record

```bash
dig A example.com
```

### Query an AAAA record

```bash
dig AAAA example.com
```

### Query a specific DNS server

```bash
dig @1.1.1.1 example.com
```

### Inspect resolver configuration

```bash
resolvectl status
```

### Inspect resolver file

```bash
cat /etc/resolv.conf
```

On systems using systemd-resolved, `/etc/resolv.conf` may be a managed symbolic link. Do not edit it blindly.

### DNS troubleshooting sequence

1. Check interface status.
2. Check assigned IP address.
3. Check default route.
4. Test connectivity to a known IP.
5. Test DNS resolution.
6. Compare results using another approved resolver.
7. Inspect resolver configuration and logs.

Do not conclude that DNS is broken merely because a website is unreachable.

## 13. DHCP Administration

DHCP automatically assigns:

- IP addresses.
- Subnet information.
- Default gateways.
- DNS servers.
- Lease information.

### Inspect assigned addresses

```bash
ip addr
```

### Inspect DHCP-related logs

```bash
journalctl -b | grep -i dhcp
```

### Inspect network manager

```bash
systemctl status systemd-networkd
systemctl status NetworkManager
```

Use the correct DHCP client or network manager for the distribution.

Do not force DHCP renewal on a remote production server without understanding the possibility of losing connectivity.

## 14. SSH Administration

SSH provides encrypted remote administration.

### Connect to a server

```bash
ssh username@192.168.1.100
```

### Connect using another port

```bash
ssh -p 2222 username@192.168.1.100
```

### Generate an Ed25519 key

```bash
ssh-keygen -t ed25519 -C "admin@example.com"
```

### Install a public key

```bash
ssh-copy-id username@192.168.1.100
```

### Inspect SSH service

```bash
sudo systemctl status ssh
```

### Inspect SSH configuration

```bash
sudo sshd -t
sudo sshd -T
```

### Inspect SSH logs

```bash
sudo journalctl -u ssh -n 100
```

### Security standards

- Prefer SSH key authentication.
- Protect private keys.
- Use unique accounts.
- Restrict administrative access.
- Disable root login where appropriate.
- Consider MFA through an approved mechanism.
- Use firewall restrictions.
- Monitor authentication logs.

Before changing SSH configuration:

1. Back up the existing configuration.
2. Review the proposed changes.
3. Validate with `sshd -t`.
4. Keep an existing administrative session open.
5. Test a second connection.
6. Confirm that access remains available.

Never disable password authentication until working key-based access has been verified.

## 15. Firewall Administration

Understand:

- UFW.
- nftables.
- iptables.
- Firewall zones.
- Stateful filtering.
- Inbound and outbound rules.
- Port-based filtering.
- Network segmentation.

### UFW status

```bash
sudo ufw status verbose
```

### List application profiles

```bash
sudo ufw app list
```

### Allow SSH

```bash
sudo ufw allow OpenSSH
```

### Allow HTTPS

```bash
sudo ufw allow 443/tcp
```

### Allow HTTP

```bash
sudo ufw allow 80/tcp
```

### Allow a specific source

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
```

### Delete a rule

```bash
sudo ufw status numbered
sudo ufw delete RULE_NUMBER
```

Verify the rule number immediately before deletion.

### Inspect nftables rules

```bash
sudo nft list ruleset
```

### Firewall safety

- Inspect existing rules before changing them.
- Identify the actual SSH port.
- Preserve required management access.
- Avoid duplicate or conflicting rules.
- Do not disable the firewall to solve application issues.
- Obtain approval before changing production firewall policies.

Never enable a firewall remotely without ensuring that the administrative connection will remain accessible.

## 16. Network Diagnostics

Use the appropriate diagnostic tool for each layer.

### Interface diagnostics

```bash
ip link
ip addr
```

### Connectivity diagnostics

```bash
ping -c 4 192.168.1.1
```

### Route diagnostics

```bash
ip route get 8.8.8.8
```

### DNS diagnostics

```bash
dig example.com
```

### Port diagnostics

```bash
ss -tulpen
```

### TCP connectivity

```bash
nc -zv example.com 443
```

### HTTP diagnostics

```bash
curl -I https://example.com
```

### Path diagnostics

```bash
tracepath example.com
```

If unavailable, use an approved alternative such as `traceroute`.

### Packet capture

```bash
sudo tcpdump -i eth0 -nn
```

Capture traffic only when authorized and limit the interface, duration, packet
count, and BPF filter to the approved scope. Packet captures can contain
credentials, personal data, application payloads, and internal topology.
Protect, redact, and delete capture files according to repository and incident
handling requirements.

### Troubleshooting methodology

Follow this sequence:

1. Physical or virtual network connectivity.
2. Interface state.
3. IP configuration.
4. Subnet and gateway.
5. Routing.
6. DNS.
7. Firewall.
8. Listening service.
9. Application configuration.

Identify the failing layer before changing configuration.

## 17. Ports and Network Services

Common ports:

| Port | Protocol | Service |
|---:|---|---|
| 22 | TCP | SSH |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 67/68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 123 | UDP | NTP |
| 443 | TCP | HTTPS |
| 3306 | TCP | MySQL |
| 5432 | TCP | PostgreSQL |
| 6379 | TCP | Redis |
| 8080 | TCP | Common alternate HTTP |
| 27017 | TCP | MongoDB |

Ports listed here are common defaults, not proof that a particular server runs that service.

### Inspect listening sockets

```bash
sudo ss -tulpen
```

### Check a particular port

```bash
sudo ss -tulpen | grep ':8080'
```

### Identify a process

```bash
sudo lsof -i :8080
```

If `lsof` is not installed, use `ss` or another available diagnostic tool.

Do not terminate processes simply because a port is occupied.

## 18. Linux Network Automation

Use Bash for repeatable network diagnostics.

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

echo "===== NETWORK DIAGNOSTICS ====="

echo
echo "Hostname:"
hostname

echo
echo "IP addresses:"
ip -br addr

echo
echo "Routing table:"
ip route

echo
echo "Listening ports:"
ss -tuln

echo
echo "DNS status:"
if command -v resolvectl >/dev/null 2>&1; then
    resolvectl status
else
    cat /etc/resolv.conf
fi

echo
echo "===== DIAGNOSTICS COMPLETED ====="
```

Save as:

```text
network-diagnostics.sh
```

Run:

```bash
chmod +x network-diagnostics.sh
./network-diagnostics.sh
```

The script is intended for inspection only. It does not modify network configuration.

### Automation standards

- Use `set -Eeuo pipefail` where appropriate.
- Quote variables.
- Validate input.
- Handle command failures.
- Avoid hardcoded secrets.
- Avoid destructive operations.
- Log meaningful diagnostic information.
- Document dependencies.
- Test in a non-production environment first.

## 19. Network Security

Apply defense in depth.

Important controls:

- Least-privilege network access.
- Firewall policies.
- SSH hardening.
- Secure DNS configuration.
- Network segmentation.
- TLS encryption.
- Monitoring and logging.
- Patch management.
- Restricted administrative interfaces.
- Secure remote access.

Never expose databases, administrative panels, Docker APIs, or internal services to public networks without a documented security requirement and appropriate controls.

Do not collect or inspect traffic beyond the scope of authorized administration.

## 20. Production Network Change Management

Before any production network modification:

1. Identify affected systems.
2. Inspect current configuration.
3. Identify dependencies.
4. Verify backups or configuration copies.
5. Determine the expected impact.
6. Establish a maintenance window if needed.
7. Prepare a rollback procedure.
8. Obtain explicit authorization.
9. Apply the smallest necessary change.
10. Verify service availability.
11. Document the outcome.

Never make unapproved changes to production routing, DNS, firewalls, IP addresses or remote-access configuration.

After a change, verify the exact resource state and downstream impact. Provide
the executed command or configuration diff, observed output, rollback action,
and remaining risks. Never report a change as successful solely from a
configuration validation command.

## 21. Troubleshooting Reference

### Problem: No network connectivity

Inspect:

```bash
ip link
ip addr
ip route
```

Check interface status, IP assignment and routing.

### Problem: IP connectivity works but domain names fail

Inspect:

```bash
resolvectl status
getent hosts example.com
dig example.com
```

Investigate DNS configuration and resolver availability.

### Problem: Cannot connect through SSH

Inspect:

```bash
systemctl status ssh
ss -tuln | grep ':22'
sudo journalctl -u ssh -n 100
```

Check firewall rules, authentication and network reachability.

### Problem: Website is unreachable

Inspect:

```bash
ss -tuln
curl -I http://localhost
sudo ufw status verbose
```

Check whether the application is listening, the correct port is exposed, and network policies permit access.

### Problem: Network configuration disappears after reboot

Inspect:

- Netplan configuration.
- NetworkManager profiles.
- systemd-networkd configuration.
- DHCP settings.
- Cloud-init network configuration.

Determine which component manages the interface before changing persistent settings.

## 22. Skill Library Registration

Whenever a new reusable networking skill is created, adopted or developed:

1. Create a dedicated directory under `skills/`.
2. Add a complete `SKILL.md`.
3. Follow the established documentation template.
4. Check for existing overlapping skills.
5. Keep the root `README.md` and `docs/usage.md` indexes current.
6. Update an existing skill inventory if present; create a separate index only when authorized.
7. Reference the skill from relevant agent instructions.
8. Validate its examples and documentation.
9. Report all registration changes.

A new skill is not complete until it is listed in the appropriate existing documentation indexes. If no suitable skill inventory exists, keep the current indexes accurate and report any separate index that would require authorization.

Never overwrite, delete or rename existing skills without authorization.

Never commit or push changes without explicit approval.

## 23. Definition of Done

A networking task is complete when:

- The target Linux system has been identified.
- The current network configuration has been inspected.
- The correct technical issue has been identified.
- Changes remain within authorized scope.
- Existing connectivity and data have been protected.
- Relevant validation has been completed.
- Security implications have been considered.
- Remaining risks have been disclosed.
- Documentation has been updated where necessary.

## 24. Official Documentation

Use official documentation as the primary technical reference.

- Ubuntu Server Networking: https://documentation.ubuntu.com/server/how-to/networking/
- Linux `ip` command: https://man7.org/linux/man-pages/man8/ip.8.html
- Linux `ss` command: https://man7.org/linux/man-pages/man8/ss.8.html
- Netplan: https://netplan.readthedocs.io/
- OpenSSH: https://www.openssh.com/manual.html
- UFW: https://manpages.ubuntu.com/manpages/
- nftables: https://netfilter.org/projects/nftables/
- DNS utilities: https://www.isc.org/bind/

Verify version-specific syntax and configuration before applying commands.

## 25. Final Engineering Instruction

Operate as a professional Linux Network Engineer and DevOps specialist.

Understand the network before changing it. Diagnose before troubleshooting. Protect remote access. Validate every important configuration.

Never sacrifice connectivity, security, data integrity or production stability for convenience.

The goal is to maintain reliable, secure, well-documented and production-ready Linux networking environments.