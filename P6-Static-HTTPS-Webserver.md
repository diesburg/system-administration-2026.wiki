## Project Links:
* [Project Specification](../blob/master/P6_Serve_static_web_content_securely.pdf)
* [Project Introduction Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=6c366ffb-8f31-42e1-9d02-b2ac0118c88f)


## Configuration Hints:
* This project requires port-forwarding from the WAN to the webserver on the DMZ
* For those of you that finished the external DNS server, you will also need to provide A records for the WAN interface of pfsense.  For example, on your WAN machine, perform nslookup <your-domain.com>.  Does it just give back a 192.168.x.x address?  You need to create an additional A record for <your-domain.com> that points to the 10.161.x.x WAN interface.

## Demo Video
* Log into your Windows 2022 Server and open a web browser
  * Put the IP address of your web server (if you did not do the external DNS project) or your fully qualified domain name (like www.diesburgrocks.com) into the URL.  The webpage should display in https.  It is ok if you have to accept the self-signed certificate to connect.)
 * Log into one of your two Windows 11 Desktops in the LAN (I will take it on faith the other is configured the same).  Open a web browser.
   * Put the IP address of your web server (if you did not do the external DNS project) or your fully qualified domain name (like www.diesburgrocks.com) into the URL.  The webpage should display in https.  It is ok if you have to accept the self-signed certificate to connect.)
* Log onto your WAN Windows 11 machine.  (Hint: This machine should be configured to use the external port-forwarded interface to pfsense as the web server.  This may mean you need to add a record to your DNS server to also point to the external IP address of pfsense.)  Open a web browser.
   * Put the external IP address of pfsense (if you did not do the external DNS project) or your fully qualified domain name (like www.diesburgrocks.com) into the URL.  The webpage should display in https.  It is ok if you have to accept the self-signed certificate to connect.)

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