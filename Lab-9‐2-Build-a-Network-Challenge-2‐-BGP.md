# 9-2 Build a Network Challenge 2- BGP
OSPF (Open Shortest Path First):  

Purpose: Routing INSIDE a single organization/company Type: Interior Gateway Protocol (IGP) Usage: Foster 202 Company's internal network  
Speed: Fast convergence (5-10 seconds) Trust: Routers share all routing info openly - they trust each other Example: BTV-Router ↔ MTL-Router ↔ BTV-Dist-Switch  

BGP (Border Gateway Protocol):  

Purpose: Routing BETWEEN different organizations/companies Type: Exterior Gateway Protocol (EGP) Usage: Connecting Foster 202 to ISPs,   Partners, Customers Speed: Slow convergence (30-180 seconds) - stability over speed Trust: Routers are careful about what routes they share - different owners Example: Foster 202 (AS 3033) ↔ Vermont ISP (AS 1010) ↔ Pacific ISP (AS 2054)  

## BVT router
```
ena
conf t

interface fa0/1
ip address 192.168.2.2 255.255.255.252
duplex auto
speed auto
no shutdown
exit

ip route 0.0.0.0 0.0.0.0 192.168.2.1

router ospf 1
default-information originate
exit

router bgp 3033
bgp log-neighbor-changes
no synchronization
neighbor 192.168.2.1 remote-as 1010
redistribute ospf 1
exit
exit
```
## Vermont ISP
```
ena
conf t
hostname Vermont-ISP

interface Fa0/1
ip address 192.168.2.1 255.255.255.252
duplex auto
speed auto
no shutdown
exit

interface Fa0/0
ip address 192.168.1.1 255.255.255.252
duplex auto
speed auto
no shutdown
exit

router bgp 1010
bgp log-neighbor-changes
no synchronization

neighbor 192.168.2.2 remote-as 3033

neighbor 192.168.1.2 remote-as 2054

network 192.168.1.0 mask 255.255.255.252
network 192.168.2.0 mask 255.255.255.252
exit
exit
```
```
show ip bgp summary
```
```
show ip interface brief
```
## Pacific ISP
```
ena
conf t
hostname Pacific-ISP

interface Fa0/0
ip address 192.168.1.2 255.255.255.252
duplex auto
speed auto
no shutdown
exit

interface Fa0/1
ip address 192.168.3.1 255.255.255.252
duplex auto
speed auto
no shutdown
exit

interface Serial0/1/0
ip address 192.168.4.1 255.255.255.252
clock rate 2000000
no shutdown
exit

router bgp 2054
bgp log-neighbor-changes
no synchronization

neighbor 192.168.1.1 remote-as 1010

neighbor 192.168.4.2 remote-as 5132

neighbor 192.168.3.2 remote-as 34908

network 192.168.1.0 mask 255.255.255.252
network 192.168.4.0 mask 255.255.255.252
network 192.168.3.0 mask 255.255.255.252
exit
exit
```
## Partner CO
```
ena
conf t
hostname Partner-Co

interface FastEthernet0/1
ip address 192.168.3.2 255.255.255.252
duplex auto
speed auto
no shutdown
exit

interface Fa0/0
ip address 10.15.6.1 255.255.255.0
duplex auto
speed auto
no shutdown
exit

router bgp 34908
bgp log-neighbor-changes
no synchronization

neighbor 192.168.3.1 remote-as 2054

network 10.15.6.0 mask 255.255.255.0
network 192.168.3.0 mask 255.255.255.252
exit
exit
```
## Customer
```
ena
conf t
hostname Customer-Co

interface Fa0/0
ip address 10.200.24.1 255.255.255.0
duplex auto
speed auto
no shutdown
exit

interface Serial0/1/0
ip address 192.168.4.2 255.255.255.252
no shutdown
exit

router bgp 5132
bgp log-neighbor-changes
no synchronization

neighbor 192.168.4.1 remote-as 2054

network 192.168.4.0 mask 255.255.255.252
network 10.200.24.0 mask 255.255.255.0
exit
exit
```