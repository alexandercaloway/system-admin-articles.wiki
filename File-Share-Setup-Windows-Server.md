# File Share Setup Windows Server

## Adding File Share Role To Server

Manage > Add Roles and Features > Next > Role-based or feature-based installation > choose the server > File and Storage Services > Next on Features > File and Storage Services > verify and install

## Creating A New Volume

File and Storage Services > Shares > right-click hostname > New Share > wizard > SMB Share (Quick)

On the next page of the wizard, it will ask you to choose a volume or enter a custom path. See the below image. But what is a volume?

<img width="769" height="565" alt="winfileshare1" src="https://github.com/user-attachments/assets/63ff5e6c-303c-4fdb-9df3-ace464020f99" />

A volume is a logical section of a storage device. The "C: Drive" in Windows by default takes the entire disk that isn't being used by other services (like the bootloader, the EFI partition, or the swap file). We can create another volume. Either:

Press Windows key > type Disk Management > select the "Create and format hard disk partitions"

or

Press Windows key + R > type "diskmgmt.msc" and hit Enter

This will open Disk Management:

<img width="764" height="602" alt="winfileshare2" src="https://github.com/user-attachments/assets/c8560463-8494-4579-839c-e7c4d45a039b" />

As you can see, I have around 80 gigs of storage on my C: drive. But I want to split this into two drives, and use the new drive for the file share. First, we have to shrink the C: drive:

Right-click C: drive > Shrink Volume 

This window will pop up. I will give the share 20 gigs of storage. However the real size of a share will differ depending on how many people are using it. For example, my college's file share had nearly 5 terabytes!

<img width="456" height="307" alt="winfileshare3" src="https://github.com/user-attachments/assets/bfb2a5bb-5ef0-43f9-882d-2e291b806c9b" />

Right-click on the unallocated space and select New Simple Volume. This will open a wizard. Unless you want to specify file system type, partition size, a folder location, or otherwise, you can probably just click through this.

As you can see, a new volume will be created. In my case, it's highlighted in a different shade because it's an extended partition. Extended partitions are caused due to a limit in the number of partitions per disk in the Master Boot Record (MBR) partitioning scheme. If that didn't make any sense, you can read up on it here: https://codefinity.com/blog/MBR-vs-GPT%3A-Understanding-Disk-Partitioning-Schemes

<img width="765" height="604" alt="winfileshare5" src="https://github.com/user-attachments/assets/03cf1c05-690f-4996-b0fd-ddb4ac37657e" />

## Creating New Share

Let's go back to Server Manager. Right-click the server again and enter the New Share Wizard. As you can see, there is now the X: drive available.

<img width="769" height="563" alt="winfileshare6" src="https://github.com/user-attachments/assets/f19fea93-88fb-4df3-8b0c-934ac1e2c11b" />

Go to the next page. Note the local and remote fileshare paths at the bottom of this window. This is how you will access the drive on the local host and remote computers respectively. In the remote path, note how it uses the DNS hostname followed by the name of the fileshare, "fileshare". The remote access path syntax can thus be described as:

\\[hostname]\[filesharename]

<img width="769" height="563" alt="winfileshare7" src="https://github.com/user-attachments/assets/15c10bed-2b25-40fb-933b-16d389f8ab2e" />

On the next page, make sure to select the "Encrypt data access" checkbox. This ensures traffic between remote computers and the server is kept confidential using encryption.

<img width="766" height="562" alt="winfileshare8" src="https://github.com/user-attachments/assets/0346ddc5-9ac9-4faa-b416-65781e0f939c" />

## Configuring Share Permissions

On the next page, we will configure permissions. Click "Customize Permissions" and the below window will appear:

<img width="777" height="525" alt="winfileshare9" src="https://github.com/user-attachments/assets/78d9fc02-39d0-49a9-8b3d-01dc8005680c" />

We want to make the most granular changes to permissions possible, so disable inheritance. Inheritance is when an object within a folder inherits permissions from that folder. Great for automation in large environments. Not great for this situation, though. 

Click "Disable Inheritance" > Remove all inherited permissions from this object.

Only the Administrators should remain. Click Add > Select a principal. In this window we can add a group, user, or computer. I'm going to add the superevilhackerclub group:

<img width="462" height="252" alt="winfileshare11" src="https://github.com/user-attachments/assets/54c97363-02ce-42ee-804e-9512bf0c66ef" />

Once you click add, you should see this. We're going to give the group full control because they're just pen testers, trust me bro.

<img width="928" height="600" alt="winfileshare10" src="https://github.com/user-attachments/assets/3ab90438-2c52-4bd8-8be0-7b3b6318a1d2" />

Apply > Create > The share will be created!

## Managing Access To The Share (Group Management)

We still have to add Trixie to the group because she's a super evil hacker. Let's go into AD and do that. Go to:

Tools > Active Directory Users and Computers > domain > Users

Trixie Fox is present at the bottom:

<img width="761" height="535" alt="winfileshare12" src="https://github.com/user-attachments/assets/718199ea-a11a-48d0-9a73-e723b6f742a2" />

Let's add Trixie to the superevilhackerclub group. Right-click her name and select Add to a group. The window should look familiar:

<img width="461" height="253" alt="winfileshare13" src="https://github.com/user-attachments/assets/bf2fb2cc-f312-475e-a353-6dddc6a0322e" />

Right click Trixie > select Properties > select Member Of. You will see she's in the group now!

<img width="412" height="543" alt="winfileshare14" src="https://github.com/user-attachments/assets/430e8561-37a4-43d8-8791-79f3b7fd0623" />

## Mapping a drive in Windows 11

I have logged into a Windows 11 Enterprise free trial VM that's joined to the domain as Trixie's domain account. Here's how to map the share:

(NOTE: Admin access is important for this so you have full control over File Explorer. Domain Users only have access to their home directory by default, so it may be easier to RDP in as an admin than to use the local user's account. I added Trixie to Domain Admins temporarily here.)

File Explorer > This PC > Right-click > Map network drive

This window will appear:

<img width="611" height="450" alt="winfileshare15" src="https://github.com/user-attachments/assets/77cdcd28-c132-44fd-b23a-e2c5733816a2" />

Remember, the remote path is "\\[domaincontrollerhostname]\[filesharename]". Enter that, and voila!

<img width="785" height="592" alt="winfileshare16" src="https://github.com/user-attachments/assets/bf416089-5c70-4852-8a29-5b137449f8a9" />