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


