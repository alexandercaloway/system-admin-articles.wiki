# Microsoft EntraID Tutorial

## What is EntraID?

Microsoft EntraID, formerly known as the more cool name "Azure Active Directory," is a cloud-based Active Directory for identity management. It has several extra features, like conditional access, event logging, and passwordless authentication. For the most part, this is a beefier, stronger version of Active Directory. And in hybrid setups, you can upload your local Active Directory to the cloud to back it up.

To access EntraID in the Admin Portal, scroll down to the following button:

<img width="1040" height="778" alt="entra1" src="https://github.com/user-attachments/assets/7faa4466-9354-4dc3-b093-040a64d7a733" />

## Adding A User in EntraID

You will be HTTPS'd away to the magical land of entra.microsoft.com. Welcome to the Entra Portal. Click Users and we can start adding a user using the following steps:

<img width="1043" height="779" alt="entra13" src="https://github.com/user-attachments/assets/2a139557-b6be-4926-9b30-b6ea0268d3f5" />

Click New User and you should see this page. Let's make Ashburn a new account. (Not to be confused with Ashburn, the city in Virginia with a major data center problem.) He needs it for blacksmithing for some reason.

<img width="1035" height="777" alt="entra15" src="https://github.com/user-attachments/assets/eaee2c54-53d0-407e-afa0-510429cf5d5a" />

If you want, you can add properties to a user. This function paired with dynamic groups can be very helpful. However in large organizations, you just won't have enough time to write in all these fields for every single user. It's highly recommended to learn to push these properties out to users using PowerShell scripts.

<img width="767" height="603" alt="entra16" src="https://github.com/user-attachments/assets/bf680213-e4a2-418f-879f-2db0cbf14eb8" />

Same thing with groups. Let's make sure Ashburn is in both the Microsoft 365 tech team group and the security group. 

<img width="773" height="604" alt="entra17" src="https://github.com/user-attachments/assets/d2d74a9e-a566-4e3d-ae9b-c323df926aca" />

Huzzah, Ashburn now exists!

<img width="771" height="498" alt="entra18" src="https://github.com/user-attachments/assets/171ac891-b22d-41e8-9bf1-ea9fb6f5b2b0" />

## Creating A Dynamic Group

The members of dynamic groups change based on the members' properties. For example, maybe "Marketing" is a dynamic group, and if Ashburn had "Marketing" under their Department property, they would automatically join that group.

Let's try that, but with a Blacksmith group. Click Groups on the sidebar:

<img width="1043" height="778" alt="entra19" src="https://github.com/user-attachments/assets/cda23247-f6ce-40cc-8046-4d8f3d8ba48f" />

You'll see "Dynamic groups." Click "New group' above Overview.

<img width="1037" height="777" alt="entra20" src="https://github.com/user-attachments/assets/50e34845-3e77-4421-8e55-1ca3125ce81c" />

We can choose "Dynamic User" as the membership type:

<img width="582" height="613" alt="entra21" src="https://github.com/user-attachments/assets/7847113c-20a7-44f2-8197-c904bcec77cb" />

Add a dynamic query to the group.

<img width="543" height="193" alt="entra22" src="https://github.com/user-attachments/assets/249f56c5-caea-4b33-9b53-860780353dd7" />

Basically what this rule says is, "if jobTitle is Blacksmith, you're in this group."

<img width="793" height="390" alt="entra23" src="https://github.com/user-attachments/assets/82a7315e-d8dc-42e9-9670-49e24f876a43" />

Ashburn is not in the group yet, because they don't have the correct property.

<img width="660" height="611" alt="entra24" src="https://github.com/user-attachments/assets/08b3c96e-05a7-4985-aae5-43073b44fa93" />

Let's change that:

<img width="801" height="612" alt="entra25" src="https://github.com/user-attachments/assets/a66107e1-51b7-4633-988a-8daa2dc4f030" />

And now, they're in the group. With automation capabilities, dynamic groups paired with PowerShell scripting can be a huge timesaver if employees move around the company.

<img width="799" height="494" alt="entra26" src="https://github.com/user-attachments/assets/7d30cfa6-336b-4cdd-b161-34fc1a654e7f" />

