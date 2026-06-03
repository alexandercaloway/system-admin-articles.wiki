# Microsoft SharePoint Tutorial

In large organizations, employees often need to access company resources from a centralized hub. This is often known as a company portal, and, unless something is terribly wrong, it's hosted on the company's internal network separate from the publicly accessible website.

Microsoft SharePoint is a way to simplify web design and web server management and maybe even automate repetitive tasks like making monthly newsletters.

Let's jump into it with some practical examples!

## Creating Sites in SharePoint

To access SharePoint, go to the Admin Portal at admin.microsoft.com and click the waffle icon at the top left. You will see the following, click SharePoint.

<img width="1279" height="834" alt="sharepoint1" src="https://github.com/user-attachments/assets/2d4d1aca-9e9d-4cbe-b247-5514473e1c2c" />

Upon clicking that, you'll be redirected to the SharePoint page. If you look at the domain name of the site, you can see what's going on. The organizational name "Knights of ProxMox" has been turned into a subdomain of Microsoft's sharepoint.com. This means essentially, when you use SharePoint, you are renting this subdomain of sharepoint.com. Pretty cool.

<img width="1277" height="833" alt="sharepoint2" src="https://github.com/user-attachments/assets/12cae6ec-af1e-45a2-8b08-0e2a25b302c2" />

This page is boring. I want to create something new. Click Create and this will pop up:

<img width="368" height="649" alt="sharepoint3" src="https://github.com/user-attachments/assets/e6ff59c5-b11c-4d1e-ad22-665018deaa29" />

I tried creating a News Post and a new Page, however I was told I didn't have the appropriate permissions. I found this is because I hadn't created a site of my own, and I'm not permitted to edit the SharePoint admin console. So I need to create a Site first. 

<img width="320" height="310" alt="sharepoint4" src="https://github.com/user-attachments/assets/7b171946-aadb-4a43-a4e4-11eb29d02a41" />

Click "Site" and you'll see these two options. 

<img width="1141" height="713" alt="sharepoint5" src="https://github.com/user-attachments/assets/cf427314-ce1b-401d-b2e9-307bff605ccc" />

A Team Site is a place for collaboration between specific people. For example, a helpdesk ticketing system where certain users need to have different permissions.

A Communication Site is more like your typical website. Think of a site where newsletters and updates get posted, and employees in certain departments will need to see certain pages.

### Creating a Team Site

Let's start by making a Team Site. When you click Team Site, you'll see a list of templates. Select IT help desk and a template will appear. You can choose to preview the template as seen below:

<img width="1144" height="713" alt="sharepoint6" src="https://github.com/user-attachments/assets/0b1dcf0c-2b15-4d44-9c3f-8c3ff4ad6cee" />

You'll have to name it. Note that the name you choose will appear as a subpage in the URL looking like this:

https://SUBDOMAIN.sharepoint.com/sites/SITENAME

You'll also get to create a group email address. You have to do this because when the page is created, a group with permission to access the site is also created. This is a great automation. In my case, I can seamlessly add any users I want to see the site into the "helpdesk" group. Then, I can assign the group email (helpdesk@knightsofproxmox.onmicrosoft.com) permission to access certain resources (such as tickets in the ticketing system) and every user in the group will have access to said resources.

<img width="1144" height="714" alt="sharepoint7" src="https://github.com/user-attachments/assets/5c07be0a-a9f7-4f7f-8d1d-36dd105d4080" />

On the next page, you'll get to choose privacy settings for the new site. Because this is a ticketing system, I want more granular control of permissions, so I'm going to choose Private.

<img width="507" height="140" alt="sharepoint8" src="https://github.com/user-attachments/assets/ffa0e367-5bde-4552-bd51-e919f027940e" />

Finish the wizard and go to My Sites. You'll see the site now appears!

<img width="367" height="361" alt="sharepoint9" src="https://github.com/user-attachments/assets/ddf8a903-fcba-4126-9e1d-7b054219dc39" />

Now, we can open the ticketing system and see what's to do:

<img width="1272" height="593" alt="sharepoint10" src="https://github.com/user-attachments/assets/260d0535-c26e-4709-b3c6-836ab2d455e0" />

