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

The demilitarized zone holds services meant to be accessed by the public internet. This can include a bastion host (SSH), file transfer proxy (FTP), DNS, web server (HTTP(S)), and email (SMTP). So we need to open the right ports, but only allow traffic to the correct server IPs. Let's assume these are the server IPs:

Web server 172.16.50.3

Bastion host 172.16.50.4

DNS server 172.16.50.5

File transfer proxy 172.16.50.6

SMTP email server 172.16.50.7

We can set destination addresses alongside the correct ports with this information.

set firewall ipv4 name WAN-to-DMZ rule 1 action accept description ‘internet traffic to web server’ destination 172.16.50.3 port 80,443 protocol tcp

set firewall ipv4 name WAN-to-DMZ rule 2 action accept description ‘internet traffic to bastion host’ destination address 172.16.50.4 port 22 protocol tcp

set firewall ipv4 name WAN-to-DMZ rule 3 action accept description 'internet traffic to dns server' destination address 172.16.50.5 port 53 protocol udp

set firewall ipv4 name WAN-to-DMZ rule 4 action accept description ‘internet traffic to file transfer proxy’ destination address 172.16.50.6 port 21 protocol tcp

set firewall ipv4 name WAN-to-DMZ rule 5 action accept description ‘internet traffic to email server’ destination address 172.16.50.7 port 465, 587 protocol tcp

### DMZ-to-WAN

Request traffic to a server on a static port, like 53 for DNS. But response traffic is sent back to the client on an ephemeral port, between 49152 to 65535. We could allow these ports to leave the DMZ but that's dangerous. What if an attacker creates a netcat session on one of these ports to exfiltrate data? It's much safer to simply allow established connections back through the firewall:

set firewall ipv4 name DMZ-to-WAN rule 1 action accept description outbound web traffic state established

NOTE: This means that the servers on the DMZ cannot access the public internet. To access updates, you have to create a rule 999 that allows all outbound traffic from a server. Or allow all traffic from all servers and update them simultaneously. If you run Linux, there may be a way to transfer update packages into the FTP server and then copy them to the other hosts. This could be a complicated work around but it allows the firewall to stay up.

### WAN-to-LAN

This one is pretty much the same thing as DMZ to WAN. In the relationship between the DMZ and the WAN, the servers being accessed are on the intranet. Requests are coming in. But in the relationship between the WAN and the LAN, the servers are on the internet. Requests are going out. Therefore the firewall rules flip accordingly and we implement the allow established connections rule on this firewall:

set firewall ipv4 name WAN-to-LAN rule 1 action accept description ‘allow established connections’ state established

### LAN-to-WAN

LAN to WAN is the most interesting zone here from a security standpoint. A typical network uses so many types of software that it would be incredibly taxing to define port numbers for all of them. It's common practice to just allow all traffic out on the LAN to WAN firewall.

set firewall ipv4 name LAN-to-WAN rule 1 action accept description ‘allow LAN to initiate connections'

NOTE: Defining allowed ports on LAN-to-WAN is not impossible, though. It may be doable in a SOHO network with few employees. It would just require the IT team to have extensive knowledge of the software stack across the company and may actually be good for maintaining inventory. If only the IT admin accounts could install software on work computers then they would be able to research every port needed for each software they install. Pair this with Ansible/Microsoft InTune for larger environments and you may be able to block all non-necessary ports. Would definitely require some testing, though.

### DMZ-to-LAN

The main cybersecurity use case of firewalls between DMZ and LAN is preventing later stages of attacks once the attacker already has access to the network. Maybe this is an insider threat who found an exploit in the web server that let them SSH in. Now they want to move laterally from the DMZ to the LAN to expose confidential data. There are other access controls for this purpose, like strong obfuscation of account names, strong passwords on top of SSH identity keys, as well as a local CA. But we can also specify a source address for SSH traffic so only the bastion host can SSH into the LAN.

set firewall ipv4 name DMZ-to-LAN rule 1 action accept description ‘allow established connections’ state established

set firewall ipv4 name DMZ-to-LAN rule 2 action accept description ‘ssh traffic’ source address 172.16.50.4 port 22 protocol tcp

If you have a SIEM tool installed on a subnet, you're going to want to allow the packets from the SIEM agent to make their way back to the SIEM server which will be in your LAN (or hopefully on a downstream network). This project uses Wazuh SIEM, which uses ports 1514 and 1515:

set firewall ipv4 name DMZ-to-LAN rule 10 action accept description ‘wazuh traffic’ destination address 172.16.200.10 port 1514,1515 protocol tcp

### LAN-to-DMZ

There are several reasons employees will need DMZ access as you'll see below:

set firewall ipv4 name LAN-to-DMZ rule 1 action accept description ‘allow established connections’ state established

What if we need to do maintenance on the web server, bastion host, DNS server, FTP proxy, or SMTP email server? Well we would need to have SSH access to the DMZ from inside the LAN. But only on a single host:

set firewall ipv4 name LAN-to-DMZ rule 2 action accept description ‘ssh into web server from LAN’ source address 172.16.150.10 port 22 protocol tcp

NOTE: Because this host is supposed to have control of the entire DMZ, set some extra passwords on it, like a boot password or a private key password for SSH!

Employees also need access to the public resources on the DMZ. We can specify the exact use case for each server using firewall destination rules. For example, a rule to allow HTTP(S) only to the web server:

set firewall ipv4 name LAN-to-DMZ rule 3 action accept description ‘web traffic into web server from LAN’ destination address 172.16.50.3 port 80,443 protocol tcp

SIEM packets also flow from the SIEM server to the SIEM agents in the DMZ. For this project, we need to open the appropriate ports for Wazuh SIEM:

set firewall ipv4 name LAN-to-DMZ rule 4 action accept description ‘wazuh traffic’ destination 172.16.50.3 port 1514,1515 protocol tcp
