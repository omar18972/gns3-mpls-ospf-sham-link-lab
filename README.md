# MPLS L3 VPN with an OSPF Sham-Link (GNS3 Lab)

A GNS3 lab of a customer with two branches in the same OSPF area. The branches are connected twice: through a provider's MPLS L3 VPN and by a direct backup link. An OSPF sham-link between the PE routers makes the MPLS path the preferred one, and the direct link takes over if a branch loses its provider connection.

![Topology](images/topology.png)

## What the lab covers

- **MPLS core:** PE1, PE2 and two P routers, with OSPF process 1 as the IGP and LDP on every core link. P1 and P2 give two equal-cost paths.
- **MP-BGP VPNv4:** an iBGP session in AS 2 between the PE loopbacks, with extended communities
- **VRF `7.10.23`:** the customer VRF on both PEs
- **OSPF as the PE–CE protocol:** process 2 on the PEs, process 1 on the CEs, all in area 0
- **OSPF sham-link:** between 99.1.1.1 on PE1 and 99.5.5.5 on PE2, inside the VRF
- **Backup link:** CE1 to CE3 through Switch3, with OSPF cost 100
- **Route maps:** filters on BGP-to-OSPF redistribution

## Why the sham-link is needed

OSPF compares route types before it compares costs: intra-area (`O`) wins over inter-area (`O IA`), which wins over external (`O E2`).

Without a sham-link, routes redistributed from MP-BGP reach a CE as inter-area at best. The backup link carries the same routes as intra-area, so it would win at any cost. The sham-link is an intra-area link between the PEs, which makes both paths `O` and lets cost decide:

| Path from CE1 to 6.6.6.0/24 | OSPF cost seen on CE1 |
|---|---|
| MPLS core, over the sham-link | 22 |
| Direct link through Switch3 | 110 |

## Devices

| Device | Role | Loopback0 | Platform | Config |
|---|---|---|---|---|
| PE1 | Provider edge, branch 1 side | 7.7.7.7/32 | c7200 | [PE1.cfg](configs/PE1.cfg) |
| P1 | Provider core, upper path | 8.8.8.8/32 | c7200 | [P1.cfg](configs/P1.cfg) |
| P2 | Provider core, lower path | 88.88.88.88/32 | c7200 | [P2.cfg](configs/P2.cfg) |
| PE2 | Provider edge, branch 2 side | 9.9.9.9/32 | c7200 | [PE2.cfg](configs/PE2.cfg) |
| CE1 | Customer edge, branch 1 | 11.11.11.11/32 | c3725 | [CE1.cfg](configs/CE1.cfg) |
| CE3 | Customer edge, branch 2 | 12.12.12.12/32 | c3725 | [CE3.cfg](configs/CE3.cfg) |

Each PE also has a Loopback99 in the VRF as its sham-link endpoint: 99.1.1.1/32 on PE1 and 99.5.5.5/32 on PE2.

| VRF | RD on PE1 | RD on PE2 | Route target |
|---|---|---|---|
| 7.10.23 | 1:1 | 1:2 | 1:1 |

## Links and addressing

| Area | Side A | Side B | Subnet | A | B |
|---|---|---|---|---|---|
| Core | P1 f0/0 | PE1 f1/0 | 3.3.3.0/30 | .1 | .2 |
| Core | P1 f1/0 | PE2 f1/0 | 4.4.4.0/30 | .1 | .2 |
| Core | P2 f2/0 | PE1 f2/0 | 30.30.30.0/30 | .1 | .2 |
| Core | P2 f1/0 | PE2 f2/0 | 40.40.40.0/30 | .1 | .2 |
| PE–CE | CE1 f0/0 | PE1 f0/0 | 2.2.2.0/30 | .1 | .2 |
| PE–CE | CE3 f0/0 | PE2 f0/0 | 5.5.5.0/30 | .1 | .2 |
| Backup | CE1 f1/0 | CE3 f1/0 | 100.100.0.0/16 | 100.100.100.1 | 100.100.100.2 |
| LAN | CE1 f0/1 | PC1 (via Switch1) | 1.1.1.0/24 | .1 | .2 |
| LAN | CE3 f0/1 | PC2 (via Switch2) | 6.6.6.0/24 | .1 | .2 |

These are lab-only addresses. Several fall in public ranges and should not be used on a real network.

## Key configuration

Sham-link on PE1 (PE2 mirrors it):

