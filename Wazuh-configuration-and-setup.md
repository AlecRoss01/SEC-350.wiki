* curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
* there were some issues with typing it out, so try to copy paste it in order to run properly
* Groups define certain areas for agents to work within, defining a group allows agents to be initiated on different systems
* groups can be made on the groups screen from accessing the wazuh web interface (via https://<Ip address of wazuh machine>)
* agents can be made within the agents section, which allows for configuration to determine the make and model of your box, for example a centOS 7 box would select, redhat/centos, then centos7 or higher
* this leads to 2 sets of commands to be run on the agent server, first configuration to install wazuh agent on the server, then to enable it
* 