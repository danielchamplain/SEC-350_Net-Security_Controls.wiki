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

