* in order to domain join to a windows domain, certain ports must be opened for traffic to pass through
* I found which ports to use from [here](https://aventistech.com/2020/02/20/firewall-ports-required-to-join-ad-domain/) and used the minimum ports required
* in order to not have to make several firewall rules to adjust for this, I made one tcp and one udp rule, that each held the associated ports for their protocols
* for example rule 60 was tcp and had ports 88,135,139,389,445 while udp rule 70 had 53,389
* alongside this, I needed to allow a handful of ephemeral ports through so that wks1 could connect to mgmt02 for handling domain stuff
* these were 49152-65535
