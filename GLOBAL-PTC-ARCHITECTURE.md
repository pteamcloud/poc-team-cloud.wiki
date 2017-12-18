
VERSION
DATE
AUTHORS
DESCRIPTION
0.1
14/12/2017
Visquis M & Boris M
Initiate DAT



General presentation

This document describes the global architecture of PTC.
Following are the main sections / stacks of that architecture:


ADMIN
This section contains our administration server and our CI/CD (Continuous Integration / Continuous Delivery ) server.

To log in to the others stacks, users should first logged in to the admin server then connect remotely to another servers.

The CI/CD server wil be used to automatically connect and run tasks remotely to others stacks.

In some, this section will contains two Virtual machines (VM):
1 admin server
a jenkins master server

REGISTRY
This will be a stack to store packages to be used by software on PTC and a registry to store container images.

This section contains 1 VM used as:
Docker Registry
packages storage


DEV 
Here, we will have 4 VMs to code and run applications in development environment with additional VM for database.

In some, 4 VMs will be running in this stack:
4 servers for coding and running applications
1 DB server

Production

The production stack will be made of:
4 application servers: these virtual machines will host the application that will be exposed to PTC clients, in other words, the Internet. They will be accessible in two different ways:
By the administrative interface: it is through this interface that the virtual machines will be administered, mainly by using SSH connection. In addition, it will be used for orchestration purposes.
By the customers interface: it is through this interface that the PTC services will be exposed, so that the customers may consume them.
2 DB servers: theses virtual machines will host the production databases.

The production stack will use the following network: 10.10.4.0/24.






































Architecture


