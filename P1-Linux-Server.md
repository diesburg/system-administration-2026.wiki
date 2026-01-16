## Project Links
* [Project Specification](../blob/master/P1_Getting_Started_With_Linux.pdf)
* [Project Introduction Video #1]
* [Project Introduction Video #2]

## Resources to Begin
* [Hyper-V manual](https://docs.google.com/document/d/1VRnJSrBD0ELUaLCGZqcrbw7yq4nBomVpEKdDWggL2ZE/edit?tab=t.0#heading=h.lj139gyx90wj)
* [Project Documentation Template](https://docs.google.com/document/d/16e_vgIgrFtsupy5TbC0yI7Nc3Q_REGRJA_PwnfY0Vp8/edit?tab=t.0) (please copy into your Google folder and modify)

## Demo Video
Take a look here for [help creating your first demo video](Creating-Demo-Videos).
* Log into your server.  You do not have to run the following commands with sudo.
* Run the command `ip a` so that I can see your IP address
* Run the command `resolvectl status` so that I can see your dns servers
* Run the command `ping -c 3 www.google.com` so that I can see you are connected to the Internet.

## Configuration Hints
* If you want to change the network IP after installation, you need to go into /etc/netplan/ and edit the .yaml file.  Then issue `sudo netplan apply` on the command line.
* You can edit files by using the command line editor nano.  You save and exit by holding down CTRL plus tapping x.

## Turning it in
* Log onto eLearning and go to this class
* Click into the Project Submission Area folder
* Select the correct project link
* Paste two links into the submission area by the deadline:
  * Link to your project documentation in google drive
  * Link to your demo video.

If you do not submit both links before the project deadline, you will only be eligible for half points for the project.

I will either give you full credit (or half points if turned in late) or a zero grade with feedback.  If you receive a zero grade, it means you need to take a look at my feedback, fix what was missed, and resubmit the project.  You can resubmit the project after the deadline and still receive full points as long as you initially submitted something before the deadline.  Often times, what is missing is something small in the documentation or demo, and it does not take long to fix.  Once I receive your resubmission, I'll check your work again.
