IN RW01  
open terminal  
adduser daniel  
enter password123  
y  
usermod -aG sudo daniel  
hostnamectl set-hostname rw01-daniel  
reboot  
  
go into network settings and go to IPV4  
add address 10.0.17.49/24   
add gateway 10.0.17.2  
add DNS 10.0.17.2  
SAVE  

For FW01-daniel
go into the edit settings page on vSphere and add interface  
edit the interfaces so  
1 is WAN  
2 is DMZ  
3 is LAN  
  
Login to the Vyos with vyos/Ch@mpl@1n!22  
configure  
set system login user daniel full-name daniel  
set system login user daniel authentication plaintext-password Password123 
commit  
save  
  
set system host-name fw01-daniel
commit  
save  
exit   
exit  
  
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
  














