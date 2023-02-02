**Installing Wazuh**   
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a   
_It is important to copy down the credentials when the installation finishes, these can be found in the terminal_   
_Navigate to wazuh dashboard by going to browser and going to https://[ip of wazuh machine]_   

***
**Wazuh agent and group configuration**   
Navigate to Wazuh > Management > Groups   
Then click add new group and name it what you like, in this instance I will name it **Linux**   
Navigate to agents, this will prompt you to create a new agent, follow the settings as listed   
Redhat/CentoS    
CentOS 6 or higher (Note, it will work on rocky 8)   
x86_64   
172.16.200.10(or ip of what machine you want the agent on)   
linux(group you created)   
Run this command on your web01 server   
Start the Wazuh agent on web01   

***

**WEB01**   
Run the command given to you by the dashboard   
sudo systemctl enable wazuh.agent   
sudo systemctl start wazuh.agent   

***
**Wazuh Dashboard**   
Navigate to agents   
_You should now see your web01 box showing up on refresh_   

***

**Testing Security Events**   
_To test security events we are going to do a false user ssh attempt onto the web01 box_   
From mgmt01, attempt to ssh onto web01 with an invalid user and enter passwords until it prompts you to stop   
**Dashboard**   
Navigate to Modules > Web01-robert > Security Events   
When scrolling down you should now see a new alert pop up named "sshd: attempt to login using a non-existent user   
_This verifies that wazuh is working and is able to capture security events correctly_   