## Enrolling A Host In EntraID 

EntraID, much like a local domain controller, requires hosts to be enrolled into the domain to connect to company resources.

As you can see, our tenant has no apps or devices enrolled currently.

<img width="1041" height="779" alt="entra2" src="https://github.com/user-attachments/assets/d21e65f4-932f-41c7-b5c0-f6a371e96fe1" />

On an alternate Windows device, you can go into the settings > Accounts > Access work or school, or just press the Windows key and type "domain," and click the first result. This should appear either way.

<img width="1035" height="775" alt="entra3" src="https://github.com/user-attachments/assets/7ffb985f-ba16-4a24-b2fe-692269881aff" />

As you can see Blizzard is connecting as an admin. Remotely through his personal computer. This guy must not know much about security. I bet he clicked "stay signed in" to generate a token, and now the attackers can just dupe the token and bypass the authentication entirely. Hopefully he understands conditional access to save his own butt. (More on that later.)

<img width="691" height="298" alt="entra4" src="https://github.com/user-attachments/assets/4b6ac623-08fb-473e-9850-f49f423396a2" />

The desktop is connected now. It also gives you the option to connect to several domains.

<img width="811" height="637" alt="entra5" src="https://github.com/user-attachments/assets/55da053c-70d2-4fdc-87f0-fda55a88aa60" />

Blizzard can now sign into the domain on the Windows login screen.

<img width="1400" height="779" alt="entra6" src="https://github.com/user-attachments/assets/791226c6-f52e-44bb-b77a-9bf9a4738036" />
<img width="1038" height="740" alt="entra8" src="https://github.com/user-attachments/assets/0b742184-817f-4ba2-95a4-d16425e0dabf" />

Two devices are now enrolled. One is the desktop we just added, and the other is an Active Directory sandbox VM I created. The application is a peer-to-peer server that runs automatically once you enroll devices.

<img width="1039" height="778" alt="entra9" src="https://github.com/user-attachments/assets/633f5fa2-e247-47ec-8c8c-d93909e063cb" />
<img width="954" height="473" alt="entra10" src="https://github.com/user-attachments/assets/27020ae5-9500-40ec-bd9c-eb12a2ea9ca9" />
<img width="1036" height="779" alt="entra11" src="https://github.com/user-attachments/assets/1d8364dd-5fc5-4c93-89d4-deea74549acc" />

The "unmanaged" devices are those without a Microsoft InTune agent installed on them for remote config, patch management, and data loss prevention. For more on that, see my Microsoft Intune guide.

<img width="1041" height="780" alt="entra12" src="https://github.com/user-attachments/assets/e1546f03-bf75-4da1-ad8c-3831babce507" />


## Hybrid Joining

Many organizations still have a local domain controller, so Microsoft offers a way to sync local AD to the AD in the cloud known as Entra. This makes it easy to migrate to a Microsoft 365 infrastructure from a pre-cloud era infrastructure.

As you can see, Localactivedirectory Lover is in the Synced Users folder. Traitor.

<img width="1042" height="780" alt="entra28" src="https://github.com/user-attachments/assets/574de479-ab20-486a-8bc6-d72dfa4c7063" />

To connect, go to the Entra Portal and click Entra Connect. You'll have to download a sync agent and install it.

<img width="1034" height="647" alt="entra29" src="https://github.com/user-attachments/assets/c553c5ac-2608-4f48-9453-05a51e564b68" />
<img width="364" height="71" alt="entra30" src="https://github.com/user-attachments/assets/4d8474bf-e210-4fe8-a98e-446293ebd46e" />

The Microsoft Entra Connect Sync agent is, in this case, taking the local Active Directory forest, "sandbox.local," and syncing it with the tenant in the data center.

<img width="892" height="630" alt="entra31" src="https://github.com/user-attachments/assets/acf2c9de-89d0-4ed2-aa17-0a4ecc73ec02" />
<img width="889" height="624" alt="entra32" src="https://github.com/user-attachments/assets/73e8177b-3ca3-4375-8564-b95a6b58a1d2" />

## Creating A Risk Policy

