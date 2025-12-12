```
interface vlan 110  
ip address 172.16.0.1 255.255.252.0  
no shutdown  
interface vlan 120  
ip address 172.16.4.1 255.255.252.0  
no shutdown  
interface vlan 130  
ip address 172.16.8.1 255.255.254.0  
no shutdown  
interface vlan 140  
ip address 172.16.10.1 255.255.255.0
no shutdown
interface vlan 160 
ip address 172.16.12.1 255.255.255.0
no shutdown
```
```
interface vlan 110 
ip address 172.16.0.1 255.255.252.0
no shutdown
interface vlan 120 
ip address 172.16.4.1 255.255.252.0
no shutdown
interface vlan 130 
ip address 172.16.8.1 255.255.254.0
no shutdown
interface vlan 140 
ip address 172.16.10.1 255.255.255.0
no shutdown
interface vlan 210 
ip address 172.16.13.1 255.255.255.0
no shutdown
interface vlan 220 
ip address 172.16.14.1 255.255.255.0
no shutdown
interface vlan 230 
ip address 172.16.15.1 255.255.255.0
no shutdown
```
```
interface vlan 110 
ip address 172.16.0.1 255.255.252.0
no shutdown
interface vlan 120 
ip address 172.16.4.1 255.255.252.0
no shutdown
interface vlan 130 
ip address 172.16.8.1 255.255.254.0
no shutdown
interface vlan 140 
ip address 172.16.10.1 255.255.255.0
no shutdown
interface vlan 150 
ip address 172.16.11.1 255.255.255.0
no shutdown
```

```
router ospf 1
network 152.16.10.0 0.0.0.255 area 0
exit
interface G0/0
ip ospf authentication message-digest
ip ospf message-digest-key 1 md5 roxirules
exit

```