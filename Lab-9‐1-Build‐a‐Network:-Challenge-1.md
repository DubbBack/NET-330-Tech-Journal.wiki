## Configure Montreal (MTL-Router) 
```
ena
conf t
hostname MTL-Router

interface fastethernet 0/0
ip address 172.16.20.1 255.255.255.0
no shutdown
exit

interface Serial0/1/0
ip address 172.16.0.2 255.255.255.252
clock rate 64000
no shutdown
exit
```
## Configure Burlington (BTV) Router
```
ena
conf t
hostname BTV-Router

interface Serial0/1/0
ip address 172.16.0.1 255.255.255.252
no shutdown
exit

interface FastEthernet0/0
ip address 172.16.10.1 255.255.255.0
no shutdown
exit
```
## Configure BTV Multi-Layer Switch
```
ena
conf t
hostname BTV-Dist-Switch

ip routing

vlan 5
name Users
exit
vlan 6
name DataCenter
exit
vlan 10
name Core
exit

interface vlan 5
ip address 172.16.5.1 255.255.255.0
no shutdown
exit

interface vlan 6
ip address 172.16.6.1 255.255.255.0
no shutdown
exit

interface vlan 10
ip address 172.16.10.2 255.255.255.0
no shutdown
exit

interface FastEthernet0/1
switchport mode access
switchport access vlan 10
exit

interface FastEthernet0/2
switchport mode access
switchport access vlan 5
exit

interface FastEthernet0/3
switchport mode access
switchport access vlan 6
exit
```
## Configure OSPF
### BTV router
```
ena
conf t
router ospf 1
network 172.16.0.0 0.0.0.3 area 0
network 172.16.10.0 0.0.0.255 area 0
exit
```
### MTL router
```
ena
conf t
router ospf 1
network 172.16.0.0 0.0.0.3 area 0
network 172.16.20.0 0.0.0.255 area 0
exit
```
### BTV-Dist MLS
```
ena
conf t
router ospf 1
network 172.16.5.0 0.0.0.255 area 0
network 172.16.6.0 0.0.0.255 area 0
network 172.16.10.0 0.0.0.255 area 0
exit
```