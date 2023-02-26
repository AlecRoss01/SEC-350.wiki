* in order to do a key based ssh to a currently inaccessible server, the solution i found was to first generate the keys on the desired use client, in this rw01
* after generating the keys, it can be copied to mgmt01 via chrome remote desktop, which prevents any errors from manually typing the key in.
* after it is on mgmt01, and in the network, scp can be used to transfer the files to a sudo user, in my case the name user "alec"
* by doing this, sudo permissions can be used to move the key into a .ssh folder for the alec-jump passwordless user
* finally after port forwarding ssh to the desired server, in this case, jump, you can ssh to the server using only key with ssh -i [key] [host]