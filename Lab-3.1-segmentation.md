**WKS01**   
Set Interface to be LAN   
IP Address:  172.16.150.50   
Netmask:  255.255.255.0   
Gateway:  172.16.150.2   
DNS:  172.16.150.2   
Set hostname as wks01-robert and add admin user robert   
**Restart machine**   
Test by running whoami, hostname, and pinging champlain.edu   
You should also be able to navigate to your web01 page by going to your browser and going to http://[web01-ip]   

***
**FW-MGMT**   
Set interface to LAN and MGMT   
Set the interfaces in the box with the commands:   
set interfaces ethernet eth0 address '172.16.150.3/24'   
set interfaces ethernet eth0 description 'SEC350-LAN'   
set interfaces ethernet eth1 address '172.16.200.2/28'   
set interfaces ethernet eth1 description 'SEC350-MGMT'   
**DNS forwarding, next-hop, and hostname**   
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2   
set service dns forwarding allow-from '172.16.200.0/28'   
set service dns forwarding listen-address '172.16.200.2'   
set service dns forwarding system   
set service ssh listen-address '0.0.0.0'   
set system host-name 'fw-mgmt-robert'   
set system name-server '172.16.150.2'   

***
**MGMT02**   
Windows server, set interface to be mgmt   
IP Address:  172.16.200.11   
Netmask:  255.255.255.240 (yes this is a /28)   
Gateway:  172.16.200.2   
DNS:  172.16.200.2   
Change hostname, add admin user, then restart box   

***
**RIP**   
_We are going to be setting up rip on both firewalls_   
**Fw01**   
set protocols rip interface eth2   
set protocols rip network 172.16.50.0/29   
**Fw-mgmt**   
set protocols rip interface eth0   
set protocols rip network '172.16.200.0/28'   
**Nat source rule on fw1**   
_This will be for mgmt to wan_ 
set nat source rule 30 description 'NAT FROM MGMT TO WAN'   
set nat source rule 30 outbound-interface 'eth0'   
set nat source rule 30 source address '172.16.200.0/28'   
set nat source rule 30 translation address 'masquerade'   
**Testing**   
on mgmt02 run whoami, hostname, and ping champlain.edu

***
**LOG01**   
We do not need log01 anymore so power off the box   

***
**Wazuh**   
Set interface to be mgmt   
IP: 172.16.200.10/28   
Gateway:  172.16.200.2   
DNS: 172.16.200.2   
Hostname: wazuh-yourname   
**NETPLAN**   
Since this machine is debian we need to use netplan, below is a pastebin link with my config since github will mess up the indexing and spacing which is important   
https://pastebin.com/H5Hyyf4r   
netplan try   
netplan apply
_If it does not work then double check brackets around certain things and retry_   
**Users**   
Add new user with the adduser command instead of useradd command so that it can have a host directory   

***
**Syslog clean up**   
We are going be cleaning up final parts of log01 so that it is perma gone   
**web01**   
delete the file /etc/rsyslog.d/sec350.conf   
**fw1**   
configure   
delete system syslog host   
commit    
save    
**Wazuh testing**   
ssh from mgmt1 on lan to wazuh on mgmt   
then ping google.com    
then tracepath -m4 champlain.edu    
**web01**   
From web01 ping wazuh and if successful you will know everything is working correctly    

***
**Configurations**   









**Fw1 configurations**   
set interfaces ethernet eth0 address '10.0.17.124/24'   
set interfaces ethernet eth0 description 'SEC350-WAN'   
set interfaces ethernet eth1 address '172.16.50.2/29'   
set interfaces ethernet eth1 description 'SEC350-DMZ'   
set interfaces ethernet eth2 address '172.16.150.2/24'   
set interfaces ethernet eth2 description 'SEC350-LAN'   
set nat source rule 10 description 'NAT FROM DMZ TO WAN'   
set nat source rule 10 outbound-interface 'eth0'   
set nat source rule 10 source address '172.16.50.0/29'   
set nat source rule 10 translation address 'masquerade'   
set nat source rule 20 description 'NAT FROM LAN TO WAN'   
set nat source rule 20 outbound-interface 'eth0'   
set nat source rule 20 source address '172.16.150.0/24'   
set nat source rule 20 translation address 'masquerade'   
set nat source rule 30 description 'NAT FROM MGMT TO WAN'   
set nat source rule 30 outbound-interface 'eth0'   
set nat source rule 30 source address '172.16.200.0/28'   
set nat source rule 30 translation address 'masquerade'   
set protocols rip interface eth2   
set protocols rip network '172.16.50.0/29'   
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2   
set service dns forwarding allow-from '172.16.50.0/29'   
set service dns forwarding allow-from '172.16.150.0/24'   
set service dns forwarding listen-address '172.16.50.2'   
set service dns forwarding listen-address '172.16.150.2'   
set service dns forwarding system   
set service ssh listen-address '0.0.0.0'   
set system host-name 'fw1-robert'   
set system name-server '10.0.17.2'   

***
**Fw-mgmt configurations**   
set interfaces ethernet eth0 address '172.16.150.3/24'   
set interfaces ethernet eth0 description 'SEC350-LAN'   
set interfaces ethernet eth1 address '172.16.200.2/28'   
set interfaces ethernet eth1 description 'SEC350-MGMT'   
set protocols rip interface eth0   
set protocols rip network '172.16.200.0/28'   
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2   
set service dns forwarding allow-from '172.16.200.0/28'   
set service dns forwarding listen-address '172.16.200.2'   
set service dns forwarding system   
set service ssh listen-address '0.0.0.0'   
set system host-name 'fw-mgmt-robert'   
set system name-server '172.16.150.2'   

