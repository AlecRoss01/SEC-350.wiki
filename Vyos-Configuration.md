* new vyos configurations have been added for the updates made during the week 4 lab
* rip can be set on a interface facing a specific network adapter in order to allow for dynamic routing
* this can be done with the "set protocols rip interface ethx" command, which will set rip to the interface specified
* alongside this you need to set the network rip will work on, for example for the MGMT network you would use "set protocols rip network 172.16.200.0/28"
* in order to setup firewall zones, first each interface must be set to a zone, for example in fw01 there is a zone called WAN which was set with "set zone-policy zone WAN interface eth0" which sets the "WAN" zone to the eth0 interface
* this can be taken to the next step when a firewall is created
* firewalls have many configurations that are allowed, but to control them the command to be used is "set firewall name (name)"
* there are many commands after that for configuration, such as default-action, rule, destination and source, all of these affect different aspects of what the firewall will allow and won't allow through
* once the firewall is configured you can set a firewall to a zone by using the command "set zone-policy zone (zone name1) from (zone name 2) firewall name (firewall name that meets the criteria)"
* in order to export all of these vyos configurations, a useful command can be used which is 
* show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"
* this command only prints the output, but you can copy and paste the output or look for specific components that may be off by using this command.
