CardBook works with the popular **Synology NAS devices**. Some users however report that the sync performance gets quite low when having more than, say, 300 contacts.

Install the **CardDav Server** App from the package centre. There is not much to configure in the App - you can only chose the ports to use and whether you want to activate https (and if so, if requests are automatically forwarded to https).

# Configuration with http
Let's assume you use http with port 8008.

First and foremost you need to set up port-forwarding on your router for the port 8008 to your Synology. How this is done depends of your router model, you will certainly find instructions on this with some research. 

_**Configure CardBook with this URL:**_

http://**yourddns.tld**:8008/addressbooks/users/**YourUsername**/addressbook/

# Configuration with https (with a letsencrypt certificate)
For https, you will first need to forward port 8443 from your router to the Synology.

Note that the connection via https will fail if there is only a self-signed certificate to the domain (as is the default), so you will need a recognised certificate. Since DSM 6 it is possible, however, to install a free certificate from letsencrypt on the Synology. There are plenty of manuals around on how to achieve this, and it is quite an easy process (hint: you will need to forward port 80 to the Synology for a letsencrypt certificate to be installed).

If you have more than one certificate installed on your Synology, make sure select the right certificate for the CardDav Server app. For this, click "Configure" on the Certificates page of your Synology and adjust as necessary.

_**Configure CardBook with this URL:**_

https://**yourddns.tld**:8448/addressbooks/users/**YourUsername**/addressbook/


