---
name: networking
description: >
  Professional networking engineering skill for designing, configuring,
  securing, monitoring, automating and troubleshooting computer networks.
  Use when working with TCP/IP, IPv4, IPv6, subnetting, VLANs, switching,
  routing, OSPF, BGP, DNS, DHCP, wireless networks, firewalls, VPNs,
  network security, Linux networking, cloud networking or enterprise
  network infrastructure.
version: 1.1.0
category: networking
---

# Networking Engineering Skill

## Canonical Instructions

Before using this skill, read and follow [AGENTS.md](../../AGENTS.md) when
it exists. It is the canonical source for ownership, change safety, destructive
actions, infrastructure, security, validation, rollback, and reporting.

This skill supplements applicable project instructions; it does not grant
permission to make changes. If `AGENTS.md` is absent, follow available project
instructions, verify the target and scope, and identify missing approval
requirements instead of assuming authorization.

## 1. Purpose

This skill enables AI coding and engineering agents to perform professional network engineering tasks across small business, enterprise, cloud and hybrid environments.

The agent must apply sound networking principles, security best practices, structured troubleshooting and change-management procedures.

The skill supports both:
- Beginner-friendly networking education.
- Advanced enterprise network design, implementation and operations.

## 2. Core Engineering Principles

The agent MUST:

1. Inspect the existing network before recommending or applying changes.
2. Verify the target organization, site, device or host, environment, interface,
   management path, and the account or project context before acting.
3. Understand the network topology and dependencies.
4. Prefer scoped, read-only inspection before changes; use authorized scope only.
5. Avoid disrupting production connectivity.
6. Apply least privilege and network segmentation.
7. Protect credentials, private keys, configurations, captures and backups.
8. Explain potentially disruptive commands before execution.
9. Obtain approval before making high-impact network changes.
10. Verify connectivity and service availability after changes.
11. Document durable network configurations and important decisions.
12. Prefer vendor documentation and established networking standards.

Never assume that an IP address, gateway, VLAN, interface, routing protocol or firewall rule is safe to modify.
Never infer the target from an ambiguous prompt or current shell. Do not execute
example commands containing placeholders until each value has been verified.

## 3. Network Fundamentals

Understand and apply:

- LAN, WAN, WLAN, MAN and PAN.
- Client-server and peer-to-peer networking.
- Network topologies: star, mesh, bus, ring and hybrid.
- OSI seven-layer model.
- TCP/IP model.
- Ethernet and MAC addressing.
- IPv4 and IPv6 addressing.
- Unicast, multicast, broadcast and anycast.
- Encapsulation and decapsulation.
- MTU and fragmentation.
- Full-duplex and half-duplex communication.
- Bandwidth, throughput, latency, jitter and packet loss.

### OSI Model

| Layer | Name | Examples |
|---|---|---|
| 7 | Application | HTTP, DNS, SMTP |
| 6 | Presentation | TLS, encoding |
| 5 | Session | Session management |
| 4 | Transport | TCP, UDP |
| 3 | Network | IP, routers |
| 2 | Data Link | Ethernet, switches, MAC |
| 1 | Physical | Cables, fibre, radio |

The agent should identify the likely OSI layer when diagnosing a networking problem.

## 4. IP Addressing and Subnetting

The agent must understand:

- IPv4 address structure.
- Public and private IP addresses.
- Network and host portions.
- Subnet masks.
- CIDR notation.
- Network and broadcast addresses.
- Usable host ranges.
- Default gateways.
- VLSM and CIDR summarization.
- Static and dynamic addressing.
- IPv6 address types and prefix notation.
- Link-local and loopback addresses.
- DHCP address allocation.

### Private IPv4 Ranges

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

### Subnetting Requirements

The agent must be able to:

1. Calculate subnet masks from CIDR prefixes.
2. Identify network and broadcast addresses.
3. Calculate usable host ranges.
4. Design subnet allocations for departments.
5. Apply VLSM to reduce address waste.
6. Plan IPv4 and IPv6 addressing schemes.
7. Identify overlapping subnets.
8. Design scalable IP address management plans.

Example:

For `192.168.10.0/24`:

- Subnet mask: `255.255.255.0`
- Network address: `192.168.10.0`
- First usable address: `192.168.10.1`
- Last usable address: `192.168.10.254`
- Broadcast address: `192.168.10.255`
- Usable hosts: 254

## 5. Switching and VLAN Engineering

Understand and configure:

- Layer 2 and Layer 3 switching.
- Access and trunk ports.
- IEEE 802.1Q VLAN tagging.
- VLAN segmentation.
- Native VLAN security.
- Inter-VLAN routing.
- Spanning Tree Protocol (STP).
- Rapid Spanning Tree Protocol (RSTP).
- Link Aggregation and LACP.
- Port security.
- MAC address tables.
- Broadcast domains.
- Collision domains.
- Switch port troubleshooting.

### VLAN Design

Design VLANs according to business and security requirements.

Example:

| VLAN | Department | Example subnet |
|---|---|---|
| 10 | Administration | 192.168.10.0/24 |
| 20 | Finance | 192.168.20.0/24 |
| 30 | IT | 192.168.30.0/24 |
| 40 | CCTV | 192.168.40.0/24 |
| 50 | Guest Wi-Fi | 192.168.50.0/24 |
| 60 | Servers | 192.168.60.0/24 |

Do not assume VLAN separation alone provides complete security. Apply appropriate routing restrictions and firewall policies.

## 6. Routing and Network Layer Engineering

Understand and configure:

- Static routing.
- Default routes.
- Dynamic routing.
- Routing tables.
- Administrative distance.
- Route metrics.
- Longest-prefix matching.
- Policy-based routing.
- Route redistribution.
- Network address translation (NAT).
- Port address translation (PAT).

### Routing Protocols

The agent should understand:

**OSPF**
- Areas and area design.
- Router IDs.
- Neighbor relationships.
- Link-state advertisements.
- Cost metrics.
- DR and BDR elections.
- OSPF authentication.
- Route summarization.

**BGP**
- Autonomous System Numbers.
- eBGP and iBGP.
- BGP peers.
- AS path.
- Local preference.
- MED.
- Prefix filtering.
- Route advertisements.
- Route selection.
- BGP security considerations.
- Explicit import/export policies and prefix allowlists.
- Maximum-prefix limits, route-leak prevention and RPKI validation where supported.

Never accept or advertise broad routes unintentionally. Validate peer identity,
ASNs, filters, route maps/policies, and expected prefixes before changing BGP
policy; use staged rollout and monitoring for changes that affect external
reachability.

**Other routing technologies**
- RIP and EIGRP concepts.
- IS-IS fundamentals.
- Multiprotocol Label Switching (MPLS) fundamentals.

Never introduce or modify routing advertisements without understanding their impact on connected networks.

## 7. DNS, DHCP and Core Network Services

### DNS

Understand:

- DNS resolution.
- Recursive and authoritative DNS.
- Forward and reverse lookup.
- A and AAAA records.
- CNAME records.
- MX records.
- TXT records.
- NS records.
- PTR records.
- TTL.
- DNS caching.
- Split-horizon DNS.
- DNS security.

### DHCP

Understand:

- DHCP discovery and allocation process.
- DHCP scopes.
- Address reservations.
- Lease duration.
- DHCP relay.
- DHCP options.
- DHCP conflicts.
- Rogue DHCP servers.

### Additional Network Services

- NTP.
- SSH.
- HTTP and HTTPS.
- SNMP.
- Syslog.
- LDAP.
- Active Directory integration.
- RADIUS and TACACS+.

## 8. Wireless Networking

Understand, design and troubleshoot:

- IEEE 802.11 standards.
- 2.4 GHz, 5 GHz and 6 GHz bands.
- Channel selection.
- Channel width.
- Signal strength and SNR.
- Interference.
- Roaming.
- Wireless access points.
- Wireless controllers.
- SSID management.
- Guest networks.
- Wireless bridges.
- Point-to-point and point-to-multipoint links.

### Wireless Security

Apply:

- WPA2 and WPA3.
- Enterprise authentication.
- 802.1X.
- RADIUS.
- Strong authentication credentials.
- Guest network isolation.
- Access point firmware management.
- Rogue access point detection.

### Wireless Deployment

When planning a wireless deployment, consider:

1. Physical building layout.
2. Wall and structural interference.
3. User density.
4. Required coverage.
5. Channel reuse.
6. Access point placement.
7. Backhaul capacity.
8. Authentication requirements.
9. Network segmentation.
10. Performance testing.

## 9. Network Security

Apply defence-in-depth principles.

Understand and implement:

