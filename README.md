# OSPF Single-Area Lab (Packet Tracer)

CCNA practice lab: single-area OSPF across four routers, with R1 acting as an ASBR that advertises a default route to the rest of the network.

**File:** `Day 27 Lab - OSPF (Part 2) (1).pkt` (open with Cisco Packet Tracer)

## Topology

![OSPF lab topology and tasks](Lab OSPF.png)

```
ISPR1 --(203.0.113.0/30)-- R1 --(10.0.12.0/30)-- R2
                           |                      |
                    (10.0.13.0/30)         (10.0.24.0/30)
                           |                      |
                           R3 --(10.0.34.0/30)--- R4 --(192.168.4.0/24)-- SW1 -- PC1
```

R1, R2, R3 and R4 are all in OSPF area 0. ISPR1 is outside the OSPF domain.

| Link | Network | Interfaces |
|---|---|---|
| R1 - ISPR1 | 203.0.113.0/30 | R1 G3/0 (.1), ISPR1 (.2) |
| R1 - R2 | 10.0.12.0/30 | R1 G0/0 (.1), R2 G0/0 (.2) |
| R1 - R3 | 10.0.13.0/30 | R1 F1/0 (.1), R3 F1/0 (.2) |
| R2 - R4 | 10.0.24.0/30 | R2 F1/0 (.1), R4 F1/0 (.2) |
| R3 - R4 | 10.0.34.0/30 | R3 F2/0 (.1), R4 F2/0 (.2) |
| R4 LAN | 192.168.4.0/24 | R4 G0/0 (.254), PC1 (.1) via SW1 |

Loopbacks: 1.1.1.1/32 (R1), 2.2.2.2/32 (R2), 3.3.3.3/32 (R3), 4.4.4.4/32 (R4).

## Lab tasks

1. Configure hostnames and IP addresses on every device and enable the interfaces.
2. Configure a loopback interface on each router.
3. Enable OSPF directly on each interface of the routers and configure passive interfaces as appropriate.
4. Configure the reference bandwidth on each router so a FastEthernet interface has a cost of 100.
5. Configure R1 as an ASBR that advertises a default route into the OSPF domain.
6. Check R4's routing table and see which default route(s) were added.
7. Use Simulation mode to view the OSPF Hello messages and the fields they contain.

## Reference configuration (R1 example)

Reconstructed from the task list. Check it against your own `show running-config`.

```
hostname R1
!
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
 ip ospf 1 area 0
!
interface GigabitEthernet0/0
 ip address 10.0.12.1 255.255.255.252
 ip ospf 1 area 0
 no shutdown
!
interface FastEthernet1/0
 ip address 10.0.13.1 255.255.255.252
 ip ospf 1 area 0
 no shutdown
!
interface GigabitEthernet3/0
 ip address 203.0.113.1 255.255.255.252
 no shutdown
!
router ospf 1
 auto-cost reference-bandwidth 10000
 passive-interface Loopback0
 default-information originate
!
ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

Notes for the other routers:
- Same pattern: loopback and every OSPF-facing interface get `ip ospf 1 area 0`, and `auto-cost reference-bandwidth 10000` goes on all four routers.
- On R4, also make the LAN interface (G0/0) passive so no Hellos go toward the PC while 192.168.4.0/24 is still advertised.
- Only R1 has the static default route and `default-information originate`.

## What I learned

- A loopback is only advertised if OSPF is enabled on it (`ip ospf 1 area 0` under the interface). Without it, other routers never learn that loopback.
- A passive interface is still advertised. Passive only stops Hellos from being sent.
- `auto-cost reference-bandwidth 10000` makes FastEthernet cost 100 and GigabitEthernet cost 10.
- With equal-cost paths, OSPF installs all of them (ECMP, up to 4 by default on Cisco IOS). Route type (intra-area, inter-area, E1, E2) is compared before cost.

## Verification output (R1)

After the reference bandwidth change, R1 learned these OSPF routes:

| Network | Cost | Next hop |
|---|---|---|
| 10.0.24.0/30 | 110 | 10.0.12.2 (via G0/0) |
| 10.0.34.0/30 | 200 | 10.0.13.2 (via F1/0) |
| 192.168.4.0/24 | 120 | 10.0.12.2 (via G0/0) |

R1's default route is the static route to 203.0.113.2 (`S*`), which `default-information originate` advertises to the other routers.

## Useful commands

```
show ip route
show ip route ospf
show ip ospf neighbor
show ip ospf interface brief
show running-config | section ospf
```
# OSPF-with-ASBR
OSPF with Loopback and ASBR in 