Wait, there's an ice cream truck outside?! We need to inform everyone immediately!! 

## Creating a Microsoft 365 Group

We need a group membership so we can assign everyone to the ticket at once. In the Microsoft 365 admin center, go to Teams & Groups > Active teams & groups. You will see the screen below. As you can see we can create several different types of groups:

Microsoft 365 Group: A basic group for collaboration across Microsoft 365 services

Microsoft Teams Group: A higher-level group with higher-level functionality in Microsoft Teams (see [my Teams tutorial](https://github.com/blizzardsnowlington/trixie.local-virtual-network-documentation/wiki/Microsoft-Teams-Tutorial) for more information)

Distribution list: A list for distributing emails to certain users and groups. (See [my Outlook and Exchange tutorial](https://github.com/blizzardsnowlington/trixie.local-virtual-network-documentation/wiki/Microsoft-Outlook-&-Exchange-Tutorial) for more information)

Security Group: A group used for managing access to resources, such as a SharePoint site. (For example, there is a "tech team" security group that I made. =I was unable to assign the "tech team" role to the ticket because that is within the SharePoint application, so it requires a Microsoft 365 Group for permission management. For managing access to the site itself, you could use the "tech team" security group.)

<img width="1270" height="787" alt="sharepoint8-1" src="https://github.com/user-attachments/assets/63a6d445-dc5d-48b2-99d0-87e804a34144" />

Click the "Add a Microsoft 365 group" button and this wizard will pop up. Name the group and add a description:

<img width="1273" height="787" alt="sharepoint8-2" src="https://github.com/user-attachments/assets/75087075-ca0e-47c3-8d6c-0fca8ef70c9e" />

Next you can assign owners to the group. Here I set Blizzard to be the owner:

<img width="590" height="541" alt="sharepoint8-3" src="https://github.com/user-attachments/assets/9758e5ad-d071-4391-9589-6ae2ae1e5dbc" />

Next I add everyone to the tech team role. Trixie isn't technically on tech team but we can make an exception for ice cream.

(NOTE: If I actually wanted to give Trixie admin permissions temporarily, it would ideally be highly supervised and her use would have to follow the rule of least privilege pretty highly. In actual live environments this would be a big gap in security.)

<img width="592" height="479" alt="sharepoint8-4" src="https://github.com/user-attachments/assets/216b9589-947e-4956-b39b-7262567bf21d" />

Last, you'll have to set up a group email address for emailing the group. You can control the privacy level. A Public group will be joinable even when the leader doesn't approve it. I only want my clique of friends to know of the ice cream outside so I'm going to make the group private. I also created a Microsoft Team for this group, which we'll dive into more in [the Teams tutorial.](https://github.com/blizzardsnowlington/trixie.local-virtual-network-documentation/wiki/Microsoft-Teams-Tutorial)

<img width="1147" height="664" alt="sharepoint8-5" src="https://github.com/user-attachments/assets/9c7ad907-f9a4-4668-bbeb-b049de7ca5af" />

Now we can return to the ticketing system. However, when you try to add the tech team group, you are still met with this error. To respond to this error, we need to return to the admin center and change the permissions.

<img width="663" height="134" alt="sharepoint8-6" src="https://github.com/user-attachments/assets/be8eb77d-ca95-450e-9b56-3fbd9caf3197" />

Scroll down to Admin Centers > click SharePoint.

<img width="279" height="787" alt="sharepoint8-7" src="https://github.com/user-attachments/assets/bb697357-8318-4aeb-879c-4fb618f7ac61" />

In the SharePoint admin center, go to Sites > Active Sites. In the screenshot below you can see the helpdesk website. 

<img width="1271" height="790" alt="sharepoint8-8" src="https://github.com/user-attachments/assets/a749f35a-ba33-4ab6-bb48-9154147572ec" />

Clicking on it will bring up a window that lets me adjust the settings. Navigating to the Settings tab shows this screen:

<img width="935" height="738" alt="sharepoint 8-10" src="https://github.com/user-attachments/assets/e9513bb0-0419-4cfd-8821-bb46b5a069f2" />

I selected the most permissive option, "Anyone," and retried sharing the ticket. However, it still did not even recognize the tech team group with these settings. I believe this is because the helpdesk site is only allowing me to add individual users, and only recognizing individual users and the helpdesk group.

There is another way to share the ice cream, though. If we select the ticket and select Share, we can enter the group and share it as a file. When we do this at the file sharing level and not the helpdesk application level, the group appears and is recognized, even though I changed the file sharing settings.

<img width="1269" height="790" alt="sharepoint8-11" src="https://github.com/user-attachments/assets/48751e77-e2be-4e9a-b2a1-915bf8d9e8e1" />

Now we can send that out and tell the Knights to go get some ice cream!

<img width="477" height="287" alt="sharepoint8-12" src="https://github.com/user-attachments/assets/2432b94b-3bde-4859-b36d-85da60e2748a" />

## Retrieving Items From The Recycle Bin

I think I accidentally deleted a ticket that wasn't complete yet. Oops. How do I get it back? Well SharePoint allows you to retrieve files deleted from the site using the Recycle Bin. 

Go to My Sites > site where you deleted the file > Recycle Bin.

<img width="1274" height="789" alt="sharepoint8-13" src="https://github.com/user-attachments/assets/1b49037f-e9a5-4879-8490-031a53b06298" />

You will see the following page. As you can see, I mistakenly deleted the ticket for [the Teams tutorial](https://github.com/blizzardsnowlington/trixie.local-virtual-network-documentation/wiki/Microsoft-Teams-Tutorial), which is still in progress! To restore it, select it and click Restore:

<img width="942" height="315" alt="sharepoint8-14" src="https://github.com/user-attachments/assets/0cc0574a-aa99-4dba-93f1-ea32feb3e804" />

## Creating a Communication Site

An IT ticketing system is a great example of a Team Site, where all users need interactivity with the site. However, some sites require much less interactivity, with only a small number of users editing the site and everyone else simply viewing it.

Let's create a Communication Site using a blank template. As you can see I'm very creative, so I literally gave it the name "blank".

<img width="1271" height="793" alt="sharepoint11" src="https://github.com/user-attachments/assets/350c482a-e9f2-4736-8981-eefa1efceddf" />

### Creating a News Post

I want to create a News Post and send it out. I'll click Create > News Post > select Topic Overview template > Use this template. Then a WordPress-like editor like seen below will appear. This is basically a content management system (CMS) for your sites on SharePoint.

<img width="1272" height="792" alt="sharepoint12" src="https://github.com/user-attachments/assets/22d66d25-4021-4728-a880-1ad6afad96ad" />

I'm proud of this extremely simple and low effort example. Let's ship it out. Click Publish news at the top right, and you'll be able to select who to email it out to. As you can see, I sent it to the helpdesk group and CC'd Trixie because she isn't in the group.

<img width="827" height="778" alt="sharepoint13" src="https://github.com/user-attachments/assets/851cdd46-9340-4681-a962-c7a739661d57" />

### Controlling Site Permissions

Only certain people should be able to see this website with nothing on it. Let's control the permissions for the site "blank". Click the "Site access" button at the top right. You'll see this menu where you can control permissions for users and groups. The user Blizzard Snowlington and the members of the helpdesk group have full control of the "blank" site.

<img width="341" height="395" alt="sharepoint15" src="https://github.com/user-attachments/assets/e94aa3aa-e9a4-4aa6-b7ba-7a206686453f" />

Let's add Trixie and give her read permissions. Pretty self-explanatory:

<img width="340" height="354" alt="sharepoint16" src="https://github.com/user-attachments/assets/10707f88-9243-49f8-a1f9-f041e09c46a6" />

### Editing Sites

This website is so empty it's starting to scare me a little bit. Let's change that.

Like WordPress, the site is divided into sections. If you click the + icon, you can add elements to any given section. Or you can drag and drop stock images from the toolbox on the right. You can also enable or disable comments on the bottom of the page.

<img width="1248" height="694" alt="sharepoint17" src="https://github.com/user-attachments/assets/b40f2ccd-bb25-46cd-8cde-3ac7edf5a875" />

Hit Publish changes, and you'll see the changes are now live.

<img width="1224" height="832" alt="sharepoint18" src="https://github.com/user-attachments/assets/e1abf9d6-41e5-4488-9e8e-dcb325004fbb" />
