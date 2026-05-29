# Wazuh SIEM Setup

A Security Information and Event Manager (SIEM) is a form of software for monitoring a network for common attack methods. Incident response teams love SIEM for its alerts when security events happen. Digital forensics analysts love SIEM for its evidence-storing capabilities. And security analysts love SIEM so much they stay up until 6 AM watching the SIEM alerts. 

Wazuh is an open-source and free SIEM tool that logs events according to the MITRE ATT&CK framework. The [MITRE ATT&CK Matrix](https://attack.mitre.org) is a centralized collection of tactics and techniques that attackers use to break into networks. Tactics refer to a goal (like causing damage, as in "Impact"), while techniques refer to the way the attacker achieves that goal (like wiping a disk of a domain controller or database).

Impact is, luckily, a late-stage phase of an attack, and Wazuh offers ways to detect techniques that could be indicative of earlier phases, such as Initial Access, or ideally, Reconnaissance.

## Downloading The Wazuh Server

Before preparing a server, check compatible operating systems and hardware setups, check this documentation on the Wazuh site:
https://documentation.wazuh.com/current/installation-guide/wazuh-server/index.html

Don't be like me and install an incompatible operating system and have to create an entirely new VM. ALSO, note that SIEM is a very demanding software. It eats a lot of memory and CPU cores to process all the log data that it ingests from an entire network. I'm only able to use 4 gigs RAM and 2 CPU cores because this is a test network for demonstration, with virtually no log data to ingest.

Once you have a compatible OS with enough hardware resources, run the following script to install Wazuh:

curl -sO https://packages.wazuh.com/4.9/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i

This installation will take a while. Maybe go get some ice cream while you wait.

Once it finishes, you will need to take note of the super long annoying password. Put it in a password manager or on paper before you forget it.

There's also something interesting you will need to do. Disable updates for the wazuh dashboard with this command:

sed -i "s/^#deb /deb /" /etc/apt/sources.list.d/wazuh.list

You need to disable updates because updating Wazuh with "sudo apt update" unexpectedly can cause compatibility issues with agent configurations. 

Normally in cybersecurity, you update everything all the time because the software developers work tirelessly to patch out all the vulnerabilities in their code. But a SIEM, which monitors the network for attacks, cannot afford to go down. Updates to the SIEM need to be measured and controlled. You need to be able to quickly roll back to a previous configuration (see my article on the Foxclone backup tool), or have the application clustered and update each one at a time (see my Kubernetes article).

## Accessing the Wazuh Dashboard

Wazuh should be installed on a minimalist Linux distro without a desktop. Therefore, you will need to access the dashboard with a remote workstation. Ideally a management workstation.

(NOTE: The SIEM should be in a downstream network behind a second firewall. User workstations should be in a different security zone (the local area network) than important non-client facing services (the management network). For more on security zones, see my article about VyOS firewalling.)

In my case, I set the Wazuh server to the IP 192.168.122.7. 

<img width="764" height="502" alt="wazuhsiem1" src="https://github.com/user-attachments/assets/7f553ee6-302b-40be-97aa-287904aba7b7" />

So to access the Wazuh server, type 192.168.122.7 into a web browser. You will need to enter admin as the username and the super long annoying password. You should see something like this:

<img width="995" height="697" alt="wazuhsiem2" src="https://github.com/user-attachments/assets/e9709070-0440-4729-97b1-f87bd9ba9cf3" />

(NOTE: Don't ever save your your password "securely" to your browser. If someone gets access to your account then any passwords you save will be stored in your browser cache, unencrypted and not requiring a password. For more information on secure password storage, see my article on KeePassXC, a secure non-cloud-based password manager.

## Setting Up Wazuh Agents

Wazuh only works with software installed on agents. An "agent" in this case is a computer being monitored by the SIEM. Let's set it up. Go to:

Hamburger menu at top left > Server Management > Endpoint Security > Deploy New Agent

You will have to go through a wizard of sorts to create a script. Below are the installation script for each OS, displayed on this page on the dashboard. The gist for each is, install the agent, start it, and enable it to start on system boot.

Remote in to each host and copy paste the respective scripts.

### Windows

Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.9.2-1.msi -OutFile $env:tmp\wazuh-agent; msiexec.exe /i $env:tmp\wazuh-agent /q WAZUH_MANAGER='192.168.122.7' WAZUH_AGENT_GROUP='default' WAZUH_AGENT_NAME='ubuntu-sandbox' 

NET START WazuhSvc

<img width="1234" height="115" alt="wazuhsiem3" src="https://github.com/user-attachments/assets/149a35b2-c4ee-400a-972b-63e46e3db3ea" />

### Linux

debian amd64-based:

wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.9.2-1_amd64.deb && sudo WAZUH_MANAGER='serverip' WAZUH_AGENT_GROUP='default' WAZUH_AGENT_NAME='agenthostname' dpkg -i ./wazuh-agent_4.9.2-1_amd64.deb

sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent

<img width="1233" height="638" alt="wazuhsiem4" src="https://github.com/user-attachments/assets/7b8fdd12-1655-4e9d-9f09-b25cd6541b96" />

rpm amd64-based:

curl -o wazuh-agent-4.9.2-1.x86_64.rpm https://packages.wazuh.com/4.x/yum/wazuh-agent-4.9.2-1.x86_64.rpm && sudo WAZUH_MANAGER='serverip' WAZUH_AGENT_GROUP='default' WAZUH_AGENT_NAME='agenthostname' rpm -ihv wazuh-agent-4.9.2-1.x86_64.rpm

sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent

### Mac

Intel:

curl -so wazuh-agent.pkg https://packages.wazuh.com/4.x/macos/wazuh-agent-4.9.2-1.intel64.pkg && echo "WAZUH_MANAGER='serverip' && WAZUH_AGENT_GROUP='default' && WAZUH_AGENT_NAME='agenthostname'" > /tmp/wazuh_envs && sudo installer -pkg ./wazuh-agent.pkg -target /

sudo /Library/Ossec/bin/wazuh-control start

Apple Silicon:

curl -so wazuh-agent.pkg https://packages.wazuh.com/4.x/macos/wazuh-agent-4.9.2-1.arm64.pkg && echo "WAZUH_MANAGER='serverip' && WAZUH_AGENT_GROUP='default' && WAZUH_AGENT_NAME='agenthostname'" > /tmp/wazuh_envs && sudo installer -pkg ./wazuh-agent.pkg -target /

sudo /Library/Ossec/bin/wazuh-control start

Return to the Endpoint screen, and you can see our agents have been added!

<img width="973" height="361" alt="wazuhsiem5" src="https://github.com/user-attachments/assets/291dc8df-db6b-482d-9e4a-b91ae5233fa0" />

## Logging and Investigating A Security Event

Word on the street is that Trixie is trying to hack into the domain controller. Uh oh. Let's investigate.

As we can see, I... I mean Trixie tried SSH-ing into the blizzardsnowlington account on the domain controller.

<img width="953" height="498" alt="wazuhsiem7" src="https://github.com/user-attachments/assets/ed5edd94-c2dc-4020-ab8d-1f9bc054b2c8" />

Remember MITRE ATT&CK from the top of the article? Wazuh lets you look at the logs using different frameworks, including MITRE.

Press the hamburger menu at the top left, and open the Threat Intelligence and Security Operations dropdowns. This will show you all the frameworks available in Wazuh 4.9:

<img width="324" height="425" alt="wazuhsiem6" src="https://github.com/user-attachments/assets/be80060b-c45f-45a2-8b7f-066799b510c8" />

Click MITRE. In my case, I see something like this. As you can see there are various graphs to offer different insights on the log data. 

<img width="965" height="749" alt="wazuhsiem8" src="https://github.com/user-attachments/assets/208c684a-c983-43e6-92a9-97bb4edbb16e" />

There's a big spike recently, though. Let's zoom in. Click on the peak of the bar graph and this should pop up:

<img width="302" height="169" alt="wazuhsiem8-1" src="https://github.com/user-attachments/assets/4b3b9494-ffd1-4cad-afef-1202e8bb4a98" />

Here's what it looks like after we condensed the timeframe. As you can see there are many incidents aligned with the "Valid Accounts" technique from the "Initial Access" tactic.

<img width="1248" height="790" alt="wazuhsiem8-3" src="https://github.com/user-attachments/assets/cf264a28-0311-42af-a535-4a1d1b394776" />


<img width="967" height="746" alt="wazuhsiem8-2" src="https://github.com/user-attachments/assets/f3c6c221-915e-41af-9cb2-3d959830a412" />

The Mitre Rule ID T1078 refers to the Valid Accounts technique. Let's filter for it. Go to Events and click "Add filter". rule.mitre.id refers to the field. Fill it out like this:

<img width="406" height="201" alt="wazuhsiem8-4" src="https://github.com/user-attachments/assets/78bb88dc-97f1-46e5-946e-faca44414894" />

After filtering to just the MITRE rule id and zooming in on when the incident occurred, we see that there's... not enough information on this dashboard to make a conclusion. The MITRE dashboard only tells you what techniques are happening to what hosts. And there is a lot of false positive data to sift through. Mastering the use of filtering and rule creation to find vital information is key. Let's look in another dashboard. Go to:

Top left hamburger > Explore > Discover

You will see a window like this. As you can see there are a lot more fields available to filter through. Because these hosts are Windows, we can filter using Windows Event IDs. Event IDs are a number attached to Windows logs that detail what the log event actually was. [Here's a cheat sheet of the important ones,](https://cdn.13cubed.com/downloads/windows_event_log_cheat_sheet.pdf) including 4625: an account failed to log in. 

<img width="968" height="752" alt="wazuhsiem8-5" src="https://github.com/user-attachments/assets/e9656ffc-b3a9-4660-af3d-b31b77d88544" />

Let's filter for Event ID 4625 in the timeframe of the incident. As you can see, this narrows it down quite a bit. We can find real-time proof that Trixie tried to break into the domain controller (192.168.122.3) using the blizzardsnowlington domain account.  Probably at the whims of the superevilhackerclub, but more investigation is needed for that:

<img width="968" height="752" alt="wazuhsiem8-6" src="https://github.com/user-attachments/assets/fc099898-d6a0-4d7d-ba85-d0714b878bc5" />

(NOTE: Windows Server actually turns off Remote SSH Access by default. Rare solid default config by Microsoft. I actually had to go in and change the configuration to make this possible. That's why the Domain Policy Modification technique appeared when looking at the MITRE dashboard.)

## To Be Continued (Rule Creation, Dashboard Creation, Report Generation, Alerting, and More!)