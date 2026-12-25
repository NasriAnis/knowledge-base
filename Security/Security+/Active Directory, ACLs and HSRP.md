Short notes on access control lists, domain controllers, Active Directory and HSRP.

## ACLs (access control lists)
Lists of rules that define permissions for accessing system resources, controlling who can do what with files, directories, or network traffic. They permit or deny actions (read, write, execute, etc.) based on criteria like user identity or IP address.
- [Fortinet: network access control list](https://www.fortinet.com/fr/resources/cyberglossary/network-access-control-list)
- [Wikipedia: Access-control list](https://en.wikipedia.org/wiki/Access-control_list)

## Active Directory
Microsoft's centralized directory service for Windows domain networks. It acts as a "phone book" that manages users, computers, resources and security by handling **authentication** (verifying identities) and **authorization** (controlling access). Its hierarchical structure lets administrators manage permissions and apply policies (Group Policy) across the entire network from a central point.

## Domain controller
A Domain Controller (DC) is the server that runs the domain, typically using Active Directory (AD). It verifies users' login credentials, checks that they have permission to access specific resources (files, printers, applications), and centrally manages user accounts, devices and security rules.

## HSRP protocol
Hot Standby Router Protocol, made by Cisco: several routers share one virtual IP used as the default gateway, so a standby router takes over if the active one fails.
- [Wikipedia: Hot Standby Router Protocol](https://en.wikipedia.org/wiki/Hot_Standby_Router_Protocol)
- [Cisco: HSRP guide](https://www.cisco.com/c/en/us/support/docs/ip/hot-standby-router-protocol-hsrp/9234-hsrpguidetoc.html)
