* in order to change a vyos password, you must run the command "set system login user [username] authentication plaintext-password [password]"
* this will set the password for a user, remember to commit and save afterwards
* in order to log authpriv systems on linux, a rsyslog config file must be made, first noting user.notice @[ip addr] then authpriv.* @ [ip addr] the start denotes all authpriv systems to be logged.
* The new drop in file handles seperating out the different syslogs to their own groups within the directory "remote-syslog"
* this is done by a drop in file that replaces the other rsyslog configuration files
* the drop in file allows for syslogs to be seperated not just by being remote, but also by system, such as fw01 and web01
* in order to forward authenticate events from vyos, you can use the set system syslog host [ip addr] facility authpriv level info, which will pass along syslogs containing authpriv level info to the ip address specified
