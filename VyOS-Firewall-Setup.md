# VyOS Overview

VyOS is an open-source router and firewall OS. It's important to understand the syntax of VyOS before beginning, as it uses its own language. However, the language is not actually that hard to understand.

To make changes to the service, type "conf" and it will put you in [edit] mode. 

VyOS configuration, once completed, appears as a series of brackets. So if I entered:

"set interfaces ethernet eth0 description 'this is a description'"

Then I entered:

"show interfaces"

It would show something like this:

<img width="534" height="286" alt="vyosexample" src="https://github.com/user-attachments/assets/be4fc042-f73e-43cd-bd6f-14bccf6ea651" />

For example, if I want to edit a new interface "eth1" in the ethernet bracket, I would enter "set interfaces ethernet eth1". However I could also take a different branching path if I wanted to set up wifi for example. 

Let's say I don't know the syntax for wifi setup. If you have a questions about possible things I can enter after any given term, I can enter ? after a word to list the possible continuations.

To save these changes, type commit to save temporarily (destroyed on reboot), then save to save permanently (stays after reboot).

# VyOS Firewall Setup

## Creating Firewall Zones

When designing a network, it's important to design security zones. A zone, basically, is a collection of IP addresses that is segmented off by a firewall. For example, Zone A (the demilitarized zone or DMZ) will have to go through the firewall to reach Zone B (the local area network or LAN). Here is how to create these zones in VyOS and associate certain interfaces with certain zones:

set firewall zone WAN

set firewall zone DMZ

set firewall zone LAN

set firewall zone WAN member interface eth0

set firewall zone DMZ member interface eth1

set firewall zone LAN member interface eth2

## Creating Zone-to-Zone Firewalls

A firewall is a defense placed between one security zone and another. For example, between the wide area network (WAN/internet) and the local area network (LAN/intranet). Because we have assigned three security zones on the firewall, we will have to create six firewalls. Use the following VyOS syntax:

set firewall zone WAN from DMZ firewall name DMZ-to-WAN

set firewall zone DMZ from WAN firewall name WAN-to-DMZ

set firewall zone WAN from LAN firewall name LAN-to-WAN

set firewall zone LAN from WAN firewall name WAN-to-LAN

set firewall zone DMZ from LAN firewall name LAN-to-DMZ

set firewall zone LAN from DMZ firewall name DMZ-to-LAN

## Default Firewall Rules

When traffic hits one of these six VyOS firewalls, it needs to know what to do with the traffic by default. VyOS offers extremely granular control over firewalling. Here is how to assign the default response so that all traffic is by default dropped, and is logged in firewall logs.

set firewall ipv4 name WAN-to-DMZ default-action drop

set firewall ipv4 name DMZ-to-WAN default-action drop

set firewall ipv4 name LAN-to-WAN default-action drop

set firewall ipv4 name WAN-to-LAN default-action drop

set firewall ipv4 name DMZ-to-LAN default-action drop

set firewall ipv4 name LAN-to-DMZ default-action drop

set firewall ipv4 name WAN-to-DMZ default-log

set firewall ipv4 name DMZ-to-WAN default-log

set firewall ipv4 name LAN-to-WAN default-log

set firewall ipv4 name WAN-to-LAN default-log

set firewall ipv4 name DMZ-to-LAN default-log

set firewall ipv4 name LAN-to-DMZ default-log

## All Zone-to-Zone Firewall Rules

Each zone-to-zone firewall will obviously have different needs depending on the services in each zone and hwo your network is designed. That sounds pretty theoretical and vague because it is, so we're just gonna dive into each zone and break it down.

### WAN-to-DMZ

set firewall ipv4 name WAN-to-DMZ rule 1 action accept state established

set firewall ipv4 name WAN-to-DMZ rule 2 action accept destination port 53, 80, 443

set firewall ipv4 name WAN-to-DMZ rule 9 action accept description ‘port forwarding to jump box’ destination address 172.16.50.4 port 22 protocol tcp

set firewall ipv4 name WAN-to-DMZ rule 10 action accept description ‘internet traffic to web server’ destination 172.16.50.3 port 80,443 protocol tcp

### DMZ-to-WAN

set firewall ipv4 name DMZ-to-WAN rule 1 action accept description outbound web traffic state established

### WAN-to-LAN

set firewall ipv4 name WAN-to-LAN rule 1 action accept description ‘allow established connections’ state established

### LAN-to-WAN

set firewall ipv4 name LAN-to-WAN rule 1 action accept description ‘allow LAN to initiate connections'

### DMZ-to-LAN

set firewall ipv4 name DMZ-to-LAN rule 1 action accept description ‘allow established connections’ state established

set firewall ipv4 name DMZ-to-LAN rule 2 action accept description ‘ssh traffic’ source address 172.16.50.4 port 22 protocol tcp

set firewall ipv4 name DMZ-to-LAN rule 10 action accept description ‘wazuh traffic’ destination address 172.16.200.10 port 1514,1515 protocol tcp

### LAN-to-DMZ

set firewall ipv4 name LAN-to-DMZ rule 1 action accept description ‘allow established connections’ state established

set firewall ipv4 name LAN-to-DMZ rule 8 action accept description ‘ssh into web server from LAN’ source address 172.16.150.10 destination address 172.16.50.3 port 22 protocol tcp

set firewall ipv4 name LAN-to-DMZ rule 9 action accept description ‘web traffic into web server from LAN’ destination 172.16.50.3 port 80,443 protocol tcp

set firewall ipv4 name LAN-to-DMZ rule 10 action accept description ‘wazuh traffic’ destination 172.16.50.3 port 1514,1515 protocol tcp
