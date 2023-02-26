* previously using vyos configuration has been done based on the "source" rules, setting ports and addresses from specific places that are allowed to pass through.
* Port forwarding is the opposite, setting a destination that is being called to, and translating that destination to a specific location on the network
* to set port forwarding, it is just like setting firewall rules, but with nat instead, such that "set nat destination rule 20 destination port 80"
* this sets that traffic should be let through if on port 80, which is nice, however you may only want certain port 80 traffic redirected, such as on the WAN facing interface (eth0 in  my case)
* this can be adjusted easily with a simple "set nat destination rule 20 inbound-interface eth0"
* finally the protocol can be set with "protocol tcp" and translation to a specific port and address can be set with "translation port 80" and "translation address 172.16.40.3" for whatever location you need