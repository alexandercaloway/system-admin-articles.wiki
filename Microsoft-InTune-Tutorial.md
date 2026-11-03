# Microsoft InTune Tutorial

## What is Microsoft InTune?

InTune is Microsoft's device platform. It's used to manage every endpoint in an organization. You can remotely push software updates and configure devices, deploy apps, and even assist with data loss prevention. This is a helpful tool to prevent misuse of mobile devices in corporate environments. 

Fun fact: it used to be called Microsoft Endpoint Manager.

Scroll down to Microsoft InTune in the Microsoft 365 Admin Center.

<img width="1717" height="976" alt="intune1" src="https://github.com/user-attachments/assets/e071d8cc-d732-48c4-9035-391535a647fe" />


## Adding a Device To InTune

Click Devices. As you can see, we have no devices added.

<img width="1716" height="978" alt="intune2" src="https://github.com/user-attachments/assets/494c3479-5c8f-4281-b89c-6fb62fb83150" />

Which is odd, because we added a Windows 11 desktop in EntraID... Enrolling a device in the domain is not the same as adding a device to InTune.

<img width="1719" height="976" alt="intune3" src="https://github.com/user-attachments/assets/9cef21eb-0055-4da3-bd1c-6cde540af988" />

Click Device onboarding on the page we were on in the InTune portal. Select Enrollment.

<img width="1721" height="979" alt="intune4" src="https://github.com/user-attachments/assets/ab2f460c-b806-4bbc-92f1-c64330aa9d3a" />

Click Device Platform Restriction.

<img width="1222" height="841" alt="intune5" src="https://github.com/user-attachments/assets/c212c0e5-002b-45ba-b948-2639637dfa55" />

There is a default restriction placed on all users. Click it to see the details.

<img width="1721" height="593" alt="intune6" src="https://github.com/user-attachments/assets/7cb6aa52-674a-41ce-b635-6c3a453d962f" />

As you can see, you are able to choose which operating systems can be added to InTune.

<img width="1497" height="936" alt="intune7" src="https://github.com/user-attachments/assets/55830316-e78f-4ac3-ad3c-683b1df92e70" />

### Enrolling Android

Let's enroll an Android device into InTune. To do so, you will need to install the InTune Company Portal app from Google Play. If you're unsure of which one is the real one, it's the one with 50 million downloads and 2.6 stars.

<img width="1705" height="972" alt="intune8" src="https://github.com/user-attachments/assets/2220c369-1b1b-4317-9ce4-06e44b27e8de" />

In the app, it will show an error that this device doesn't meet the Knights of Proxmox's requirements for enrolling. This is because  we haven't created a managed Google Play account yet. Simply installing the company portal app will not enroll the device. Go to Devices > Android > Enrollment, and select Managed Google Play.

<img width="1224" height="791" alt="intune19" src="https://github.com/user-attachments/assets/a4de3659-0a23-40f4-ad3f-8dc8f2d63ef0" />

As you can see, Managed Google Play is not set up for the organization. Android phones are Google-owned devices, and therefore Google collaborates with Microsoft 365 to offer management services. To proceed, you'll need to consent to allowing Microsoft to "send user and device information to Google." (Note: If you live in a country where GDPR isn't in place, they were probably doing that without your consent anyways.)

<img width="850" height="749" alt="intune15" src="https://github.com/user-attachments/assets/7c297445-6838-4697-b50c-b1d31c45d188" />

You will be transferred to a Google wizard to create your managed account. 

<img width="1400" height="809" alt="intune16" src="https://github.com/user-attachments/assets/380199e0-fad0-4ff4-b903-40d17405972e" />

However, our Android device isn't enrolled just yet. There is a red exclamation mark next to your Within the InTune Company Portal app.

<img width="1080" height="2400" alt="Screenshot_20261102_081719_Company Portal" src="https://github.com/user-attachments/assets/7178c4c8-6b0d-49d2-afcf-a62e33121ab7" />

