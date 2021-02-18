## Vyos Configuration:
Enter configure mode: configure

## Set VYOS Hostname:
Set the system host name: set system host-name fw01-daniel
set system host-name fw-mgmt01-daniel

## Add user to VYOS:
set system login user daniel authentication plaintext-password Password123

## Set Interfaces:

### Set a description: 
set interface ethernet eth0 description SEC350-WAN
set interface ethernet eth1 description SEC350-DMZ
set interface ethernet eth2 description SEC350-LAN

### fw01-daniel

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2


### fw-mgmt01-daniel

set system host-name fw-mgmt01-daniel
set system login user daniel authentication plaintext-password Password123

### Set a description: 
set interface ethernet eth0 description SEC350-LAN
set interface ethernet eth1 description SEC350-MGMT

### Set addresses 
set interface ethernet eth0 address 172.16.150.3/24
set interface ethernet eth1 address 172.16.200.2/28
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set system name-server 172.16.150.2






