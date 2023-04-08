* in order to domain join to a windows domain, certain ports must be opened for traffic to pass through
* I found which ports to use from [here](https://aventistech.com/2020/02/20/firewall-ports-required-to-join-ad-domain/) and used the minimum ports required
* in order to not have to make several firewall rules to adjust for this, I made one tcp and one udp rule, that each held the associated ports for their protocols
* for example rule 60 was tcp and had ports 88,135,139,389,445 while udp rule 70 had 53,389
* alongside this, I needed to allow a handful of ephemeral ports through so that wks1 could connect to mgmt02 for handling domain stuff
* these were 49152-65535
* the main problems I faced initially were actually just getting the domains linked
* I eventually decided to work backwards, opening up the firewall and then closing it and adding the ports needed and checking if everything works after the domain join
* this worked alright, though it was time consuming making sure everything worked properly
* The next problem I faced was with the wazuh agents
* in order to handle setting up wazuh on MGMT02 I temporarily opened up the firewall again, however the main problem I faced was hand copying the Web-Invoke command into powershell since I was having trouble sshing into MGMT02 likely because of the new domain
* however this eventually worked and added wazuh to wks01 and mgmt02