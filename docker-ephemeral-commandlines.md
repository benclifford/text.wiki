'c' command

NFS style - but with added property that you can mess as root differently - you're impacting *less* rather than *more* by running as root

cost to startup, encouraging a style of putting lots of commands separated by &&
esp in degenerate case where my postgres image starts up a DB even if you only want it for client mode. (maybe that should be separated/parameterised?)

how to deal with long running containers / containers that host services that need all users? in one deployment I have users supplied through an LDAP server, although some kind of munging of host-side /etc/password and mounting all of /home would also work without needing the cost of an nscd on each container.