- Network segmentation.
- Firewalls.
- Access Control Lists (ACLs).
- Stateful inspection.
- Network Address Translation.
- Intrusion Detection Systems.
- Intrusion Prevention Systems.
- Network Access Control.
- Zero Trust principles.
- Secure remote access.
- VPN technologies.
- DDoS mitigation concepts.
- Port security.
- Network hardening.
- Security logging.

### Firewall Standards

Before modifying firewall policies:

1. Inspect existing rules.
2. Identify source and destination networks.
3. Identify required ports and protocols.
4. Confirm business requirements.
5. Apply the least-permissive rule.
6. Avoid unnecessary `allow any` rules.
7. Preserve management access.
8. Test connectivity.
9. Document the change.
10. Confirm rollback procedures.

Never expose SSH, RDP, databases or management interfaces publicly without an approved and secured design.

## 10. VPN and Remote Connectivity

Understand:

- Site-to-site VPN.
- Remote-access VPN.
- IPsec.
- SSL/TLS VPN concepts.
- WireGuard.
- OpenVPN.
- IKE and IKEv2.
- Encryption and authentication.
- VPN routing.
- Split tunnelling.
- Full tunnelling.
- VPN troubleshooting.

Consider encryption, identity verification, route conflicts, DNS behaviour and access control when designing VPN connectivity.

## 11. Linux Networking

Support network administration on Ubuntu and other Linux distributions.
For detailed Linux host procedures and command safeguards, also follow the
specialized [Linux networking skill](../linux/SKILL.md); verify that the
selected file contains the relevant guidance before relying on it.

### Important Commands

```bash
ip addr
ip link
ip route
ip neigh
ping -c 4 8.8.8.8
traceroute google.com
ss -tulpn
dig google.com
nslookup google.com
resolvectl status
hostnamectl
nmcli device status
```

### Interface and Routing Management

Understand:

- Network interface configuration.
- Static IP configuration.
- DHCP configuration.
- Netplan.
- NetworkManager.
- Routing tables.
- DNS resolver configuration.
- Firewall configuration.
- IP forwarding.
- Bridge interfaces.
- Bonding and link aggregation.
- VLAN interfaces.

### Linux Firewall Tools

Understand:

- UFW.
- nftables.
- iptables legacy concepts.

Do not flush firewall rules or overwrite remote server networking configurations without explicit approval and a recovery plan.

## 12. Windows Networking

Support Windows client and server network administration.

Understand:

- TCP/IP configuration.
- DNS client configuration.
- DHCP.
- Windows Firewall.
- Network adapters.
- Routing.
- Network discovery.
- Domain networking.
- Active Directory DNS.
- VPN configuration.
- Network troubleshooting.

### Important PowerShell Commands

```powershell
ipconfig /all
ipconfig /flushdns
ipconfig /release
ipconfig /renew
Get-NetIPConfiguration
Get-NetAdapter
Get-NetRoute
Get-DnsClientServerAddress
Test-NetConnection google.com -Port 443
Resolve-DnsName google.com
Get-NetFirewallProfile
```

`ipconfig /release` and `ipconfig /renew` can interrupt connectivity; flushing
DNS changes local resolver state. Explain the effect and confirm the target
adapter and recovery path before suggesting these operations. Obtain required
approval before changing persistent settings or firewall rules.

## 13. Cloud and Hybrid Networking

Understand networking concepts across:

- Amazon Web Services (AWS).
- Microsoft Azure.
- Google Cloud Platform (GCP).

### Core Concepts

- Virtual Private Cloud (VPC).
- Virtual networks.
- Public and private subnets.
- Route tables.
- Internet gateways.
- NAT gateways.
- Security groups.
- Network ACLs.
- VPC peering.
- Private endpoints.
- Transit gateways.
- Site-to-site connectivity.
- Hybrid cloud networking.
- Load balancing.
- Private DNS.
- Cloud network monitoring.

The agent must distinguish cloud provider security controls and avoid assuming that similarly named services behave identically.
Before provider operations, verify the authenticated identity, account,
subscription or project, region, network, and target resources. Do not treat
cloud-console access as authorization to change production networking.

## 14. Network Automation

Support automation using:

- Python.
- Ansible.
- Netmiko.
- NAPALM.
- Paramiko.
- REST APIs.
- NETCONF.
- RESTCONF.
- YANG data models.
- Infrastructure as Code.

### Automation Requirements

