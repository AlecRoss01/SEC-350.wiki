* OpenVPN access server is a server based vpn software that allows for various vpn use cases within a private network
* to initally gain access to the access server, you must first make an account with openvpn and use those credentials [when getting the software installed on your system](https://as-portal.openvpn.com/get-access-server/ubuntu)
* after starting the software, take note of the client and server access urls, the main difference usually being that server/admin access ends the url in /admin
* take note of the port as well, as it may not use the default http port 80, in my case it used port 943
* because of this, since I was using mgmt01 to handle most of the configurations, I needed to make a LAN-to-DMZ firewall rule that allowed port 943 traffic from mgmt01 to jump
* the client web ui allows the client to download a configured vpn, which is configured in the server/admin web GUI or via config files in the /usr/local/openvpn_as folder
* configurations must be made to allow the vpn to get through edge01, this can be done with the remote config, which allows you to specify an address and port to use as the gateway, then the gateway must redirect to the proper location