# Multi-Site Enterprise Network (Cisco Packet Tracer)

A three-site enterprise network built and tested in Cisco Packet Tracer, covering the
switching, routing, security and service topics from the Cisco CCNA path
(ITN, SRWE and ENSA).

![Topology](tobology.jpg)

## Sites and devices

| Site | Router | Switches | End devices |
|------|--------|----------|-------------|
| HQ | R1 (2911) | SW1 core, SW2 access | HR PC, IT PC, Guest PC, SRV1 |
| Branch 1 | R2 (2911) | SW3 | Branch 1 PC |
| Branch 2 | R3 (2911) | SW4 | Branch 2 PC |
| ISP | R4 (2911) | SW5 (WAN cloud) | loopback 8.8.8.8/32 |

## Addressing plan

| Segment | Network | Gateway |
|---------|---------|---------|
| WAN (all sites + ISP) | 10.0.0.0/24 | R1 .1, R2 .2, R3 .3, ISP .254 |
| HQ VLAN 10 HR | 192.168.10.0/24 | 192.168.10.1 |
| HQ VLAN 20 IT | 192.168.20.0/24 | 192.168.20.1 |
| HQ VLAN 30 Guest | 192.168.30.0/24 | 192.168.30.1 |
| HQ VLAN 50 Servers | 192.168.50.0/24 | 192.168.50.1 |
| HQ VLAN 99 Management | 192.168.99.0/24 | 192.168.99.1 |
| Branch 1 | 192.168.110.0/24 | 192.168.110.1 |
| Branch 2 | 192.168.120.0/24 | 192.168.120.1 |

SRV1 is static at 192.168.50.10 (DHCP server). SW1 and SW2 are managed at
192.168.99.11 and 192.168.99.12.

## What is configured

**Layer 2 (SRWE)**
- VLANs 10, 20, 30, 50 and 99 on SW1 and SW2.
- 802.1Q trunk from SW1 to R1 (router-on-a-stick).
- Two-link LACP EtherChannel between SW1 and SW2, trunked on the Port-channel.
- STP: SW1 is root primary, SW2 root secondary for every VLAN.

**Routing and services (ITN / ENSA)**
- Subinterfaces on R1 give each VLAN its default gateway.
- DHCP is centralised on SRV1 for VLAN 10 and 20, reached through
  `ip helper-address 192.168.50.10` on the R1 subinterfaces.
- Branch routers run their own DHCP pools.
- OSPF area 0 across R1, R2 and R3; R1 injects a default route with
  `default-information originate` so the branches learn the path to the ISP.
- NAT overload on R1 translates every internal network to the WAN interface.

**Security**
- Extended ACL 100 on the VLAN 30 subinterface blocks Guest traffic to every
  internal network (10, 20, 50, 99, 110, 120) while still permitting the internet.
- Port security on every access port: sticky MAC, maximum 1, violation shutdown.
- SSH management on SW1 and SW2 over VLAN 99; Telnet is disabled.

## Verification

| Test | Expected | Result |
|------|----------|--------|
| HR pings SRV1 (192.168.50.10) | success | pass |
| HR pings 8.8.8.8 | success through NAT | pass |
| HR gets an IP over DHCP from SRV1 | address in 192.168.10.0/24 | pass |
| Branch PC pings HR | success over OSPF | pass |
| Guest pings 192.168.50.10 | blocked by ACL 100 | pass |
| Guest pings 192.168.110.2 | blocked by ACL 100 | pass |
| Guest pings 8.8.8.8 | success | pass |
| `show etherchannel summary` | Po1 in use (SU), both members bundled | pass |
| `show spanning-tree` on SW1 | this bridge is the root | pass |
| SSH from HR to 192.168.99.11 | login prompt, SSH session | pass |

## Files

- `Multi Site Enterprise.pkt` - the Packet Tracer topology
- `tobology.jpg` - topology diagram

## Notes

Built as the second portfolio lab after
[small-enterprise-network](https://github.com/ziadhafez14/small-enterprise-network).
IPsec VPN is not used because the Packet Tracer 2911 image in use does not
support the `crypto isakmp` commands.