```
interface Loopback99
 ip vrf forwarding 7.10.23
 ip address 99.1.1.1 255.255.255.255
!
router ospf 2 vrf 7.10.23
 area 0 sham-link 99.1.1.1 99.5.5.5
 redistribute bgp 2 subnets route-map ac5
 network 2.2.2.0 0.0.0.3 area 0
!
router bgp 2
 address-family ipv4 vrf 7.10.23
  redistribute ospf 2 vrf 7.10.23 match internal external 1 external 2
  network 99.1.1.1 mask 255.255.255.255
```

The sham-link endpoints are advertised in BGP, not with a `network` statement in OSPF process 2. Each PE has to reach the other endpoint through the MPLS core before the sham-link can come up.

Backup link on CE1 (CE3 uses the same cost):

```
interface FastEthernet1/0
 ip address 100.100.100.1 255.255.0.0
 ip ospf cost 100
```

## Notes

- The route maps `ac5` on PE1 and `ac2` on PE2 only filter what is redistributed from BGP into OSPF. While the sham-link or the backup link is up, CE1 still learns 5.5.5.0/30 and CE3 still learns 2.2.2.0/30 as intra-area OSPF routes.
- The diagram says the domain ID depends on the OSPF process ID of CE1 and CE3. On Cisco IOS it comes from the process ID on the PEs, which is 2 on both here.
- The diagram labels the backup link `100.100.100.0/16`; the network is `100.100.0.0/16`.
- The GNS3 project also contains CE2 and CE4, two routers that are not connected or configured. The lab does not use them.

## Test results

Run on 25 December 2026 on GNS3 2.2.54 with the IOS images listed in [Running the lab](#running-the-lab).

| Test | Run on | Result |
|---|---|---|
| `show mpls ldp neighbor` | P1, P2 | Each has two operational sessions: PE1 and PE2 |
| `show ip bgp vpnv4 all` | PE1 | Routes from PE2 are received, including 99.5.5.5/32 |
| `show ip ospf sham-links` | PE1, PE2 | Up, adjacency FULL |
| `show ip route ospf` | CE1 | 6.6.6.0/24 is `O`, cost 22, through PE1 |
| `show ip route ospf` | CE3 | 1.1.1.0/24 is `O`, cost 22, through PE2 |
| `traceroute 6.6.6.1 source 1.1.1.1` | CE1 | Crosses PE1, P1 and PE2, with MPLS labels |
| `ping 6.6.6.2` | PC1 | Passed |
| `ping 1.1.1.2` | PC2 | Passed |

Backup path, tested by shutting down CE1 f0/0:

| Step | Route to 6.6.6.0/24 on CE1 | PC1 to PC2 |
|---|---|---|
| Normal | Cost 22 through PE1 | Passed, through the MPLS core |
| CE1 f0/0 down | Cost 110 through 100.100.100.2 | Passed, over the direct link |
| CE1 f0/0 up again | Cost 22 through PE1 | Passed, through the MPLS core |

The failure of a P router was not tested.

## Repository layout

| Path | Contents |
|---|---|
| `configs/` | Startup configuration of each router in use, named by hostname |
| `gns3/` | GNS3 project, with the same configurations in the folders GNS3 expects |
| `images/` | Topology diagram |

## Running the lab

1. Install GNS3 (the project was saved with 2.2.54).
2. Add your own licensed copies of `c7200-adventerprisek9-mz.124-24.T5` and `c3725-adventerprisek9-mz.124-15.T14`. IOS images are not included.
3. Clone this repository and open `gns3/mpls-ospf-sham-link.gns3`.
4. Start all devices and wait about three minutes. The CEs use the backup link until MP-BGP has exchanged its routes and the sham-link is up.

If a router starts without its configuration, paste it from `configs/`.

## Verification commands

| Command | Run on | What to check |
|---|---|---|
| `show mpls ldp neighbor` | PE1, PE2, P1, P2 | Label sessions are up |
| `show ip bgp vpnv4 all summary` | PE1, PE2 | The VPNv4 session is established |
| `show ip ospf sham-links` | PE1, PE2 | The sham-link is up and FULL |
| `show ip route vrf 7.10.23` | PE1, PE2 | The remote LAN is an `O` route through the other PE's loopback |
| `show ip route ospf` | CE1, CE3 | The remote LAN is `O` through the PE, not through 100.100.100.x |
| `trace 6.6.6.2` | PC1 | The path goes through 2.2.2.2 and the core |
