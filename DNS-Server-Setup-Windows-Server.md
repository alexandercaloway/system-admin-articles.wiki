# DNS Server Setup Windows Server

This is a section of this wiki's Active Directory Domain Services Setup article. For more information on this, see the "Local DNS" section of said article.

## Local DNS

Lets say you need to remote into a device for troubleshooting as an IT technician, but the IP address changes every day due to DHCP. In a multi-day issue, you'd have to ask the user for their IP twice. Sounds frustrating. Local DNS solves issues like this, making centralized management easier by assigning each workstation a hostname. This is the same technology that makes it possible to look up google.com instead of the IP address of one of Google's load balanced servers. Here's how to set up local DNS on Windows Server:

Click DNS tab > right-click host > DNS Manager > fully qualified domain name > Forward Lookup Zones > domain name. This will show you the following screen:

<img width="763" height="535" alt="adds14" src="https://github.com/user-attachments/assets/7e7d8177-2201-44d0-aaea-7bf35ec3ef1e" />

As you can see, a DNS record for the domain controller has already been created, mapping the adds-sandbox hostname to the static IP 192.168.122.3. However, what if we wanted to create a record for another computer? For example, a workstation in the organization?

First, let's check the config on this workstation:

<img width="955" height="499" alt="adds15" src="https://github.com/user-attachments/assets/65aa570b-63ad-4693-97c1-295f947b2af6" />

As you can see, we have two DNS servers listed. The primary DNS server is set as the domain controller, AKA our local DNS server. The alternative DNS server is the default gateway, which forwards DNS requests to upstream DNS servers on the internet. We can also glean that our IP is 192.168.122.202 and hostname is win11-sandbox.

(NOTE: the actual hostname of the computer is irrelevant in DNS, as whatever the DNS server says the hostname is is what will be used in live networking.)

With this information, let's create a record on the domain controller. Go to Forward Lookup Zones > domain > right-click > New Host (A or AAAA) > check the "create associated PTR record" checkbox

(NOTE: A is for IPv4 addresses, AAAA is for IPv6 addresses)

You should see something like this:

<img width="347" height="360" alt="adds16" src="https://github.com/user-attachments/assets/64ef133f-a077-4abb-8c58-9fd37de61b39" />

However, this warning will pop up:

<img width="391" height="157" alt="adds17" src="https://github.com/user-attachments/assets/652511a2-0cc9-405b-8b08-365fa1340144" />

This is because we haven't created the associated Reverse Lookup Zone for the domain yet. Where a Forward Lookup Zone looks up the IP address for a host name, a Reverse Lookup Zone looks up the hostname for an IP address. To make DNS flow both ways, we need to create this zone:

Reverse Lookup Zones > Action > New Zone > Next > Primary Zone > choose domain option > IPv4 Reverse Lookup Zone > Only allow secure dynamic updates (important for later) > Finish

Now you can right-click on the new zone and create the associated PTR record.

However, there is one core problem with this approach: DNS records for workstations using DHCP (such as win11-sandbox) need to change with the DHCP addresses. To see how to do this, check my article about DHCP on Windows Server. Or look at [this Microsoft documentation.](https://learn.microsoft.com/en-us/windows-server/networking/dns/dynamic-update)