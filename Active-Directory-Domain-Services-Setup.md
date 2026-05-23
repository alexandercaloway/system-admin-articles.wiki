# Active Directory Domain Services Setup

## Install Windows Server 2025

Download Windows Server 2025 from [Microsoft's website](https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025) or get the free trial version [here](https://info.microsoft.com/ww-landing-evaluate-windows-server-2025.html). Burn this .ISO to a USB and boot from it to install to hardware. In my case, I'm creating a virtual machine for homelabbing purposes.

You can select Windows Server Core for just a command line, or you can also install the desktop which simplifies configuration a little bit.

Windows Server requires a license. You can register for a version with a free trial [here](https://info.microsoft.com/ww-landing-evaluate-windows-server-2025.html). They currently give you an evaluation period of around 180 days, which you can renew twice. So that's around a year and a half.

## Create a Local Admin Account

You will have to assign the default Administrator a password during setup. But when the server is promoted to a domain controller, it may upgrade a

New-LocalUser localadmin

Add-LocalGroupMember -Name Administrator -Member localadmin

## Promoting To A Domain Controller

Server Manager > Add Roles and Features > Next > Role-based or feature-based installation > Select the appropriate server from the pool > Select the Active Directory Domain Services Role > Select Next on Features > ADDS screen > verify compatibility before restarting 

