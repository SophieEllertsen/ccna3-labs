# CHECKPOINT 1 - Single-Area OSPFv2 (Mod 1–2)

## Overview
I rebuilt the NetAcad's "Verify Single-Area OSPFv2" PT, built from scratch to demonstrate
mod 1–2 OSPF concepts: neighbor adjacency, route propagation, DR/BDR election,
and live LAN addition. Lessons and own reflections are also included. 

## Topology
<!-- paste/embed your hand-drawn topology image here once scanned, e.g.: -->
![topology](Checkpoint1_topology.JPG)
This is handdrawnn in iPad to help illustrating the network Im building.
## Addressing Table

| Device     | Interface | IP Address    | Subnet Mask     | Default Gateway |
|------------|-----------|---------------|------------------|------------------|
| R1         | G0/0/0      | 172.16.1.1    | 255.255.255.0    | N/A              |
| R1        | S0/1/0    | 172.16.3.1    | 255.255.255.252  |                  |
| R1         | S0/1/1    | 192.168.10.5  | 255.255.255.252  |                  |
| R2         | G0/0/0      | 172.16.2.1    | 255.255.255.0    | N/A              |
| R2         | S0/1/1    | 172.16.3.2    | 255.255.255.252  |                  |
| R2         | S0/1/0    | 192.168.10.9  | 255.255.255.252  |                  |
| R2         | G0/0/1      | 64.100.54.6   | 255.255.255.252  |                  |
| R3         | G0/0/0      | 192.168.1.1   | 255.255.255.0    | N/A              |
| R3         | G0/0/1      | 192.168.11.2  | 255.255.255.0    |                  |
| R3         | S0/1/1    | 192.168.10.6  | 255.255.255.252  |                  |
| R3         | S0/1/0    | 192.168.10.10 | 255.255.255.252  |                  |
| R4         | G0/0/0    | 192.168.1.2   | 255.255.255.0    | N/A              |
| R4         | G0/0/1    | 192.168.11.1  | 255.255.255.0    |                  |
| ISP Router  | NIC       | 64.100.54.5   | 255.255.255.252  | N/A              |
| PC1        | NIC       | 172.16.1.2    | 255.255.255.0    | 172.16.1.1       |
| PC2        | NIC       | 172.16.2.2    | 255.255.255.0    | 172.16.2.1       |
| PC3        | NIC       | 192.168.1.3   | 255.255.255.0    | 192.168.1.1      |
| Laptop     | NIC       | DHCP          | DHCP             | DHCP             |

## PHASE 0 — Build the network from scratch

### Step 1: Base configuration (all routers)
- [x] Hostname set
- [x] `no ip domain-lookup`
- [x] Local user: `username BranchAdmin secret Branch1234`
- [x] `enable secret class`
- [x] `service password-encryption`
- [x] `line vty 0 4` → `login local`, `transport input ssh` (or telnet if not doing SSH)
- [x] `line console 0` → `logging synchronous`
- [x] Banner motd set
- [x] `no cdp run` (or disable per-interface where not needed)

### Step 2: Interface configuration
- [x] IP address + subnet mask applied per addressing table
- [ ] Description added on every active interface (e.g. `description Link to R2`)
- [x] `no shutdown` on all active interfaces

### Step 3: OSPF configuration
- [ ] `router ospf 1` started on R1 (1.1.1.1), R2 (2.2.2.2), R3(3.3.3.3), R4 (4.4.4.4)
- [x] Router ID manually set on each (`router-id x.x.x.x`)
- [x] `network` statements + wildcard masks calculated for each connected subnet:

| Router | Network statements |
|----|---|
| R1 | network 172.16.1.0 0.0.0.255 area 0|
| R1 | network 172.16.3.0 0.0.0.3 area 0|
| R1 | network 192.168.10.4 0.0.0.3 area 0|
| R1 | passive-ineterface g0/0/0|
| R2 | network 172.16.2.0 0.0.0.255 area 0|
| R2 | network 172.16.3.0 0.0.0.3 area 0|
| R2 | network 192.168.10.8 0.0.0.3 area 0|
| R2 | passive-interface g0/0/0|
| R3 | network 192.168.10.4 0.0.0.3 area 0
| R3 | network 192.168.11.0 0.0.0.255 area 0|
| R3 | network 192.168.1.0 0.0.0.255 area 0|
| R3 | network 192.168.10.4 0.0.0.3 area 0|
| R3 | passive-interface g0/0/0|
| R4 | network 192.168.1.0 0.0.0.255 area 0|
| R4 | network 192.168.11.0 0.0.0.255 area 0|
| R4 | passive-interface g0/0/1|

