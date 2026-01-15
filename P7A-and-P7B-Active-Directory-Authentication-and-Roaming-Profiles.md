## Project Links:
* [Project Specification](../blob/master/P7A_and_P7B_Active_Directory.pdf)
* [Project Introduction Video 7A](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=2a39f98c-206b-46e6-9d80-b2b1011861fd)
* [Project Introduction Video 7B](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=914a6518-1f67-4be1-a2e1-b2b80118464d)

## Configuration Hints:
* Here is a nice guide on how to add your Workstations to the domain once you've promoted Windows 2022 to an AD server: https://woshub.com/add-computer-to-active-directory-domain/
* If you used Linux/bind9 as your DNS server, you need to change your DNS Windows 11 Workstation settings to now point to the Windows domain controller first.  (Windows uses DNS in a hacky way to make active directory work.)
* Take a snapshot in vSphere of your Windows 2022 server before you begin.
* Make sure both of your LAN workstations have different names.
  * Here is an article to show you how. https://support.microsoft.com/en-us/windows/rename-your-windows-device-750bc75d-8ff8-e99a-b9dc-04dff566ae74
* After adding your LAN workstations to your domain, remove the local users accounts (only leaving Administrator).
* Active directory actually connects computers to a domain using DNS.  When Windows server asks you to create a domain name, make sure it is different than the ones you've used before.  Something like ad.net or ad.loc is fine.

## Demo Video for 7A
* For the purpose of this demonstration, you should have two windows 11 workstations connected to the domain and two active directory users. 
* Log into one of your Windows 11 Workstations. (Make sure your other Windows 11 workstation is configured the same way, even though I don't make you show it on the demo video this time.)
  * Log in with the first active directory user.  Make sure your login screen shows that the windows 11 workstation is connected to a domain.
  * Log out.
  * Log in with the second active directory user.
  * Navigate to Local Users and Groups
  * Show me that none of the local accounts are enabled.

## Demo Video for 7B
* For the purpose of this demonstration, you should have two windows 11 workstations connected to the domain and two active directory users. 
* Log into the first Windows 11 Workstation with the first active directory user. 
  * Use notepad to create a user1.txt file on the desktop and another user1.txt file in their Documents folder.  Make sure to save the text files.  (They can contain anything.)
  * Log out.
* Log into the first Windows 11 workstation with the second active directory user.
  * Make sure they can't find the user1.txt file on the Desktop or in the Documents folder.
  * Log out.
* Log into the second Windows 11 workstation with the first active directory user.
  * Make sure they can find the user1.txt file both on the Desktop and in the Documents folder.

## Turning it in
* Log onto eLearning and go to this class
* Click into the Project Submission Area folder. (Note: there are separate areas for 7A and 7B with different deadlines.)
* Select the correct project link
* Paste two links into the submission area by the deadline:
  * Link to your project documentation in google drive (Note: You can use the same google doc for both 7A and 7B if you like.)
  * Link to your demo video.
* Also be sure to update your network diagram, even though you don't need to turn in the link.

If you do not submit both links before the project deadline, you will only be eligible for half points for the project.

I will either give you full credit (or half points if turned in late) or a zero grade with feedback.  If you receive a zero grade, it means you need to take a look at my feedback, fix what was missed, and resubmit the project.  You can resubmit the project after the deadline and still receive full points as long as you initially submitted something before the deadline.  Often times, what is missing is something small in the documentation or demo, and it does not take long to fix.  Once I receive your resubmission, I'll check your work again.
