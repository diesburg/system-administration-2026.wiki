## Project Links:
* [Project Specification](../blob/master/P2_Getting_Started_With_Windows_Server.pdf)
* [Project Introduction Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=4100bb3a-b2f5-4dcc-ba80-b27901296335)
* [Configuring Networking and Installing VMware Tools](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=cd6e5669-5f26-4fc9-a019-b27b011e9bd3)

## Demo Video
* Log into your server as administrator.  
* Click in the search bar, type `cmd`, and hit enter to bring up a command prompt.
* Run the command `ipconfig` so that I can see your IP address
* Run the command `nslookup` so that I can see your dns servers, then type `quit` and hit enter to quit the nslookup program.
* Run the command `ping www.google.com` so that I can see you are connected to the Internet.

## Configuration Hints:
* This project is relatively straight-forward.  Unlike the Windows 11 virtual machines installed in later projects, Windows Server 2022 does not yet require a TPM.
* Set your IP address by right-clicking on the Internet symbol in the bottom right of your toolbar, selecting "Open Network & Internet Settings", selecting "Change adapter options", right-clicking on Ethernet0, select Properties, click on "Internet Protocol Version 4 (TCP/IPv4), and click the Properties button.

## IP Address Settings
* Please fill in the proper IP address, Subnet mask, and Default gateway.  Your IP address should be 10.161.\<vSphere folder number\>.\<host number you assign\>.  The Subnet mask should be 255.255.255.0 if your network is a /24.  The default gateway should be 10.161.\<vSphere folder number\>.1  The gateway is the way "out" to the Internet, and by common configuration, should almost always be .1
* UNI's internal DNS servers are 10.120.16.10 and 10.120.16.11 (yes, these are in a private subnet space)
* Never trust the Internet symbol in your toolbar!  Instead, click in the search area and type `cmd`.  This brings up a command shell.  Try to run commands like `ping` with both IP addresses and domain names like google.com to make sure things are connected.

## Turning it in
* Log onto eLearning and go to this class
* Click into the Project Submission Area folder
* Select the correct project link
* Paste two links into the submission area by the deadline:
  * Link to your project documentation in google drive
  * Link to your demo video.

If you do not submit both links before the project deadline, you will only be eligible for half points for the project.

I will either give you full credit (or half points if turned in late) or a zero grade with feedback.  If you receive a zero grade, it means you need to take a look at my feedback, fix what was missed, and resubmit the project.  You can resubmit the project after the deadline and still receive full points as long as you initially submitted something before the deadline.  Often times, what is missing is something small in the documentation or demo, and it does not take long to fix.  Once I receive your resubmission, I'll check your work again.