We need to set up the work profile for this device. This step may seem extra. We have to do this because we authorized Google Play using this account, but the company portal app still needs to be tied to a user account for management and accounting purposes. Hence "This device is not managed." We could theoretically now log in as Shockstrike or Asburn or anyone else in the organization, but this is Blizzard's device so we will set it up for him.

<img width="1080" height="2400" alt="Screenshot_20261102_081826_Work Setup" src="https://github.com/user-attachments/assets/237ac7d3-aba1-41e7-bbb6-24325479296e" />


As you can see, we have set up Managed Google Play for our tenant.

<img width="421" height="257" alt="intune17" src="https://github.com/user-attachments/assets/a0673db2-e872-4436-a53a-6d5df78a3339" />

Blizzard can now access all his other work-related apps. This allows the Knights of ProxMox to ensure the data on their employee's mobile devices aren't falling into the hands of evildoers around the kingdom.

<img width="1080" height="2400" alt="Screenshot_20261102_081834_Device Policy" src="https://github.com/user-attachments/assets/1d2fcbcd-b5d2-4e4e-9c14-9e538629cbea" />

<img width="1080" height="2400" alt="Screenshot_20261102_131640_One UI Home" src="https://github.com/user-attachments/assets/f4027d62-d83f-49e5-a890-e5c73fc8deba" />

### Enrolling Windows

Here's how to add a Windows device, assuming it isn't already added when joined to the EntraID domain. Go to Accounts and select Enroll only in device management.

<img width="1194" height="926" alt="intune9" src="https://github.com/user-attachments/assets/6a3d64be-01ff-47f3-a778-5de717663351" />

Enter your domain credentials, and be prepared to MFA. This will link your user account to this device, and add the device to InTune. Note that there is a default limit of five devices that can be added per user.

<img width="648" height="628" alt="intune10" src="https://github.com/user-attachments/assets/e347c751-feb1-4d26-9196-eefba2608bd5" />

Install the Company Portal app from the Microsoft Store.

<img width="1194" height="927" alt="intune11" src="https://github.com/user-attachments/assets/5a2ae764-f7ef-4c0a-9b6a-7ba69c1aa8f4" />

Pick the correct account.

<img width="645" height="626" alt="intune12" src="https://github.com/user-attachments/assets/cef4a553-b401-4668-a52b-ed7c579e5d6f" />

As you can see, we are now in the company portal, and the admins can make apps available to Blizzard at their discretion.

<img width="1199" height="928" alt="intune14" src="https://github.com/user-attachments/assets/ac98ff26-1d9c-4d19-94f2-f78683ec73b7" />

Back in InTune, we have a Windows and Android device added.

<img width="1221" height="790" alt="intune18" src="https://github.com/user-attachments/assets/7d87e901-6abc-4f4a-a1fc-e4a8e3e9ebac" />

The reason why the device was not automatically enrolled was due to a default setting. To automatically enroll Windows devices in InTune upon EntraID domain join, go back to the Enrollment page, click Automatic Enrollment, and set this setting to "All."

<img width="920" height="839" alt="intune13" src="https://github.com/user-attachments/assets/bb7b84a6-793d-4a6f-8450-cf86ab2fca15" />

### Enrolling Apple

I do not have an Apple device for testing, so I will use screenshots from [[text]this video(url)](https://www.youtube.com/watch?v=mJyv6YcHi7c) for this explanation.
And here's the full URL in case you don't trust my strange hyperlink: https://www.youtube.com/watch?v=mJyv6YcHi7c



## Managing Enrolled Devices (Runtime Permissions & Microsoft Defender for Endpoints)

## EntraID Permissions & Settings

device settings
bitlocker management
enterprise state roaming (GP synced with cloud)

## Creating A Configuration Profile

windows and mac

## Pushing An App To Windows Endpoints

add an app to windows profile (candy crush/subway surfers lol)

## App Protection Policies

select an app
data loss prevention controls

## Deploying Windows Updates

