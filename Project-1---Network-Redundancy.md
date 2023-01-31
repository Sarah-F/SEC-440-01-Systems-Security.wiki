# Network Redundancy
* It is not uncommon to double the amount of equipment when addressing network, service and host redundancy.  You will note that you have two vyos systems (vyos1 and vyos2).  There are several ways to achieve redundancy, but VRRP is typically the choice when using vyos.  You will also note that you have a new version of VYOS than previously exposed to.  Some of the commands have changed such as gateway configuration.

* You have at your disposal, a few IP's on the SEC440-WAN and access to that network.
* Your very own LAN and OPT networks to do what you wish.  Consult the  [Network Assignments](https://docs.google.com/spreadsheets/u/0/d/1U-Z5782lk_AtCqzfND0rPV1MzNhMMXZSQ3lcWXZ58zY/edit) table for further details.

## References
* https://docs.vyos.io/en/latest/configuration/highavailability/index.html

-To do list
-Make sure network adapters are on the right nets
-Set passwords on the wan
-Set WAN ips correctly, set hostnames
-Set up xubuntu wan, SSH from xubuntu wan to vyos boxes in order to copy and paste commands

## xubuntu-wan configuration
* Click on the spinning icon in the top right-hand corner, click edit settings, select edit Wired connection 1, select IPv4 settings, click add, configure the following setting
<img width="599" alt="Screen Shot 2023-01-29 at 6 05 03 PM" src="https://user-images.githubusercontent.com/60114072/215360771-52c613de-670a-46ac-b8ca-b652d972c32e.png">

* Click save
* Open terminal ```ping 8.8.8.8``` to check internet connection
![image](https://user-images.githubusercontent.com/60114072/212952966-6c3248bb-e8b0-4846-a4ad-4b83d95f6f42.png)

## xubuntu-lan configuration
* On the vcenter homepage, click edit settings, change network adapter 1 to SEC440-01-LAN-sarah.fornaldes

* Click on the spinning icon in the top right-hand corner, click edit settings, select edit Wired connection 1, select IPv4 settings, click add, configure the following setting
<img width="598" alt="Screen Shot 2023-01-29 at 6 17 57 PM" src="https://user-images.githubusercontent.com/60114072/215361354-b441af1b-ce45-483e-bf36-cacff8d39dd2.png">

* Click save

## vyos1 configuration
* On the vcenter homepage, click edit settings, change network adapter 2 to SEC440-01-LAN-sarah.fornaldes
![image](https://user-images.githubusercontent.com/60114072/212947150-3b08c203-224c-4a45-bbb2-9e3bdc550b3d.png)
* Log into vyos1 box
https://github.com/Sarah-F/SEC350-Tech-journal/wiki/Lab-01.1---Routing-and-DMZ
```
show interfaces
configure
set system host-name vyos1-sarah
set interfaces ethernet eth0 description "To WAN"
set interfaces ethernet eth0 address 10.0.17.25/24
set interfaces ethernet eth1 description "To LAN"
set interfaces ethernet eth1 address 10.0.5.2/24
# Set default gateway and DNS server to SEC-350-Gateway Firewall (10.0.17.2), points WAN interface to the internet
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
show interfaces
# Nat rules
configure
set nat source rule 10 description "NAT FROM LAN to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
commit
save
show nat source rule 10
#Configuring DNS forwarding
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding system
set service ssh listen address 0.0.0.0
commit
save
show service
ping google.com
```
![image](https://user-images.githubusercontent.com/60114072/212966627-a2fc035d-f93f-4c3a-a51a-dcd6141b10dd.png)

## vyos2 configuration
* On the vcenter homepage, click edit settings, change network adapter 2 to SEC440-01-LAN-sarah.fornaldes
![image](https://user-images.githubusercontent.com/60114072/212947516-426e13e8-a2e2-4925-aa06-8f95bab14adb.png)
```
show interfaces
configure
set system host-name vyos2-sarah
set interfaces ethernet eth0 description "To WAN"
set interfaces ethernet eth0 address 10.0.17.85/24
set interfaces ethernet eth1 description "To LAN"
set interfaces ethernet eth1 address 10.0.5.3/24
# Set default gateway and DNS server to SEC-350-Gateway Firewall (10.0.17.2), points WAN interface to the internet
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
show interfaces
# Nat rules
configure
set nat source rule 10 description "NAT FROM LAN to WAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade
commit
save
show nat source rule 10
#Configuring DNS forwarding
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding system
set service ssh listen address 0.0.0.0
commit
save
show service
ping google.com
```
![image](https://user-images.githubusercontent.com/60114072/212970046-f9cec753-0e61-4788-a3b1-b17c1db3147b.png)

## Set up web01
* On the vcenter homepage, click edit settings, change network adapter 1 to SEC440-01-LAN-sarah.fornaldes
![image](https://user-images.githubusercontent.com/60114072/214350096-2416db95-59a4-4480-b38e-d3a2cca597c1.png)

### To reset root password
* Power on to web01, click e at the boot menu
* After you press ```e``` from keyboard you would see a lot of text which may be clipped as per the size of your screen.
* Search for the text ```rhgb quiet``` and replace it with ```init=/bin/bash```.
* Once done editing press ```ctrl+x``` and it will start booting with specified parameter. And you will get bash prompt.
* Now check the status of root partition by running ```mount | grep root``` on the single user mode.
* You may notice that root partition is reported to be 'ro' (Read Only). We need to have read-write permission on root partition to change the root password, to do so use the following command: ```mount -o remount,rw /``` then rerun the ```mount | grep root``` command to. ensure the changes were made
<img width="561" alt="Screen Shot 2023-01-22 at 2 34 40 PM" src="https://user-images.githubusercontent.com/60114072/213936362-d3f4ed9a-3603-4e21-8d20-ae1437876a92.png">

* Now you can change the root password by typing the passwd command. But that is not done. We need to relabel SELinux context. If we skip relabeling the whole SELinux context we would be able to login using using password. Type ```passwd root``` (your username), then enter. your new password twice. Then enter the following command ```# touch /.autorelabel```
* Reboot using the following command ```exec /sbin/init``` and login again to root account and see if everything works
<img width="608" alt="Screen Shot 2023-01-22 at 2 38 25 PM" src="https://user-images.githubusercontent.com/60114072/213936489-07b6b054-6eda-426f-9996-46a766475275.png">

### Configure web01 IP address:
* log into web01
* type ```nmtui```
* select edit a connection
  * Change IPv4 from automatic to manual
  * IP addr: 10.0.5.100/24
  * Gateway and DNS servers: 10.0.5.2
<img width="689" alt="Screen Shot 2023-01-30 at 8 46 44 PM" src="https://user-images.githubusercontent.com/60114072/215639333-2a5cff53-d0bf-4e5b-be6c-8e24440f2733.png">


* Edit back to main menu of nmtui and select set system hostname, change hostname to web01-sarah

### Set up port forwarding, http to web01
* Go back to vyos1
```
configure
show nat destination
set nat destination rule 10 description "HTTP->WEB01 on WAN"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 10.0.5.100
set nat destination rule 10 translation port 80
commit
save
show nat destination rule 10

set nat destination rule 20 description "SSH->WEB01 on WAN"
set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 10.0.5.100
set nat destination rule 20 translation port 22
show nat destination rule 20
```
* Repeat for vyos2

* Go back to web01 and ```ping 8.8.8.8```. to test connection to internet
<img width="492" alt="Screen Shot 2023-01-22 at 3 46 10 PM" src="https://user-images.githubusercontent.com/60114072/213939556-f9a730b4-7ed4-4bc8-92a1-6e45c329a13b.png">

### Two-Factor Authentication
* Do the following on web01
https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-8
  * To install epel repository and the Google Authenticator PAM module, Start a terminal session and type:
```
sudo yum search epel
sudo yum install epel-release
sudo yum install google-authenticator qrencode-libs
yum install google-authenticator
google-authenticator
```
* You will be presented with a QR code, but the screen will cut it off. Instead open the Google Authenticator app, press the plus sign in the bottom right corner, click enter a set-up key, Account: root@localhost:localdomain, and then enter the key at the bottom of the QR code.
    * You will be first asked: Do you want authentication tokens to be time-based (y/n) y. Answer yes to that and you’ll be presented with a QR code. Scan that code with the Google Authenticator app, so you can add that account to your two-factor authentication app on your mobile device. You will also want to copy and save the emergency codes you are presented.
    * Next you will be asked: Do you want me to update your "~/.google_authenticator" file (y/n) y
    * Then you will be asked: Do you want to disallow multiple uses of the same authentication token? This restricts you to one login about every 30s, but it increases your chances to notice or even prevent man-in-the-middle attacks (y/n) y
    * After that you will be asked: By default, a new token is generated every 30 seconds by the mobile app. In order to compensate for possible time-skew between the client and the server, we allow an extra token before and after the current time. This allows for a time skew of up to 30 seconds between authentication server and client. If you experience problems with poor time synchronization, you can increase the window from its default size of 3 permitted codes (one previous code, the current code, the next code) to 17 permitted codes (the 8 previous codes, the current code, and the 8 next codes). This will permit for a time skew of up to 4 minutes between client and server. aptDo you want to do so? (y/n) n
    * Finally, you will be asked: If the computer that you are logging into isn't hardened against brute-force login attempts, you can enable rate-limiting for the authentication module. By default, this limits attackers to no more than 3 login attempts every 30s. Do you want to enable rate-limiting (y/n) y
  * Configuring OpenSSH to Use MFA/2FA

```
sudo cp /etc/pam.d/sshd /etc/pam.d/sshd.bak
sudo nano /etc/pam.d/sshd
```

* add the following line to the end of the /etc/pam.d/sshd file

```
auth       required     pam_google_authenticator.so
```

* Save and exit the file
![image](https://user-images.githubusercontent.com/60114072/214340895-2cfeb9b3-a56d-497d-b11a-a177da6c6973.png)

```
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo nano /etc/ssh/sshd_config
```

* Change ChallengeResponseAuthentication from no to yes
* Save and exit the file

```
sudo systemctl restart sshd.service
```

* Go to xubuntu-lan and ssh into web01

```
ssh root@10.0.5.100
```
![image](https://user-images.githubusercontent.com/60114072/214357549-6d418992-8c42-40a2-b40c-78690c4b3cfb.png)


## Set up vrrp
https://docs.vyos.io/en/latest/configuration/highavailability/index.html
### Configure VRRP group on vyos1
```
configure
set high-availability vrrp group WAN vrid 10
set high-availability vrrp group WAN interface eth0
set high-availability vrrp group WAN priority '200'
set high-availability vrrp group WAN address 10.0.17.115/24

set high-availability vrrp group LAN vrid 20
set high-availability vrrp group LAN interface eth1
set high-availability vrrp group LAN priority '200'
set high-availability vrrp group LAN address 10.0.5.1/24

show high-availability vrrp
commit
save
```

### Configure VRRP group on vyos2
```
configure
set high-availability vrrp group LAN vrid 20
set high-availability vrrp group LAN interface eth1
set high-availability vrrp group LAN priority '100'
set high-availability vrrp group LAN address 10.0.5.1/24

set high-availability vrrp group WAN vrid 10
set high-availability vrrp group WAN interface eth0
set high-availability vrrp group WAN priority '100'
set high-availability vrrp group WAN address 10.0.17.115/24

show high-availability vrrp
commit
save
```
 * Nat Rules (already done)

## Install Apache on web01
* Open web01
```
sudo yum update
yum install httpd
systemctl start httpd
systemctl enable httpd.service
firewall-cmd --add-service=http --permanent
firewall-cmd --reload
```

## Change xubuntu gateway
* Change xubuntu gateway to the IP address for your vrrp
<img width="566" alt="Screen Shot 2023-01-30 at 11 37 38 PM" src="https://user-images.githubusercontent.com/60114072/215666649-848e6707-bd3d-4882-9261-148ec244acb1.png">

## Demo Video Commands
* From WAN, using arp, determine the real firewall host behind your virtual IP
```
arp -a
```
* From xubuntu-lan, determine active firewall using tracepath 10.0.17.2
```
tracepath -m 4 -b champlain.edu
```
* Active WAN and LAN firewalls should be either vyos 1 or 2.
* Kill the active firewall (it should be vyos1 or vyos2 for the active WAN/LAN connections
```
This is done manually, disconnect the network in vsphere
```
* Port forwarding should work from WAN to a virtual IP that fronts a team of vyos firewalls ->Web01
  * http (2 points)
```
curl http://10.0.5.100
```
  * ssh (2 points)
     * with MFA (1 point)
```
ssh root@10.0.5.100
```
* xubuntu-lan should still be able to route to the internet (3 points)
```
ping google.com
```
* tracepath/traceroute from xubuntu-lan should show the first hop as the redundant firewall.
```
tracepath -m 4 -b champlain.edu
```

## How I fixed not being able to curl and ssh on xubuntu-lan when I turn off vyos1
* Go to web01, ```nmtui```, change the gateway and dns servers to 10.0.5.1
![image](https://user-images.githubusercontent.com/60114072/215805054-dd11fe09-b640-413a-a6f2-ec4af54edfe3.png)




## Reflection:
* This assignment was interesting. I had some trouble getting xubuntu-lan to connect to the internet, the issue turned out to be an incorrect source nat rule on my vyos machines, I had the source address set to 10.0.17.0/24, when it should have been set to 10.0.5.0/24, so I fixed that and was able to connect to the internet. I also had trouble curling and sshing to web01 when I turned off my vyos1 firewall, I was unable to resolve this issue.