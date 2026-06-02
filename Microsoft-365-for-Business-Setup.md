# Microsoft 365 for Business Setup

## What is Microsoft 365? 

Many organizations, especially recently, outsource most of their computing to the cloud. If you've used Microsoft Word, PowerPoint, or Excel, the data you enter is not stored locally on your computer. It's stored on one of Microsoft's servers, which allows you to access it from several devices. You can access Microsoft Office apps locally on Windows systems, or via a web app on Linux. It also works Android, and interestingly on iOS and MacOS even though Apple is generally the proprietary tech final boss.

There are many more apps than just those three: 

<img width="491" height="283" alt="ms365_1" src="https://github.com/user-attachments/assets/7a2d32a7-b229-4b5c-9b1d-3a9c4376f15e" />

The ones we will focus on in this wiki are SharePoint, Teams, EntraID, InTune, Outlook & Exchange, and Azure with AzureIP protection.

There are more, but these are the big six:

SharePoint lets you create web portals, mainly for use on the corporate intranet. 

Teams is a communication server, like Slack, Discord, or Mattermost. 

EntraID is a cloud-based domain controller. It used to be called Azure Active Directory but that name was too intuitive I guess.

InTune is an endpoint management software, like a mobile device manager (MDM) for all your endpoints. Including tvOS and visionOS, [Apple proprietary operating systems.](https://www.apple.com/os/)

Outlook is the email client software, and Exchange is the email server software.

And Azure is a platform for cloud services, such as infrastructure as a service (IaaS) and software as a service (SaaS). The [AzureIP Advantage program](https://opensource.microsoft.com/blog/2017/02/17/protecting-innovation-cloud-azure-ip-advantage/) is used for legal protection against cloud computing risks. (With that said, it's debatable if a company developing public AI that harvests data indiscriminately across the internet even cares about the idea of intellectual property. Just something to keep in mind.)

The other six articles in this wiki will break down common use cases of those softwares. This article is simply about giving exposition and setting up the Admin Portal for the rest of the tutorials. With that said...

## How To Sign Up For Microsoft 365 Business Premium

This link is the portal to sign up for Microsoft 365 Business plans: https://www.microsoft.com/en-us/microsoft-365/business/microsoft-365-plans-and-pricing 

Business plans are different from Individual plans. An individual plan is more focused on individual productivity, with access to software like Microsoft Designer and Microsoft ClipChamp. I selected the Business Premium plan, which includes every app I described and a few more. Now they offer a free trial for thirty days with up to 25 users. Notice below how you are charged. The licensing is based on the number of users, not the number of devices. When looking for services to sign up for, understanding this principle can save you big on subscription costs in the long haul...

<img width="701" height="760" alt="ms365_3" src="https://github.com/user-attachments/assets/d5a8f1ce-0c28-42fc-a6bf-3af03444712e" />

Next in this page it will verify that you have a "work or school email" suitable to use as a MS365 account. "Work or school email" accounts are, that I can tell, domain-level accounts on a cloud-based domain controller that you access using EntraID. That or a more privileged account on Microsoft's backend. However I have to double-check that once I write the respective tutorials. If you don't have a sufficient account then you'll have to go through the portal to make a new one. As you can see made the following account for the user "Blizzard Snowlington" in my new company "Knights of ProxMox".

<img width="693" height="317" alt="ms365_4" src="https://github.com/user-attachments/assets/ccefb7ab-9da2-4baa-8aee-a6a20c68d733" />

Next you'll have to enter payment details which I'm not taking a screenshot of.

Keep going through the wizard and you'll eventually get to the Admin Portal, seeing a screen like this:

<img width="1280" height="837" alt="ms365_2" src="https://github.com/user-attachments/assets/45968a41-63ba-417f-87e0-9a0738ae0c0a" />

Next we have to add users. Take note of the number of licenses remaining, as well as the option to set up a custom domain that you own. However I don't own any custom email domains right now, so we're going to just use the default. Now let me just add my employees in here:

<img width="1278" height="794" alt="ms365_5" src="https://github.com/user-attachments/assets/9970feb6-71e2-49a2-bf44-e1d2da3785b7" />

As you can see you can specify a different email name to the assigned first and last name. For example, John Microsoft's email could be john123@knightsofproxmox.onmicrosoft.com.

Just like that we're good!

<img width="894" height="666" alt="ms365_6" src="https://github.com/user-attachments/assets/fc47522b-3e00-4f42-b30b-efeaceaf21b8" />

Click Done and you'll pop onto the full Microsoft 365 Admin Portal. 

<img width="1280" height="836" alt="ms365_7" src="https://github.com/user-attachments/assets/cac115a9-b6a9-4b5c-bf6f-3f5ae308c4a5" />

As you can see, there is a lot to dive into here. Check out my other wiki articles for more information!