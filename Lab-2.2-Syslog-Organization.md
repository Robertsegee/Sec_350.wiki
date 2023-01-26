MGMT01 set up, allow us to chrome remote desktop so that we can copy paste   
**New Source rule**   
LAN TO WAN   
configure   
set nat source rule 20 description "NAT FROM LAN to WAN"   
set nat source rule 20 outbound-interface eth0   
set nat source rule 20 source address 172.16.150.0/24   
set nat source rule 20 translation address masquerade   
commit   
save   
**Set DNS forwarding for LAN**   
set service dns forwarding listen-address 172.16.150.2   
set service dns forwarding allow-from 172.16.150.0/24   
set service dns forwarding system   
commit   
save   
_You should be able to ping 8.8.8.8 but not google.com, make sure to restart network on mgmt01_   

***
**Log 01**   
Comment out the lines that we uncommented in the previous lab that have to do with port 514   
Then go into /etc/rsyslog.conf and wget the link to the configuration into the directory   
Restart rsyslog
***
**Web01**   
run logger -t test web01test   
_This will create the remote-syslog directory in log01_   
You should now be getting logs from web01 in log01   
Edit the /etc/rsyslog.d/sec350.conf so that it reads   
user.notice @172.16.50.5   
authpriv.* @172.16.50.5   
restart rsyslog   
***
**RW01**   
From rw01, ssh into web01 and fail the login a couple of times   
***
**LOG01**   
Now go into /var/log/remote-syslog/web01-robert/ and there should be a sshd log file which shows the failed authentication attempt.   
***
**Fw1**   
set system syslog host 172.16.50.5 facility authpriv level info   
commit   
save   
From a different box fail the authentication on fw1 and the failed attempts should show up in log01


