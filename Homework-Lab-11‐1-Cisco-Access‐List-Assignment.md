# Create and Apply Standard Named ACL on R3:
## 1. Create the Standard Named ACL On R3:
enable  
config t  
ip access-list standard STND-1  
deny 192.168.11.0 0.0.0.255  
permit any   
exit  

interface serial 0/0/0   
ip access-group STND-1 in   
end   
write memory     

## 2. Create the Named Extended ACL On R2:
enable  
config t  
ip access-list extended EXTEND-1    
deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1  
permit ip any any  
exit  

interface serial 0/0/0  
 ip access-group EXTEND-1 out  
end  
write memory  

## 3. Create the Named Extended ACL On R1
 
enable  
config t  
ip access-list extended WEB-FILTER  
deny tcp any host 192.168.20.201 eq 80  
permit ip any any    
exit    

interface s0/0/0  
ip access-group WEB-FILTER out  
end  
write memory  

## 4. Create mail extended ACL on R1
enable  
config t  
ip access-list extended MAIL-FILTER  
permit tcp any host 192.168.20.200 eq 25  
deny ip any host 192.168.20.200  
permit ip any any  
exit  

interface s0/0/0  
ip access-group MAIL-FILTER out  
end  
write memory  