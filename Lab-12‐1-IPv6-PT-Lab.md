## Step 1: Assign a General Prefix for the internal Champlain network.
### On the champlain college router enter these confiurations 
ena  
config t  
ipv6 general-prefix champ-pre 2620:E4:C000::/64  
interface fa0/1  
ipv6 address 2620:E4:C000::1/64  
no shutdown  
ipv6 unicast-routing  

## Step 2: Configure Champlain host with SLAAC
### SLAAC is a service that host can use to auto-assign an IP address based on the local routers prefix and the hosts MAC address  
On Champlain Host PC click Desktop > IP Configuration  
Change IPv6 to Automatic  
To test go into Command Prompt and ping 2620:e4:c000::1  

## Step 3: Configure the Middlebury Router and PC
ena  
config t  
ipv6 general-prefix middle-pre 2001:1890:139D::/64  
interface fa0/1  
ipv6 address 2001:1890:139D::/64  
no shutdown  
ipv6 unicast-routing  

On Middlebury Host PC click Desktop > IP Configuration  
Change IPv6 to Automatic  
To test go into Command Prompt and ping 2001:1890:139D::1  

## Step 4: Configure VTEL Router
### Enable ipv6 unicast-routing as you did with Champlain and Middlebury
ena  
config t  
ipv6 unicast-routing  
interface fa0/0  
ipv6 address 1800:2200:185::/64 eui-64  
exit  
exit  
show ipv6 interface brief  

## Step 5: Configure Middlebury and Champlain router ISP interfaces to get IPv6 addresses
### On both routers, for FastEthernet 0/0, set the ipv6 address to autoconfigure
ena  
config t  
interface fa0/0  
ipv6 address autoconfig  
no shutdown  

## Step 6: Configure IPv6 RIP so that the Routes are Broadcast
### For all the interfaces that are using IPv6 on the routers enable rip with the following configuration command
ipv6 rip process6 enable  

## Submit:

### Screenshots of output from "show ipv6 route" command on all 3 routers  
<img width="369" height="223" alt="image" src="https://github.com/user-attachments/assets/d5012c86-e7cd-4c1a-86fc-c9d13a66162a" />  

<img width="369" height="201" alt="image" src="https://github.com/user-attachments/assets/5829ad26-84ff-45bd-b06c-5f6ae08c6337" />  

<img width="369" height="223" alt="image" src="https://github.com/user-attachments/assets/51cccbf2-9ba8-4598-b421-ac9061137b00" />  

### Screenshot of successful ping using ipv6 address between Champlain and Middlebury hosts 
<img width="383" height="236" alt="image" src="https://github.com/user-attachments/assets/8c9c211d-0cd7-4ed3-80b2-469a16c39d24" />  
