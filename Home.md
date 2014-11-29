# History
In the first stage The CFEngine Roadshow was just a small Debian host, a portable Intel NUC, that accomodated up to 20 virtual Debian servers on the local machine. This ran at The CFEngine Roadshow Maiden Voyage at Cohesion, October 9th 2014, by Martin Simons and Hans Spaans. It was then that Antal Lohmann suggested to make The CFEngine Roadshow an example Open Source showcase.<br/>
The second edition of The CFEngine Roadshow was at T-Dose October 26th in Eindhoven. The intention was to have an interactive mulitple platform demonstration, but the configuration was far from ready. We had Centos, Ubuntu, Debian and openSuse machines that were managed by CFEngine to a certain extent. The differences between the Linux flavors were not covered beyond very basic elements.<br/>
After October 26th Ted Zlatanov came into play and introduced the concept of having The CFEngine Roadshow setup on top of the standard masterfiles.
# Mission
The goal of CFEngine Roadshow Team is to provide the following:
* A rich coherent setup of cooperating servers
* To support multiple platforms and offer support to add more platforms
* To have a dynamic setup, so that each and every node only receives policies that are relevant to the host
* To offer an interactive demonstration during which attendees are allowed to login to configured machines
* To offer interactive configuration so that attendees are allowed to have nodes configured by The CFEngine Roadshow policy Hub

The CFEngine Roadshow uses an arbitrary naming convention: aaabbbcccc
Where
* aaa is a mnemonic for the role and thus the installed software
* bbb is the function or implementation of the software.
* cccc is in hexadecimal the last two octets of the Mac address of the node, ust to make it unique.

Example: Tomcat webserver running the sample app:
websam3d4c.example.com
* web stands for Tomcat Webserver
* sam stands for the standard sample application that comes with every install
* 3d4c are the last two octets of the Mac address in hexadecimal.

It is Open Source, so this can change whenever needed.
# Access
The CFEngine Roadshow has two classes of servers:
* Utility servers, belonging to The CFEngine Roadshow set of cooperating servers
* Common nodes
Common nodes all are accessible with the special private key available here: http://wiki.webhuis.nl/index.php/The_CFengine_Roadshow. Utility servers are only accessible with a private key only available to the inner circle.

# Functionality
The CFEngine Roadshow aims at offering support for single task nodes.
* Webserver
* Nameserver
* Database server
* nfs server
* File server

The CFEngine Roadshow supports complex roles though. For instance
* pdns nameserver with sql backend
* ips, Intrusion prevention gateway operating as a proxy

## Webserver
The CFEngine Roadshow will support the following webservers
* web, tomcat
* wjb, jBoss
* wap, Apache2 webserver
* wng, nginx webserver

## Database server
* Mysql
* Postgresql
* MariaDB

## Name server
* Powerdns (pdns)
- mysql backend
- postgresql backend
- mariaDB backend

## File server
* Sambaserver
* nfs server
* backup / recovery
