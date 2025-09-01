Tech Journal Entry for Lab 2-1 Subnet Design

Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in  
To enable a device hit enter then type enable the (>) symbol should change to this (#)  
Next to enter config mode type config and hit enter twice should now be seeing (config)#  
To enter interface config mode type (config)# interface and you should now be seeing (config-if)#  
To enter interface range configuration mode type (config)# interface range FastEthernet 0/x-y  
  
Commands to create VLANS on switch  
to create a vlan on a switch in (config) mode type vlan x  
then type (config-vlan)# name abcde

Setting access and trunk ports on switch  
To change a port from access to trunk go to the config tab and click on the port  
Next select access and change it to port then select the vlans to be in the trunk

Configure interfaces in "ranges"  
To configure the interfaces for vlan 100 enter this command (config)# interface range FastEthernet 0/4-12  
and then enter (config-if-range)# switchport access vlan 100  
To configure the interfaces for vlan 110 enter this command (config)# interface range FastEthernet 0/13-20  
and then enter (config-if-range)# switchport access vlan 110  
To configure the interfaces for vlan 130 enter this command (config)# interface range FastEthernet 0/21-24  
and then enter (config-if-range)# switchport access vlan 130  
To configure the interfaces for vlan 140 enter this command (config)# interface range FastEthernet 0/21-24  
and then enter (config-if-range)# switchport access vlan 140  