## Project Links:
* [Project Specification](../blob/master/P4_Configure_an_Internal_Caching_DNS_Server.pdf)
* [Project Introduction Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=19a4934d-b9f1-4244-92c0-b28e0128d7c1)

## Hints for Internal Caching DNS Server (using pfsense):
* If you are using pfSense, use the "DNS Resolver".
* You must "forward" DNS requests that you do not know (are not yet cached).
* Turn off DNSSEC
* Make sure you are forwarding to UNI's servers of 10.120.16.10 and 10.120.16.11 in pfSense General Settings.
* Don't forget to set the LAN and DMZ machines to use pfSense as the DNS instead of the UNI servers.  Check this by issuing: `nslookup google.com` in a cmd window or terminal.

## Settings you should update
* Update both Windows 11 desktops to use the caching DNS instead of UNI's DNS servers.  How?  You'll have to update the dhcp service in pfsense to give out the caching DNS address instead.
* Update both the Windows server and Linux server to use the caching DNS.

## Demo Video
* Log into your Linux server.  You do not have to run the following commands with sudo.
  * Run the command `ip a` so that I can see your IP address
  * Run the command `resolvectl status` so that I can see your dns server (should be 192.168.2.1)
  * Run the command `ping -c 3 www.google.com` so that I can see you are connected to the Internet.
* Log into your Windows server as administrator.  
  * Click in the search bar, type `cmd`, and hit enter to bring up a command prompt.
  * Run the command `ipconfig` so that I can see your IP address
  * Run the command `nslookup` so that I can see your dns servers, then type `quit` and hit enter to quit the nslookup program. (should be 192.168.2.1)
  * Run the command `ping www.google.com` so that I can see you are connected to the Internet.
* Log into one of your two Windows 11 Desktops (I will take it on faith the other is configured the same)
  * Click in the search bar, type `cmd`, and hit enter to bring up a command prompt.
  * Run the command `ipconfig` so that I can see your IP address 
  * Run the command `nslookup` so that I can see your dns servers, then type `quit` and hit enter to quit the nslookup program. (should be 192.168.1.1)
  * Run the command `ping www.google.com` so that I can see you are connected to the Internet.


## Turning it in
* Log onto eLearning and go to this class
* Click into the Project Submission Area folder
* Select the correct project link
* Paste two links into the submission area by the deadline:
  * Link to your project documentation in google drive
  * Link to your demo video.

If you do not submit both links before the project deadline, you will only be eligible for half points for the project.

I will either give you full credit (or half points if turned in late) or a zero grade with feedback.  If you receive a zero grade, it means you need to take a look at my feedback, fix what was missed, and resubmit the project.  You can resubmit the project after the deadline and still receive full points as long as you initially submitted something before the deadline.  Often times, what is missing is something small in the documentation or demo, and it does not take long to fix.  Once I receive your resubmission, I'll check your work again.