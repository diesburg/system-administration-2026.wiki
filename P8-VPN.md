## Project Links:
* [Project Specification](../blob/master/P8_Configure_a_VPN.pdf)
* [Project Introduction Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=343ccf36-b822-4942-8dda-b2bf0118fd2f)

## Configuration Hints:
* I highly recommend using pfSense as your VPN server.  It makes the most sense because it is the "edge" device.
* I recommend going with Wireguard unless you want experience with another solution.
* Create a separate VPN interface with a subnet of 192.168.3.0/24 in pfsense for incoming connections.  Note: You do not need a new ethernet card to do this.  It should look something like this: [[https://github.com/diesburg/system-administration-2025/blob/83793fc38421d8bd213ecc95e3cd53087816cb24/images/P8_VPN_interface.png|pfsense-VPN]]
* Be sure to leave the boxes for "Block Private Networks" and "Block Bogon Networks" unchecked.
* You'll want to go to System -> Package Manager and list the available packages to install wireguard.  If you get an error, make sure pfsense has a good DNS server for itself under System -> General Setup.  (I add UNI's DNS servers: 10.120.16.10 and 10.120.16.11)  You may also need to reboot pfsense, even if you already have these DNS servers entered.
* Be sure to install wireguard clients on your WAN Windows 11 machine.  (Why not the LAN machines?  They are already in the network, so they don't need a VPN.)
* Create pfsense firewall rules from the VPN interface to block all traffic to the LAN but allow all other traffic.
* Be sure to update the firewall rules on pfsense WAN interface to allow connections to the VPN port. (Port-forwarding is not necessary, since we are connecting directly to pfsense.)
* You'll probably want to use a split-tunnel configuration on your Windows 11 WAN computer.  This means that it uses the VPN for all VPN and DMZ subnet requests, but uses your original IP address/DNS server for any other requests (including regular Internet requests).
* **Make sure to delete your pre-shared key if you don't use it.**  (You'll know what this means later.)

## Demo Video
* Log into pfsense. 
  * Click on Interfaces, and show me that you've created a new IP pool in the 192.168.3.0/24 subnet range called VPN.
  * Go to the Firewall and click on Rules.  Click on the VPN subnet.  Show me that you have blocked all traffic to the LAN but allowed all other traffic.
* Go to your WAN Windows 11 machine.
  * Start the VPN to connect to the network.
  * Open up a command line, run `ipconfig`, and show me that you are connected via a split tunnel to both the company (with an IP address in the 192.168.3.0/24 subnet) and to the regular internet with a WAN address.  Here is an example to give you an idea of what this looks like. [[https://github.com/diesburg/system-administration-2025/blob/e6486285f603ad84de47d15b0402978328c29204/images/P8_VPN_host.png|VPN-connected]]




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