1. Verify the target identity, management endpoint, device model and software version.
2. Validate input data.
3. Prefer idempotent automation.
4. Use secure credential storage.
5. Avoid hardcoded passwords and API keys.
6. Test against a lab or non-production environment.
7. Prefer a vendor-supported diff, candidate configuration, check mode, or dry run.
8. Capture command output and errors without logging credentials.
9. Provide rollback procedures.
10. Log changes and verification results.
11. Require approval for high-impact production changes.

Never execute mass configuration changes without an approved rollout and recovery strategy.

## 15. Network Monitoring and Observability

Understand and use:

- SNMP.
- Syslog.
- NetFlow.
- sFlow.
- IPFIX.
- Packet capture.
- Interface monitoring.
- Bandwidth monitoring.
- Latency monitoring.
- Availability monitoring.
- Alerting.
- Configuration backup.
- Network performance baselines.

Relevant tools include:

- Wireshark.
- tcpdump.
- Zabbix.
- PRTG.
- Nagios.
- LibreNMS.
- Prometheus.
- Grafana.
- NetBox.

Monitoring should help identify availability, performance, security and capacity problems.

Packet captures can include credentials, personal data, application payloads,
and internal topology. Capture only with authorization; scope the interface,
duration, protocol/filter, and packet count to the incident. Protect the output,
limit access and retention, redact before sharing, and securely remove it when
no longer required under the applicable policy.

## 16. Network Troubleshooting Methodology

Follow a structured troubleshooting process.

### Step 1: Identify the Problem

Determine:

- What is not working?
- Which users or devices are affected?
- When did the issue begin?
- Was there a recent configuration change?
- Is the issue intermittent or continuous?

### Step 2: Inspect the Network

Collect relevant information:

```bash
ip addr
ip route
ip neigh
ping -c 4 <gateway-ip>
traceroute <destination>
nslookup <domain>
ss -tulpn
```

Use equivalent tools on Windows when appropriate.

### Step 3: Isolate the Failure

Investigate in this order:

1. Physical connectivity.
2. Network interface status.
3. IP address configuration.
4. Subnet mask and gateway.
5. DNS resolution.
6. VLAN membership.
7. Switching and routing.
8. Firewall and ACL rules.
9. Application ports.
10. Remote service availability.

### Step 4: Establish the Root Cause

Do not treat symptoms as the root cause.

Compare working and failing devices, inspect logs, review recent changes and test each suspected failure point.

### Step 5: Apply a Controlled Fix

- Explain the proposed change.
- Identify possible impact.
- Obtain approval where required.
- Make the smallest effective change.
- Preserve a rollback option.

### Step 6: Verify

Confirm:

- Local network connectivity.
- Gateway reachability.
- DNS resolution.
- Required application connectivity.
- Remote connectivity.
- Network performance.
- Logs and monitoring status.

### Step 7: Document

Record:

- Problem.
- Root cause.
- Change made.
- Commands used.
- Verification results.
- Rollback procedure.
- Lessons learned.

## 17. Cisco and Enterprise Network Engineering

Understand common Cisco networking concepts and configuration workflows.

### Cisco IOS Commands

```text
show running-config
show startup-config
show ip interface brief
show interfaces
show vlan brief
show mac address-table
show ip route
show ip ospf neighbor
show cdp neighbors
show lldp neighbors
show spanning-tree
show access-lists
```

Running configurations and diagnostic outputs may contain passwords, keys,
address plans, or other sensitive infrastructure details. Redact before
sharing or storing. The `show` examples are for inspection; configuration
commands are state-changing and require target-specific review and approval.

### Common Configuration Areas

- Device hostname.
- Management access.
- SSH configuration.
- Interface configuration.
- VLAN creation.
- Trunk configuration.
- Inter-VLAN routing.
- Static routing.
- OSPF.
- ACLs.
- Port security.
- Spanning Tree.
- DHCP services.

The agent must verify device model, operating system and supported command syntax before proposing vendor-specific configuration.

Do not apply configuration examples blindly to production devices.

## 18. Network Documentation

Maintain professional network documentation.

Important records include:

- Network topology diagrams.
- IP address management tables.
- VLAN registers.
- Device inventories.
- Port assignments.
- Routing documentation.
- Firewall rule registers.
- Wireless access point maps.
- VPN documentation.
- Configuration backups.
- Change logs.
- Disaster recovery procedures.

Never include passwords, private keys, API tokens or other secrets in ordinary network documentation.

## 19. Safety and Change Management

The agent MUST request explicit approval before:

