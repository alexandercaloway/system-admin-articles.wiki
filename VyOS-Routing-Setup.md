# VyOS Overview

VyOS is an open-source router and firewall OS. It's important to understand the syntax of VyOS before beginning, as it uses its own language. However, the language is not actually that hard to understand.

To make changes to the service, type "conf" and it will put you in [edit] mode. 

VyOS configuration, once completed, appears as a series of brackets. So if I entered:

"set interfaces ethernet eth0 description 'this is a description'"

Then I entered:

"show interfaces"

It would show something like this:

<img width="534" height="286" alt="vyosexample" src="https://github.com/user-attachments/assets/ef8598b1-cf5e-4c94-b1e2-360a332fc6e5" />

For example, if I want to edit a new interface "eth1" in the ethernet bracket, I would enter "set interfaces ethernet eth1". However I could also take a different branching path if I wanted to set up wifi for example. 

Let's say I don't know the syntax for wifi setup. If you have a questions about possible things I can enter after any given term, I can enter ? after a word to list the possible continuations.

To save these changes, type commit to save temporarily (destroyed on reboot), then save to save permanently (stays after reboot).

# # VyOS Routing Setup

## ## Interface Assignments

VyOS should be installed on a server with several network interface cards (NICs). This usually takes the form of several RJ45 ports on the back of the device, ports used for Ethernet cables. VyOS runs on Linux, so you can enter the following to find the interface names:

ip a

Once you have the names, you are able to assign them IP addresses. Generally a router has a public IP address on the external/upstream interface but this changes in layered networks. For this guide, we'll reuse the IP configuration of trixie.local. Enter the following commands into VyOS:

conf

set interfaces ethernet eth0 description "external WAN interface"

set interfaces ethernet eth0 address 172.16.1.1/32 (VERIFY THAT THIS SETUP WORKS, MAY HAVE TO ASSIGN PUBLIC IP HERE)

set interfaces ethernet eth1 description "DMZ interface"

set interfaces ethernet eth1 address 172.16.50.2/29 

set interfaces ethernet eth2 description "LAN interface"

set interfaces ethernet eth2 address 172.16.150.2/24

This is the setup for an edge firewall. A secure network will have a demilitarized zone (DMZ) for front-end services (email, web server, bastion host, DNS server for external users, etc) and a local area network (LAN) for internal workstations. The external interface connects the DMZ and LAN to the wide area network (WAN) in most cases also known as the public internet.

## ## Next Hop

Traffic that goes to the router does not automatically know where to go. We need to tell it a next hop, or the next router to send traffic to. If you have multiple routers, use the following command:

set protocols static route 0.0.0.0/0 next-hop [NEXT-ROUTER]

0.0.0.0/0 refers to all traffic.

## ## Network Address Translation (NAT) Setup

When routing several hosts, it's beneficial to translate all outbound traffic into a singular public IP address. This process is referred to as NAT. It saves address space across the internet and masks your external firewall interface IP. To set this up in VyOS:

set nat source rule [RULENUMBER] description 'nat masquerading'

set nat source rule [RULENUMBER] outbound-interface name eth0

set nat source rule [RULENUMBER] source address eth2

set nat source rule [RULENUMBER] translation address masquerade

The source address should be set to the LAN. The DMZ, despite at times of patching and other updating, should not be able to access the public internet. This is to prevent exfiltration from the web server oremail server, malicious downloads to the bastion host, etc.

## ## Domain Name System (DNS) Forwarding

If I enter google.com on a LAN workstation, the workstation requires a DNS record to associate the google.com domain name with an IP address. So my computer will check its DNS cache, find it doesn't know google.com, and send out a DNS query over port 53. This query will not know where to go without DNS forwarding set up. To set up DNS forwarding on VyOS:

set service dns-forwarding listen-address 172.16.150.2 (LAN gateway address)

set service dns-forwarding allow-from 172.16.150.0/24

set service dns forwarding system

Once the DNS packet returns the IP address, the LAN workstation will cache that information to save time on the next trip to google.com, and send out an HTTPS request to google.com over port 443.

## ## Routing Information Protocol (RIP) Setup

RIP helps routers find the fastest possible route for packets across a network. RIP uses the number of hops as its metric, where OSPF (Open Shortest Path First) uses bandwidth of each router. The big thing is, RIP also lets routers exchange their information with neighboring routers. To set up RIP:

set protocols rip interfaces [OUTBOUND-INTERFACE]
set protocols rip networks [NETWORKADDRESSTOADVERTISE]

For example, to advertise the DMZ to the LAN:

set protocols rip interfaces eth2
set protocols rip networks 172.16.50.0/29
