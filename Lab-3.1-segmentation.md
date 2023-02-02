**WKS01**   
IP Address:  172.16.150.50   
Netmask:  255.255.255.0   
Gateway:  172.16.150.2   
DNS:  172.16.150.2   
Set hostname as wks01-robert and add admin user robert   
**Restart machine**   
Test by running whoami, hostname, and pinging champlain.edu   
You should also be able to navigate to your web01 page by going to your browser and going to http://[web01-ip]   

***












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

