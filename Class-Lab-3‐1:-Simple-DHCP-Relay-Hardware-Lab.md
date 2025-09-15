Class Lab 3-1: Simple DHCP Relay Hardware Lab
Simple DHCP Relay - Hardware Lab
Equipment:
1841 router will be an 1841 router!

2960 switches can be small Netgear switches for simplicity

Laptop/server can be Foster Workstations booted to Kali Linux Thumbdrives

Lab Setup
Plug everything in

Use ethernet cables to connect gear use Ethernet ports on the 1841 (and not the Serial ports)

Download putty / open putty

Under Connection - Go to Serial and enter the following

Serial Line to Connect: COM port from Step 2
Bits per sec    :  9600 
Data bits       :     8 
Parity          :  none 
Stop bits       :     1 
Flow control    :  none
Under Session - Select Serial and change the COM port to the # from Step 2:
Click Open 
{0E526A9C-0875-4D63-B613-6B2F10B99AA5} {69041455-05A4-462E-A525-67A906DCB76A}
Configure router
   Router> enable
   Router# configure terminal
   Router(config)# interface fastethernet0/0
   Router(config-if)# ip address 192.168.3.1 255.255.255.0
   Router(config-if)# no shutdown
   Router(config-if)# exit
   Router(config)# interface fastethernet0/1
   Router(config-if)# ip address 192.168.1.1 255.255.255.0
   Router(config-if)# no shutdown
   Router(config-if)# exit
   Router(config)# exit
show run space down until you find it

You will Use Bootable Kali Thumbdrives for Foster Laptop and Skiff Server - but do not connect them to switches yet!

Set-up DHCP on Skiff Server (live Kali)
Leave the Skiff/Kali Live system on the Ireland Network (make sure you have Internet Access)

Open a terminal and add sudo apt update

Install isc dhcp server sudo apt install isc-dhcp-server

Disconnect Skiff/Kali NUC from Ireland network and connect to your Skiff Switch

GROUP MEMBERS STEPS
Leave the Skiff/Kali Live system on the Ireland Network (make sure you have Internet Access) Open a terminal and update:
sudo apt update

Install isc dhcp server:
sudo apt install isc-dhcp-server -y

Disconnect Skiff/Kali NUC from Ireland network and connect to your Skiff Switch Configure default interface Edit:

sudo nano /etc/default/isc-dhcp-server

Set:

INTERFACESv4="eth0" (replace eth0 with your NIC if different)

Configure DHCP subnets
Edit: sudo nano /etc/dhcp/dhcpd.conf

Append:

subnet 192.168.1.0 netmask 255.255.255.0 {
  range 192.168.1.200 192.168.1.205;
  option routers 192.168.1.1;
}

subnet 192.168.3.0 netmask 255.255.255.0 {
  range 192.168.3.200 192.168.3.205;
  option routers 192.168.3.1;
}
Assign static IP to server

sudo ip addr flush dev eth0
sudo ip addr add 192.168.1.100/24 dev eth0
sudo ip link set eth0 up
ip addr show eth0

Expected:

inet 192.168.1.100/24 brd 192.168.1.255 scope global eth0

Restart DHCP service

sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server

Update Cisco router with "ip helper-address" on the Foster interface using the ip address of the DHCP server (e.g. 192.168.1.100)
ip helper-address 192.168.1.100

Router(config)#interface fastethernet0/0
Router(config-if)#ip helper-address 192.168.1.100
Getting DHCP to work for Foster laptop
Make sure it's on DHCP for IP addressing

Set Foster laptop to DHCP and obtain address and IP config

If it works, you should be able to ping the Skiff server

