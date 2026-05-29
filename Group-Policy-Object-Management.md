# Group Policy Object Management

This is a section of this wiki's Active Directory Domain Services Setup article. For more information about this, see the "Group Policy" section of said article.

## Group Policy

Group Policy is a way to centrally manage all the computers on your network. A great example of this is setting a password policy for the organization. As quantum computing grows stronger, long passwords are becoming more vital to increase team for incident response teams. Here's how to create a Group Policy Object (GPO) for a password length requirement:

Tools > Group Policy Management > Forest > Domain > Group Policy Objects > right-click > New

You should see something like this:

<img width="761" height="534" alt="adds9" src="https://github.com/user-attachments/assets/d89c4e22-11ca-41d2-aabf-2d38a7b3b369" />

Name your new GPO, right-click it in the window, and click "Edit". You'll then see something like this:

<img width="794" height="570" alt="adds10" src="https://github.com/user-attachments/assets/9d9db6ef-b1bc-4ae9-8d53-e0c61cd10f88" />

Group Policy is based on keys in the [Windows Registry](https://learn.microsoft.com/en-us/troubleshoot/windows-server/performance/windows-registry-advanced-users). Just as Local Group Policy controls settings on the local computer, Group Policy on a domain controller controls these settings across a domain. Dive into the menu in this order to find the Password Policy object:

Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy

Here, we can set up several settings relating to password policies, including minimum password length, length audits, and complexity requirements. I double-clicked on them to create the config in the image below:

<img width="797" height="569" alt="adds11" src="https://github.com/user-attachments/assets/5250024d-c22e-43db-8d59-04822b59e4eb" />

(NOTE: I would have set the minimum password length to 16 or even 18 personally but Microsoft caps it at 14 for some lame reason.)

Let's test it. Go to:

Tools > Active Directory Users and Computers > domain > Users > right-click user > Reset Password

You should see this window below. Select the "User must change password on next logon" checkbox:

<img width="763" height="534" alt="adds12" src="https://github.com/user-attachments/assets/d58b9aaa-8078-4dbd-aec4-2c62a1321c8a" />

Logout, log back in. It'll ask for a new password, and if the password is too small or too simple:

<img width="601" height="528" alt="adds13" src="https://github.com/user-attachments/assets/cb835f9f-60e8-4cc2-aa1d-2ca266938fe2" />