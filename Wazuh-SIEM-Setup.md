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



## Accessing the Wazuh Dashboard

## Setting Up Wazuh Agents

### Windows

### Linux

### Mac