Deliverables
screenshot of "ip addr" command on Foster laptop showing the DHCP assignment
image
screenshot of the contents of "/var/lib/dhcp/dhcpd.leases" on skiff server showing DHCP lease
image
Pages 9
Find a page…
[Home](https://github.com/InaFricke/NET-330/wiki)
[Class Lab 3‐1: Simple DHCP Relay Hardware Lab](https://github.com/InaFricke/NET-330/wiki/Class-Lab-3%E2%80%901:-Simple-DHCP-Relay-Hardware-Lab)
[Class Lab 3-1: Simple DHCP Relay Hardware Lab](https://github.com/InaFricke/NET-330/wiki/Class-Lab-3%E2%80%901:-Simple-DHCP-Relay-Hardware-Lab#class-lab-3-1-simple-dhcp-relay-hardware-lab)
[Simple DHCP Relay - Hardware Lab](https://github.com/InaFricke/NET-330/wiki/Class-Lab-3%E2%80%901:-Simple-DHCP-Relay-Hardware-Lab#simple-dhcp-relay---hardware-lab)
[Equipment:](https://github.com/InaFricke/NET-330/wiki/Class-Lab-3%E2%80%901:-Simple-DHCP-Relay-Hardware-Lab#equipment)
[Lab Setup](https://github.com/InaFricke/NET-330/wiki/Class-Lab-3%E2%80%901:-Simple-DHCP-Relay-Hardware-Lab#lab-setup)
[Set-up DHCP on Skiff Server (live Kali)](https://github.com/InaFricke/NET-330/wiki/Class-Lab-3%E2%80%901:-Simple-DHCP-Relay-Hardware-Lab#set-up-dhcp-on-skiff-server-live-kali)
[GROUP MEMBERS STEPS](https://github.com/InaFricke/NET-330/wiki/Class-Lab-3%E2%80%901:-Simple-DHCP-Relay-Hardware-Lab#group-members-steps)
[Configure DHCP subnets](https://github.com/InaFricke/NET-330/wiki/Class-Lab-3%E2%80%901:-Simple-DHCP-Relay-Hardware-Lab#configure-dhcp-subnets)
[Getting DHCP to work for Foster laptop](https://github.com/InaFricke/NET-330/wiki/Class-Lab-3%E2%80%901:-Simple-DHCP-Relay-Hardware-Lab#getting-dhcp-to-work-for-foster-laptop)
[Deliverables](https://github.com/InaFricke/NET-330/wiki/Class-Lab-3%E2%80%901:-Simple-DHCP-Relay-Hardware-Lab#deliverables)
[screenshot of "ip addr" command on Foster laptop showing the DHCP assignment](https://github.com/InaFricke/NET-330/wiki/Class-Lab-3%E2%80%901:-Simple-DHCP-Relay-Hardware-Lab#screenshot-of-ip-addr-command-on-foster-laptop-showing-the-dhcp-assignment)
[screenshot of the contents of "/var/lib/dhcp/dhcpd.leases" on skiff server showing DHCP lease](https://github.com/InaFricke/NET-330/wiki/Class-Lab-3%E2%80%901:-Simple-DHCP-Relay-Hardware-Lab#screenshot-of-the-contents-of-varlibdhcpdhcpdleases-on-skiff-server-showing-dhcp-lease)
[Lab 1‐1: Simple Network Hardware lab](https://github.com/InaFricke/NET-330/wiki/Lab-1%E2%80%901:-Simple-Network-Hardware-lab)
[Lab 1‐2: Register for Cisco Net Academy](https://github.com/InaFricke/NET-330/wiki/Lab-1%E2%80%902:-Register-for-Cisco-Net-Academy)
[Lab 1‐3: Packet Tracer Review‐Class Lab](https://github.com/InaFricke/NET-330/wiki/Lab-1%E2%80%903:-Packet-Tracer-Review%E2%80%90Class-Lab)
[Lab 2‐1: Subnet Design](https://github.com/InaFricke/NET-330/wiki/Lab-2%E2%80%901:-Subnet-Design)
[Lab 3 2 Lab Prep](https://github.com/InaFricke/NET-330/wiki/Lab-3-2---Lab-Prep)
[Lab 3 3 DHCP Server in Packet Tracer](https://github.com/InaFricke/NET-330/wiki/Lab-3-3-DHCP-Server-in-Packet-Tracer)
[Stuff you should know](https://github.com/InaFricke/NET-330/wiki/Stuff-you-should-know)
Clone this wiki locally