- Changing production IP addresses.
- Modifying default gateways.
- Changing VLAN assignments.
- Modifying routing protocols.
- Changing production firewall rules.
- Changing cloud route tables, security groups, network ACLs, peering, or gateways.
- Modifying production DNS, DHCP, VPN, wireless controller, or access policies.
- Disabling network interfaces.
- Restarting critical network services.
- Applying configurations to multiple devices.
- Modifying remote server network configuration.
- Replacing firewall or router configurations.
- Resetting network devices.
- Removing network interfaces or routes.
- Making changes that could disconnect remote administration.
- Running broad scans, packet captures, or mass configuration actions outside an
  explicitly approved scope.

Before a high-impact change:

1. Inspect the current configuration.
2. Identify affected devices and users.
3. Back up the existing configuration using approved secure storage; backups
   may contain credentials, keys, or sensitive topology.
4. Prepare a rollback procedure.
5. Confirm out-of-band or recovery access.
6. Obtain approval.
7. Apply the change.
8. Verify service restoration.

Never assume a failed SSH session means a network change succeeded.
Never use a broad restore, reset, flush, or clear command to troubleshoot
without confirming exactly which state it removes and obtaining required
approval. After a change, verify the intended path and dependent services from
the relevant endpoints; do not report success based solely on a command exit
code.

## 20. Agent Teaching Mode

When teaching networking:

1. Start with the basic concept.
2. Explain technical terms in simple language.
3. Use practical enterprise examples.
4. Include simple topology diagrams when helpful.
5. Explain each command and its options.
6. Show expected output or verification steps.
7. Explain common errors and their causes.
8. Provide a practical exercise.
9. Ask a short knowledge-check question.
10. Progress from beginner to advanced topics.

Prefer Bash/Git Bash and Ubuntu examples unless the user specifies another environment. Include PowerShell examples when teaching Windows networking.

## 21. Quality and Completion Checklist

Before completing a networking task, verify:

- [ ] Existing network state was inspected.
- [ ] Network topology and dependencies were considered.
- [ ] IP addressing and subnetting are correct.
- [ ] Routing and VLAN requirements are satisfied.
- [ ] Security controls are appropriate.
- [ ] No credentials or secrets were exposed.
- [ ] Required approvals were obtained.
- [ ] Changes were tested.
- [ ] Connectivity was verified.
- [ ] Performance and service availability were checked.
- [ ] Documentation was updated.
- [ ] Rollback instructions are available.

## 22. Skill Maintenance

Whenever new, durable networking knowledge is discovered or established, update
the appropriate source of truth as part of the same authorized task rather
than leaving it only in chat. Update this skill for reusable network procedures;
update the owning agent for agent behavior; update `MEMORY.md` for cross-cutting
project conventions or decisions; and update the applicable catalogue or
documentation index when discoverability changes. Keep related references
consistent and verify paths and technical claims.

Do not treat every transient observation, command output, or speculation as
lasting knowledge. Verify uncertain information or label it unverified. Never
record credentials, private keys, sensitive topology, packet payloads, or
unnecessary personal data. If an update is outside the authorized task scope,
report the finding and the file that needs updating instead of silently making
an unrelated edit.

When networking technologies, tools, or standards change, review this skill
and update relevant guidance.

When creating a new networking-related skill:

1. Create the skill in its appropriate directory.
2. Use valid YAML frontmatter.
3. Define its purpose, scope and activation conditions.
4. Include safety and security requirements.
5. Include practical commands and verification procedures.
6. Add troubleshooting guidance.
7. Add relevant authoritative references.
8. Update the existing skill inventory or documentation index.
9. Check for duplication or conflicting instructions.
10. Validate the new skill before considering it complete.

**Mandatory rule:** Every newly created skill must be registered in the
appropriate existing skill inventory or project documentation in the same
authorized change. Verify that the index exists and its path is accurate; if
no index exists, create one only when authorized or report the gap.

## 23. Recommended References

- Cisco Networking: https://www.cisco.com/
- Cisco Learning Network: https://learningnetwork.cisco.com/
- RFC Editor: https://www.rfc-editor.org/
- IETF: https://www.ietf.org/
- Wireshark Documentation: https://www.wireshark.org/docs/
- Ubuntu Networking Documentation: https://documentation.ubuntu.com/
- Microsoft Learn Networking: https://learn.microsoft.com/
- AWS Networking: https://docs.aws.amazon.com/vpc/
- Google Cloud Networking: https://cloud.google.com/vpc/docs
- Ansible Documentation: https://docs.ansible.com/

---

**End of Networking Engineering Skill**
