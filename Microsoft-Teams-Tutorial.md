# Microsoft Teams Tutorial

## What is Microsoft Teams?

Microsoft Teams is a lot like Slack and Mattermost, an online platform for communication. However, Microsoft Teams offers significantly more built-in functionality for tasks like brainstorming in notes, collaborating on documents and spreadsheets, and even building sites. All with solid built-in permission management.

If you're surprised I'm glazing Microsoft like this, don't worry, I am too.

To get to Teams, click the waffle icon in the top left and select Teams.

<img width="1268" height="784" alt="teams1" src="https://github.com/user-attachments/assets/54d8ec4e-47cf-4b25-ac17-a794ed63d654" />

You will pop onto a site similar to below. Note the URL, teams.cloud.microsoft. Teams is so popular, Microsoft decided to give it its own .microsoft top-level domain. Wild.

<img width="1278" height="840" alt="teams2" src="https://github.com/user-attachments/assets/a6f33eb4-35e0-4e50-8a03-4a878e7ab7a9" />

## Creating A New Team

To make changes to this Teams interface, such as adding a new Team, we need to click the Admin tab on the left side. Go to the Teams tab in the admin portal:

<img width="1203" height="520" alt="teams3" src="https://github.com/user-attachments/assets/0de4e2f0-21a9-4a77-b3b6-af906a64077e" />

As you see, we can add a Team using the button in this interface.

A Team is different than a usual MS365 Group because it is given its own channel in MS365. For example, the helpdesk group I created in [my SharePoint tutorial](https://github.com/blizzardsnowlington/trixie.local-virtual-network-documentation/wiki/Microsoft-SharePoint-Tutorial) is not Teams enabled, so there is no Teams channel for it in the second screenshot from the top of the article.

A wizard will pop up. Enter a Team name and description, as seen below:

<img width="800" height="742" alt="teams4" src="https://github.com/user-attachments/assets/516bdc1c-d558-4d4c-bfc0-1051dcd4f048" />

You can add a Team owner:

<img width="798" height="736" alt="teams5" src="https://github.com/user-attachments/assets/b1891252-4420-47e3-9843-cf66883b53b4" />

And Team members:

<img width="799" height="741" alt="teams6" src="https://github.com/user-attachments/assets/3527c209-ba72-407c-a40a-c9887a5e09f0" />

Then, you have to set a Team email address. This mimics the process for setting up a group because it actually is setting up a group behind the scenes. One way to look at it is, creating a Team is really just creating a Teams-enabled group.

You can also control the privacy settings. This group is set to private. It follows a Discretionary/Role-based Access Control model. Trixie is head of the marketing Team, so she gets full control of it. If this were following a Mandatory Access Control model, Blizzard would have full control of all resources because he's leader of the knights. I wonder if there's some fancy medieval term for that...

<img width="800" height="740" alt="teams7" src="https://github.com/user-attachments/assets/8b879567-d04c-4215-8bc9-351f886e3d8a" />

As you can see in the screenshot below, I... I mean Trixie signed in, and she can now see the General channel in Marketing. This channel was automatically created when we created the Team.

<img width="1274" height="831" alt="teams8" src="https://github.com/user-attachments/assets/8eaf8896-3dd1-4af4-8f3c-4d23f926b6cd" />

## Features of Microsoft Teams

Microsoft Teams also automatically creates a Team for the whole organization, i.e., Knights of ProxMox. If you want to post it's as simple as clicking "Post in channel".

<img width="1270" height="789" alt="teams9" src="https://github.com/user-attachments/assets/4bbca70d-675c-42c4-b310-3b3c6cf64c79" />

If someone replies to you, you will also get a notification pop up on the highlighted areas. No notifications pop up because Trixie already read Blizzard's reply.

<img width="1273" height="790" alt="teams10" src="https://github.com/user-attachments/assets/7e40186a-9419-4838-9afc-a41e3809047c" />

In Teams, you have access to several apps. For instance, the screenshot below shows Trixie's use of Microsoft OneNote to take notes for her marketing plan. She can add textboxes, images, and even draw on the screen.

<img width="1203" height="743" alt="teams11" src="https://github.com/user-attachments/assets/f5953193-807b-4e69-a528-595620700840" />

She also has access to Microsoft Loop, a WordPress-like content management system for creating documents. If you click the + button in Loop, you can see a large number of options to add in, including "Mermaid."

<img width="1273" height="792" alt="teams12" src="https://github.com/user-attachments/assets/7691a6bd-457b-4438-900d-7ffe76a87b6c" />

## Integration With SharePoint

If you click the + on the top taskbar, however, you can add new tabs for new apps. Teams has major integration with other apps, which is very helpful. This integration includes SharePoint. If you add SharePoint, you'll see this screen:

<img width="597" height="602" alt="teams13" src="https://github.com/user-attachments/assets/c4c44bca-b6bf-4144-9225-c000bf1ddaf3" />

When you create a MS365 group, you also create an associated site. In our case, creating the marketing Team also created a marketing site. Select Home, and the Home page will pop up within the Microsoft Teams interface!

<img width="1270" height="791" alt="teams14" src="https://github.com/user-attachments/assets/4eead865-2838-4682-ace3-970fb3bb26ab" />

We can also view this site in SharePoint. Click the waffle icon > SharePoint:

<img width="320" height="409" alt="teams15" src="https://github.com/user-attachments/assets/2c0a2659-6c9f-43dc-8864-571fec7b6a4a" />

Navigate to the My Sites tab on the left sidebar. You can see the marketing site:

<img width="1271" height="788" alt="teams16" src="https://github.com/user-attachments/assets/aaeb4076-8226-42dd-8291-c8ef4fb82e66" />

When we go to this site, we can see the marketing notes that Trixie made in Teams, integrated into SharePoint!

<img width="945" height="742" alt="teams17" src="https://github.com/user-attachments/assets/9392f8e2-cd41-445c-b7d9-a3ffdb85f4c0" />

## Removing A User From A Team

Trixie wants to remove Blizzard from the marketing group to align with the role-based access control model. She can do that by going to:

Three dots on side of team > Manage team > Members > Members and Guests:

<img width="1278" height="790" alt="teams18" src="https://github.com/user-attachments/assets/1ad07ec5-f85e-46e3-847f-5d8e388d2348" />


Click the X at the end of the member you want to remove. Easy as that:

<img width="866" height="169" alt="teams19" src="https://github.com/user-attachments/assets/721a8bba-14fe-4645-9399-e71d56f21461" />
