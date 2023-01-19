**VYOS CONFIGURATIO**   
configure   
set interfaces ethernet eth0 description SEC350-WAN   
commit   
save   
exit   

***

set interfaces ethernet ethX address IPADDRESS/MASK for each interface   
gateway and dns will be 10.0.17.2   
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2   
set system name-server 10.0.17.2   
commit   
save   
**Ping google.com to confirm**   

***

DMZ TO WAN    
configure   
set nat source rule 10 description "NAT FROM DMZ to WAN"   
set nat source rule 10 outbound-interface eth0   
set nat source rule 10 source address 172.16.50.0/29   
set nat source rule 10 translation address masquerade   
commit   
save   
**You should be able to ping 8.8.8.8 but not google.com**   

***
** Set DNS forwarding for fw1**   
set service dns forwarding listen-address 172.16.50.2   
set service dns forwarding allow-from 172.16.50.0/29   
set service dns forwarding system   
commit   
save   
**You should now be able to resolve DNS**   

***
**WEB01 Configurations and rw01 httpd**   
sudo firewall-cmd --zone=public --add-port=80/tcp --permanent   
sudo firewall-cmd --zone=public --add-port=443/tcp --permanent   
sudo firewall-cmd --reload   
sudo firewall-cmd --list-all   
**On rw01 create a new static route with 172.16.50.0 255.255.255.248 10.0.17.124 then restart the network**   
**This will now allow you to go to web01 page from browser on rw01**
***
**LOG01**   
sudo yum install rsyslog   
sudo vim /etc/rsyslog.conf   
**Uncomment the lines**   
module(load="imudp")   
input(type="imudp" port="514")   
module(load="imtcp")   
input(type="imtcp" port="514")   
sudo netstat -tupan | grep 514 **This will tell you if rsyslog is listening to ports**   

***

**Rsyslog on web01 and log01**   
On log01 type - tail -f /var/log/messages   
on web01 install rsyslog and enable it
sudo vim /etc/rsyslog.d/sec350.conf   
user.notice @172.16.50.5   
**restart rsyslog**   
logger -t test TESTFROMWEB01TOLOG01   
**On log01 you should now see a new log come in with the message you just typed**   

***
**SSH from rw01 -> Web01 -> log01**   
At this point this should be possible but if not possibly allow ports 22