* in order to not use standard time stamps within ubuntu and rocky linux you must disable them from the config
* in this case, it is in /etc/rsyslog.conf, and it is called the Action File Default template under global directives
* commenting this out will enable a secondary template which shows the time offest and other information, though less readable.