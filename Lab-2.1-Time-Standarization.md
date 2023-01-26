**rw01, log01, web01**   
In this lab we want to fix the time standardization so that it is consistent among all systems   
In /etc/rsyslog.conf find the line that has to do with traditionalfileformat or time   
Comment out this line and restart rsyslog   
Send test log with whattimeisit   
You can test this by running sudo cat /var/log/syslog | grep whattimeisit   
The correct time format should now show up