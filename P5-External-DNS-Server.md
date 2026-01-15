## Project Links:
* [Project Specification](../blob/master/P5_Configure_an_External_DNS_Server.pdf)
* [Project Introduction Video - Inside the LAN and DMZ](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=47d1760b-fe30-42ac-9cc6-b29901298e0c)
* [Project Introduction Video - Getting it to work in the WAN with port forwarding](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=5d26f7c1-67d8-4a04-998d-b29c011acb84)

## Hints for External DNS Server (General):
* If you are using bind9, make sure your trusted zones include LAN/DMZ/and WAN subnets
* You must forward DNS requests that you do not know.  [Windows Server Forwarders](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a40447f1-6f07-4ccb-9e6c-b1410126c51b)
* You must have at least one A record and one reverse ptr for your domain
* Pick a domain that does not exist (e.g. nslookup fails on the regular internet)
* I'll want to test the DNS server from the LAN, DMZ, and WAN.  This means you need a test machine on the WAN and should port-forward (see section below)

## Hints for External DNS Server (Windows):
* Creating A records and PTRs for your domains and the need to add pfsense as a forwarder - [Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a40447f1-6f07-4ccb-9e6c-b1410126c51b)

## Hints for Port Forwarding your External DNS Server to your WAN:

* <img width="483" alt="test-machine" src="https://github.com/diesburg/system-administration/assets/41272823/bcde1582-a41d-4d22-9c60-c47a870832ea">

* Create a new virtual machine (e.g. Win 11 desktop).  Give it a WAN IP address.  The next issue will be how to forward requests from the WAN into your private DMZ subnet.  The proper way to do this is to enable Network Address Translation (NAT) to port-forward all external requests to pfsense's external interface on port 53 (the DNS port) to your DNS server.  [Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=af8ac5bd-7545-41bf-8017-b12d0139da45)
* You will need to make a NAT rule in pfsense.  To do this, go to Firewall->NAT. (not Rules)

There are two important configurations you need to make to make sure a machine from your WAN (private subnet) can port-forward to a DNS server in your DMZ (private subnet):
1. Go into your pfSense browser menu.  Interfaces -> WAN.  Scroll to the second-to-last checkbox and uncheck "Block private networks".  Save.
2. Go into your pfSense browser menu.  System -> Advanced -> "Firewall & NAT" tab.  In the Network Address Translation box, look for "NAT Reflection Mode for Port Fowards".  Select Pure Nat.  Also check the box for "Enable NAT Reflection for 1:1 NAT".


## Demo Video
* Log into your external DNS server (could be Linux or Windows).  Bring up a command window or command line.  Substitute <your-domain> with your custom domain name in the commands below.
  * Run the command `nslookup <your-domain>`.  This command should resolve to your external DNS server.  (It's ok if it resolves to a localhost IP address). 
  * Run the command `ping www.google.com` so that I can see you are *still* connected to the Internet.
* Log into the other server and bring up a command window or command line.  
  * Run the command `nslookup <your-domain>`.  This command should resolve to your external DNS server. 
  * Run the command `ping www.google.com` so that I can see you are *still* connected to the Internet.
* Log into one of your two Windows 11 Desktops in the LAN (I will take it on faith the other is configured the same).  Bring up a command window.
  * Run the command `nslookup <your-domain>`.  This command should resolve to your external DNS server. 
  * Run the command `ping www.google.com` so that I can see you are *still* connected to the Internet.
* Log onto your WAN Windows 11 machine.  (Hint: This machine should be configured to use the external port-forwarded interface to pfsense as it's first DNS server, then one of the UNI DNS servers as the second DNS server.)
  * Run the command `nslookup <your-domain>`.  This command should resolve to your external DNS server. 
  * Run the command `ping www.google.com` so that I can see you are *still* connected to the Internet.

## Turning it in
* Log onto eLearning and go to this class
* Click into the Project Submission Area folder
* Select the correct project link
* Paste two links into the submission area by the deadline:
  * Link to your project documentation in google drive
  * Link to your demo video.
* Also be sure to update your network diagram, even though you don't need to turn in the link.

If you do not submit both links before the project deadline, you will only be eligible for half points for the project.

I will either give you full credit (or half points if turned in late) or a zero grade with feedback.  If you receive a zero grade, it means you need to take a look at my feedback, fix what was missed, and resubmit the project.  You can resubmit the project after the deadline and still receive full points as long as you initially submitted something before the deadline.  Often times, what is missing is something small in the documentation or demo, and it does not take long to fix.  Once I receive your resubmission, I'll check your work again.