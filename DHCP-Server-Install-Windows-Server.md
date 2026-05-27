# DHCP Server Install Windows Server

When handling large or even small offices, it would be very tedious to manually configure IP addresses on every single workstation every time a change has to be made to the network. This is why the Dynamic Host Configuration Protocol exists, to serve as a form of automation, saving IT admins time to crunch the real challenging issues on the network.

## Installing DHCP Server Role

Here's how to install DHCP on Windows Server

Server Manager > Manage > Add Roles and Features > Next > Role-based or feature-based installation > Select the appropriate server from the pool > Select the DHCP Server Role (NOTE: highly recommend a local DNS server alongside a DHCP server on Windows for dynamic DNS, as we'll get into later.) > Select Next on Features > DHCP screen > verify compatibility

DHCP shouldn't take a restart, unlike domain controller promotion. When it's done, you'll see DHCP on the left side.

<img width="1044" height="780" alt="windhcp1" src="https://github.com/user-attachments/assets/d6cc4bf6-0412-416b-8dcd-23d8b57babaa" />

As you can see, it requires configuration. Click the flag, then:

Complete DHCP configuration > Next to create DHCP Server Admins and DHCP Users groups > designate admin credentials to authorize this change > commit

## DHCP Scope Setup

With DHCP, you can configure the range of addresses that are given out to client computers. This is very important to think through. DHCP should really only be used on a LAN where the workstations are, but still, you may need a static IP range for critical servers or sometimes critical IT management workstations. To designate a scope, go to:

DHCP > right-click the server > DHCP Manager

You will see this page: 

<img width="595" height="412" alt="windhcp2" src="https://github.com/user-attachments/assets/b795b8e8-ce22-4532-a380-6b04551ddbd0" />

(NOTE: Beware, if you don't have AD DS installed you will see a different hierarchy here. I'd assume it would be the IPv4 and IPv6 options just not inside the domain container.)

Click IPv4 > Action > New Scope > New Scope Wizard > Next > IP Address Range

Here, take a second to consider your scope. On a /24 network, 32 hosts for central management is around an eighth of the network so I went with that. However this may be closer to 16 static or even 8 static hosts in your case.

(NOTE: By the way, the scope doesn't have to be a multiple of 8. Thinking about numbers that are two to the power of something (2^x) just keeps my brain in subnetting mode.)

<img width="1045" height="780" alt="windhcp3" src="https://github.com/user-attachments/assets/156b01c8-3319-4b03-9ff8-6a98a0ba5e2b" />


Next we can define an exclusion. This is a way to simplify it if you have IPs in the middle of your DHCP scope that you need to be static. As you can see, when I try to define an exclusion, it fails because the exclusion I defined is not within the scope I previously defined.

<img width="548" height="577" alt="windhcp4" src="https://github.com/user-attachments/assets/db4b737c-60f5-43ca-804b-be10b705442e" />

Next:

Lease time (I prefer a week, so workstations only get new leases once a week) > configuration options now > add router > add DNS server > Next > activate scope now > Finish

Your scope should now be active! Test it by typing ipconfig /release and ipconfig /renew on a domain-joined machine.

## Dynamic DNS

There is a core issue with the DNS records on a domain controller, or on any local DNS server, though. What happens when we need to change a DNS record according to a DHCP address change? Do we have to manually update each record? That would suck. Luckily, there is a solution in dynamic DNS records. And more luckily for us, when we set up DHCP alongside DNS on Windows Server, we can streamline this configuration.

Go to:

Tools > DHCP Manager > domain > IPv4 > right-click > Properties > DNS

You will see this window:

<img width="401" height="459" alt="windhcp6" src="https://github.com/user-attachments/assets/c3db48e4-c886-4cef-b993-299c59af0c56" />

Check the box for "Enable DNS dynamic updates according to the settings below". Make sure you select the "Always dynamically update DNS records option." This will make it so when a client requests a DHCP address from the DHCP server, it will also update its DNS record on the local DNS server.