```
Read the above sections and pick two monitors to describe.  

1: The first plugin I chose, check_ftp is, like the plugins for POP and IMAP, a symbolic link to the generic plugin check_tcp, so that it also has the same options. It is a monitor for internet services.

2: The other one I chose, the check_dns plugin checks whether a speciﬁed host name can be resolved to an IP address. Used locally, the plugin tests the DNS conﬁguration of the computer on which it is run. For the name resolution, it uses the name server conﬁgured in /etc/resolv conf. The possible options are just as unspectacular. It is a monitor to check if the  domain name system configuration is running properly.

1:
check_ftp sets the parameters if it's called with the name 

check_ftp: 

--port=21 --expect=*220* --quit="QUIT\r\n". 

It is defined as a command object like this:

define command{ 
  command_name check_ftp 
  command_line $USER1$/check_ftp -H $HOSTADDRESS$ 
}

And as a service definition like this:

define service{ 
service_description FTP 
host_name linux01 
check_command check_ftp 
... 
}

2: check_dns is used like so:
check_dns -H host [-s server] [-a expected-address] [-A] [-t timeout] [-w warn] [-c crit]

The corresponding command deﬁnition appears as follows in this case:

define command{ 
command_name check_dns 
command_line $USER1$/check_dns -H www.google.de 
}

The following service tests whether the name server conﬁguration for the computer linux01 is functioning:

define service{ 
service_description DNS/nslookup 
host_name linux01 
check_command check_dns 
... 
}

What do they check?  


1: Basically check_ftp sets the port, expects a response of 220, without sending a string to the server, and it ends the connection to the standby port 21 cleanly with QUIT\r\n. 

In other words it checks to make sure that file transfer protocol works on your remote server, sets the port given the response, and decides whether to quit the check if it is connected or not.

2: The check_dns tests whether a host name can be resolved, using the external nslookup program. In other words check_dns uses nslookup to obtain the IP address of the given host/domain query, and if no DNS server is specified the default server will specify and resolve itself in /etc/resolve.conf. 


Are they compiled code or scripted code? 

I'm not sure. I believe that they are compiled code with scripted code commands underlying within them. For instance check_dns -H is a compiled code, but check_dns -H host / --hostname=host is a scripted code because it can be used to create a flag or variable for a server based on what you get from the check_dns -H command. The same applies for check_ftp. There are several scripted underlying commands for it that can be used as resolutions to missing information for monitoring specific servers.


What have you learned from the study of these monitors that you can use to create your own?

From the check_ftp I learned that ftp typically operates out of port 21. I also learned that if a reply of whatever I set, doesn't get returned I get a CRITICAL message. I would use this to find information on an ftp server whether what my response time is, etc. check_ftp is a fairly simple service to check which is cool. 

I learned that for check_dns which will be used when we can't find a resolution for domain names that we need to get the IP address from. There is so much information out there, but when I have a website that has all the script information I want to use and the website is unavailable I can use check_dns to find it, so I can get the IP address that I need properly point my path if I get stuck. This is great for when creating code that needs information stored in a script on a website, like say an instance or a django web server, and all I have is the website name. I can now point to the right path with it. I also like that we can create our own service options to get the right hostnames, and checks in order to make sure it's functioning right. So if I want to monitor a web server I can use this to get all the parameters liek hostname, dns server name, authority queries, timeouts, ip addresses and more. It's pretty cool. 
```