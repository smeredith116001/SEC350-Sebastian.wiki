In order to change timezones to be precise you need to enter the /etc directory and edit the rsyslog.conf file, Find the line that does the default scheme

and comment out the line, then restart rsyslog service and the time will be precise