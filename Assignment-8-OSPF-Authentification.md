## Border Router
```
ena
conf t
hostname BorderRouter
interface g0/0
ip address 10.29.1.1 255.255.255.248
ip ospf authentication
ip ospf authentication-key cisco
ip ospf 1 area 0
no shutdown
exit
router ospf 1
network 10.29.1.0 0.0.0.7 area 0
exit
```
## Data Center Router
```
ena
conf t
hostname DataCenterRouter
interface g0/1
ip address 10.29.1.33 255.255.255.252
ip address 10.29.1.1 255.255.255.248
ip ospf authentication
ip ospf authentication-key cisco
ip ospf 1 area 0
no shutdown
exit
interface g0/2
ip address 10.29.1.2 255.255.255.248
ip address 10.29.1.1 255.255.255.248
ip ospf authentication
ip ospf authentication-key cisco
ip ospf 1 area 0
no shutdown
exit
interface g0/0
ip address 10.29.1.22 255.255.255.252
ip address 10.29.1.1 255.255.255.248
ip ospf authentication
ip ospf authentication-key cisco
ip ospf 1 area 0
no shutdown
exit
router ospf 1
network 10.29.1.0 0.0.0.7 area 0
network 10.29.1.20 0.0.0.3 area 0
network 10.29.1.32 0.0.0.3 area 0
exit
```
## East Router
```
ena
conf t
hostname EastRouter
interface g0/0
ip address 10.29.1.21 255.255.255.252
ip address 10.29.1.1 255.255.255.248
ip ospf authentication
ip ospf authentication-key cisco
ip ospf 1 area 0
no shutdown
exit
interface g0/1
ip address 10.29.20.1 255.255.255.0
ip address 10.29.1.1 255.255.255.248
ip ospf authentication
ip ospf authentication-key cisco
ip ospf 1 area 0
no shutdown
exit
router ospf 1
network 10.29.1.20 0.0.0.3 area 0
network 10.29.20.0 0.0.0.255 area 0
exit
```
## West Router
```
ena
conf t
hostname WestRouter
interface g0/1
ip address 10.29.1.1 255.255.255.248
ip ospf authentication
ip ospf authentication-key cisco
ip ospf 1 area 0
no shutdown
exit
interface g0/0
ip address 10.29.1.1 255.255.255.248
ip ospf authentication
ip ospf authentication-key cisco
ip ospf 1 area 0
no shutdown
exit
router ospf 1
network 10.29.1.32 0.0.0.3 area 0
network 10.29.40.0 0.0.0.255 area 0
exit
```
