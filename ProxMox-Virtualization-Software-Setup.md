# ProxMox Virtual Environment Setup

ProxMox is a software for servers that can host several virtual computers on said virtualization server. It's specifically called the ProxMox Virtual Environment, and it's popular in data centers. In other words, it's a core part of this mythical entity you may have heard of called "the cloud." We'll go through the steps to install ProxMox on a server below, and start building a mini-homelab

(NOTE: I just used a spare disk on my PC to install ProxMox because my landlord might eviscerate me if he found a mini data center in my room. However the process should be 99% the same on a real world server.)

## Download ProxMox

First, you have to actually download the ProxMox installer file from the website below. It will show you the SHA256 hash value of the file if you want to check the integrity of the download: 

https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso/proxmox-ve-9-2-iso-installer


## Burn Installer to USB

Once you've downloaded the ISO file from the above link, now you have to actually install it. To do this, you'll need a USB and a spare disk (and if you're like me who installed this on one disk of several on the same motherboard, a good deal of courage). You'll also need a software to burn the ISO to the USB. One great software for this is called balenaEtcher, which you can get from this site:

https://etcher.balena.io

When you "burn" an .ISO file to a USB, you're really just installing the installer onto it. It's actually called "burning" because ISOs used to be literally burned onto CDs and DVDs in the olden days.

Install balenaEtcher. When you open it, you have to choose your drive and the iso file you'd like to burn. Choose your drive ****very carefully****. It should automatically select the USB you have mounted, but you should double-check. Trust me, you don't want to learn that the hard way...

Once you've burned it to the USB, restart your system. Spam the BIOS key, which could change based on your OS and firmware. For me it's F11. Once you get into BIOS, you have to change the boot order so the USB is the first device the system boots from. Save and exit BIOS, and you should see the following screen.

(NOTE: Thanks to Hake Hardware for the following images, as I already set up ProxMox as of writing this guide. Check out their tutorials here: https://www.youtube.com/@hakehardware)

<img width="771" height="579" alt="proxmox1" src="https://github.com/user-attachments/assets/52c32c73-384c-4012-8a3a-bb59ce424635" />

## ProxMox Installation Wizard

Use graphical installation > Agree to EULA > **Double-check your target harddisk** > Time zone > root password and notification email address > network config (Not the config for your virtual network in ProxMox, the network the ProxMox server itself is hosted on. This is the network upstream from the virtual network.) > review and install

You can also choose options on the "Target Harddisk" page for the file system you want to use. By default ProxMox will set up an LVM pool for you, which basically means several disks on the same motherboard will be combined into one storage pool. However, you can also set up ZFS, a file system for Redundant Array of Independent Disks (RAID). The different levels of RAID offer disk striping to increase speed, and disk mirroring for failover (i.e., RAID 1, where if one disk breaks, the second mirrored disk retains all the data. ZFS is essentially software RAID, which in an actual data center would save you big on expensive hardware RAID controllers.

## Access The ProxMox Graphical Interface

When you next boot up the ProxMox server, you should see something like this: 

<img width="458" height="88" alt="proxmox2" src="https://github.com/user-attachments/assets/66a8b424-5e8f-4991-a749-dd20bfa2c4b2" />

This URL is known as a socket, an IP address and TDP/UDP port combo. This socket is for accessing the ProxMox server. 

Sockets allow computers to connect to other computers in the TCP/IP model, using IP addresses at the network layer (layer 3) to identify the network location, and TCP/UDP port numbers at the transport layer (layer 4) to identify which service traffic should be directed to. 

In our case, in a request on the OSI reference model, a client device identifies that the IP address of the server is 192.168.10.158, then identifies that the port number needed to connect to the ProxMox application is 8006. Then it goes up the OSI reference model stack from there.

I could go on about networking all day but that's not what this article is for. Enter the socket on your ProxMox server into your web browser. Login as root and you'll see an interface like this.

<img width="1396" height="635" alt="proxmox3" src="https://github.com/user-attachments/assets/ef8bb70d-556f-4882-9d4c-e11a9ac78844" />

## Uploading ISOs to ProxMox Server



## Create New VM

click shiny "create new vm" button