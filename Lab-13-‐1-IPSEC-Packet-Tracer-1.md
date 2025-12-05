## Configure interfaces - 
### Assign IP addresses:
| Device | Interface | IP Address |
|:---------------- | :----: | ------------: |
| Champlain Router | Fa0/0 | 216.93.144.2 |
| Champlain Router | Fa0/1 | 172.16.84.1 |
| Champlain Server | Fa0/0 | 172.16.84.100 |
| VTEL ISP | Fa0/0 | 216.93.144.1 |
| VTEL ISP | Fa0/1 | 140.230.18.1 |
| Middlebury Router | Fa0/0 | 140.230.18.2 |
| Middlebury Router | Fa0/1 | 192.168.25.1 |
| Middlebury Server | Fa0/0 | 192.168.25.50 |
### Assign default routes:
Champlain Router-  
```  
ip route 0.0.0.0 0.0.0.0 216.93.144.1
```
Middlebury Router-  
```
ip route 0.0.0.0 0.0.0.0 140.230.18.1
```
## Configure Champlain Router
### 1. Identify traffic to send through tunnel with access-list
Create an Access list using Champlain Private network as the source, Middlebury Private network as the destination and use a number greater than 100 to assign an identity to the VPN tunnel  
``` 
access-list 101 permit ip 172.16.84.0 0.0.0.255 192.168.25.0 0.0.0.255
```
### 2. Configure IKE Phase 1 ISAKMP Policy on Champlain Router
You will configure the crypto ISAKMP policy idenitified with the number "10" and the shared authentication key "NET330" . You will configure the encryption method, key exchange method, and DH method. Note: The highest DH group currently supported by Packet Tracer is group 5. In a production network, you would configure at least DH 14.
``` 
crypto isakmp policy 10  
encryption aes 256  
authentication pre-share  
group 5  
exit  
crypto isakmp key NET330 address 140.230.18.2  
```
### 3. Configure the IKE Phase 2 IPsec policy
a. Create the transform-set "VPN-SET" to use esp-aes and esp-sha-hmac as your cryptographic settings:  
``` 
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac

```
b. Create the crypto map "VPN-MAP" that binds all of the Phase 2 parameters together. We will use sequence number 10 and identify it as an ipsec-isakmp map.
``` 
crypto map VPN-MAP 10 ipsec-isakmp
description VPN connection to Middlebury
set peer 140.230.18.2
set transform-set VPN-SET
match address 101
exit
```
### 4. Configure the "crypto map" on the outgoing interface.
You can bind the "VPN-MAP" crypto map you created to the outgoing interface (likely FastEthernet 0/0 in our lab)
``` 
interface FastEthernet 0/0
crypto map VPN-MAP
```
## Configure Middlebury Router 
Repeat the same steps for the Middlebury router.  
### 1. Identify traffic to send through tunnel with access-list  
``` 
access-list 101 permit ip 192.168.25.0 0.0.0.255 172.16.84.0 0.0.0.255
```
### 2. Configure IKE Phase 1 ISAKMP Policy on Champlain Router
``` 
crypto isakmp policy 10  
encryption aes 256  
authentication pre-share  
group 5  
exit  
crypto isakmp key NET330 address 216.93.144.2  
```
### 3. Configure the IKE Phase 2 IPsec policy
a. Create the transform-set "VPN-SET" to use esp-aes and esp-sha-hmac as your cryptographic settings:  
``` 
crypto ipsec transform-set VPN-SET esp-aes esp-sha-hmac

```
b. Create the crypto map "VPN-MAP" that binds all of the Phase 2 parameters together. We will use sequence number 10 and identify it as an ipsec-isakmp map.
``` 
crypto map VPN-MAP 10 ipsec-isakmp
description VPN connection to Middlebury
set peer 216.93.144.2
set transform-set VPN-SET
match address 101
exit
```
### 4. Configure the "crypto map" on the outgoing interface.
You can bind the "VPN-MAP" crypto map you created to the outgoing interface (likely FastEthernet 0/0 in our lab)
``` 
interface FastEthernet 0/0
crypto map VPN-MAP
```
## Submit Screenshots of the command output of "show crypto ipsec sa" on both Champlain and Middlebury Routers  
<img width="676" height="591" alt="image" src="https://github.com/user-attachments/assets/5ca86e34-a84d-422d-b072-93c76aa1d9c5" />
<img width="676" height="591" alt="image" src="https://github.com/user-attachments/assets/720891bf-c792-420f-85f9-bd0c51d379d6" />
