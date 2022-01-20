# RW01:
 
## Add user to RW01:  
open terminal  
adduser daniel  
enter password123  
y  
usermod -aG sudo daniel  
hostnamectl set-hostname rw01-daniel  
reboot  
  
## Set Network:  
go into network settings and go to IPV4  
add address 10.0.17.49/24   
add gateway 10.0.17.2  
add DNS 10.0.17.2  
SAVE  
Screenshot the screen with Champlain.edu   
## Deliverable 1:  
Using rw01's web browser, go to champlain.edu.  Take a screenshot that shows your vsphere console name and your browser window similar to the following screenshot.  
  
# FW01-daniel:  
   
## Add interface:  
  
Go into the edit settings page on vSphere and add interface  
edit the interfaces so  
1 is WAN  
2 is DMZ  
3 is LAN  
 
## Vyos Configuration:   
Login to the Vyos with vyos/Ch@mpl@1n!22  
  
## Add user to VYOS:    
configure  
set system login user daniel full-name daniel  
set system login user daniel authentication plaintext-password Password123  
commit  
save  
  
## Set VYOS Hostname:  
set system host-name fw01-daniel
commit  
save  
exit   
exit  
  
## Set Interfaces description and values:  

login with  
daniel/Password123  
configure  
  
delete interfaces ethernet eth0 address dhcp  
delete interfaces ethernet eth1 address dhcp  
commit  
save  
  
set interfaces ethernet eth0 description SEC350-WAN  
set interfaces ethernet eth0 address 10.0.17.149/24  
commit  
save  
  
set interfaces ethernet eth1 description SEC350-DMZ  
set interfaces ethernet eth1 address 172.16.50.2/29  
commit  
save  
  
set interfaces ethernet eth2 description SEC350-LAN  
set interfaces ethernet eth2 address 172.16.150.2/24   
commit  
save  
  
## Set Static Route:  
  
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2  
set system name-server 10.0.17.2  
commit  
save  
ping -c1 google.com  
  
## Deliverable 2:  
Successfully ping google.com and provide a screenshot similar to the one below.

  
# On to WEB01:  
  
## Add User:
adduser daniel  
passwd daniel  
Password123  
usermod -aG wheel daniel  
  
## Set-Hostname:
hostnamectl set-hostname web01-daniel  

## Set Network:

nmtui  
In the connection make the IPv4 Manual  
Add address 172.16.50.3/29
  
## Configure Nat and DNS forwarding on fw01-daniel:
  
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"  
set nat source rule 10 outbound-interface eth0  
set nat source rule 10 source address 172.16.50.0/29  
set nat source rule 10 translation address masquerade  
commit  
save  
  
## Set DNS forwarding:

set service dns forwarding listen-address 172.16.50.2  
set service dns forwarding allow-from 172.16.50.0/29  
set service dns forwarding system  
commit  
save  










