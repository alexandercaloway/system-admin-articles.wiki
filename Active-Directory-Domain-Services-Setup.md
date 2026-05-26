# Active Directory Domain Services Setup

## Install Windows Server 2025

Download Windows Server 2025 from [Microsoft's website](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025) or get the free trial version [here](https://info.microsoft.com/ww-landing-evaluate-windows-server-2025.html). Burn this .ISO to a USB and boot from it to install to hardware. In my case, I'm creating a virtual machine for homelabbing purposes.

You can select Windows Server Core for just a command line, or you can also install the desktop which simplifies configuration a little bit.

Windows Server requires a license. You can register for a version with a free trial [here](https://info.microsoft.com/ww-landing-evaluate-windows-server-2025.html). They currently give you an evaluation period of around 180 days, which you can renew twice. So that's around a year and a half.

## Create a Local Admin Account

You will have to assign the default Administrator a password during setup. But when the server is promoted to a domain controller, it will upgrade the local admin you use for installation to a domain admin. I won't be doing that in my case, but you may want to create a specific admin account for this purpose.

New-LocalUser localadmin

Add-LocalGroupMember -Name Administrator -Member localadmin

## Promoting To A Domain Controller

The way Windows Server works is, a server has to be promoted to a domain controller. I'm not sure why they use the fancy term "promoted," which makes me think it's not just installing domain controller software when you click "promote to domain controller," but something deeper on the Windows operating system level that allows ADDS to function. Windows 11 has roughly 50 million lines of code, and that's fifty million more than we have time to analyze here. Here's how to install the domain controller.

Server Manager > Manage > Add Roles and Features > Next > Role-based or feature-based installation > Select the appropriate server from the pool > Select the Active Directory Domain Services Role (NOTE: a local DNS server is required for Active Directory. I highly recommend you install the DNS role alongside AD as it streamlines everything.) > Select Next on Features > ADDS screen > verify compatibility before restarting 

The system will need to restart, but first you will have to go through a wizard:

Click the flag with the warning > Promote this server to domain controller > add a new forest (there are no forests, so we need to create one) > choose your super cool (and super hard to change so choose wisely) domain name > enter a Directory Services Restore Mode (DSRM) password > next on DNS delegation > next on NETBIOS name > next on Paths > Review > check prerequisites > installation > restart

While you wait for the restart, let me clarify on some of that: a domain is sort of like a file system to organize everything on your network. A forest is a file system to organize all your domains. As we only need one domain we can create a root forest with no issues.

DSRM is like safe mode in WIndows, but for a domain controller. They make you create a separate password for this, probably in case your DC gets compromised and you need to remove malware or backup critical files on the domain controller. 

And the local DNS server here is the first DNS zone on the network I'm building here, so there is no other local DNS zone to delegate to. 

## How To Actually Use Active Directory Domain Services

Once you restart, you should see something like this:

<img width="1031" height="864" alt="adds1" src="https://github.com/user-attachments/assets/e42e25b0-83c9-4f7e-adbc-56cec9cc3215" />

In my case, I named my device sandbox.local. This is a domain account, denoted by the syntax [NETBIOS name]\[account username]. We can sign in with the same password.

If you click on Local Server, you can see sandbox.local has appeared. You can also see the ADDS and DNS roles are now present on the left.

<img width="1004" height="498" alt="adds2" src="https://github.com/user-attachments/assets/8ea0cc9c-5edb-421a-a124-0d5e7cc34668" />

Active Directory allows for centralized management of a "domain." In most cases, orgs will put all their devices on a domain to prevent shadow IT. There are three main benefits I've seen with ADDS, however there are more practical ones in production. The three I'll cover here are Network-Based Domain Accounts, Group Policy, Local DNS.

### Network-Based (Not Disk-Based) Domain Accounts

An local account is usually disk-based, meaning it lives on your local computer's storage. A domain account, however, lives on the domain controller and is accessed remotely. This means that if there's an issue with your computer one day, you can still access your account and its file system from another computer. As you could imagine, this can be super helpful and also allows for centralized account management from the domain controller.

Let's add a new user to the domain. Go to: 

Tools > Active Directory Users and Computers > [domain.name] (in my case sandbox.local) > Users folder > right-click > New > User

Enter anything other than your personally identifying information in these fields. Or put in your real name, I don't control you. I clearly put in mine below:

<img width="439" height="381" alt="adds3" src="https://github.com/user-attachments/assets/2cc2f277-2861-4b38-bbf7-ad0bf5c05758" />

Next you can set a temporary password for the user. If you check the box for "User must change password at next login, this can be something you know while allowing the user to make it something they know upon their next login:

<img width="440" height="380" alt="adds4" src="https://github.com/user-attachments/assets/00b33df0-d6b8-4afa-b8c7-0ada43d66cfc" />

Click next to create the user. Now let's add the user to the Domain Admins group. To do this:

Right-click > Add to a group > type Domain Admins in the "enter the object names to select" field:

<img width="465" height="284" alt="adds5" src="https://github.com/user-attachments/assets/a2deadbd-b439-4c9f-bedf-56585d7f7715" />

While we're at it, let's create a group. To do this:

Right-click > New > Group > enter your group name

<img width="441" height="379" alt="adds6" src="https://github.com/user-attachments/assets/8bf0532d-b3b4-4811-9a8c-6796b5d30685" />

We could add the domain user "blizzardsnowlington" to the domain group "superevilhackerclub" the same way we added it to "Domain Admins." If you want to see more on managing group permissions, see my File Share Setup on Windows Server article in this wiki.

We should now be able to log out and log back in as blizzardsnowlington with Domain Admin permissions. As you can see, the device automatically logs into the domain now:

<img width="1035" height="660" alt="adds7" src="https://github.com/user-attachments/assets/8d7c6b05-fedd-4346-afb4-6bb1caddf125" />

<img width="1042" height="779" alt="adds8" src="https://github.com/user-attachments/assets/8bd0a216-cc75-44f4-a469-3fd0185da7b9" />

### Group Policy

Group Policy is a way to centrally manage all the computers on your network. A great example of this is setting a password policy for the organization. As quantum computing grows stronger, long passwords are becoming more vital to increase team for incident response teams. Here's how to create a Group Policy Object (GPO) for a password length requirement:

Tools > Group Policy Management > Forest > Domain > Group Policy Objects > right-click > New

You should see something like this: 

<img width="761" height="534" alt="adds9" src="https://github.com/user-attachments/assets/ce33b7d4-a953-4a12-ae1e-6f0b20100539" />

Name your new GPO, right-click it in the window, and click "Edit". You'll then see something like this: 

<img width="794" height="570" alt="adds10" src="https://github.com/user-attachments/assets/7ce24794-799e-4281-93c4-812b8b5c23af" />

Group Policy is based on keys in the [Windows Registry](https://learn.microsoft.com/en-us/troubleshoot/windows-server/performance/windows-registry-advanced-users). Just as Local Group Policy controls settings on the local computer, Group Policy on a domain controller controls these settings across a domain. Dive into the menu in this order to find the Password Policy object:

Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy

Here, we can set up several settings relating to password policies, including minimum password length, length audits, and complexity requirements. I double-clicked on them to create the config in the image below:

<img width="797" height="569" alt="adds11" src="https://github.com/user-attachments/assets/bd36fd06-5846-459b-b6e0-9e462dc8bfd9" />

(NOTE: I would have set the minimum password length to 16 or even 18 personally but Microsoft caps it at 14 for some lame reason.)

Let's test it. Go to:

Tools > Active Directory Users and Computers > domain > Users > right-click user > Reset Password

You should see this window below. Select the "User must change password on next logon" checkbox:

<img width="763" height="534" alt="adds12" src="https://github.com/user-attachments/assets/5972448d-d1f0-402c-bcf8-e38db5c43be2" />

Logout, log back in. It'll ask for a new password, and if the password is too small or too simple:

<img width="601" height="528" alt="adds13" src="https://github.com/user-attachments/assets/cfd73e5d-d733-4f72-ad14-d76ddc5bd7a4" />

### Local DNS

Lets say you need to remote into a device for troubleshooting as an IT technician, but the IP address changes every day due to DHCP. In a multi-day issue, you'd have to ask the user for their IP twice. Sounds frustrating. Local DNS solves issues like this, making centralized management easier by assigning each workstation a hostname. This is the same technology that makes it possible to look up google.com instead of the IP address of one of Google's load balanced servers. Here's how to set up local DNS on Windows Server:

Click DNS tab > right-click host > DNS Manager > fully qualified domain name > Forward Lookup Zones > domain name. This will show you the following screen: 

<img width="763" height="535" alt="adds14" src="https://github.com/user-attachments/assets/9a02f4f7-fba9-4429-9308-54ad0898dea6" />

As you can see, a DNS record for the domain controller has already been created, mapping the adds-sandbox hostname to the static IP 192.168.122.3. However, what if we wanted to create a record for another computer? For example, a workstation in the organization?

First, let's check the config on this workstation:

<img width="955" height="499" alt="adds15" src="https://github.com/user-attachments/assets/59c03822-7d3d-47af-aad4-a83853c44f6f" />

As you can see, we have two DNS servers listed. The primary DNS server is set as the domain controller, AKA our local DNS server. The alternative DNS server is the default gateway, which forwards DNS requests to upstream DNS servers on the internet. We can also glean that our IP is 192.168.122.202 and hostname is win11-sandbox. 

(NOTE: the actual hostname of the computer is irrelevant in DNS, as whatever the DNS server says the hostname is is what will be used in live networking.)

With this information, let's create a record on the domain controller. Go to Forward Lookup Zones > domain > right-click > New Host (A or AAAA) > check the "create associated PTR record" checkbox

(NOTE: A is for IPv4 addresses, AAAA is for IPv6 addresses)

You should see something like this:

<img width="347" height="360" alt="adds16" src="https://github.com/user-attachments/assets/aa3db2d2-3e57-4034-a702-8eddca6116e3" />

However, this warning will pop up:

<img width="391" height="157" alt="adds17" src="https://github.com/user-attachments/assets/7dbe4d6a-36b0-4f06-8860-3f3c9593c81e" />

This is because we haven't created the associated Reverse Lookup Zone for the domain yet. Where a Forward Lookup Zone looks up the IP address for a host name, a Reverse Lookup Zone looks up the hostname for an IP address. To make DNS flow both ways, we need to create this zone:

Reverse Lookup Zones > Action > New Zone > Next > Primary Zone > choose domain option > IPv4 Reverse Lookup Zone > Only allow secure dynamic updates (important for later) > Finish

Now you can right-click on the new zone and create the associated PTR record.

However, there is one core problem with this approach: DNS records for workstations using DHCP (such as win11-sandbox) need to change with the DHCP addresses. To see how to do this, check my article about DHCP on Windows Server. Or look at [this Microsoft documentation.](https://learn.microsoft.com/en-us/windows-server/networking/dns/dynamic-update)

## Enrolling Windows 11 Host in Domain

To enroll a Windows 11 host in a domain:

Settings > Accounts > Access work or school > Connect > Enroll in Active Directory Domain > enter domain > enter user > enter password

NOTE: The operating system needs to be a Pro or higher version of Windows. Windows 11 Home cannot join a domain.

## Enrolling Linux Host in Domain (and why you would do this)

Linux, by default, does not know how to interact with Active Directory. It takes quite a few dependencies to enroll a Linux box in an AD domain. This Red Hat article goes into pretty solid detail about it if you would like to check it out. I don't have time to dive into it quite yet. 
https://www.redhat.com/en/blog/linux-active-directory