- [x] `passive-interface` applied to LAN-facing interfaces (G0/0 on R1/R2/R3, LAN side of R4)
- [x] Static default route on R2 toward ISP: `ip route 0.0.0.0 0.0.0.0 64.100.54.5`
- [x] `redistribute static` added under R2's OSPF process so default route propagates to the other routers 

### Step 4: Pre-verify sanity checks
- [x] `show ip interface brief` — confirmed all configured interfaces up/up
- [x] `show ip ospf neighbor` — confirm adjacencies forming as expected
- [x] `show running-config` reviewed per device for typos


## PHASE 1 — Verify existing OSPFv2 network


### Step 1: `show ip route` on R1
**Q: How did R1 receive the default route?**
> The route was given through OSPF (O*E2). The route propagated because I used the `default-information originate` command on R2, which has the default gateway to ISP. 

**Q: From which router?**
> R1 got this information from R2, via its Se0/1/0 from source IP 172.16.3.2

**Q: How do you filter `show ip route` for OSPF-only routes?**
> `show ip route ospf` command

### Step 2: `show ip ospf neighbor` on R1
**Q: Which routers are adjacent to R1?**
> R2 and R3. This is a P2P network, and they are therefore all FULL/ and not DR/BDR/DROTHER

**Q: Router IDs and neighbor states?**
> R1 1.1.1.1 FULL
> R2 2.2.2.2 FULL
> R3 3.3.3.3 FULL
> R4 4.4.4.4 FULL

### Step 3: `show ip ospf interface` on R2
**Q: OSPF network type on this interface?**
> It is a POINT TO POINT Network. 

**Q: Are hello packets sent? Why?**
> Yes, always during OSPF. They are at default 10sec, and dead is 4x that: 40sec

### Step 4: `show ip protocols` on R3
**Q: Which networks is R3 routing for?**
> Routing for Networks:
    >192.168.10.4 0.0.0.3 area 0, 
    >192.168.11.0 0.0.0.255 area 0,
    >192.168.1.0 0.0.0.255 area 0,
    >192.168.10.8 0.0.0.3 area 0

### Step 5: `show ip ospf neighbor detail` on R3
**Q: Neighbor priority value — why is it default?**
> Because I have not changed the default prioroty it remains 1. In a P2P network there is no need to change it as its mainly for DR/BDR election on boradcast multiaccess networks. The link between R1, R2 and R3 is point to point, and changing the priority has no effect here. In the R3-R4 link there is DR/BDR election however, but as the priority is default 1 for both, the election is based on router id and R4 should win (4.4.4.4). However in this case the routerID for R3 was added first, and R4 second - which decided the DR. The election is preemptive. 


## PHASE 2 — Add Branch Office LAN (R4)

### Step 1: `show run | begin router ospf` on R4
**Q: Which interface is set to NOT send OSPF updates (passive)?**
> 

### Step 2: Connect R4 to R3, verify adjacency
**Q: What state does R3 show?**
> R3 is DR in the R3-R4 link, R4 is BDR 

**Q: What state does R3 see for R4, and why might it differ from R1/R2's state?**
> R3 sees FULL/BDR for 4.4.4.4, meaning it is Backup Designated Router. 

### Step 3: Ping test from Laptop to PC2
**Q: Successful? If not, why?**
> Not successful. 
> Why: the IPv4 on Laptop is invalid as DHCP failed. So I configured a dhcp pool in R4 called BRANCH, network 192.168.11.0 , and default router. Then included excluded address: 192.168.11.1 - 192.168.11.10, as well as toggled off/on DHCP in Laptops IP configuration. The excluded-address line reserves .1 through .10 for static assignments (routers, APs etc) so DHCP only hands out .11 and above.


## Lessons learned
> 1. running ´no cdp run´ disables Cisco Discovery Protocol globally, stopping the router
>    from broadcasting device information (model, IOS version, interface details) to neighbors.
>    Important on untrusted network edges — an attacker on the same segment could use CDP
>    to map your infrastructure for free.
> 2. A DHCP pool on R4 was necessary because the Laptop connects wirelessly via the Access
>    Point and has no static IP — without a pool, it falls back to an APIPA 169.254.x.x
>    address and cannot reach any other network. R4 acts as the DHCP server for the
>    192.168.11.0/24 branch segment, handing out addresses and a default gateway so the
>    Laptop can route traffic through R4 → R3 → rest of network.
