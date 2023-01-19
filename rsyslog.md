* Similar to http and ssh, rsyslog has and associated daemon in order to run on the server
* after installing rsyslog via yum or whatever necesarry package manager, you need to allow for traffic through port 514 for both udp and tcp
* this is done with firewall-cmd zone=public --permanent -add-port=514/tcp -add-port=514/udp
* alongside that the rsyslog config file must be edited, as it is in /etc/ under rsyslog.conf, allowing port 514 on tcp and udp there
* you can use netstat to determine if the ports are being listened on
* configure the syslog.d config file to do udp traffic to the web server
* can use "logger" command to test logs, as well as "tail" in /var/log/messages to check if successful
