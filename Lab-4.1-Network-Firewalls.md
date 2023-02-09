**At this point you should be able to do the following:**   
* rw01 can ping web01 via its static route, rw01 can browse to web01   
* wks01 can browse web01   
* wks01 can browse wazuh    
* web01 can ping wazuh   


***
**Setting Zones on FW1**   
set zone-policy zone WAN interface eth0   
set zone-policy zone DMZ interface eth1   
set zone-policy zone LAN interface eth2   
commit save   

***
**Firewalls for WAN and DMZ**    
set firewall name WAN-to-DMZ default-action drop   
set firewall name DMZ-to-WAN default-action drop   
set firewall name WAN-to-DMZ enable-default-log    
set firewall name DMZ-to-WAN enable-default-log   
***
**Assign firewalls to zones**    
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN    
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ    
commit save    
_If you attempt to ping web01 from rw01 it will fail_   
***
**WAN to DMZ**   
set firewall name WAN-to-DMZ default-action drop   
set firewall name WAN-to-DMZ enable-default-log   
set firewall name DMZ-to-WAN default-action drop   
set firewall name DMZ-to-WAN enable-default-log   
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ   
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN   
commit   
save   
**Rule 10**    
set firewall name WAN-to-DMZ rule 10 action accept   
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3   
set firewall name WAN-to-DMZ rule 10 destination port 80   
set firewall name WAN-to-DMZ rule 10 protocol tcp    
set firewall name WAN-to-DMZ rule 10 description "Allow WAN Access to Web01 HTTP"   
_Connection should still fail_   
***
**DMZ-to-WAN**   
configure   
set firewall name DMZ-to-WAN rule 1 action accept   
set firewall name DMZ-to-WAN rule 1 state established enable   
commit save    

***
**DMZ-to-LAN**   
**Traffic**    
configure   
set firewall name DMZ-to-LAN default-action drop    
set firewall name DMZ-to-LAN enable-default-log    
set firewall name LAN-to-DMZ default-action drop   
set firewall name LAN-to-DMZ enable-default-log    
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ    
set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN    
commit save    
**Rule 1**   
set firewall name DMZ-to-LAN rule 1 action accept   
set firewall name DMZ-to-LAN rule 1 state established enable   
commit save   
**Rule 10**   
set firewall name DMZ-to-LAN rule 10 action accept   
set firewall name DMZ-to-LAN rule 10 description "wazuh agent communications with wazuh server"    
set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10   
set firewall name DMZ-to-LAN rule 10 destination port 1514,1515   
set firewall name DMZ-to-LAN rule 10 protocol tcp   
commit save   
***
**LAN-to-WAN**   
set firewall name LAN-to-WAN default-action drop   
set firewall name Lan-to-WAN enable-default-log   
set firewall name Lan-to-WAN rule 1 action accept   
commit save   
***
**WAN-to-LAN**   
set firewall name WAN-to-LAN default-action drop   
set firewall name WAN-to-LAN enable-default-log   
set zone-policy zone LAN from WAN firewall name WAN-to-LAN   
commit save   
set firewall name WAN-to-LAN rule 1 action accept   
set firewall name WAN-to-LAN rule 1 state established enable   
commit save   
*** 
**LAN-to-DMZ**   
set firewall name LAN-to-DMZ rule 1 action accept   
set firewall name LAN-to-DMZ rule 1 state established enable   
commit save   
set firewall name LAN-to-DMZ rule 10 action accept   
set firewall name LAN-to-DMZ rule 10 description "LAN TO WEB01"   
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3   
set firewall name LAN-to-DMZ rule 10 destination port 80   
set firewall name LAN-to-DMZ rule 10 protocol tcp   
commit save   
set firewall name LAN-to-DMZ rule 15 action accept   
set firewall name LAN-to-DMZ rule 15 description "mgmt01 ssh to dmz"   
set firewall name LAN-to-DMZ rule 15 source address 172.16.150.10      
set firewall name LAN-to-DMZ rule 15 destination port 22   
set firewall name LAN-to-DMZ rule 15 protocol tcp   
commit save   

***
**FW-MGMT**
***
**zone policy and defaults**   
set zone-policy zone LAN interface eth0   
set zone-policy zone MGMT interface eth1   
commit save   
set firewall name LAN-to-MGMT default-action drop   
set firewall name LAN-to-MGMT enable-default-log   
set firewall name MGMT-to-LAN default-action drop   
set firewall name MGMT-to-LAN enable-default-log   
set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT   
set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN   
commit save   
***
**LAN-to-MGMT**   
set firewall name LAN-to-MGMT rule 1 action accept   
set firewall name LAN-to-MGMT rule 1 state established enable   
commit save   
set firewall name LAN-to-MGMT rule 10 action accept   
set firewall name LAN-to-MGMT rule 10 description "LAN to Wazuh through 1514,1515"    
set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10   
set firewall name LAN-to-MGMT rule 10 destination port 1514,1515   
set firewall name LAN-to-MGMT rule 10 protocol tcp   
commit save   
set firewall name LAN-to-MGMT rule 15 action accept
set firewall name LAN-to-MGMT rule 15 description "MGMT01 on LAN to wazuh" 
set firewall name LAN-to-MGMT rule 15 destination address 172.16.200.10   
set firewall name LAN-to-MGMT rule 15 destination port 443   
set firewall name LAN-to-MGMT rule 15 protocol tcp   
set firewall name LAN-to-MGMT rule 15 source address 172.16.150.10   
commit save   
set firewall name LAN-to-MGMT rule 20 action accept 
set firewall name LAN-to-MGMT rule 20 description "mgmt01 on LAN to wazuh through 22/tcp   
set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10   
set firewall name LAN-to-MGMT rule 20 destination port 22   
set firewall name LAN-to-MGMT rule 20 protocol tcp   
set firewall name LAN-to-MGMT rule 20 source address 172.16.150.10   
commit save   
***
**MGMT-to-LAN**   
set firewall name MGMT-to-LAN rule 1 action accept   
set firewall name MGMT-to-LAN rule 1 state established enable   
commit save   
set firewall name MGMT-to-LAN rule 10 action accept   
set firewall name MGMT-to-LAN rule 10 description "MGMT initiate connection to LAN"   
set firewall name MGMT-to-LAN rule 10 destination address 172.16.150.0/24   
commit save   
set firewall name MGMT-to-LAN rule 15 action accept   
set firewall name MGMT-to-LAN rule 15 description "MGMT initiate connection to DMZ"   
set firewall name MGMT-to-LAN rule 15 destination address 172.16.50.0/29   
commit save   