Crazy idea. The Knights of ProxMox's corporate building is in, uh, let's say ProxMox-land. So maybe anyone trying to authenticate who isn't currently located in ProxMox-land should be trusted less than someone who is. And maybe admins should be held to stricter requirements for logging in, such as software having to be up-to-date to reduce the risk posed by compromised devices. Maybe if a device can't pass an antivirus check, or Microsoft Defender for Endpoints detects anything off, the authentication packets should be dropped.

This is the basis of conditional access. Under various conditions, the amount of access can be altered. As you can see, you can set a rule to enforce that if a device is not InTune compliant (that is, compliant with a policy defined in Microsoft Intune), admins cannot sign into it.

<img width="1038" height="778" alt="entra33" src="https://github.com/user-attachments/assets/7d49ff57-23a4-452c-8883-b0397c63ab2a" />

Let's look at these templates. There are suggestions for a zero trust policy, which is always a good choice for security. 

<img width="1042" height="777" alt="entra34" src="https://github.com/user-attachments/assets/c75481f0-85e4-44b5-b613-4b2a5025be61" />

Let's click on Emerging Threats, as I think phishing is the biggest threat to an organization's IT infrastructure. Click Review + Create.

<img width="1283" height="939" alt="entra41" src="https://github.com/user-attachments/assets/f6e6eb73-a3e8-4139-a3d4-212ef2bda1e2" />

This page will show you the details of the policy. You can determine whether or not to turn it on immediately, see which groups are impacted, see which of the cloud apps are impacted, and what access controls are being put in place.

<img width="1286" height="949" alt="entra42" src="https://github.com/user-attachments/assets/e4b89f8c-e33b-415e-a8ff-2340a1f0a620" />

If you wanted to make a more granular conditional access policy using users and groups you made yourself. you could follow the outline of one of these templates.

## Separation of Admin Duties

In NIST 800-171, there is an idea known as "separation of duties." It basically means that one person should not have control of the entire network, or ideally even access to the entire network. This way if one of the admins "wins a free iPad," only part of the network is infected with the ransomware. Segment your networks, folks.

Click Roles & admins on the sidebar, and you'll see a massive list of admin roles we could select. Let's create a new custom role, though.

<img width="1038" height="778" alt="entra35" src="https://github.com/user-attachments/assets/0431120f-8296-4a1c-ac64-4b9c9149a5b7" />

Here we could choose granular permissions for an admin role based on the minimum privileges they need to do their job.

<img width="801" height="586" alt="entra36" src="https://github.com/user-attachments/assets/e83d42f4-655e-4647-a3a3-693e4767945d" />

The diagram below shows the concept of an administrative unit. Admin units are portions of a network that only certain admins have access to and control over. For example, the admins at the bottom only have power in the business school. This way, if they were compromised, only the business school would be affected. Though, I think business majors would be too busy partying to notice a cyberattack on the school infrastructure anyways.

<img width="696" height="230" alt="entra37" src="https://github.com/user-attachments/assets/993f363f-db2c-491b-913c-009a1efe23fb" />

Let's add an admin unit. (The button to do this is also under the Roles & admins page, seen on the sidebar.) This unit will manage the castle.

<img width="1041" height="776" alt="entra38" src="https://github.com/user-attachments/assets/61f3db64-edfb-463b-be9c-04bc5e6ef7da" />

Here, we can decide what permissions the admins actually have in this unit.

<img width="794" height="582" alt="entra39" src="https://github.com/user-attachments/assets/b26cdefd-96fa-40a1-874e-039113491821" />

As you can see, there are now separate administrative units for the castle and the non-castle. However, the non-castle staff supposedly didn't know they had an off-site base to manage until recently. King ProxMox won't be happy about this one.

<img width="1040" height="778" alt="entra40" src="https://github.com/user-attachments/assets/ffe986d5-3eb9-4781-8115-0d8868949361" />

Administrative units are a form of network segmentation. Pair that with separation of duties, and you can significantly reduce the impacts if a cyberattack occurs.

## Conclusion (sort of)

There are many more capabilities of EntraID, such as Single-sign on between cloud apps and MFA management and enforcement. More on this to come later!

