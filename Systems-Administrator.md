You make the computer science club function - make sure it functions well!
## Duties
Include:  
Maintain the door access lists.  Send updated lists to operator  
Maintain the servers in the server closet  
Maintain the computers in the room that are available  
Maintain the network for members  
Monitor and log the network, make sure people are not torrenting or using our infrastructure inappropriately - otherwise we will lose it for sure.  
Help with network design and setup for SDC, MinneHack and LAN Parties

Does not include:  
The website - we have a webmaster for this  
Graphics - Not your job  

## Door Access
Send an email to operator@cs.umn.edu and CC acm@umn.edu with the updated members.txt and a message of the following format.

Hi Operator,

I have added more people to the door list for 2-204.

Thanks,
     System Admin


## SDC

## MinneHack

## LAN Parties
  
## Advice
We are given a subnet within the U of M's network and effectively allowed to do anything we want.  
What we cannot do, and will be caught as we are behind Kellers packet inspection:  
Tor Exit Node  
Email Server  
Torrenting  
Any sort of large, consistent uploading  
  

There is a network folder in the 'ACM Files' google drive.  Within there, there is a networking spreadsheet that shows the DNS entries for all our external facing IP's.  These are world wide accessible IP's that we have, there are a bunch.  We can have the DNS entries changed at any time we see fit.  
  
Currently we have the first IP as our firewall, and have a NAT subnet behind that. We then redirect IP's on the external IP's subnet through the firewall and have them as static IP's on the NAT subnet.  
  
Irene Jakobson is the liaison between ACM and Keller Hall IT.  She has helped defend our right to have a subnet over time, and helped us repeatedly with equipment and networking over the years. Be nice to her.  